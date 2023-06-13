# TimerInterrupt    RISC V 的時間中斷

### 時間中斷介紹

* 時間中斷是由硬體計時器觸發的中斷，用於在指定的時間間隔內執行特定的操作。
* 在RISC-V架構中，時間中斷通常由計時器中的計數器到達指定值時觸發。

### 計時器硬體

* RISC-V架構通常具有一個計時器硬體，用於跟蹤時間和觸發時間中斷。
* 計時器通常包括一個計數器和一組控制寄存器，用於設置計數器的初始值和控制計時器的運作。

```
.section .text
.globl _start

# 定義計時器中斷處理程序
.align 2
.globl timer_interrupt_handler
timer_interrupt_handler:
    # 在此處執行時間中斷處理邏輯
    # 例如更新計時器，執行任務切換等
    # ...

    # 完成中斷處理後，從中斷返回
    mret

# 配置計時器中斷
.align 2
.globl configure_timer_interrupt
configure_timer_interrupt:
    # 將時間間隔設置為指定值
    li t0, <計時器間隔值>
    csrw <計時器計數器地址>, t0

    # 設置中斷處理程序
    la t1, timer_interrupt_handler
    csrw mtvec, t1

    # 啟用計時器中斷
    li t2, <計時器中斷位>
    csrs mie, t2

    # 啟用全域中斷
    csrs mstatus, 8

    ret

# 程式入口點
_start:
    # 配置時間中斷
    call configure_timer_interrupt

    # 啟用計時器
    # ...

    # 無窮迴圈
    loop:
        j loop
```
