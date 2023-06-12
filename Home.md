# 印出 Hello OS!

### 要執行檔案需要有 **啟動程式 start.s ，連結檔案 os.ld，以及建置檔 Makefile**

UART 映射區

* 0x10000000 THR (Transmitter Holding Register) 同時也是 RHR (Receive Holding Register)
* 0x10000001 IER (Interrupt Enable Register)
* 0x10000002 ISR (Interrupt Status Register)
* 0x10000003 LCR (Line Control Register)
* 0x10000004 MCR (Modem Control Register)
* 0x10000005 LSR (Line Status Register)
* 0x10000006 MSR (Modem Status Register)
* 0x10000007 SPR (Scratch Pad Register)

### 執行檔

```
#include <stdint.h>

#define UART        0x10000000
#define UART_THR    (uint8_t*)(UART+0x00) // THR:transmitter holding register
#define UART_LSR    (uint8_t*)(UART+0x05) // LSR:line status register
#define UART_LSR_EMPTY_MASK 0x40          // LSR Bit 6: Transmitter empty; both the THR and LSR are empty

int lib_putc(char ch) {
	while ((*UART_LSR & UART_LSR_EMPTY_MASK) == 0);
	return *UART_THR = ch;
}

void lib_puts(char *s) {
	while (*s) lib_putc(*s++);
}

int os_main(void)
{
	lib_puts("Hello OS!\n");
	while (1) {}
	return 0;
}
```
下列函數來送一個字元給 UART 以便印出到宿主機 (host) 上
```
int lib_putc(char ch) {
	while ((*UART_LSR & UART_LSR_EMPTY_MASK) == 0);
	return *UART_THR = ch;
}
```
能印出一個字之後，就能用以下的 lib_puts(s) 印出一大串字
```
void lib_puts(char *s) {
	while (*s) lib_putc(*s++);
}
```
於是我們的主程式就呼叫 lib_puts 印出了 Hello OS!
```
int os_main(void)
{
	lib_puts("Hello OS!\n");
	while (1) {}
	return 0;
}
```

### 建置檔 Makefile
```
CC = riscv64-unknown-elf-gcc
CFLAGS = -nostdlib -fno-builtin -mcmodel=medany -march=rv32ima -mabi=ilp32

QEMU = qemu-system-riscv32
QFLAGS = -nographic -smp 4 -machine virt -bios none

OBJDUMP = riscv64-unknown-elf-objdump

all: os.elf

os.elf: start.s os.c
	$(CC) $(CFLAGS) -T os.ld -o os.elf $^

qemu: $(TARGET)
	@qemu-system-riscv32 -M ? | grep virt >/dev/null || exit
	@echo "Press Ctrl-A and then X to exit QEMU"
	$(QEMU) $(QFLAGS) -kernel os.elf

clean:
	rm -f *.elf
```
Makefile 文法符號
```
$@ : 該規則的目標文件 (Target file)
$* : 代表 targets 所指定的檔案，但不包含副檔名
$< : 依賴文件列表中的第一個依賴文件 (Dependencies file)
$^ : 依賴文件列表中的所有依賴文件
$? : 依賴文件列表中新於目標文件的文件列表
$* : 代表 targets 所指定的檔案，但不包含副檔名

?= 語法 : 若變數未定義，則替它指定新的值。
:= 語法 : make 會將整個 Makefile 展開後，再決定變數的值。
```





