# OS Lab8 实验报告

严洪钧 20302010015

---



## 运行效果展示

#### 通过测试截图

![image-20221209135522165](/Users/jasonyan/Library/Application Support/typora-user-images/image-20221209135522165.png)



## 实现思路和创新点



#### cache.c

- 将swap分区定义为最后200个磁盘块，单独管理，不参与log与bitmap

  因此cache_alloc时，bitmap的检查区域要额外减少`SWAP_NUM`个块：

  ```C
  static usize cache_alloc(OpContext* ctx) {
      // ignore the swap-area
      for (usize bitmap_block_index = 0; bitmap_block_index < ((sblock->num_blocks - SWAP_NUM + BIT_PER_BLOCK - 1) / BIT_PER_BLOCK); bitmap_block_index++) {
        // ...
      }
  }
  ```

- 用`static bool swap_used[SWAP_NUM / BLOCK_PER_PAGE]`作为swap分区自己的map单独管理

  好处是find_and_set_8_blocks、release_8_blocks的实现更加简单，只需要更改标记即可：

  其中，当无法找到连续8块时，kill当前进程
  
  ```C
  void release_8_blocks(u32 bno) {
      _acquire_spinlock(&swap_lock);
      swap_used[(bno - SWAP_START) / BLOCK_PER_PAGE] = false;
      _release_spinlock(&swap_lock);
  }
  
  u32 find_and_set_8_blocks() {
      u32 start_no = 0;
      _acquire_spinlock(&swap_lock);
      for (int i = 0; i < SWAP_NUM / BLOCK_PER_PAGE; i++) {
          if (!swap_used[i]) {
              swap_used[i] = true;
              start_no = SWAP_START + i * BLOCK_PER_PAGE;
              break;
          }
      }
      _release_spinlock(&swap_lock);
      if (start_no == 0) {
          ASSERT(kill(thisproc()->pid) == 0);
      }
      return start_no;
  }
  ```
  
  

#### mem.c

- zero_page在init阶段就初始化好，由于不会特地释放zero_page，只有页面映射到此处，因此zero_page的ref至少为1，不用考虑被真正释放掉

  ```C
  define_early_init(pages_available)
  {
      //...
  
      // alloc zero page
      zero_page = kalloc_page();
      memset(zero_page, 0, PAGE_SIZE);
      ASSERT(check_zero_page());
  }
  WARN_RESULT void* get_zero_page()
  {
      return zero_page;
  }
  ```



#### pt.c

- vmmap映射时，被映射的页面需要将ref加一

  ```C
  void vmmap(struct pgdir* pd, u64 va, void* ka, u64 flags)
  {
      *get_pte(pd, (u64)va, true) = K2P(ka) | flags;
      ref_page(ka);
  }
  ```



#### proc.c

- 遍历进程树，寻找online为false且其heap段未被swapout的进程作为此次swapout的目标

  注意带锁返回

  ```C
  struct proc* get_offline_proc()
  {
      return _find_offline_proc(&root_proc);
  }
  struct proc *_find_offline_proc(struct proc *p)
  {
      _acquire_spinlock(&p->pgdir.lock);
      // 此处满足条件时直接返回，因此是带着锁返回的
      if (!p->pgdir.online && !(find_heap_section(&p->pgdir)->flags & ST_SWAP))
          return p;
      _release_spinlock(&p->pgdir.lock);
      _for_in_list_skip_head(child, &p->children)
      {
          auto child_proc = container_of(child, struct proc, ptnode);
          auto res = _find_offline_proc(child_proc);
          if (res)
              return res;
      }
      return NULL;
  }
  ```



#### paging.c

- 当页面数量少于限制时，尝试swapout一个其他进程的heap段来增加可用页面

  当`get_offline_proc`找不到满足要求的进程时，kill掉当前进程

  ```C
  void* alloc_page_for_user(){
  	while(left_page_cnt() <= REVERSED_PAGES){ //this is a soft limit
  		auto proc = get_offline_proc();
  		if (!proc) {
  			ASSERT(kill(thisproc()->pid) == 0);
  			return NULL;
  		}
  		
  		struct section *heap_sec = find_heap_section(&proc->pgdir);
  		swapout(&proc->pgdir, heap_sec);
  	}
  	return kalloc_page();
  }
  ```




##### （其余实现与文档提供的思路基本一致）
