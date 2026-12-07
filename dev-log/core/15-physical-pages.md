# K15 · 把可用 RAM 交给明确的页面所有者

第 K14 章的内核启动后能从两次预定异常返回，再进入串口控制台。下一步要让这个内核从 RAM 中取出一块自己可以写的空间。我们希望在串口看到它借出两块不同的内存，在其中一块写入并读回一个数，再全部归还。归还后再次借到同一个地址，说明这块内存可以重新使用。

引导器已把本次开机的内存地图交给内核，保存在 `AiriBootInfo` 中。地图说一段物理地址在开机时可以使用。可如果启动代码刚从中借走一页，地图里的用途还是 `AIRI_MEMORY_USABLE`，下次仅凭地图选地址会把同一页再借出去。页池因此在内核里保存两项状态，一项记录哪些页归它管理，另一项记录哪些页还在别人手里。

先用本章主机程序里的地址看懂分配。例如 `0x1000` 是池里能借出的第一项，紧随其后的 `0x2000` 存着内核。主机程序把它们当作整数推演哪一页能借。写好页池后，同一个算法会在 QEMU 启动的内核里读真实地图。那次得到的实际地址由串口给出，内核还会经过现有页表真的写读一次。两个观察都在 `K14` 的同一学习目录内完成。

<a id="page-ownership"></a>

## 一页能不能分配，需要两种状态共同判断

这个池按 4096 字节一块分配 RAM，这样一块对齐的物理内存叫页帧。相邻页帧的起点是 `0x0000`、`0x1000`、`0x2000` 等。页帧号乘 4096 就得到物理起点。主机程序中的一段可用范围从 `0x10003` 开始，到 `0x14000` 为止，右端地址本身已在范围外。`0x10000` 那一页的前三个字节不在这段范围里，整页交出去会包含池没有拿到的字节，所以只选起点为 `0x11000`、`0x12000`、`0x13000` 的三页。

一页的状态只需要一位。页号 `1` 的位置在数组第 `1 / 8 = 0` 个字节、按从低位起算的第 `1 % 8 = 1` 位。在 `struct airi_page_pool` 中，`managed` 的这一位表示 `0x1000` 归池管理，`allocated` 的同一位表示是否已经借出。不同状态会影响下一次调用。

| `managed` | `allocated` | 下一次能否借出 |
| --- | --- | --- |
| 0 | 0 | 跳过，这页从未交给池管理 |
| 1 | 0 | 可以借出，例如初始的 `0x1000` |
| 1 | 1 | 跳过，这页已有使用者 |

归还 `0x1000` 将 `allocated` 清成 0，`managed` 仍为 1。想归还从未纳入池的 `0x2000` 时，检查 `managed` 就会拒绝。物理页 0 始终保留，借页函数可以用返回值 0 表示未取得页。

首版索引低 1 GiB，每张位图有 `1 GiB / 4096 / 8 = 32 KiB`，两张合计 64 KiB，放在内核静态空间。固定的 QEMU 机器有 256 MiB 内存，实际哪些位置进入池仍由地图和保留范围决定。引导器待回收区域 `BOOT_RECLAIM`、ACPI 和帧缓冲在这一版均留在池外。初始化还会额外排除与内核映像相交的页，其中包含位图自身占用的内存。

用 `mkdir -p kernel/mm` 准备新增的内存实现目录，在已有 `include/airi` 下新建 `pages.h`。接口用 `uint64_t` 传递物理页起点，稍后在内核演示中才把它换成可访问的指针。

