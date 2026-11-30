# 问题记录

> 规则：每解决一个 bug 记一条。**这一页是你面试时「调试能力」的唯一证据。**
> 面试官问「你遇到过什么难题」时，你从这里挑一条讲，比背八股强 10 倍。

## 模板

```
## #00X 一句话标题（现象）

- **现象**：看到什么（报错原文 / 灯不亮 / 数据乱码 / 死机）
- **环境**：芯片 / 板子 / 工具 / 复现频率
- **排查过程**：
  1. 先怀疑什么，怎么验证的，结果如何
  2. 再怀疑什么，怎么排除的
- **根因**：真正的原因（一句话说清）
- **修复**：改了什么，改完现象如何
- **耗时**：约 X 小时
- **学到**：下次遇到同类问题，第一个该查什么
```

---

## #001 IWDG_Feed() 函数未定义

- **现象**：编译报错 `undefined symbol IWDG_Feed`（Keil 链接阶段）
- **环境**：STM32L151 教学板 / Keil MDK / HAL 库
- **排查过程**：
  1. 先看是不是头文件没 include → 已 include `iwdg.h`
  2. 再看 `iwdg.c` 里有没有定义 → 没有，只在 `main.c` 调用了
- **根因**：函数只在 `main.c` 中调用，没有在任何 `.c` 里定义，也没在 `.h` 里声明
- **修复**：在 `iwdg.h` 声明 `void IWDG_Feed(void);`，在 `main.c` 实现
- **耗时**：约 0.5 小时
- **学到**：C 的「声明」和「定义」是两件事；`undefined symbol` 永远是链接期错误，说明编译器见过调用、没见过实现

---

## #002 Keil 下载报 No ULINK2/ME Device found

- **现象**：点下载弹出 `ULINK2/ME - Cortex-M Error: No ULINK2/ME Device found`；Settings 里 `SW Device: No target connected`，`Selected` 显示 0 MHz，IDCODE 为空
- **环境**：STM32F103C8T6 最小系统板 / ST-Link V2 / Keil MDK 5.25
- **排查过程**：
  1. 先看调试器本身：Settings 里 `Unit: ST-LINK/V2`、Serial、FW 版本都正常 → 说明调试器没坏
  2. 再看是不是板子没电：确认电源指示灯
  3. 最后查 SWD 四根线（3.3V / GND / SWDIO / SWCLK）
- **根因**：两个问题叠加。① Keil 的 `Use:` 下拉默认选了 `ULINK2/ME`；② 改成 ST-Link Debugger 后仍连不上，因为 SWD 接线接错（ST-Link 排座丝印与开发板 SWD 接口线序不一致）
- **修复**：`Options for Target → Debug → Use: ST-Link Debugger`；对照两端丝印重新接线，`Settings` 中读到 IDCODE，下载成功
- **耗时**：约 1 小时
- **学到**：调试器报错要分层排查——先分「调试器是否被识别」，再分「目标芯片是否连上」；接线前必须看丝印，GND 先接、VCC 后接、全程断电操作

---
## 待补充（动手时按顺序填）

- [ ] #003 串口收到的数据被拆成两半（粘包/半包）
- [ ] #004 按键按一次 LED 翻转好几次（抖动）
- [ ] #005 LED 接了 PC8 但 F103 没有 PC8，编译过、灯不亮
- [ ] #006 I2C 读 SHT20 一直返回 0xFF（无应答）
- [ ] #007 FreeRTOS 里两个任务抢 I2C，偶发死机
- [ ] #008 程序跑飞，进 HardFault，不知道停在哪
