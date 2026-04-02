##OS Lab1 实验报告
#####严洪钧 20302010015
---

- 代码运行效果展示
  ![](https://i.imgur.com/i7WeJJI.png)

- 实现思路和创新点
  - 初始化bss段
    仿照`init.c`中写法，声明代表bss段的外部指针`edata`与`end`。编写do_init_bss函数，将两指针之间的空间每字节赋值0。
    ```C
    void do_init_bss()
    {
      for (u8* p = (u8*)&edata; p < (u8*)&end; p++)
        *p = 0;
    }
    ```
    同时在`init.h`中声明该函数。
  - 其他要求
    使用`strncpy`和`uart_put_char`函数分别实现字符串的赋值与打印功能，声明在`early_init`与`init`段中。
    `main`函数中判断cpuid，为0时按步骤进行初始化，最后退出cpu：
    ```C
    if (cpuid() == 0)
    {
        do_init_bss();
        do_early_init();
        do_init();
    }
    arch_stop_cpu();
    ```

- 思考题
  - 初始化`.bss`段，将其填充为0。（为什么？）
    在`.bss`段中声明的变量只会分配空间而不赋值，其值是不确定的。这可能会导致预期之外的行为，因此将其全部填充为0。
  - 如果一切顺利，你将看到`Hello world!`(怎么实现的?)
    `main.c`中的`hello`字符串被声明在了bss段中，在`do_init_bss`函数调用中被初始化为全0。
    同时：
    ```C
    define_early_init(hello)
    {
      strncpy(hello, "Hello world!", 16);
    }

    define_init(print)
    {
      for (char* p = hello; *p; p++)
      {
        uart_put_char(*p);
      }
    }
    ```
    通过宏`define_early_init`与`define_init`，分别在`early_init`与`init`段中声明了函数`init_hello`与`init_print`。
    而`do_early_init`与`do_init`函数会将各自段中的所有函数指针执行一遍，因此在依次调用两函数的过程中，对`hello`的赋值与打印先后被执行。
    最终`Hello world!`被打印出来。