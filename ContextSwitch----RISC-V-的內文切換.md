### 執行結果
![](https://scontent.ftpe8-4.fna.fbcdn.net/v/t1.15752-9/354035334_960455895107121_2731521805743609979_n.jpg?_nc_cat=102&ccb=1-7&_nc_sid=ae9488&_nc_ohc=878he4rZN7kAX8IfG1C&_nc_ht=scontent.ftpe8-4.fna&oh=03_AdQ4WnKU57uiWvWU9ckBuuBrzTnL9TEKlZ9m-0cQaNZZiw&oe=64AEB526)
```
#include "os.h"

#define STACK_SIZE 1024
uint8_t task0_stack[STACK_SIZE];
struct context ctx_os;
struct context ctx_task;

extern void sys_switch();

void user_task0(void)
{
	lib_puts("Task0: Context Switch Success !\n");
	while (1) {} // stop here.
}

int os_main(void)
{
	lib_puts("OS start\n");
	ctx_task.ra = (reg_t) user_task0;
	ctx_task.sp = (reg_t) &task0_stack[STACK_SIZE-1];
	sys_switch(&ctx_os, &ctx_task);
	return 0;
}
```
* task0_stack[STACK_SIZE] = stack
* ctx_os 作業系統
* user_task0 是第一個stack
* lib_puts("OS start\n");啟動作業系統
* 呼叫 sys_switch(&ctx_os, &ctx_task); os控制權切換到task
* 主要是印出 os start 後印出 task0
* 主要換掉整個暫存器

***

但是每個任務都必須有堆疊空間，才能在 C 語言環境中進行函數呼叫。所以我們分配了 task0 的堆疊空間，並用 ctx_task.sp 指向堆疊開頭。
```
.globl sys_switch
.align 4
sys_switch:
        ctx_save a0  # a0 => struct context *old
        ctx_load a1  # a1 => struct context *new
        ret          # pc=ra; swtch to new task (new->ra)
```
*  ctx_save a0  # a0 => struct context *old 存取舊的暫存器
*  ctx_load a1  # a1 => struct context *new 在載入a1**
*  ret          # pc=ra; swtch to new task (new->ra) return後進行pc=ra的動作

呼叫 save 和 load 後 把整個暫存器存起來，在 RISC-V 中，參數主要放在 a0, a1, ..., a7 這些暫存器當中，當參數超過八個時，才會放在堆疊裏傳遞。

```
上述程式的 a0 對應 old (舊任務的 context)，a1 對應 new (新任務的context)，整個 sys_switch 的功能是儲存舊任務的 context ，然後載入新任務 context 開始執行。

最後的一個 ret 指令非常重要，因為當新任務的 context 載入時會把 ra 暫存器也載進來，於是當 ret 執行時，就會設定 pc=ra，然後跳到新任務 (例如 void user_task0(void) 去執行了
# ============ MACRO ==================
base屬於a0
.macro ctx_save base
        sw ra, 0(\base)
        sw sp, 4(\base)
        sw s0, 8(\base)
        sw s1, 12(\base)
        sw s2, 16(\base)
        sw s3, 20(\base)
        sw s4, 24(\base)
        sw s5, 28(\base)
        sw s6, 32(\base)
        sw s7, 36(\base)
        sw s8, 40(\base)
        sw s9, 44(\base)
        sw s10, 48(\base)
        sw s11, 52(\base)
.endm

.macro ctx_load base
        lw ra, 0(\base)
        lw sp, 4(\base)
        lw s0, 8(\base)
        lw s1, 12(\base)
        lw s2, 16(\base)
        lw s3, 20(\base)
        lw s4, 24(\base)
        lw s5, 28(\base)
        lw s6, 32(\base)
        lw s7, 36(\base)
        lw s8, 40(\base)
        lw s9, 44(\base)
        lw s10, 48(\base)
        lw s11, 52(\base)
.endm
# ============ Macro END   ==================
```