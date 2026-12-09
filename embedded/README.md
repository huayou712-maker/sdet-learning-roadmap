# 嵌入式实习路线：先做出第一份能投的项目

**目标：用一个「STM32 采集节点 + Python 串口验收」项目，准备 2027 年暑期的 MCU 固件、软硬件联调和有编码内容的设备测试岗位。**

已经学过 C 的变量、循环、函数，跳过语法入门。GPIO、定时器、中断、UART/I²C 和调试方法仍然要学，在做项目时补。先不买板；建议每周 4–6 小时，时间不够就把阶段拉长，按验收结果推进，不按看完多少集推进。

## 第一版做到什么程度就能着手投递？

- [ ] 能自己把采样周期从 500 ms 改为 1000 ms，并用设备时间戳或仿真日志验证；不把电脑接收时间当成 MCU 的采样时间。
- [ ] 能让 Python 检查串口上报的序号，复现一次漏帧或超时；失败时给出明确提示，不误报通过。
- [ ] 能讲清一条故障记录：现象、怎么复现、用什么证据定位、怎么修、如何回归验证。
- [ ] 有源码、运行步骤、正常与故障日志。把模拟数据、仿真整合、真板结果分别标明。

做到这些就能开始对照 JD 写第一版简历，符合要求就投。明确要求真机联调的岗位，等拿到真板证据再算技术匹配；不需要等 RTOS、Linux 驱动和 PCB 全部学完。

## A｜无板阶段：先跑通上报和验收（建议 3–5 次练习）

