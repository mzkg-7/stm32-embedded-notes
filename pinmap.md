# 引脚分配表

> 规则：**动手前先填这张表，改一个引脚就改一行。**
> L151 教学板的引脚来自《物联网工程报告》16 个训练，F103 列是迁移后的建议值。
> ⚠️ F103C8T6 是 LQFP48 封装，**只有 PA0–PA15、PB0–PB15、PC13–PC15**，没有 PC0–PC12。照抄 L151 的 PC8/PC9 会编译通过、下载成功、灯不亮。

## 主控

| 板子 | 型号 | 封装 | Flash | RAM | 主频 |
|---|---|---|---|---|---|
| L151 教学板 | STM32L151（报告未写具体后缀） | 待确认 | — | — | ≤32 MHz |
| F103 最小系统板 | STM32F103C8T6 | LQFP48 | 64 KB | **20 KB** | ≤72 MHz |

## 引脚映射

| 功能 | 模块 | L151 教学板 | F103 建议 | 备注 |
|---|---|---|---|---|
| LED1 | 板载 LED | **PC8** | **PB0** | F103 无 PC8，必须改 |
| LED2 | 板载 LED | **PC9** | **PB1** | F103 无 PC9，必须改 |
| KEY1 | 独立按键 | PA0 | PA0 | 上拉输入，低电平有效 |
| KEY2 | 独立按键 | PA1 | PA1 | 上拉输入，低电平有效 |
| 串口 TX | USB-TTL | USART3 PB10 | **USART1 PA9** | F103 板载 CH340 一般接 PA9/PA10 |
| 串口 RX | USB-TTL | USART3 PB11 | **USART1 PA10** | 交叉连接：TX→RX，RX→TX |
| SHT20 SCL | 温湿度（软 I2C） | PB8 | PB8 | GPIO 模拟，需外接 4.7k 上拉 |
| SHT20 SDA | 温湿度（软 I2C） | PB9 | PB9 | 同上 |
| EEPROM SCL | AT24C256（硬件 I2C1） | 未写 | PB6 | F103 I2C1 默认引脚 |
| EEPROM SDA | AT24C256（硬件 I2C1） | 未写 | PB7 | 同上 |
| LCD SCK | TFT（SPI） | SPI2 | **SPI1 PA5** | 教学板用 SPI2，F103 上 SPI1 更常见 |
| LCD MOSI | TFT（SPI） | SPI2 | **SPI1 PA7** | 屏幕只写不读，MISO 可不用 |
| LCD CS | TFT | PB12 | PB12 | GPIO 输出 |
| LCD RS | TFT | PB13 | PB13 | GPIO 输出，0=命令 1=数据 |
| LCD RST | TFT | PB15 | PB15 | GPIO 输出 |
| ADC 采样 | 电位器 | ADC1_CH0 = PA0 | **PA4** | ⚠️ 报告里 PA0 同时是 KEY1 和 ADC_CH0，冲突，改 PA4 |
| 蜂鸣器 | 无源 | 未写 | PB5 | 需 PWM 驱动（TIM3_CH2） |
| RTC 晶振 | LSE 32.768kHz | 板载 | PC14/PC15 | 最小系统板一般已焊，确认一下 |
| IWDG | 内部看门狗 | 无引脚 | 无引脚 | 时钟源 LSI，与外部无关 |

## 已知冲突与坑

1. **PC8 / PC9 不存在于 F103C8T6** —— 最容易踩的坑，报错都没有。
2. **PA0 一芯两用** —— 报告训练二写 KEY1=PA0，训练十一写 ADC1_CH0=PA0，不能同时用。
3. **USART3 vs USART1** —— L151 教学板用 USART3（PB10/PB11），F103 最小系统板的板载 CH340 通常接 USART1（PA9/PA10），不改就收不到数据。
4. **20 KB RAM** —— 开 FreeRTOS 后每个任务栈按 128 字（512 字节）算，5 个任务就 2.5 KB，加缓冲区和 LCD 显存容易爆。
5. **5V / 3.3V** —— ESP8266-01S 必须 3.3V 供电且电流要够（峰值 300mA），F103 板上的 3.3V LDO 可能带不动，需单独供电。

## 变更记录

| 日期 | 改了什么 | 原因 |
|---|---|---|
| 2026-11-26 | 建表 | 迁移前先对齐引脚 |
