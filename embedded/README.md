# 嵌入式首份实习学习路线｜2027 暑期

**先用个人项目写简历 V1，拿到实习后再用真实工作做简历 V2。** 首选 MCU 固件与软硬件联调，带编码的设备验证是并行投递方向。国考优先、论文不断线；以 8 个学习周作为参考，每周有 5 小时就分成 **3 小时项目、1 小时八股、1 小时手写代码**。一周没做完就顺延，不用补进度硬堆课。

## 先做什么项目

**主项目：STM32 采集终端的通信、故障诊断与恢复。** 使用一颗现成的 I²C 传感器和一个串口，不为简历单独造一台机器。读到温度只是热身，真正要交付的是三个能现场演示的场景：

1. 修改采样周期，设备继续上报，使用设备时间戳核对采样间隔，不拿电脑收到包的时间冒充设备采样时间。
2. 复现故障。设备报告读失败或数据无效，没有新样本就明确报错，不把旧值伪装成新值；查错误发生在 I²C 地址、测量阶段、数据校验，还是 PC 等串口超时。
3. 排除故障后恢复上报。保留失败前后的原始记录，有条件用逻辑分析仪抓一段总线作为额外证据；没有仪器就用实际日志说明边界。

**为什么这样选：** [国内实习投递版](https://www.nowcoder.com/discuss/520265709704757248)和[国内 2027 届、未列企业实习的求职简历](https://github.com/userAlex110/resume/blob/main/index.html)能看到芯片驱动、定时采集、通信及调试怎么写进项目；[骑行终端作者的实习前笔记](https://xthba11.github.io/archives/2026/01/)说明采集、显示、存储为什么分开，作者已有旧固件基础；[个人求职版的一盏 ESP32 灯](https://grahamsprojects.com/assets/files/Graham_Lopez_Resume.pdf)把亮点写成协议和实测刷新率，而不是设备名字。这些样本阶段不同，不能证明项目能换来 Offer，也不需要复制它们的规模。

## 8 周：每周做什么、学什么、怎么过关

| 周次 | 项目实作 | 八股＋手写 | 过关证据 |
| --- | --- | --- | --- |
| **1｜无板串口** | 用 Wokwi 跑 GPIO／串口。支持 `GET_STATUS`、`SET_INTERVAL 1000`，周期输出带序号和时间的模拟样本。 | 指针、数组退化、`sizeof`、字符串边界；写一个限长命令解析器。不重学变量、循环、函数。 | 用设备侧模拟时钟改出 500→1000 ms，留命令和上报日志。 |
| **2｜无板测试** | 把命令分段、连续输入和超长输入放进测试。Python 先离线回放日志并标记正常、缺帧、超时；带时间的模拟输入才用于验证超时。 | UART 帧、波特率、阻塞与非阻塞；手写固定容量环形队列，覆盖回绕与满。 | 同一条命令分两次发仍可执行，超长命令不影响下条；脚本能对坏样本给出失败。 |
| **3｜真板入门** | 有板再烧录、断点、接虚拟串口，确认复位后设备重新启动。看板卡原理图，确认供电、公共地、引脚。 | GPIO 和时钟、栈/堆、`static`、`volatile`；手写位掩码读写。 | 真板收发截图或原始日志，能区分「无 COM 口」「COM 有但无数据」。 |
| **4｜真板定时采集** | 接一颗 I²C 传感器；按它的手册实现初始化与取样。定时器中断只记时/通知，I²C 访问放主循环或任务。 | I²C 地址、ACK/NACK、上拉；中断/轮询取舍，`volatile` 不保证原子性；手写样本解码。 | 交接线图和两档周期的时间戳；用可控条件变化验证读数趋势，不声称已标定精度。 |
| **5｜故障与恢复** | 故意改错 I²C 地址做可复现对照；用坏帧、丢帧、停止上报分别验收。传感器失败要有限重试、记录错误；恢复正常条件后重新采集。 | 状态机、超时、重试上限、缓冲区满；手写状态机转移。 | 一份「正常→故障→恢复」记录，包含输入条件、原始输出、根因和回归结果。 |
| **6｜首版仓库和投递简历** | 整理源码、README、协议、接线表和真板日志；录 90 秒演示，自己现场改一条需求并重新验收。 | 每条简历项目练 2 个追问：为何这样设计、怎么证明。另手写一次链表反转和一条拆包逻辑。 | 一页简历 V1。到这一步就投已开放且资格、时间匹配的岗位，不等可选功能全做完。 |
| **7–8｜选一支加深** | **固件**：FreeRTOS 两任务和一个有界队列；故意让通信消费变慢，记录队列满和恢复。**设备验证**：Python 一键跑两版固件，输出用例、判定、失败日志和退出码。 | RTOS 方向补优先级、队列、信号量与互斥；测试方向补超时边界、可重复性和失败证据。 | 固件交不同负载下的对照；验证交至少一次能检出回归的对照。另一支不强求。 |

**还没板：** 前两周独立做完，再决定借板或买板。网页仿真串口不等于本机 COM；先导出文本回放，真机阶段再接 pySerial。借到别的板优先用。若选 [NUCLEO-G071RB](https://www.st.com/en/evaluation-tools/nucleo-g071rb.html)，Wokwi 的 C031C6 不是同一板，移植时重配时钟、引脚和外设；G071RB 默认 USB 虚拟串口接 USART2（PA2/PA3），查 [ST 板卡手册](https://www.st.com/resource/en/user_manual/um2324-stm32-nucleo64-boards-mb1360-stmicroelectronics.pdf#page=31)。无板阶段产物在简历标「仿真/离线测试」，不写成真机。

### 一个不靠买板的工程练习

如果选 SHT30，就用 [Sensirion SHT3x 原厂手册](https://sensirion.com/media/documents/213E6A3B/63A5A569/Datasheet_SHT3x_DIS.pdf) §4.3–4.4、§4.12 实现一小段数据检查。它是先发测量命令，再读两组数值各自的 CRC-8，不照抄 MPU6050 的 ID 寄存器例程。合成输入 `BE EF 92 80 00 A2` 应通过；改成 `BE EF 92 80 01 A2` 应报湿度校验失败；只给前五字节应报长度不足。下一帧有效样本必须还能正常接收。这些是**软件测试输入，不是真板测量**。

上板后先对照错误地址造成的 NACK；使用不拉伸时钟的单次模式时，命令可以先被 ACK，但测量没完成而提前读仍可能被 NACK。记录发生阶段，不把它当另一种地址错误。正常读完时主机最后一字节给从机的 NACK，与上述失败不是一回事。换传感器就用它自己的手册与验证样例。

## 配套视频：卡在哪里看哪里

- **第 1–2 周：** [Wokwi GPIO](https://wokwi.com/projects/365551778332549121)、[Wokwi UART 回显](https://wokwi.com/projects/481468928179986433)；[江协 STM32 合集](https://www.bilibili.com/video/BV1th411z7sn/)选 GPIO、USART。
- **第 3–4 周：** [江协 STM32 HAL 合集](https://www.bilibili.com/video/BV1zRhEzjE6F/)选环境、串口、定时器；[CubeIDE 断点调试](https://www.bilibili.com/video/BV1D84y1S7Ln/)、[I²C 地址与应答](https://www.bilibili.com/video/BV1th411z7sn?p=31)、[ST STM32CubeG0 例程](https://github.com/STMicroelectronics/STM32CubeG0)。
- **第 5–6 周：** [串口中断](https://www.bilibili.com/video/BV1NVjwzgECn/)、[总线解码](https://www.bilibili.com/video/BV1Xb4y1J7zc/)、[STM32 与 Python 串口](https://www.bilibili.com/video/BV1WD4y1M73u/)；[pySerial 官方示例](https://pyserial.readthedocs.io/en/latest/shortintro.html)。
- **第 7–8 周：** [FreeRTOS 任务](https://www.bilibili.com/video/BV1yZWizXETb/)、[队列](https://www.bilibili.com/video/BV1vT2CB8EN4/)、[FreeRTOS Kernel Book](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book)；测试用例多了再看 [pytest 起步](https://docs.pytest.org/en/stable/getting-started.html)。
- **面经仅作题型样本：** [CVTE 暑期实习复盘](https://www.nowcoder.com/discuss/353156490615791616?sourceSSR=subject)从项目追问 UART/I²C、中断，也出现过指针和链表手写；不认为这些题每家都会考。

## 实习僧的要求怎么用

| 岗位样本 | 用来决定什么 |
| --- | --- |
| [滴滴 AI 软硬件技术开发](https://www.shixiseng.com/intern/inn_djbvrc74b6b1?pcm=pc_SearchList) | 北京、2028 届优先、至少 4 天/周和 3 个月；嵌入式、PCB、仪器三类要求至少一种。Python 是加分。首投走实机固件和联调，不用先独立画板。 |
| [锣辑科技智能硬件开发](https://www.shixiseng.com/intern/inn_v3nlgxd7ufo2?pcm=pc_SearchList) | 北京、在读本科/研究生，平台卡片写 2 个月，正文写 2–5 天/周、6 个月以上优先；C 调试、Python 脚本与 CAD/PCB 基础都涉及。能用来校准联调项目，不当纯测试开发岗。 |
| [深圳科创学院孵化团队](https://www.shixiseng.com/intern/inn_4re6gcvkuqtc) | 深圳、平台写 5 天/周、3 个月，届别未写；电机、PWM、PID、FreeRTOS 及仪器排障偏电控。确定投这类岗，再加低压电机闭环，不拿采集终端硬套。 |
| [恩智浦 Linux/Yocto](https://www.shixiseng.com/intern/inn_esypk0q0xutz?pcm=pc_SearchList) | 上海、硕士在读，平台写 4 天/周、6 个月；Linux、Shell/Python、C/C++、构建排障。另立 Linux 系统方向，不占 MCU 首投前置时间。 |
| [田螺布机器人](https://www.shixiseng.com/intern/inn_gdohwjzchsez?pcm=pc_SearchList) | 北京、硕博、页面标 5 天/周、3 个月；课程设计和可分享代码也有用，届别、AI 专业和暑期窗口仍需确认。 |

这些是 **2026-12-10 校准学习的岗位样本，不等于 2027 暑期开放名单**。找岗时以岗位编号去重，逐条验状态、2028 届、AI 专业、城市、导师与校内安排、开始日期、每周天数、最短时长。8 周、3 个月和 6 个月分开记；平台显示可投不等于企业官网已确认。岗位反复明确要 SPI/存储，才选 SPI Flash 事件记录器；反复要求 Linux/BSP、CAN 或电机，再决定是否另做对口项目。不要把岗位技能的合集当作每个岗位的共同要求。

## 简历过关点

**V1 只写实际完成的动作和证据。** 主项目 3 条已经足够起稿：①设计并验证可配置采样和设备协议；②复现、定位并验证一项真实通信故障的恢复；③按岗位展示验证脚本或 RTOS 调度实测。第 3 条还没做，就写实际完成的改动和测量，不填空造数字。已有图像科研可另列，但别写成设备驱动经验。实习之后的 **V2** 再用真实职责、团队协作和可公开的成果替换弱条目。

**今晚的第一步：** 打开 [Wokwi UART 回显](https://wokwi.com/projects/481468928179986433)，把回显改成 `GET_STATUS` 命令。先留正常、分段、非法三个输入的预期与实际结果。
