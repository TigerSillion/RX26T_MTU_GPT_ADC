# RX26T 让 PWM 决定 ADC 的采样时刻：从片上 DAC 正弦波到双触发数据

[English version](README.en.md) · [主程序](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/RX26T_MTU_GPT_ADC.c#L15-L55) · [MTU3/4 配置](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/smc_gen/Config_MTU3_MTU4/Config_MTU3_MTU4.c#L55-L153) · [ADC 配置](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/smc_gen/Config_S12AD0/Config_S12AD0.c#L55-L112)

想学电机控制中的电流采样，未必一开始就要接三相逆变器。先让 MCU 的 DAC 输出一个可预测的模拟信号，再用 PWM 计数器在不同位置触发 ADC，最后观察读到的数据是不是对应正确的时间点。这比盲目在控制循环里读一个 ADC 寄存器更容易定位问题。

原仓库的两条说明“DAC输出正弦波 / ADC采样更新”正好浓缩了这个实验。实际代码用 CMT0 按表更新 DA0，MTU3/4 产生载波和 A/D 转换请求，S12AD0 针对 AN000 双触发，在计数器的峰、谷中断分别搬运 ADDBLDRA/B 的数据。**虽然项目名称包含 GPT，但这个提交没有 GPT 配置模块，也没有 FOC 算法或三相闭环电流控制。** 项目最有价值的地方是定时器事件、转换完成、缓冲更新和 CPU 读取之间的因果关系。

![片内信号源到 ADC 的实验路径](docs/experiment-path-zh.svg)

> 本文图示均由仓库配置推导，不是示波器实测。只建议在低压、断开功率级的授权实验板上研究这个路径：工程仅启用一路 MTU 输出，死区生成被关闭，绝非能够直接驱动实际逆变桥的完整保护方案。

## 1. 还原实验台：连接哪几个管脚？

| 信号 | MCU 引脚 / SC 管脚号 | 用途 |
|---|---|---|
| DA0 | P64 / pin 71 | DAC 产生模拟信号，可接高阻探头 |
| AN000 | P40 / pin 91 | S12AD0 模拟输入通道 0 |
| MTIOC3B | P71 / pin 56 | MTU3/4 单路 PWM 观察信号 |
| P43 | pin 88 | ADC 完成 ISR 软件脉冲 |
| POE0# | P70 / pin 57 | POE 保护输入配置 |
| GND | 板上公共参考地 | 模拟信号/示波器参考，按板级接地规则 |

在**确认 DA0 和 AN000 的电压范围、参考端、输出能力与负载符合实际板设计后**，可以用低压板上的 DA0→AN000 作为建议的实验连接。仓库只记录引脚配置，没有原理图、接线照片、已实测波形或具体电阻，不能当成原作者已完成那条跳线。不要把 DA0 接到外部带电输出，不要给 MCU 施加超过允许范围的模拟电压。

重点核对 [Pin.c](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/smc_gen/r_pincfg/Pin.c#L54-L76) 和 [SC](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/RX26T_MTU_GPT_ADC.scfg)，另外 P43 是 [PORT 配置](src/smc_gen/Config_PORT/Config_PORT.c) 中的 GPIO 输出。示波器优先观察 DA0、MTIOC3B 与 P43，三者不是同一种信号。分别代表输入波形、PWM 参考和转换后的软件响应。

| 开发环境 / 模块 | 仓库证据 |
|---|---|
| MCU | R5F526TFCxFP（RX26T） |
| 工程 | e² studio HardwareDebug；.cproject 指定 CC-RX v3.06.00；历史链接路径含 e² studio 202307 |
| FIT / CG | BSP 7.41；S12AD 1.12.0；MTU3/4 1.11.0；POE 1.11.0；DA 1.11.0；CMT 2.3.0；PORT 2.4.1 |
| 系统时钟 | HOCO 16 MHz → PLL ×15 → 240 MHz；ICLK/PCLKA/PCLKC 120 MHz，PCLKB/PCLKD/FCLK 60 MHz |
| 电源配置 | BSP VCC=5000 mV；不等于 ADC 实际参考电压 |
| Debug | [launch](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/RX26T_MTU_GPT_ADC%20HardwareDebug.launch) 记录 E2 Lite、JTAG 6 MHz、目标供电选项启用/3.3 V；与 BSP 5 V 设定不同，实际板上电压未知 |
| 输出 | 仅 MTIOC3B，TDERA.TDER=0，不输出其余五路；POE 有配置但无实测封波证据 |

参见 [.cproject](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/.cproject)、[BSP](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/smc_gen/r_config/r_bsp_config.h)、[POE](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/smc_gen/Config_POE/Config_POE.c#L55-L115)。配置值不是台架量测结果；核实实际元件、电压、时钟、接线再测试。

## 2. DAC 为什么“像正弦”，不是直接输出模拟正弦？

[Config_CMT0_user.c](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/smc_gen/Config_CMT0/Config_CMT0_user.c) 有一份 1024 点的 12 位整数表 `full_sine_zero_start`。它不是绕过 DAC 分辨率的浮点函数；每次 CMI0 中断把表项写给 `R_Config_DA0_Set_ConversionValue()`，下一次把 index 加一，达到 1024 再从零开始。[DAC 驱动](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/smc_gen/Config_DA/Config_DA.c#L55-L111) 把值掩到低 12 位并写 DADR0。

对真实数组做静态解析得到：1024 个值、最小 0、最大 4095、算术平均 2047.5。以下是其中几处真实表项：

| index | DAC 码值 |
|---:|---:|
| 0 | 0 |
| 128 | 600 |
| 256 | 2047 |
| 512 | 4095 |
| 768 | 2048 |
| 1023 | 0 |

它是从最低点开始、带直流偏置的周期波形，不是正负双极性电压。若理想 DAC 满量程为 3.3 V，600 约为 0.484 V；实际满量程、输出驱动和稳定时间需核对参考电压与板级负载。

### 软件想要 1 µs，寄存器到底设置了多少？

[CMT0 配置](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/smc_gen/Config_CMT0/Config_CMT0.c#L55-L105) 使用 PCLKB/8 = 7.5 MHz；[CMCOR](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/smc_gen/Config_CMT0/Config_CMT0.h#L45) 为 7，普通比较匹配计数周期为 (7+1)/7.5 MHz = **1.0667 µs**。也就是约 937,500 次更新/秒。若不受其他中断、调试和 DAC 阶跃稳定时间影响，连续查表一圈需要 1024×1.0667 µs ≈ 1.0923 ms，对应 915.53 Hz。SC 的输入目标是 1 µs，而非恰好采出每 1 µs 的证明。

但 main 里 `R_Config_CMT0_Start()` 被注释掉了。真正启动 CMT0 的是 MTU **TGIB3 ISR**：先 Stop、index=0，再 Start。该 Start 未显式清 CMTCNT；若 TGIB3 周期性发生，可能在完整查表前重新从第一项开始，不能把理想连续查表频率当作实际 DA0 波形。

一个值得观察的算例：如果 TGIB3 恰好每 1 ms 重置一次 index，且没有中断延迟，一段 1 ms 只容纳约 937.5 个 CMT 更新间隔，1024 点表就会提前重启。实际 TGIB3 的频次、服务延迟和 CMT 重启相位需要一起测，不能默认只有一次重启或固定相位。

![按硬件配置和实际数组绘制的 DAC 波形](docs/dac-lut-zh.svg)

## 3. 让 ADC 由 PWM 事件触发，而不是让 CPU 猜什么时候读

[MTU3/4 生成代码](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/smc_gen/Config_MTU3_MTU4/Config_MTU3_MTU4.c#L55-L153) 配置相补 PWM Mode 3，时钟 PCLKC/1 = 120 MHz。按 [Renesas MTU3/GPTW ADC 触发应用笔记](https://www.renesas.com/en/document/apn/ad-conversion-start-request-delayed-function-using-mtu3gptw-rev100)，TGIA3 在载波峰，TCIV4 在载波谷；实际工程使用 MTU4 计数器的上/下数。

| 项目 | 生成值 | 按 120 MHz 理想换算 |
|---|---:|---:|
| TCDRA / TCBRA | 60000 (0xEA60) | 半载波约 500 µs |
| 完整上数+下数 | 2×60000 | 1 ms，约 1 kHz |
| MTU3.TGRA/TGRC | 60001 | 生成的峰值相关设置 |
| MTU3.TGRB/TGRD | 10 | 比较值；不能直接从该数推出外部波形宽度 |
| TADCORA / TADCOBRA | 12000 | 上数 100 µs |
| TADCORB / TADCOBRB | 48000 | 上数 400 µs |
| TADCR | UTAE、DTAE、UTBE、DTBE 全开 | A/B 比较在上、下数均配置触发 |
| BF | _8000_MTU_BF_LOW | A/D 比较缓冲值在谷底传送 |

保留这些为初值不变时，理想 0→60000→0 三角计数中会出现 4 个比较交点：

| 相对谷底时间 | 计数方向 / 比较 | 理想计数值 |
|---:|---|---:|
| 100 µs | 上数 A | 12000 |
| 400 µs | 上数 B | 48000 |
| 600 µs | 下数 B | 48000 |
| 900 µs | 下数 A | 12000 |

![四个比较交点、峰谷读取和软件更新事件](docs/carrier-trigger-zh.svg)

这是按计数交点算出来的**示意请求事件**，不是已经通过 ADC 转换并成功存储的四个数据，也不是实际 PWM pin 电平。ADC 请求是否接受、哪一个结果存入哪一个寄存器，以及采样保持和转换完成的时间，都必须另外验证。

[ADC 配置](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/smc_gen/Config_S12AD0/Config_S12AD0.c#L55-L112) 选 AN000，Group Scan，double trigger enable，Group A trigger = TRG4AN/TRG4BN，Group C 关闭，Group B 的触发选择不等于本实验有 B 组通道。采样状态寄存器 ADSSTR0=0x1B（27），PCLKD=60 MHz，单按 27×时钟周期估算是 450 ns；这不是 ADC 请求到 S12ADI 的全部延迟。ADC 结果配置为右对齐。

特别要分清 **TGR 的 Mode 3 缓冲行为和 ADC 比较值自己的 BF 位**；本工程 [r_cg_mtu3.h](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/smc_gen/general/r_cg_mtu3.h#L215-L244) 给 ADC 的 BF 选择谷传送，并不意味着你写入 TADCOBRA 后立刻改了本半周比较值。

## 4. 双触发结果如何搬到 CPU：看似两个数组，实际采集链有四层

[MTU 用户代码](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/smc_gen/Config_MTU3_MTU4/Config_MTU3_MTU4_user.c) 并不是在 ADC ISR 中保存结果：

| 事件 | 主逻辑 | A/D 比较缓冲写入 |
|---|---|---|
| TGIA3（峰） | 将 ADDBLDRA/ADDBLDRB 各读一次，写入 adc_buf_crest | A=48000、B=12000 |
| TCIV4（谷） | 读相同两个寄存器，写入 adc_buf_ADI | A=12000、B=48000 |
| TGIB3 | 停止 CMT0、index=0、重新启动 CMT0 | 不写 ADC 比较值 |
| S12ADI | 软件 P43 拉高、连续 nop、再拉低 | 不保存 ADDBLDRA/B |

于是地址顺序、读取顺序和真实采样时间不能混为一谈。以峰中断为例，理想上数的两个请求发生在距峰 400 µs 和 100 µs 的位置；在硬件真正接受并完成转换的前提下，峰 ISR 读取的是此时硬件复制寄存器中的结果。缓冲值交换后，不仅要看硬件的传送边界，也要确认后续事件与读寄存器的先后顺序。谷 ISR 发生时，写缓冲的 CPU 指令本身晚于硬件的谷事件；不能未经核验就声称两次写入在当次峰谷同时生效。Create 结束时 TRWERA.RWE=0，用户 ISR 没显式重新开放；针对 TADCOBRA/B 的写保护适用范围及运行时读回也应核对硬件手册。

另外 Renesas 有专门的 [TN-RX*-A0282A/E](https://www.renesas.com/en/document/tcu/point-note-usage-extended-double-trigger-mode-12-bit-ad-converter-s12adha-rx26t-group-products) 技术更新，描述 **GPTW** 作为扩展双触发源时复制寄存器 A/B 的对应关系。当前 Demo 的触发源是 MTU，不应把 GPTW 的结论未经核对直接套到 MTU。

如果在电机控制场景里使用双触发，有两个结果并不代表采到两相独立电流。必须知道采样时刻的功率级开关状态、电流重建规则和模拟链路时延。本工程只采 AN000，一个模拟通道。

### P43 脉冲是“采样时刻”吗？

不是。[S12ADI ISR](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/smc_gen/Config_S12AD0/Config_S12AD0_user.c) 在执行 C 代码时把 P43 置高，插入 nop，再置低；它标记的是 CPU 响应转换结束中断的时间段，不是 ADC 采样保持开关实际打开的时刻。ICU 优先级、同优先级 CMT/MTU 中断、编译后的指令、GPIO 访问时间都会影响观察。要测真正时序，最好把 PWM 事件参考、DA0 波形和 P43 同时抓取，并明确哪一沿代表请求，哪一沿表示 ISR。

## 5. 为什么打印 100 点，并不等于持续采集 100 点？

main 中两份数组每份 100 个 uint16_t（200 B），总计 400 B。两个计数器 i/i_AD0 在 ISR 中每次增加 2，访问时先判断 <99，正常从 0 开始经过 50 次写入便填满。第 51 次相应 ISR 才将完成 flag 置 1；并且**主循环只清 flag，没有重置 i/i_AD0**。因此填满后硬件还在工作，数组不再更新，而 IRQ 不断重新置 flag，可能重复打印同一批旧数据。

另外两个 flag 并非 volatile，涉及 ISR 和主线程共享变量；这个 Demo 没有明确的同步、双缓冲所有权或错误计数。若要连续记录，应该另做完整的采集状态机与读写切换，并量测 CPU 负载。

BSP 默认 charput 重定向未启用，工程也没有 SCI 发送配置；printf 应从调试器输出路径观察，不是物理 UART 波形。打印大量浮点数据的前台耗时同样不等于 ADC 转换时间。

主程序将 ADC 原始码用 `code / 4095 × 3.3` 换成电压。假如 raw=2048，这会得到 1.6504 V；若实际 ADC 参考端为 5.0 V，则同一码对应约 2.5006 V。BSP 配置 VCC=5 V **不直接证明**参考端为 5 V，3.3 也未被示波器证实。应先记录真实 VREF/AVCC、保留 raw code，再选择转换系数。这是开环实验常见的误会，不等于 ADC 精度差。

[历史代码](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/trash/2025-06-22-18-57-04/src/smc_gen/Config_MTU3_MTU4/Config_MTU3_MTU4_user.c)（2025-06-22 18:57:04）已有峰谷搬运、TGIB3 重启 DAC，尚无两组交换 TADCOBRA/B 的写入；[19:55:16 快照](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/trash/2025-06-22-19-55-16/src/smc_gen/Config_MTU3_MTU4/Config_MTU3_MTU4_user.c) 与当前 MTU 用户代码一致，加入交换时序。原始目录与历史 MAP（2025-06-22 19:55:23）只证明文件存在，不证明今日重新编译或测量成功。

## 6. 建议按这个次序把实验做扎实

1. 离线导入工程，核对器件、配置插件和当前源码，保留用户自写部分，先编译和检查 MAP；本次 README 未实际重编。
2. 功率级断开，只用低压 GPIO/DAC/ADC 实验。看真实 DA0、P71、P43；确认 DA 参考、输入范围和板级接线。先用静态合法参考电压检查 raw ADC，再接 DAC。
3. 核对 CMT 实际周期与 TGIB3 重启频率；记录实际 LUT index 和输出阶跃，不能只看理想正弦图。
4. 对同一载波，在 A/B 固定条件下比较硬件预期请求时间、P43 上升沿、两复制结果与实际波形；有一致基本证据才研究比较缓冲交换。
5. 在保障低压实验的前提下审查 TRWERA、比较寄存器写回与 BF 谷传送，记录峰/谷事件前后值；区分“写到了缓冲”和“成为实际比较值”。
6. 整理采样编号、完成/丢帧计数、原始值与实际单位，并确认数组每次采集是否更新。不要将本代码作为逆变器功率级保护或 FOC 上板方案。

**证据来源**：提交 `33288fb07b04ee2bc397a243e3eec3da93932d42` 的主文件、生成外设配置、用户 ISR、1024 点表、SC、历史快照及 [MAP](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/HardwareDebug/RX26T_MTU_GPT_ADC.map)。未重新编译、下载或抓取波形，不承诺 ADC 实测时刻、DAC 输出精度或运行成功率；原固件、历史文件、版权保持不变。