<!-- write: include/airi/pages.h -->
```c
#ifndef AIRI_PAGES_H // 物理页接口只声明一次。
#define AIRI_PAGES_H // 包含保护标记。
#include <airi/boot.h> // 分配器只消费稳定启动地图，不包含 Limine 协议。
#define AIRI_PAGE_SIZE 4096ull // 一个页帧的字节数。
#define AIRI_PHYSICAL_LIMIT (1024ull * 1024 * 1024) // 首版只管理低 1 GiB，固定目标内存为 256 MiB。
#define AIRI_PAGE_COUNT (AIRI_PHYSICAL_LIMIT / AIRI_PAGE_SIZE) // 位图可表示的页帧总数。
struct airi_page_pool { // 两张位图区分“允许管理”和“本分配器当前已借出”。
    uint8_t managed[AIRI_PAGE_COUNT / 8]; // 一位对应一个完整可用页帧。
    uint8_t allocated[AIRI_PAGE_COUNT / 8]; // 只对 managed 中的页面记借出状态。
    uint32_t total, free, hint; // 管理总页数、空闲页数和下一次扫描起点。
};
bool airi_pages_init(struct airi_page_pool *pool, const AiriBootInfo *info); // 初始化只接收有效地图，不回收加载器区域。
uint64_t airi_page_alloc(struct airi_page_pool *pool); // 返回物理页起点，耗尽返回 0；物理页 0 永不借出。
bool airi_page_free(struct airi_page_pool *pool, uint64_t physical); // 对齐、归属和借出状态均有效才释放。
void airi_memory_init(const AiriBootInfo *info); // 在真实 guest 上建立页池并演示分配、写入和回收。
#endif // 结束包含保护。
```

<a id="page-allocate"></a>

## 从启动地图建池，再登记借出和归还

新建 `kernel/mm/pages.c`，先让 `bit()` 和 `change()` 能访问一页对应的位。以 `0x1000` 所在页为例，`1u << 1` 产生 `0x02`，只有第二位为一。将该字节与掩码按位与，可以读取这一位。按位或可以置位，和掩码的反码按位与就能清位。同一个字节里其他页的状态在两次修改中都能保留。

<!-- write: kernel/mm/pages.c -->
```c
#include <airi/base.h> // 使用自己的字节清零实现。
#include <airi/pages.h> // 物理页状态与固定管理范围。
static bool bit(const uint8_t *map, uint64_t index) { // 读取某个页帧对应的一位。
    return (map[index / 8] & (1u << (index % 8))) != 0; // 商定位字节，余数定位字节中的位。
}
static void change(uint8_t *map, uint64_t index, bool value) { // 只修改当前页帧的一位。
    uint8_t mask = (uint8_t)(1u << (index % 8)); // 页号的低三位选择一个位掩码。
    if (value) // 借出或纳入管理时置位。
        map[index / 8] |= mask; // 按位或保留同字节其他页面的状态。
    else // 释放或排除范围时清位。
        map[index / 8] &= (uint8_t)~mask; // 取反掩码只清目标位。
}
```

接着追加 `airi_pages_init()`。它接到内核或主机程序提供的 `AiriBootInfo`，先调用第 05 章的 `airi_boot_validate()`。通过意味着本次会用到的地址相加可以表示，地图按地址排列且没有相交。出现重叠时直接返回 `false`，早于清零或写位图。

从验证过的地图中只取 `kind == AIRI_MEMORY_USABLE` 且起点低于 1 GiB 的段。先将右端截到 1 GiB，再将起点向上除到第一个完整页，将右端向下除到最后一个完整页之后。由于起点已经小于 1 GiB，用 `base + 4095` 向上取整也能表示。在 `managed` 中为 `first <= page < last` 的页置位。先将本次地图里的整页记下来，下一块仍在 `airi_pages_init()` 内，将要保留的页移出池。

<!-- append: kernel/mm/pages.c -->
```c
bool airi_pages_init(struct airi_page_pool *pool, const AiriBootInfo *info) { // 调用者持有 pool 的全部寿命。
    if (!pool || airi_boot_validate(info)) // 无效地图不参与任何地址计算。
        return false; // 不把损坏地图解释成可分配物理内存。
    airi_memset(pool, 0, sizeof(*pool)); // 初始所有页都不可管理且未借出。
    for (uint32_t i = 0; i < info->region_count; ++i) { // 按已验证的有序非重叠地图检查区域。
        const struct airi_memory_region *r = &info->regions[i]; // 只借用描述，不修改 BootInfo。
        if (r->kind != AIRI_MEMORY_USABLE || r->base >= AIRI_PHYSICAL_LIMIT) // ACPI、内核、设备和加载器区域均保持保留。
            continue; // 高于管理上限的 RAM 当前也不纳入页池。
        uint64_t end = r->base + r->length; // boot_validate 已排除加法溢出。
        if (end > AIRI_PHYSICAL_LIMIT) // 固定容量不能被高地址范围越界索引。
            end = AIRI_PHYSICAL_LIMIT; // 截到位图可表示的半开右端。
        uint64_t first = (r->base + AIRI_PAGE_SIZE - 1) / AIRI_PAGE_SIZE; // 起点向上取整，放弃不完整的第一页。
        uint64_t last = end / AIRI_PAGE_SIZE; // 右端向下取整，放弃不完整的最后一页。
        for (uint64_t page = first; page < last; ++page) // 只标记完全落入可用区的页。
            change(pool->managed, page, true); // 此时还没有任何页面借出。
    }
```

