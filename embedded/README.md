# STM32 / 嵌入式实习学习路线：从无板仿真到真机项目

目标：做出一个能演示、能复现、能说明怎么排障的「传感器采集 + 电脑端自动验收」项目。用同一个项目准备 MCU 固件、软硬件联调和带编码的设备测试岗位，不把三条路线分别学一遍。

**起点：知道 C 的变量、循环、函数，目前没有开发板。** 不重刷 C 入门，但要学嵌入式原理；指针、结构体、位运算和 `volatile` 在用到时补。每周建议 4–6 小时，进度按过关标准，不按刷视频数量。下面的周数是排期建议，不是必须完成的期限。

- [今天开练：无板阶段](#阶段-0无板先练23-次)
- [真板到手后的路线](#阶段-1真板先做最小闭环第-12-周)
- [GitHub 资源怎么选](#值得跟做的-github-仓库)
- [从项目到暑期投递](#阶段-5整理作品与投递第-9-周起)

## 阶段 0：无板先练（2–3 次）

1. **GPIO 输入与输出。** 先理解高低电平、输入和输出、上拉下拉、共地。看 [江协科技 STM32 合集](https://www.bilibili.com/video/BV1th411z7sn/)「3-1 GPIO 输出」「3-3 GPIO 输入」。打开 [Wokwi STM32 HAL 示例](https://wokwi.com/projects/365551778332549121)，把 LED 翻转间隔从 500 ms 改为 1000 ms，解释为什么亮灭一个完整周期是翻转间隔的两倍。看原理即可，不照抄合集里另一块板的工程。
2. **UART 收发。** 看同一合集「9-1 USART 串口协议」，理解 TX/RX、波特率、数据位和停止位。打开 [串口回显练习](https://wokwi.com/projects/481468928179986433)，预期输入 `A` 时收到 `RX=A`。改成 `A` → `OK`、其他有效字符 → `ERR`；若终端附带回车或换行，忽略它们。解释接收超时时程序会做什么，别把本地回显当成板子回复。
3. **读图和查文档。** 看 [ST 的 G071RB 同板 UART 实验](https://community.st.com/stm32-mcus-60/implementing-uart-receive-and-transmit-functions-on-an-stm32-136199)，找出 USB 虚拟串口接的外设和引脚。仿真是 C031C6，不是 G071RB；能迁移的是收发思路，不是整份引脚和时钟配置。[Wokwi 板卡说明](https://docs.wokwi.com/parts/board-st-nucleo-c031c6)列出了仿真支持项和限制。

**购板节点：** 前两项能独立修改并解释结果，再买一块带板载调试器与 USB 虚拟串口的 STM32 板。可用 [NUCLEO-G071RB](https://www.st.com/en/evaluation-tools/nucleo-g071rb.html)，先备一根匹配接口的数据线；传感器和连接线到 I²C 阶段再配。不需要为了入门买综合套装或额外串口模块。如果到货慢，先用样例日志写电脑端解析，不把仿真结果当真机数据。

## 阶段 1：真板先做最小闭环（第 1–2 周）

- **原理：** 区分固件下载、调试和串口；看懂 GPIO 配置和串口波特率。对 NUCLEO-G071RB，默认板载 ST-LINK 的虚拟串口用 USART2（PA2/TX、PA3/RX）；排针 D1/D0 默认接 USART1，不是同一路。[ST 板卡手册（引脚部分）](https://www.st.com/resource/en/user_manual/um2324-stm32-nucleo64-boards-mb1360-stmicroelectronics.pdf#page=31)
- **动手：** 用 CubeMX/CubeIDE 配置并烧录，验证点灯；打开 Windows 上出现的 COM 口，能看到启动日志，发送字符后收到带前缀的回复。下断点看接收变量。然后每秒上报一行序号，增加修改上报周期的指令。先做能读懂的版本，不加 DMA。
- **视频：** [江协 HAL 合集](https://www.bilibili.com/video/BV1zRhEzjE6F/)选「开发环境搭建」「19 USART 串口发送」「20 USART 接收」；[CubeIDE 调试功能](https://www.bilibili.com/video/BV1D84y1S7Ln)看断点和变量。也可用 [ST 官方 G071RB 实操课](https://www.st.com/content/st_com/en/support/learning/stm32-moocs/STM32CubeIDE_basics_MOOC.html)选 GPIO / USART；旧视频的一体化菜单与新版不同，参考 [ST 当前工具说明](https://wiki.st.com/stm32mcu/wiki/STM32CubeIDE%3ASTM32CubeIDE_introduction)。
- **过关：** 能区分「电脑没出现 COM 口」和「出现了 COM 口但没有日志」，给出各自第一条排查路径，并保存一次真机日志。

## 阶段 2：接一颗 I²C 传感器（第 3–4 周）

- **原理：** 看懂 SDA/SCL、开漏与上拉、7 位地址、ACK/NACK、寄存器地址；先查具体模块供电与引脚。搞清器件手册的地址写法和所用 HAL API 对地址的约定。
- **动手：** 用 MPU6050 或手头同类模块，按手册先读设备 ID，再读一组原始数值。更改传感器姿态，验证至少一个读数随之变化；故意改错软件地址，看错误返回和日志能否指向 I²C，而不是猜接线。
- **视频：** [江协 I²C 通信协议](https://www.bilibili.com/video/BV1th411z7sn?p=31)先看地址和应答；[HAL 硬件 I²C 读写 MPU6050](https://www.bilibili.com/video/BV11uVmzfEkR/)再跟做。
- **过关：** README 有接线表、模块型号、寄存器出处和一段可复查日志；能解释读设备 ID 成功为什么不代表采样正确。

## 阶段 3：让设备出错时也说得清（第 5–6 周）

- **原理：** 理解轮询、中断和超时的区别；理解 MCU 为什么能发日志却收不到指令，以及为什么不应在中断回调里执行长耗时工作。
- **动手：** 分开采集与上报两个模块；设备无应答时报告错误而不是写成正常值，限制重试次数。增加串口中断接收作为进阶练习；没有仪器可先读仿真波形或记录日志，有仪器才写实测波形。
- **视频：** [USART 中断模式](https://www.bilibili.com/video/BV1NVjwzgECn/)；[UART / I²C / SPI 总线解码](https://www.bilibili.com/video/BV1Xb4y1J7zc/)选 UART 和 I²C。
- **过关：** 至少留一条「现象 → 假设 → 实验 → 修复 → 回归」记录，说明实测的是哪种故障。先用软件切换错误地址复现，不要求带电插拔裸线。

## 阶段 4：用 Python 自动验收（第 7–8 周）

- **原理：** 约定帧格式、换行边界、序号、超时与错误状态。正常数据和错误行分开处理；主机收到的时间不直接当 MCU 采样时间。
- **动手：** 用 pySerial 读设备串口并存 CSV，给正常上报、漏帧、非法指令、读超时各写一个可重复用例。没有板子时用合成日志或 `loop://` 验证解析和断言；不声称测过硬件时序。先用标准库与简单断言，不做 GUI。
- **视频与文档：** [STM32 与 Python 串口实验](https://www.bilibili.com/video/BV1WD4y1M73u/)看收发；[pySerial Quickstart](https://pyserial.readthedocs.io/en/latest/shortintro.html)看 `readline`、`timeout`、`loop://`；[pytest 入门](https://docs.pytest.org/en/stable/getting-started.html)留到用例开始重复时再看。
- **过关：** 提供执行说明、测试结果和一段刻意失败的输出，证明断言真的能抓到错误，而不是永远显示通过。

## 阶段 5：整理作品与投递（第 9 周起）

- **作品最低交付：** 一个 README（板卡、接线、启动与复现）、固件源码、验收脚本、一条故障复盘、一段 1–2 分钟真机演示。日志与截图区分「仿真」「实际板卡」；简历只写做过和测过的。
- **固件方向：** 若多个合适岗位都要求 FreeRTOS，再把同一项目拆成采集与上报任务，用队列传数据，验证队列满了如何处理。只看 [创建第一个任务](https://www.bilibili.com/video/BV1yZWizXETb/) 和 [队列实战](https://www.bilibili.com/video/BV1vT2CB8EN4/)。SPI、CAN、DMA、Linux BSP 只有在合适岗位确实要求时再排，不一起学。
- **设备测试方向：** 若实际能投的岗位更偏验证，则优先做批量回归、异常恢复、重复跑与失败证据。用同一项目写两版简历，分别突出固件实现或测试判定，不把产线人工测试和自动化开发混算。
- **投递节奏：** 2027 年 2 月起准备初版，发现符合资格的岗位就投；3 月到暑期建议每两周更新一次。先看官方岗位，核对毕业届别、专业／学历、每周到岗天数、最短实习期、能否暑期开始。按公司＋岗位编号去重。分别记「可投」「只差一项技能」「资格待核」；实习时长和可到岗日期未确认时分别试算两、三个月，8 周按原文另记。不要把已关岗、全职或信息不明的职位算进可投数。
- **优先级怎么调：** 只补能让多份合适职位从「差一项」变成「可投」的技能，而不是为了一个岗位另外开一门大课。

职位记录表头：公司｜岗位／编号｜官方链接｜城市｜届别／专业｜最短时长｜每周天数｜可到岗窗口｜缺口｜投递状态。

## 值得跟做的 GitHub 仓库

| 仓库 | 在这条路线里怎么用 | 注意 |
| --- | --- | --- |
| [STMicroelectronics/STM32CubeG0](https://github.com/STMicroelectronics/STM32CubeG0) | **真板首选。** 进入 `Projects/NUCLEO-G071RB`，按 GPIO、UART、I²C 查示例，并读工程说明。 | 认准具体板型与 CubeG0 版本；完整克隆按上游说明带子模块。不是从头到尾都要读。 |
| [QuantumLeaps/modern-embedded-programming-course](https://github.com/QuantumLeaps/modern-embedded-programming-course) | **补原理首选。** 按课程目录选 GPIO、调试、定时和中断，对照“HAL 背后做了什么”。仓库含与课程配套的项目。 | 英文，有多个目标板及工具链；部分项目是 C031C6，不直接烧到 G071RB。 |
| [pyserial/pyserial](https://github.com/pyserial/pyserial) | 到第 7 周，按官方文档跑串口打开、限时读取和回环示例，再接真实设备。 | 它是库和示例，不是现成的设备测试套件。 |
| [FreeRTOS/FreeRTOS-Kernel-Book](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book) | 选固件进阶才用；先查任务章节，再读 [第 5 章队列](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book/blob/main/ch05.md)，试发送一条采样结构体。 | 不必通读内核源码；示例的平台不全是 STM32。 |

外部仓库和视频仅作学习入口，不复制进此仓库。链接与示例用途已按公开资料核对；未声称运行全部项目或完成真机验收。
