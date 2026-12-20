# 嵌入式系统及应用

> [!NOTE]
> - 仓库内的 C 工程使用 CMake 构建（依赖 `stm32f1-spl-platform` 子模块），部分实验附带 Rust 工具。若需 Keil 工程，可使用 `resources/工程模板(教师提供).zip` 自行配置。

## 目录结构

| 目录 | 说明 |
| --- | --- |
| [`EXP/`](EXP/) | 实验一至五的固件工程、要求模板与实验报告 |
| [`EXP/resources/`](EXP/resources/) | 实验指导书与 miniSTM32 开发板资料 |
| [`CCP/`](CCP/) | 综合课程设计资料与 [LaTeX 报告模板](<CCP/report(template)/>) |
| [`resources/`](resources/) | 课程共用参考资料与教师提供的工程模板 |
| [`stm32f1-spl-platform/`](stm32f1-spl-platform/) | STM32F1 SPL 平台子模块 |

## 实验索引

| 实验 | 主题 | 工程与产物 |
| --- | --- | --- |
| [`EXP_1`](EXP/EXP_1/) | 摩尔斯灯光输出实验 | `MORSE_CODE_LIGHTS`、`resources/`、报告 PDF、要求模板 |
| [`EXP_2`](EXP/EXP_2/) | GPIO-蜂鸣器发声实验 | `BEEP-BEEP`、[`Music2Beep`](EXP/EXP_2/Music2Beep/README.md)（Rust 工具）、报告 PDF、要求模板 |
| [`EXP_3`](EXP/EXP_3/) | GPIO 输入与外部中断实验 | `Q1`–`Q7`（7 个子工程）、报告 PDF、要求模板 |
| [`EXP_4`](EXP/EXP_4/) | USART 串行通信实验 | `SERIAL_TRANSMISSION`、报告 PDF、要求模板 |
| [`EXP_5`](EXP/EXP_5/) | 软件时钟日历实验 | `SOFTWARE_CLOCK`、报告 PDF、要求模板 |

## 编译与烧录

### 1. 编译（CMake + Arm GNU 工具链）

需安装 CMake、Python 3、Git、Make 和带 Newlib 的 Arm GNU 工具链。先初始化子模块，再进入具体实验工程目录（如 `EXP/EXP_1/MORSE_CODE_LIGHTS`）：

```bash
git submodule update --init --recursive
cmake --preset Debug
cmake --build --preset Debug
```

各工程的 `CMakePresets.json` 使用 `Unix Makefiles`，同时提供 `Debug` 和 `Release` 预设，默认目标芯片为 `STM32F103RCT6`。

### 2. 烧录（OpenOCD）

在实验工程目录下执行（将 `FIRMWARE` 替换为 `CMakeLists.txt` 中的工程名，如 `MORSE_CODE_LIGHTS`、`BEEP-BEEP`、`Q1` 等；若使用 `Release` 预设，路径中的 `Debug` 改为 `Release`）：

```bash
openocd -f stm32f1-spl-platform/tools/openocd/stlink.cfg -c "program build/platform/Debug/FIRMWARE.elf verify reset exit"
```

### 3. 串口烧录（stm32flash）

先在构建输出目录把 `.elf` 转成 `.bin`（以实验四 `SERIAL_TRANSMISSION` 为例）：

```bash
arm-none-eabi-objcopy -O binary *.elf SERIAL_TRANSMISSION.bin
```

通过板载 `USB_232` 口连接开发板，确认 `P4` 处 `RXD/PA9`、`TXD/PA10` 已接通，然后检测串口设备并烧录：

```bash
ls /dev/tty.usb*
stm32flash /dev/tty.usbserial-XXXX
stm32flash -b 115200 -w SERIAL_TRANSMISSION.bin -v -g 0x0 /dev/tty.usbserial-XXXX
```

## 报告模板

`CCP/report(template)/` 提供综合课程设计 LaTeX 报告模板，可在该目录运行 `tectonic template.tex` 编译，也可配合自带的 `.latexmkrc` 用 `latexmk` 编译。