### 去掉仍在使用的页，再数出初始空闲量

主机地图的第一段将 `0x2000` 写为可用，但同一份 `info` 也写明内核刚好占用这一页。现在根据内核物理区间再做一次排除。只要页起点比内核的右端小，而且页的右端比内核起点大，两者就有重叠。这样即使内核只用到页内的几个字节，整页也不会借出。第 0 页单独清除作为返回 0 的约定。每检查一页就看它是否仍在 `managed` 中，用它数出 `total`。`allocated` 还全为零，`free` 从 `total` 开始。继续追加到 `airi_pages_init()`，到函数结束。

<!-- append: kernel/mm/pages.c -->
```c
    uint64_t kernel_end = info->kernel_physical_base + info->kernel_size; // 已验证的内核物理半开区间。
    for (uint64_t page = 0; page < AIRI_PAGE_COUNT; ++page) { // 一次扫描建立准确统计，同时额外保护内核范围。
        uint64_t start = page * AIRI_PAGE_SIZE; // 页号转换回物理起点。
        if (!page || (start < kernel_end && start + AIRI_PAGE_SIZE > info->kernel_physical_base)) // 页零作失败哨兵；任何与内核相交的页都保留。
            change(pool->managed, page, false); // 即使错误地把内核标成 usable，也不交给调用者。
        if (bit(pool->managed, page)) // 只有实际可管理页进入统计。
            ++pool->total; // 初始全部可管理页都还空闲。
    }
    pool->free = pool->total; // total 是容量，free 随借出和归还变化。
    pool->hint = 1; // 从页一开始查找，页零永不分配。
    return pool->total != 0; // 无完整可用页时明确拒绝启动后续机制。
}
```

### 先在位图登记，再把页地址交给调用者

在主机的十页地图中，`hint` 初值是 1，第一次扫描就遇到 `0x1000`。`airi_page_alloc()` 读到它属于 `managed` 且尚未 `allocated`，于是把借出位置一，将 `free` 从 10 减到 9，把下一次的起点 `hint` 移到页号 2，最后才返回 `0x1000`。第二次从页号 2 开始，`0x2000` 与内核相交，`managed` 为 0，接着选中 `0x3000`。从 `hint` 开始的扫描到达池尾时用取模回到前面，最多检查一圈。`free` 已为零时直接返回 0。

在 `pages.c` 末尾追加这段分配操作。当前启动路径只有一个 CPU，内核在这些调用之间串行访问位图。后续若允许多个执行者同时分配，需要把检查、置位及改计数放在同一段受保护的操作中。

<!-- append: kernel/mm/pages.c -->
```c
uint64_t airi_page_alloc(struct airi_page_pool *pool) { // 单核、不可抢占内核下串行修改位图。
    if (!pool || !pool->free) // 空池或耗尽不扫描、不修改统计。
        return 0; // 0 明确表示未取得任何页面。
    for (uint64_t n = 0; n < AIRI_PAGE_COUNT; ++n) { // 最多一圈，避免失配状态产生无限循环。
        uint64_t page = (pool->hint + n) % AIRI_PAGE_COUNT; // 越过上界后从零继续，位图索引总在范围内。
        if (!bit(pool->managed, page) || bit(pool->allocated, page)) // 保留或已借出的页面都不能再次借出。
            continue; // 检查下一个候选页。
        change(pool->allocated, page, true); // 在交出地址前先记录所有权。
        --pool->free; // 一次成功恰好减少一个空闲页。
        pool->hint = (uint32_t)((page + 1) % AIRI_PAGE_COUNT); // 下一次优先从当前页之后扫描。
        return page * AIRI_PAGE_SIZE; // 返回物理地址，不是可直接解引用的 C 指针。
    }
    return 0; // 统计失配也不得返回未拥有的页面。
}
```

