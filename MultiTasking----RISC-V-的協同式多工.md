# MultiTasking    RISC V 的協同式多工

### 執行結果
![](https://scontent.ftpe8-4.fna.fbcdn.net/v/t1.15752-9/352853618_3445774729009969_4080734980292283404_n.jpg?_nc_cat=110&ccb=1-7&_nc_sid=ae9488&_nc_ohc=ybcRCNxU8MsAX8sQT3C&_nc_ht=scontent.ftpe8-4.fna&oh=03_AdS2ywSkYu8D8ZJgILVZpbxEIKc8uvM8Hk6sH0-iGF_Sig&oe=64AECE27)

![](https://scontent.ftpe8-4.fna.fbcdn.net/v/t1.15752-9/352843110_838075447652127_2908147115454152811_n.jpg?_nc_cat=102&ccb=1-7&_nc_sid=ae9488&_nc_ohc=ud1TIC0uwN4AX8B_fiH&_nc_ht=scontent.ftpe8-4.fna&oh=03_AdQxJcNUCJ3qkoyBjmjtSOxCoTgNSjypJpNnGl-aWhjwPA&oe=64AEA8F5)

現代的作業系統，都有透過時間中斷強制中止行程的《搶先》(Preemptive) 功能，這樣就能在某行程霸佔 CPU 太久時，強制將其中斷，切換給別的行程執行。

但是在沒有時間中斷機制的系統中，作業系統《無法中斷惡霸行程》，因此必須依賴各個行程主動交回控制權給作業系統，才能讓所有行程都有機會執行。

這種仰賴自動交還機制的多行程系統，稱為《協同式多工》(Coorperative Multitasking) 系統。

RISC-V協同式多工


###  協同式多工的優點
*     簡單易於實現：相較於抢占式多工，協同式多工不需要複雜的排程算法和硬體支持。
*     低開銷：由於不需要額外的硬體支持，協同式多工可以在資源受限的系統中實現。
*     可預測性：協同式多工允許任務按照預定的順序運行，提供可預測性和確定性。

### RISC-V協同式多工的實現方式
*    狀態保存：每個任務需要保存其狀態，例如暫存器內容、堆疊指針等。
*    任務切換：任務切換發生在任務自願釋放CPU控制權的時候，通常是在任務完成或遇到I/O等待的時候。
*    上下文切換：當任務切換發生時，系統需要保存當前任務的狀態，並還原下一個任務的狀態。
*    中斷處理：中斷處理與協同式多工密切相關，當中斷發生時，系統需要處理中斷並可能進行任務切換。

###  協同式多工的限制和挑戰
*     可靠性：如果一個任務進入無限迴圈或發生錯誤，可能會影響整個系統的運行。
*     響應時間：由於任務切換是由任務自主釋放CPU控制權觸發的，某些任務可能占用較長的時間，導致其他任務的響應時間延遲。
*     資源管理：協同式多工需要良好的資源管理，以確保每個任務獲得足夠的資源並避免任

### start.s檔
```
.equ STACK_SIZE, 8192

.global _start

_start:
    csrr a0, mhartid                # 讀取核心代號
    bnez a0, park                   # 若不是 0 號核心，跳到 park 停止
    la   sp, stacks + STACK_SIZE    # 0 號核心設定堆疊
    j    os_main                    # 0 號核心跳到主程式 os_main

park:
    wfi
    j park

stacks:
    .skip STACK_SIZE                # 分配堆疊空間
```
```
#include "os.h"

void os_kernel() {
	task_os();
}

void os_start() {
	lib_puts("OS start\n");
	user_init();
}

int os_main(void)
{
	os_start();
	
	int current_task = 0;
	while (1) {
		lib_puts("OS: Activate next task\n");
		task_go(current_task);
		lib_puts("OS: Back to OS\n");
		current_task = (current_task + 1) % taskTop; // Round Robin Scheduling
		lib_puts("\n");
	}
	return 0;
}

上述排程方法原則上和 [Round Robin Scheduling](https://en.wikipedia.org/wiki/Round-robin_scheduling) 一致，但是 Round Robin Scheduling 原則上必須搭配時間中斷機制，但本章的程式碼沒有時間中斷，所以只能說是協同式多工版本的 Round Robin Scheduling。

協同式多工必須依賴各個 task 主動交回控制權，像是在 user_task0 裏，每當呼叫 os_kernel() 函數時，就會呼叫內文切換機制，將控制權交回給作業系統 [os.c](https://github.com/ccc-c/mini-riscv-os/blob/master/03-MultiTasking/os.c) 。
```
void user_task0(void)
{
	lib_puts("Task0: Created!\n");
	lib_puts("Task0: Now, return to kernel mode\n");
	os_kernel();
	while (1) {
		lib_puts("Task0: Running...\n");
		lib_delay(1000);
		os_kernel();
	}
}
```
```

void os_kernel() {
	task_os();
}
```
而 task_os() 則會呼叫組合語言 [sys.s](https://github.com/ccc-c/mini-riscv-os/blob/master/03-MultiTasking/sys.s) 裏的 sys_switch 去切換回作業系統中。
```
// switch back to os
void task_os() {
	struct context *ctx = ctx_now;
	ctx_now = &ctx_os;
	sys_switch(ctx, &ctx_os);
}
```

user_init()設定使用者形成

```
int os_main(void)
{
	os_start();
	
	int current_task = 0;
	while (1) {
		lib_puts("OS: Activate next task\n");
		task_go(current_task);
		lib_puts("OS: Back to OS\n");
		current_task = (current_task + 1) % taskTop; // Round Robin Scheduling
		lib_puts("\n");
	}
	return 0;
}
```

``` void user_task0(void)
{
	lib_puts("Task0: Created!\n");
	lib_puts("Task0: Now, return to kernel mode\n");
	os_kernel();
	while (1) {
		lib_puts("Task0: Running...\n");
		lib_delay(1000);
		os_kernel();
	}
}

```