1. **点灯并改周期。** 在 [Wokwi STM32 HAL 示例](https://wokwi.com/projects/365551778332549121)把翻转间隔 500 ms 改为 1000 ms。说明高低电平、输入输出，以及为什么亮灭一次的完整周期是翻转间隔的两倍。看[江协 STM32 合集](https://www.bilibili.com/video/BV1th411z7sn/)的「3-1 GPIO 输出」「3-3 GPIO 输入」。
2. **让板子收发，并周期上报。** 用 [Wokwi 串口回显](https://wokwi.com/projects/481468928179986433)先做到输入 `A` 返回 `OK`，无效指令返回 `ERR`。再周期输出 `DATA,seq,t_ms,value`：序号、设备相对时间、模拟读数。第一版可用时钟判断何时上报，后面再改定时器；暂不需要 DMA。看同一合集「9-1 USART 串口协议」。在填接收缓冲区时补指针、数组边界和结构体。
3. **在电脑端写第一个验收脚本。** 把仿真输出复制成文本，先用 Python 标准库读日志。正常样例用 `1,2,3`；漏帧样例用 `1,2,4`，预期报告缺少 3。超时用可控的模拟输入验证；普通日志若没有到达时间，不能仅凭内容证明真实串口超时。仿真日志与脚本可以分开运行，不假定网页串口终端会变成本机 COM 口。参考 [pySerial Quickstart](https://pyserial.readthedocs.io/en/latest/shortintro.html)，真板阶段再接 `serial.Serial`。
4. **交付：** 一份仿真入口或源码、两个输入样例、脚本输出、一次改周期的记录。能独立改 GPIO 和串口，并确认想继续做真机，再考虑买板。

## B｜真板阶段：把同一个项目搬过去（建议 2–3 周，有板后开始）

| 步骤 | 做什么 | 过关证据 |
| --- | --- | --- |
| 下载、断点、串口 | 用 CubeIDE 配置并烧录；打开 COM 口看启动日志，PC 发送指令后设备应答。 | 能区别「没有 COM 口」和「有 COM 口但无日志」，并分别说出先查什么。 |
| 定时采样 + I²C | 用一颗 MPU6050 或手头的 I²C 模块，查供电、地址、上拉和 ACK/NACK；先读 ID，再周期读值。了解定时器和中断，不在中断回调里执行耗时任务。用到寄存器时补位运算，解释 `volatile` 为什么不能保证原子性。 | 有接线表、模块型号、寄存器出处。改变传感器姿态，能说明哪个读数变了、怎么验的。 |
| 故障复现 + Python 验收 | 用错误 I²C 地址复现设备不应答；用测试开关跳过一帧或暂停上报来验证主机漏帧/超时。分开记录设备错误和主机错误。固件上报明确错误并限制重试，脚本保存正常与失败结果。 | 交付日志、可重复操作和修复后的回归结果；列出正常、漏帧、超时、非法指令四种用例。 |

**板卡与迁移：** 可用带板载调试器和 USB 虚拟串口的 [NUCLEO-G071RB](https://www.st.com/en/evaluation-tools/nucleo-g071rb.html)，先准备 Micro-USB 数据线，传感器和连接线到 I²C 阶段再配。[Wokwi C031C6](https://docs.wokwi.com/parts/board-st-nucleo-c031c6) 与 G071RB 不是同一板；收发逻辑可以沿用，引脚、时钟和工程配置需要重配。G071RB 默认虚拟串口是 USART2（PA2/TX、PA3/RX）；D1/D0 默认是 USART1。见 [ST 板卡手册](https://www.st.com/resource/en/user_manual/um2324-stm32-nucleo64-boards-mb1360-stmicroelectronics.pdf#page=31)和 [G071RB 串口实操](https://community.st.com/stm32-mcus-60/implementing-uart-receive-and-transmit-functions-on-an-stm32-136199)。没有仪器先保留日志，不写成实测波形；不需要带电插拔裸线来制造故障。

### 按卡点看视频

| 卡点 | 看什么 |
| --- | --- |
| 安装、烧录、串口 | [江协 HAL 合集](https://www.bilibili.com/video/BV1zRhEzjE6F/)的环境搭建、19 串口发送、20 串口接收；[CubeIDE 断点和变量](https://www.bilibili.com/video/BV1D84y1S7Ln/)；[ST 官方 CubeIDE 课](https://www.st.com/content/st_com/en/support/learning/stm32-moocs/STM32CubeIDE_basics_MOOC.html)可作补充。 |
| I²C、传感器 | [江协 I²C 协议](https://www.bilibili.com/video/BV1th411z7sn?p=31)看地址和应答，再跟做 [HAL 硬件 I²C 读 MPU6050](https://www.bilibili.com/video/BV11uVmzfEkR/)。 |
| 中断、排障 | [USART 中断接收](https://www.bilibili.com/video/BV1NVjwzgECn/)；需要看波形时参考[总线解码](https://www.bilibili.com/video/BV1Xb4y1J7zc/)。 |
| 电脑接真板 | [STM32 与 Python 串口](https://www.bilibili.com/video/BV1WD4y1M73u/)；[pySerial 官方示例](https://pyserial.readthedocs.io/en/latest/shortintro.html)看限时读取，`loop://` 只用于软件回环。 |

## C｜同一个项目写两版，按真实岗位补一项

| 投递方向 | 项目里要讲什么 | 什么时候加内容 |
| --- | --- | --- |
| MCU 固件 / 软硬件联调 | 采样周期怎么设、I²C 地址怎么查、超时怎么返回、设备如何恢复。 | 多个资格和到岗都合适的岗位明确需要 FreeRTOS，再加采样任务、上报任务与队列，并验证队列满的行为。先看[第一个任务](https://www.bilibili.com/video/BV1yZWizXETb/)和[队列实战](https://www.bilibili.com/video/BV1vT2CB8EN4/)。 |
| 设备测试 / 自动化验证 | 脚本如何判断漏帧和超时，如何重复跑用例，怎样区分设备故障与脚本故障。 | 若相关岗位强调回归和报告，再加批量用例、可保存的失败证据；用例多了再看 [pytest](https://docs.pytest.org/en/stable/getting-started.html)。不把纯人工测试当编码岗位。 |

简历句式：**通过什么手段，实现了哪个可核验功能，在什么条件下验证。** 只写自己做过的贡献和实际测得的数据；还在无板阶段时写「仿真」「日志解析」，不写「真机联调」。面试前用 90 秒说清项目输入、输出和自己负责的一次排障，再准备 1–2 分钟可重现演示。

## D｜用可投岗位数决定要不要继续加码

2027 年 2 月起准备能投的版本并看官方入口，发现匹配岗位就投；不等到暑假才搜。每两周按「公司＋岗位编号」去重：

- **8 周、至少 3 个月、至少 6 个月**分列；不要把 8 周自动当成满足「两个月」或「3 个月」。每周天数、可开始日期、导师许可或校内安排未确定时单独标出。
- 再核对 **2028 届、学历、专业、城市、岗位是否开放**。日常实习不当成已开放暑期项目，资格未写不算已确认。
- 标记「可投」「只差一项技能」「资格待核」「时间不符」。优先补能让几条目标岗位从「只差一项」变成「可投」的技能。Linux BSP、PCB 制板、CAN、DMA 不默认塞进主线；有目标岗位再分开判断。

记录表头：公司｜岗位/编号｜来源链接｜地点｜届别/专业｜每周天数｜最短时长｜到岗窗口｜技能缺口｜投递状态。

## 案例和代码参考

- [机械硕士的实习版与秋招版公开简历](https://www.nowcoder.com/discuss/520265709704757248)：先看第一版；实习两个月后的经历属于第二版，不能倒推成第一份实习的要求。
- [研二补 RTOS、7 月收到首份实习 Offer 的复盘](https://www.nowcoder.com/feed/main/detail/b3eb4f59913e4b10b5a461ea0c79e2b5)：作者此前已有 STM32 外设和 PCB 经验，不能当零基础耗时。
- [RFID 项目、博世实习和海康暑期 Offer 的时间线](https://www.nowcoder.com/discuss/695235915651760128)：看怎么说清个人项目贡献和真实调试。后两篇是自述复盘，不是完整简历；案例不代表录取保证。
- [STM32CubeG0](https://github.com/STMicroelectronics/STM32CubeG0)：真板找 `Projects/NUCLEO-G071RB` 下的 GPIO/USART/I²C 示例；按上游要求处理子模块。
- [QuantumLeaps 实战课](https://github.com/QuantumLeaps/modern-embedded-programming-course)：按需看 GPIO、调试、定时和中断，注意目标板与工具链不同。
- [pySerial](https://github.com/pyserial/pyserial) 和 [FreeRTOS Kernel Book](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book)：分别在接串口和准备任务/队列时查，不用从头通读。

本文是路线和验收清单，不代表项目已经完成或真板已经测试。