### 归还一页以后，较低的地址可以再次借出

`airi_page_free()` 先确认物理地址是非零、在范围内的页起点。如果误把 `0x3001` 当作第二页归还，页内偏移为 1，这一步就返回 `false`，`0x3000` 仍在借出状态。对齐地址先除以 4096 换成页号，再核对它由本池管理且确实借出。第一次归还 `0x1000` 将借出位清零，`free` 加一，同时把 `hint` 降回较早的页号 1。第二次传同一个地址时该位已经是零，函数会在改计数前返回 `false`。

再次借出后会得到相同的物理地址。地址中没有借用次数，所以函数能拒绝尚且空闲时的重复归还，调用者仍必须保证归还后不会继续拿着旧地址读写或再归还一次。追加 `airi_page_free()`，到这里分配器的三个入口已经齐全。

<!-- append: kernel/mm/pages.c -->
```c
bool airi_page_free(struct airi_page_pool *pool, uint64_t physical) { // 调用者必须先结束所有借用与映射，再归还页。
    if (!pool || !physical || physical >= AIRI_PHYSICAL_LIMIT || physical % AIRI_PAGE_SIZE) // 拒绝空哨兵、越界和页内地址。
        return false; // 不让无效释放改变位图。
    uint64_t page = physical / AIRI_PAGE_SIZE; // 对齐地址换成唯一页号。
    if (!bit(pool->managed, page) || !bit(pool->allocated, page)) // 拒绝保留页和重复释放。
        return false; // 不增加空闲统计，也不让别人的页面进入空闲池。
    change(pool->allocated, page, false); // 页从已借出回到可借出。
    ++pool->free; // 恰好归还一个页面。
    if (page < pool->hint) // 下次可以尽早复用刚归还的低地址页。
        pool->hint = (uint32_t)page; // 缩短下一次扫描，不代表页面内容已清零。
    return true; // 状态改变后才报告归还成功。
}
```

<a id="page-direct-map"></a>

## 已拥有物理页，还要通过有效映射访问它

上一节用主机程序里的 `0x1000` 来计算页号。现在写 QEMU 内核里的演示函数 `airi_memory_init()`。启动时，内核主函数 `airi_kernel_main()` 会把这次启动的实际地图交给它，它再用内核静态对象 `pages` 保存页池。这一次真的要往借出的页写入数据。C 指针交给 CPU 访存时是虚拟地址，所以这里要为同一页找一个当前就能访问的虚拟地址。

第 08 章保存的 `info->direct_map_offset` 来自 Limine 建好的高半直接映射 HHDM。这段虚拟地址区间按固定偏移访问对应的物理地址。例如偏移为 `0xffff800000000000` 且物理页起点为 `0x1000` 时，加法得到 `0xffff800000001000`。CPU 沿当前页表访问后，写入仍落到 `0x1000` 这页。加法只算出已有页表中的别名，第 K16 章才会自建并切换页表。

过程先把 `pages.free` 保存到 `before`，再借两页，确认两次返回均非零且地址不同。将第一项 `first` 加上映射偏移并转成指针 `mapped`，用它写入 `0x4149524950414745` 并读回。`volatile` 要求编译器保留这次写读，这里要观测实际访存。另查 `free == before - 2`，将刚才拿到的地址和池的借出计数对上。任一步出错都通过 `airi_panic()` 在串口报告，并停止启动。

新建 `kernel/mm/memory.c`，写到读回并核对计数的位置。函数的归还步骤紧接在下一块。

