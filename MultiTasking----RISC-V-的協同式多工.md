### 執行結果
![](https://scontent.ftpe8-4.fna.fbcdn.net/v/t1.15752-9/352853618_3445774729009969_4080734980292283404_n.jpg?_nc_cat=110&ccb=1-7&_nc_sid=ae9488&_nc_ohc=ybcRCNxU8MsAX8sQT3C&_nc_ht=scontent.ftpe8-4.fna&oh=03_AdS2ywSkYu8D8ZJgILVZpbxEIKc8uvM8Hk6sH0-iGF_Sig&oe=64AECE27)

![](https://scontent.ftpe8-4.fna.fbcdn.net/v/t1.15752-9/352843110_838075447652127_2908147115454152811_n.jpg?_nc_cat=102&ccb=1-7&_nc_sid=ae9488&_nc_ohc=ud1TIC0uwN4AX8B_fiH&_nc_ht=scontent.ftpe8-4.fna&oh=03_AdQxJcNUCJ3qkoyBjmjtSOxCoTgNSjypJpNnGl-aWhjwPA&oe=64AEA8F5)

現代的作業系統，都有透過時間中斷強制中止行程的《搶先》(Preemptive) 功能，這樣就能在某行程霸佔 CPU 太久時，強制將其中斷，切換給別的行程執行。

但是在沒有時間中斷機制的系統中，作業系統《無法中斷惡霸行程》，因此必須依賴各個行程主動交回控制權給作業系統，才能讓所有行程都有機會執行。

這種仰賴自動交還機制的多行程系統，稱為《協同式多工》(Coorperative Multitasking) 系統。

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