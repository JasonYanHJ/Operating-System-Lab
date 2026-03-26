##OS Lab2 实验报告
#####严洪钧 20302010015
---

####代码运行效果展示

![](https://i.imgur.com/vUqe4TT.png)
在测试代码中添加了`总可分配物理页数`与`总执行用时`的打印
&emsp;`总可分配物理页数` ：257814页
&emsp;`物理页用量`: 约1197页
&emsp;`总执行用时`: 约880ms

####实现思路和创新点

#####创新点

- 能在`kfree`中调用`kfree_page`释放物理页
- 空间利用率高：分配内存块时向16的倍数取整，相比于`Buddy System`向2的幂次取整，在大内存分配时更有优势
- 将物理空间划分为`share`与`local`两种，每个核优先分配自己的`local`区域，配合合适的加锁逻辑，尽量避免因加锁竞争产生的时间浪费
- `kalloc`与`kfree`的算法均为O(1)时间复杂度
- 不声明大数组，元信息均在分配时写在物理页内
- 使用位运算、类型转换等方式，以最少的空间表达尽可能多的信息，每张物理页仅需要16字节空间存储元信息

#####实现思路

- 使用到的术语（方便后续原理说明）：
  - `数据单元`：物理页中能分割的最小单元，一个`数据单元`大小为16字节
  - `数据块`：物理页中用于分配内存的空间，一个`数据块`由若干个连续的`数据单元`组成，定义`数据块`的大小为`数据单元`的个数，范围为1～255；`数据块`的首尾各用一字节存储其自身的大小，特殊地，对于首字节，其最高位用于表示该`数据块`是否空闲，剩余7位，1～127表示对应大小，为0时表示它是一个大小大于127的`大数据块`，由于一个物理页中最多只有一个`大数据块`，将其具体大小使用一字节记录在`页头信息`中
  - `空闲块链表`：`数据块`空闲时拥有`prev`与`next`属性，一个物理页内所有空闲的`数据块`组成`空闲块链表`
  - `页头信息`：用于存储一个物理页的元信息，共占16字节，信息包括：`next`、`prev`指针（物理页也能构成链表），`空闲块链表`的头节点，`大数据块`的具体大小，当前剩余的`各范围空闲块`个数记录，`页当前已分配大小`
  - `各范围空闲块`：根据`空闲块`大小分为8个范围：128～255，64～127，32～63，16～31，8～15，4～7，2～3，0～1；`页头信息`中记录前7个范围的空闲块个数
  - `页表组`：根据`页头信息`，可以判断出每个物理页的最大可分配范围，按范围将页表放入对应的链表中；8个范围对应的这8条链表称其为`页表组`
  <br/>
- `页头信息`结构与整体空间结构：
  - `页头信息`由一张物理页的前15字节与最后1字节组成，共16字节
  - `数据块`跟在`页头信息`之后排列，由于最开始被占用了15字节，因此每个`数据块`的地址都相对于16字节对齐偏移1字节，这样恰好可以将`size`属性后1字节——即16字节对齐的可写地址，作为结果返回
  - `页头信息`和`数据块`在代码中的结构如下：
    ```C
    typedef u32 PageOffset;
    typedef u8 BlockOffset;

    // 15-byte page header info
    /*
    available_block_size_cnt_1:

            +-+-------------+
    128~255 |1|      7      | 2~3
            +-+-+-----------+
    64~127  | 2 |     6     | 4~7
            +---+-----------+

    available_block_size_cnt_2:

            +-----+---------+
      32~63 |  3  |    5    | 8~15
            +-----+-+-------+
            |       |   4   | 16~31
            +-------+-------+

    */
    typedef struct MemPage
    {
        BlockOffset block_list_head_prev, block_list_head_next;
        u16 available_block_size_cnt_1;
        PageOffset prev, next;
        u16 available_block_size_cnt_2;
        u8 big_block_size;
    } MemPage;
    #define usedBlocksCnt(pageAddr) (*(u8 *)((u64)pageAddr + PAGE_SIZE - 1))

    #define toPageAddr(pageOffset) ((MemPage *)(KSPACE_MASK + (pageOffset)))
    #define toPageOffset(pageAddr) ((PageOffset)(u64)(pageAddr))

    #define getRngCnt_128(pageAddr) ((u8)((pageAddr)->available_block_size_cnt_1 >> 15))
    #define getRngCnt_64(pageAddr) ((u8)(((pageAddr)->available_block_size_cnt_1 >> 6) & 0x03))
    // ...

    #define plusRngCnt_128(pageAddr) ((pageAddr)->available_block_size_cnt_1 ^= (1 << 15))
    #define plusRngCnt_64(pageAddr) ((pageAddr)->available_block_size_cnt_1 += (1 << 6))
    // ...

    #define subRngCnt_128(pageAddr) ((pageAddr)->available_block_size_cnt_1 ^= (1 << 15))
    #define subRngCnt_64(pageAddr) ((pageAddr)->available_block_size_cnt_1 -= (1 << 6))
    // ...

    typedef struct MemBlock
    {
        u8 block_size;
        BlockOffset prev, next;
    } MemBlock;

    #define toBlockAddr(blockOffset, pageAddr) ((MemBlock *)((u64)(pageAddr) + ((blockOffset) << 4) - 1))
    #define toBlockOffset(blockAddr, pageAddr) ((BlockOffset)(((u64)(blockAddr) - (u64)(pageAddr) + 1) >> 4))
    #define getBlockSize(blockAddr, pageAddr) (((blockAddr)->block_size & 127) != 0 ? ((blockAddr)->block_size & 127) : (pageAddr)->big_block_size)
    #define _block_in_use(blockAddr) ((bool)((blockAddr)->block_size & 128))
    #define _set_block_in_use(blockAddr) ((blockAddr)->block_size |= 128)
    ```
    - 对于指向页表的指针，由于可分配页表的区间限制，仅需要4字节即可表示，将其定义为`PageOffset`(u32)，并添加宏来实现到正常指针的转换
    - 类似地，由于在一个物理页内最多只有256个`数据单元`,因此只需1字节(和页地址)即可定位一个`数据块`，将其定义为`BlockOffset`(u8)，并添加宏来实现到正常指针的转换
    - 对于`各范围空闲块`个数记录，考虑到属于越大范围的`数据块`在页中出现的最大个数越小，因此根据最大个数不同，不同范围仅需要不同的几位来记录。
    例如：128～255在一页中至多出现1个，因此仅需要1位来记录；32～63在一页中至多出现7个，因此仅需要3位来记录...
    7种范围(0~1不记录)总共需要`1+2+3+4+5+6+7=28位`，因此分配4字节用于记录，表示方式见上方代码段的注释部分，并通过定义一系列宏来读写这些个数记录。
    - 对于`数据块`大小的获取、设置`数据块`是否空闲，由于设置了特殊规则，也需要定义一些宏来进行操作
    <br/>
- 物理页内空间示意图：
  ![](https://i.imgur.com/9C2II3m.png)
  <br/>
- 物理页与物理页间关系示意图：
  ![](https://i.imgur.com/kBzxNFd.png)
  <br/>
- `kalloc`算法思路：
  1. 根据需要分配的字节数计算得到应分配的`数据块`大小：`acquire_block_size = round_up(size + 2, 16)`
  2. 根据应分配的`数据块`大小，在`页表组`中选择合适的（这些链表中的每一个物理页元素都一定能成功分配所需的大小）物理页链表
    例如：需要分配的大小为28单元，则选择的链表有：32～63、64～127、128～255这三条链表（链表可能为空，所以这三条链表都可能需要尝试分配）
  3. 从小到大，找到第一个物理页节点；若选择的链表均为空链表，则调用`kalloc_page`获得一个新的物理页。该步骤获得的物理页一定能够成功分配所需分配的`数据块`
  4. 根据该物理页的`页头信息`中的`空闲块链表`的头节点信息，遍历该页中的`空闲块`找到第一个 *大小 ≥ 所需分配大小* 的`空闲块`。
  5. 若恰好等于，直接将其从`空闲块链表`中删除，标记为`占用`并返回；若大于，则重新设置该`空闲块`的大小为 *原大小 - 所需分配大小* ，将减少的部分看作一个新的`数据块`，标记为`占用`并返回。
  6. 在返回前，更新所在页的`页头信息`：删去的`数据块`对应范围的记录-1；若剩余部分`数据块`，对应范围的记录+1
  7. 更新`页头信息`中`页当前已分配大小`的值
  8. 判断本次操作后，是否会改变物理页所在分组，若改变，则将该物理页从原本的链表中删除，并重新加入到新的对应范围的链表中。
  例如：在128～255链表中的一个物理页，假设它最大的`数据块`大小为140，在分配了80单元的空间后，只剩下60单元，若其原本还有一个在64～127范围内的`数据块`，则它应被移动到64～127对应的链表中，否则移动到32～63对应的链表中
  <br/>
- `kfree`算法思路：
  1. 根据提供的指针参数得到需要释放的`数据块`地址
  2. 由于`数据块`的首尾配置了各一字节用于记录大小，可以通过大小对地址进行相应的偏移，得到邻近的`前一块数据块`与`后一块数据块`
    - `前一块数据块`：`数据块`的地址向前偏移1字节，读取到`前一块数据块`在末尾设置的`size`属性，再根据`size`属性继续向前偏移`size * 16`字节，得到`前一块数据块`的地址
    - `后一块数据块`：`数据块`所在地址直接读取到`size`属性，再根据`size`属性继续向后偏移`size * 16`字节，得到`后一块数据块`的地址
  3. 根据前后数据块是否`空闲`，进行不同的合并操作：
    - 均`空闲`：将`后一块数据块`从`空闲块链表`中删除，重新设置`前一块数据块`的大小为`三数据块`大小之和
    - 前`空闲`：重新设置`前一块数据块`的大小为原大小与`该数据块`大小之和
    - 后`空闲`：将`后一块数据块`从`空闲块链表`中删除，将`该数据块`加入`空闲块链表`中，并将大小重新设置为原大小与`后一块数据块`大小之和
    - 均不`空闲`：将`该数据块`加入`空闲块链表`中
  4. 更新`页头信息`中`页当前已分配大小`的值
  5. 若`页头信息`中的`页当前已分配大小`为0，调用`kfree_page`释放该物理页
  6. 更新`页头信息`中的当前剩余`各范围空闲块`个数记录：删去的`数据块`对应范围的记录-1；重新设置大小的`数据块`，原大小对应范围的记录-1，新大小对应的范围+1
  7. 判断本次操作后，是否会改变物理页所在分组，若改变，则将该物理页从原本的链表中删除，并重新加入到新的对应范围的链表中
  <br/>
- 性能优化
  - 划分一部分空间给每个核单独使用，核优先使用`local`页表，当用完时，再从`share`中获取页表，当cpu的运行任务不重时，均会用自己专属的空间进行分配，从而一定程度上避免了加锁竞争。
    代码如下，划分的多与少可自行调控，目前设置的是每个核拥有总空间的`1/32`作为专属空间
    ```C
    define_early_init(pages_available)
    {
        local_page_boundary = P2K((K2P(round_up((u64)end, PAGE_SIZE)) + PHYSTOP) >> 3);
        for (int i = 0; i < 8; i++)
        {
            for (int j = 0; j < 4; j++)
                init_alloc_page_list_node_ptr(&pages_for_alloc_local[j][i]);
            init_alloc_page_list_node_ptr(&pages_for_alloc_share[i]);
        }
        for (u64 p = round_up((u64)end, PAGE_SIZE); p < P2K(PHYSTOP); p += PAGE_SIZE)
        {
            if (p <= local_page_boundary)
                add_to_queue(&pages_available_local[(p >> 12) & 0x3], (QueueNode *)p);
            else
                add_to_queue(&pages_available_share, (QueueNode *)p);
        }    
    }

    void *kalloc_page()
    {
        _increment_rc(&alloc_page_cnt);
        auto page = fetch_from_queue(&pages_available_local[cpuid()]);
        if (!page)
            return (void *)fetch_from_queue(&pages_available_share);
        else
            return (void *)page;
    }

    void kfree_page(void *p)
    {
        _decrement_rc(&alloc_page_cnt);
        if (isSharePage(p))
            add_to_queue(&pages_available_share, (QueueNode *)p);
        else
            add_to_queue(&pages_available_local[((u64)p >> 12) & 0x3], (QueueNode *)p);
    }
    ```
  - 在专属空间未使用完时，每个核在自己专属的页表中分配内存时，相互不会产生竞争；但是在释放内存时，核可能会拿到其他核专属空间的页表。针对此问题，每个核各自添加一个锁，代表自己正在操作自己的专属空间，而内存释放时，专属空间的页表无论被哪个核释放中，都需要先取得该专属页表所属核的锁才能执行。（操作`share`空间时则使用同一把共享锁）
    简易代码如下：
    ```C
    static SpinLock alloc_share_lock, alloc_local_lock[4];

    void *kalloc(isize s)
    {
        void *ptr = NULL;

        _acquire_spinlock(&alloc_local_lock[cpu_id]);
        // try_to_alloc_in_local_page
        _release_spinlock(&alloc_local_lock[cpu_id]);
        if (ptr) return ptr;
        
        _acquire_spinlock(&alloc_share_lock);
        // try_to_alloc_in_share_page
        _release_spinlock(&alloc_share_lock);

        if (!ptr) 
        {
            MemPage *page = kalloc_page();
            // try_to_alloc_in_new_page
        }

        return ptr;
    }

    void kfree(void *p)
    {
        auto page = (MemPage *)(round_down((u64)p, PAGE_SIZE));
        auto block = (MemBlock *)((u64)p - 1);
        if (isSharePage(page))
            _acquire_spinlock(&alloc_share_lock);
        else
            _acquire_spinlock(&alloc_local_lock[((u64)page >> 12) & 0x3]);
        
        // do free block
        
        if (isSharePage(page))
            _release_spinlock(&alloc_share_lock);
        else
            _release_spinlock(&alloc_local_lock[((u64)page >> 12) & 0x3]);
    }

    ```