<!-- write: kernel/mm/memory.c -->
```c
#include <airi/pages.h> // 物理页分配与启动信息。
#include <airi/kernel.h> // 日志和具体失败出口。
static struct airi_page_pool pages; // 页池元数据放在内核 BSS，不能自己被分配。
void airi_memory_init(const AiriBootInfo *info) { // 在异常设施安装后调用，仍使用加载器页表。
    if (!airi_pages_init(&pages, info)) // 没有可管理页就不能继续建立内存服务。
        airi_panic("physical page pool has no usable pages"); // 停止，而不是假装分配成功。
    airi_log("[PAGES_READY] page_bytes=4096 capacity_bytes=%llu managed=%u free=%u", // 明确固定上限和实际管理数量。
             (unsigned long long)AIRI_PHYSICAL_LIMIT, pages.total, pages.free); // 内存地图中的非 usable 页面不在统计中。
    uint32_t before = pages.free; // 保存演示前空闲数量，最后必须恢复。
    uint64_t first = airi_page_alloc(&pages); // 取得第一个物理页，0 是失败。
    uint64_t second = airi_page_alloc(&pages); // 第二个页面必须独立借出。
    if (!first || !second || first == second) // 耗尽和重复借出都不允许继续写入。
        airi_panic("physical page allocation failed"); // 停止潜在的内存破坏。
    volatile uint64_t *mapped = (volatile uint64_t *)(uintptr_t)(info->direct_map_offset + first); // HHDM 将物理页转换为当前可访问的虚拟别名。
    *mapped = 0x4149524950414745ull; // 真正写入刚借出的 RAM，volatile 保留本次普通 RAM 写读，不提供并发同步。
    if (*mapped != 0x4149524950414745ull || pages.free != before - 2) // 验证内容和所有权统计是同一次分配结果。
        airi_panic("physical page write/accounting failed"); // 不能只凭非零地址宣称可用。
```

两页写读检查通过后，先归还 `first`，再用重复的 `first` 和未对齐的 `second + 1` 检查拒绝路径。这个条件用 `||` 串接，第一个归还失败时就会停在第一项。顺利执行时，`free` 从 `before - 2` 变成 `before - 1`，两个无效归还都保持计数。接着再次借页，`hint` 已回到刚归还的位置，所以 `again` 应等于 `first`。这一次借用重新登记了所有权。代码最后归还 `again` 和 `second`，核对计数恢复到 `before`。

首个物理页归还时，后面的演示只保留这个地址数值，`mapped` 的有效使用随归还结束。池的归还操作只清位，留在页里的数据仍要由下一个使用者初始化，交给用户空间前同样需要清理。继续追加到 `airi_memory_init()`，闭合整个函数。

<!-- append: kernel/mm/memory.c -->
```c
    if (!airi_page_free(&pages, first) || airi_page_free(&pages, first) || airi_page_free(&pages, second + 1)) // 验证正常归还、重复释放拒绝和未对齐释放拒绝。
        airi_panic("physical page release validation failed"); // 失败释放不应改变 second 的所有权。
    uint64_t again = airi_page_alloc(&pages); // 应复用刚归还的低地址页。
    if (again != first || !airi_page_free(&pages, again) || !airi_page_free(&pages, second) || pages.free != before) // 所有演示借用在结束前归还。
        airi_panic("physical page reuse/accounting failed"); // 任何泄漏都阻止后续阶段。
    airi_log("[PAGES_DEMO_OK] first=0x%llx second=0x%llx reused=0x%llx free=%u", // 日志给出本轮真实分配地址。
             (unsigned long long)first, (unsigned long long)second, (unsigned long long)again, pages.free); // 记录数值，不在归还后解引用旧指针。
}
```

<a id="page-boundaries"></a>

## 把小池借尽，才能看见耗尽后的状态

内核开机只借两页。要用同一份分配器观察耗尽以及错误地图，下面的主机 `main()` 准备一张足够小的地图。主机在自己的地址空间持有 `pool` 和 `info`，从 `airi_page_alloc()` 拿到的物理起点只存进 `values[]`，用于比较整数。

| `info.regions` 中的半开范围 | 池从这段取得的页 |
| --- | --- |
| `[0, 0x9000)` | 共九页，去掉页零和装有内核的 `0x2000` 后剩七页 |
| `[0x9000, 0x10000)` | 保留，取零页 |
| `[0x10003, 0x14000)` | 从 `0x11000` 到 `0x13000` 共三页 |
| `[1 GiB, 1 GiB + 4096)` | 超出首版管理范围，取零页 |

新建 `tests/unit/pages_test.c`。先用上表的四段信息填成 `info`，调用真正的页池初始化，查看 `total` 和 `free` 是否都是十。`assert()` 遇到错误会指出对应语句并结束主机进程，后面的 Make 还会为这个程序启用内存和未定义行为检查。写到初始页数的检查，接下来会从同一个 `pool` 借页。

<!-- write: tests/unit/pages_test.c -->
```c
#include <assert.h> // 失败状态交给 Make，不依赖输出文字猜测成功。
#include <stdio.h> // 主机检查可使用宿主输出，guest 实现不链接它。
#include <airi/pages.h> // 使用同一页分配器实现。
static struct airi_page_pool pool; // 大位图不放进小型测试栈。
int main(void) { // 主机只验证地址与所有权算法，不把物理地址当宿主指针。
    AiriBootInfo info = {.magic=AIRI_BOOT_MAGIC, .version=AIRI_BOOT_VERSION, .size=sizeof(info), .direct_map_offset=0xffff800000000000ull, .kernel_physical_base=0x2000, .kernel_virtual_base=0xffffffff80000000ull, .kernel_size=4096, .region_count=4}; // 构造可验证的启动描述。
    info.regions[0] = (struct airi_memory_region){0, 0x9000, AIRI_MEMORY_USABLE, 0}; // 内含页零和故意误标的内核页，均须额外排除。
    info.regions[1] = (struct airi_memory_region){0x9000, 0x7000, AIRI_MEMORY_RESERVED, 0}; // 中间保留范围不能分配。
    info.regions[2] = (struct airi_memory_region){0x10003, 0x3ffd, AIRI_MEMORY_USABLE, 0}; // 向内取整后只有 0x11000、0x12000、0x13000 三页。
    info.regions[3] = (struct airi_memory_region){AIRI_PHYSICAL_LIMIT, 4096, AIRI_MEMORY_USABLE, 0}; // 超过固定管理上限的页不纳入位图。
    assert(airi_pages_init(&pool, &info)); // 正常地图应形成非空页池。
    assert(pool.total == 10 && pool.free == 10); // 第一段七页，第三段三页。
```

### 沿刚建立的十页地图观察耗尽与拒绝

现在有十个空闲页。每借到一页，就将新地址和 `values[]` 中所有尚未归还的地址相比，确认页池没有重复分配。第十一次时 `free` 已为零，返回 0。接着用保留地址和 `values[0] + 1` 检查归还，后者是已经借出的页内地址，只有页起点才是有效输入。两类调用都应当失败，留到合法的归还循环才让 `free` 恢复为十。最后将第二段起点从 `0x9000` 改成 `0x8000`，它会和第一段最后一页相交。重新初始化应在写入位图前拒绝。把这些步骤追加到观察程序，然后写完 `main()`。

<!-- append: tests/unit/pages_test.c -->
```c
    uint64_t values[10]; // 保留本轮全部借出地址，以核对唯一性和最终回收。
    for (unsigned i = 0; i < 10; ++i) { // 借出直到耗尽，而不是只试一次成功。
        values[i] = airi_page_alloc(&pool); // 调用真实分配器，不用替身。
        assert(values[i] && values[i] != 0x2000 && values[i] % 4096 == 0); // 页零、内核和未对齐地址均不能返回。
        assert(values[i] < 0x9000 || (values[i] >= 0x11000 && values[i] < 0x14000)); // 不得借出保留或不完整页面。
        for (unsigned j = 0; j < i; ++j) // 与所有仍借出的页比较。
            assert(values[i] != values[j]); // 不能同时把同一页交给两个所有者。
    }
    assert(pool.free == 0 && airi_page_alloc(&pool) == 0); // 耗尽必须返回失败且保持统计。
    assert(!airi_page_free(&pool, 0) && !airi_page_free(&pool, 0x2000)); // 页零和内核不能伪装成有效释放。
    assert(!airi_page_free(&pool, 0x9000) && !airi_page_free(&pool, AIRI_PHYSICAL_LIMIT)); // 保留范围和上界均被拒绝。
    assert(!airi_page_free(&pool, values[0] + 1) && pool.free == 0); // 未对齐释放不改变原页状态。
    for (unsigned i = 0; i < 10; ++i) // 归还每一个真实借出的页。
        assert(airi_page_free(&pool, values[i])); // 正确释放必须成功。
    assert(pool.free == pool.total && !airi_page_free(&pool, values[0])); // 全部收回后重复释放仍失败。
    info.regions[1].base = 0x8000; // 作者完整演示重叠地图的拒绝。
    assert(!airi_pages_init(&pool, &info)); // 无效地图不能重新建立可分配范围。
    puts("PASS pages: inward rounding, ownership, exhaustion, reuse, invalid maps"); // 实际全部断言通过后输出。
    return 0; // 正常返回主机。
}
```

## 让同一页池进入两次不同的运行

先把 `pages.c` 与 `memory.c` 加入 `Makefile` 的 `SOURCES`。`SOURCES` 决定内核目标会编译哪些 C 文件，最终 ELF 需要这两份新定义才能从主函数调用页池。找到以下旧窗口，按所示内容替换。

在文件中依次找到以下旧窗口，分别用对应新文本完整替换；窗口以外保留。

<!-- replace: Makefile -->
<!-- before -->
```make
SOURCES := kernel/main.c kernel/boot/limine.c kernel/boot/info.c \
    kernel/lib/base.c kernel/lib/runtime.c kernel/arch/x86_64/serial.c \
    kernel/console/console.c kernel/arch/x86_64/input.c kernel/arch/x86_64/cpu.c kernel/arch/x86_64/trap.c
# 只有 desktop- 前缀目标才读取图形支线自己的构建片段。
ifneq ($(filter desktop-%,$(PROFILE)),)
```
<!-- after -->
```make
SOURCES := kernel/main.c kernel/boot/limine.c kernel/boot/info.c \
    kernel/lib/base.c kernel/lib/runtime.c kernel/arch/x86_64/serial.c \
    kernel/console/console.c kernel/arch/x86_64/input.c kernel/arch/x86_64/cpu.c kernel/arch/x86_64/trap.c kernel/mm/pages.c kernel/mm/memory.c
# 只有 desktop- 前缀目标才读取图形支线自己的构建片段。
ifneq ($(filter desktop-%,$(PROFILE)),)
```

`host-test` 会先运行第 K12 章已有的 `base_test`。接下来的替换在它后面编译并运行 `pages_test`。这里 `$(HOST_CC)` 使用运行 Make 的主机编译器。同一份 `pages.c` 与地图校验、基础库和观察入口链接，输出到 `build/tests/pages_test`，由下一行执行。新的编译命令仍属于 `host-test`，每个命令行起始保留 Make 规则使用的制表符。

<!-- replace: Makefile -->
<!-- before -->
```make
# 只有全部assert成立才打印PASS，失败状态返回Make。
	./build/tests/base_test
# 清理仅删除可重建产物，保留运行证据artifacts。
clean:
```
<!-- after -->
```make
# 只有全部assert成立才打印PASS，失败状态返回Make。
	./build/tests/base_test
# 独立编译同一物理页算法，主机不解引用 guest 地址。
	$(HOST_CC) -std=c11 -g -O1 -Wall -Wextra -Werror -fno-builtin \
	    -fsanitize=address,undefined -Iinclude tests/unit/pages_test.c \
	    kernel/mm/pages.c kernel/boot/info.c kernel/lib/base.c -o build/tests/pages_test
# 验证耗尽、保留范围、重复释放和舍入边界。
	./build/tests/pages_test
# 清理仅删除可重建产物，保留运行证据artifacts。
clean:
```

在 `kernel/main.c` 先增加 `<airi/pages.h>`，让编译器看到 `airi_memory_init()` 的声明。

<!-- replace: kernel/main.c -->
<!-- before -->
```c
#include <airi/trap.h> // 安装异常表并演示处理器现场。
#include <airi/arch.h>     // 通过架构边界使用忙等提示。
```
<!-- after -->
```c
#include <airi/pages.h> // 在稳定内存地图上建立物理页所有权。
#include <airi/trap.h> // 安装异常表并演示处理器现场。
#include <airi/arch.h>     // 通过架构边界使用忙等提示。
```

启动信息验证和异常设施已在 `airi_kernel_main()` 的前半段完成。`[LESSON]` 之后加入调用，将这次启动持有的 `info` 原样交给 `airi_memory_init()`。页池初始化或演示失败时可以走已经可用的串口和异常处理。演示返回以后，代码才初始化文字会话，进入命令循环。

<!-- replace: kernel/main.c -->
<!-- before -->
```c
             (unsigned long long)airi_memory_bytes(info, AIRI_MEMORY_BOOT_RECLAIM));  // 另行累计加载器可回收区域，不混入 usable。
    airi_log("[LESSON] %s", AIRI_DEMO_MESSAGE);  // 发送当前配置的学习文本，修改实验可据此核对版本。
    airi_console_init(&console, info);  // 初始化内核静态控制台，借用整个启动期间有效的 info。
    bool graphics = airi_console_draw(&console);  // 实际完成首帧后取得布尔结果，不能仅凭描述存在认定成功。
```
<!-- after -->
```c
             (unsigned long long)airi_memory_bytes(info, AIRI_MEMORY_BOOT_RECLAIM));  // 另行累计加载器可回收区域，不混入 usable。
    airi_log("[LESSON] %s", AIRI_DEMO_MESSAGE);  // 发送当前配置的学习文本，修改实验可据此核对版本。
    airi_memory_init(info); // 只借出完整 usable 页，并在真实 RAM 演示写入与归还。
    airi_console_init(&console, info);  // 初始化内核静态控制台，借用整个启动期间有效的 info。
    bool graphics = airi_console_draw(&console);  // 实际完成首帧后取得布尔结果，不能仅凭描述存在认定成功。
```

## 核对小池耗尽与真实 RAM 写读

从学习目录根运行下面的命令。构建先完成当前内核和启动镜像，随后 Python 先运行 `host-test`，再用 `check('normal')` 开启 QEMU。`check()` 会启动现有的镜像，所以这里用单独的 `sh -eu`，在重新构建失败时停在构建处。主机观察失败时，`subprocess.run(..., check=True)` 会抛出错误，停止后面的 QEMU 启动。

<!-- run -->
```sh
sh -eu <<'SH'  # 只有构建成功才运行本次观察。
./airios build  # 交叉编译并形成同一配置的镜像。
PYTHONPATH=scripts python3 - <<'PYPAGES'  # 原样交给Python，不由Shell展开。
import subprocess  # 外部命令按参数列表执行。
from tools import make_command  # 继续使用同一工具选择规则。
from boot import check  # 继续等待本轮guest标记并回收QEMU。
subprocess.run(make_command(target='host-test'), check=True)  # 主机穷尽小地图和非法释放。
check('normal')  # guest实际写入、读回、归还并复用RAM。
PYPAGES
SH
```

主机程序的结果在终端中，页池一项会打印 `PASS pages: inward rounding, ownership, exhaustion, reuse, invalid maps`。若它在 `assert()` 处停止，先看报告的行属于 `airi_pages_init()`、借出，还是归还。例如第十一次仍返回非零时，先查看前十次是否逐次将 `free` 减到 0。

QEMU 的详细输出在 `artifacts/boot-normal/serial.log`。在 `[AIRI_P1_READY]` 之前，应先有 `[PAGES_READY]` 和 `[PAGES_DEMO_OK]`。下面是同一份代码的一次实际启动。

```text
[PAGES_READY] page_bytes=4096 capacity_bytes=1073741824 managed=53104 free=53104
[PAGES_DEMO_OK] first=0x1000 second=0x2000 reused=0x1000 free=53104
[AIRI_P1_READY] graphics=0 usable_bytes=217518080
```

第一行记录借出前的页数，`managed` 与 `free` 都是 53,104。真实启动的地图可用范围里包含 `0x2000`，所以它成了第二页。主机程序的人工地图特意把内核放在这个地址，在主机观察中第二页因此是 `0x3000`。下次更换启动材料或构建内核后，地址和总页数都可能变化。核对本轮的两个借用地址不同，`reused` 等于 `first`，以及末尾 `free` 回到第一行的值即可。启动脚本的 `PASS boot/normal` 表示已到既有启动标记，页池的状态要在这两行中核对。若写读或计数不符，先找串口中具体的 `physical page` 错误，再检查对应的地址转换或位图状态。

要在 GDB 检查刚才的写入，可在 `memory.c` 完成 `*mapped = ...` 后暂停，用 `x/gx` 读 `mapped` 对应的虚拟地址。直接在 GDB 输入 `first` 的数值作为读地址会使用那个数值所代表的虚拟位置。之后对照 Linux 的 `malloc()`、`mmap()` 时也保留这一区分，Linux 的调用返回虚拟地址，RSS 统计已经驻留的页。

到这里可以从真实内存里取得并访问页帧了。第 K16 章会把其中一些页用作自己的页表。等包含当前代码和栈的新映射建立以后，内核才会将页表根装进 CPU 的 `CR3` 寄存器，接管地址翻译。
