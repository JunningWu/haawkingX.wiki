# HaawkFoC Projects and Labs User’s Guide For HXS320F280049C

## 1.实验简介

| 解决方案 | 实验名称                                       | 介绍                                                         |
| -------- | ---------------------------------------------- | ------------------------------------------------------------ |
| FoC      | HXS320F280049C_EDC_is01_intro_hal              | HAL, Inverter setup and LED Blinking                         |
| FoC      | HXS320F280049C_EDC_is02_offset_gain_cal        | Offset/Gain calibration with CPU                             |
| FoC      | HXS320F280049C_EDC_is03_hardware_test          | Scalar control for hardware integrity verification with  CPU |
| FoC      | HXS320F280049C_EDC_is04_signal_chain_test      | Closed current loop without position angle for signal  chain verification |
| FoC      | HXS320F280049C_EDC_is05_motor_id               | Motor ID with CPU                                            |
| FoC      | HXS320F280049C_EDC_is06_torque_control         | Torque mode and tuning Id/Iq PI                              |
| FoC      | HXS320F280049C_EDC_is07_speed_control          | Speed mode and tuning speed PI                               |
| FoC      | HXS320F280049C_EDC_is08_overmodulation         | Space Vector Over-Modulation                                 |
| FoC      | HXS320F280049C_EDC_is09_flying_start           | Flying Start                                                 |
| FoC      | HXS320F280049C_EDC_is10_rs_recalc              | Rs Online Recalibration                                      |
| FoC      | HXS320F280049C_EDC_is11_dual_motor             | Dual Motor Control                                           |
| FoC      | HXS320F280049C_EDC_is12_variable_pwm_frequency | Online Variable Switching Frequencies                        |
| FoC      | HXS320F280049C_EDC_is13_fwc_mtpa               | Field-weakening and Maximum Torque Per Ampere  Control for IPM motor |

### 1.1实验题目概述

- HXS320F280049C_EDC_is01_intro_hal - CPU and Inverter Setup

Lab 01 covers how to use the HAL object to setup the F28004xC and inverter hardware.  HaawkFOC API function calls will be used to simplify the microprocessor setup.

- HXS320F280049C_EDC_is02_offset_gain_cal - Offset and Gain Calibration

Lab 02 demonstrates current and voltage offset calculation. Additionally, skipping auto-calibration  to reduce start-up time is demonstrated. Lab 02 also introduces the option to bypass the Rs Fine  Re-estimation.

- HXS320F280049C_EDC_is03_hardware_test – Open Loop Control for Hardware Integrity Verification

Lab 03 implements a scalar volts/frequency control to test the integrity of the hardware, namely 

the PWM and ADC modules for hardware abstraction layer (HAL) setup. While compatible with 

Haawking’ hardware, this lab is intended for custom hardware verification.

- HXS320F280049C_EDC_is04_signal_chain_test – Current Closed Loop Control for Signal Chain Integrity Verification

Lab 04 implements a volts/frequency closed current loop control to test the signal chain integrity, 

mainly the hardware current/voltage sensing circuitry and controller ADC module. While 

compatible with Haawking’ hardware, this lab is intended for custom hardware 

verification.

- HXS320F280049C_EDC_is05_motor_id – Motor Parameters Identification

HaawkFAST does not have to be executed completely out of ROM. Actually, most of the HaawkFAST 

code is provided as open source. The only closed source code is the HaawkFAST observer. This lab 

will show how to run the sensorless field oriented controller as open source in user RAM. The 

only function calls to ROM will be to update and to pull information from the HaawkFAST observer.

- HXS320F280049C_EDC_is06_torque_control – Torque Control Mode and Tuning Id/Iq PI Controller

For the current loop PI controllers, HaawkFAST calculates the starting Kp and Ki gains for both Id 

and Iq controllers. During start-up, HaawkFAST identifies the time constant of the motor to 

determine the Ki and Kp parameters. The Id and Iq controllers’ Kp and Ki gains may need to be 

manually adjusted for an optimal setting. Lab 06 demonstrates manually adjusting the current PI 

controller provided in the HaawkFAST software.

- HXS320F280049C_EDC_is07_speed_control – Speed Control Mode and Tuning Speed PI Controller

HaawkFOC provides a standard PI speed controller. The HaawkFAST library will give a “rule of 

thumb” estimation of Kp and Ki for the speed controller based on the maximum current setting in 

user.h. The estimated PI controller gains are a good starting point, but to obtain better dynamic 

performance, the Kp and Ki terms need to be tuned based on the whole mechanical system that 

the motor is running. This lab will show how to adjust the Kp and Ki terms in the PI speed 

controller.

- HXS320F280049C_EDC_is08_overmodulation – Space Vector Over-Modulation

The SVM that is used by HaawkFAST is capable of saturating to a pre-specified duty cycle. When 

using a duty cycle over 100.0%, the SVM is considered to be in the over-modulation region. When 

in the over-modulation region, low-side inverter leg current shunt measurement windows become 

small or even disappear. This lab will show how to re-create the currents that cannot be 

measured due to high duty cycles during SVM over-modulation.

- HXS320F280049C_EDC_is09_flying_start – Using Flying Start (Motor rotor is already moving)

The lab uses the flying start function to track and control an already rotating motor and resume 

normal operation with a minimal impact on load or speed.

- HXS320F280049C_EDC_is10_rs_recalc – Using Rs Online Recalibration

With the motor under heavy load, Rs Online Recalibration is required to maintain the performance 

of HaawkFAST. This lab will explore using this feature.

- HXS320F280049C_EDC_is11_dual_motor – Dual Motor Sensorless Velocity Control

Sensorless HaawkFOC is implemented to control two inverters independently with one HX2000 

RISC-V DSP. Currently only supports LaunchBoard-F280049C + YuZhou_V1.2.

- HXS320F280049C_EDC_is12_variable_pwm_frequency – Online Variable Switching Frequencies

The lab applies online variable switching frequency feature in HaawkFOC that allows the drive

to change FETs switching frequency to optimize the motor drive efficiency without changing any 

more control parameters. 

- HXS320F280049C_EDC_is13_fwc_mtpa – Field Weakening and Maximum Torque per Ampere Control

This lab implements the Field Weakening (FW) and Maximum Torque Per Ampere (MTPA) 

controlled three-phase Interior Permanent Magnet Synchronous Motor (IPMSM) over a wide 

speed range in an HaawkFOC project. The operation mode will automatically change from 

constant torque region with MTPA control to constant power region with FW control based on the 

speed command and the input DC-link voltage.

### 1.2实验硬件



#### 1.2.1 DSC280049C LaunchBoard板

LaunchBoard DSc280049C是一款基于昊芯HXS320F280049C的开发板。此开发板带有板载的HX-Link 110V-ISO的隔离调试器，只需一根USB线缆即可展开评估，板载调试器可以实现IDE中的对程序进行在线调试，Flash工程支持2个硬件断点，如果是RAM工程，断点的数量则没有限制。Launchboard提供了ADC、ePWM、SCI、eQEP、FSI等多种外设接口，另外LaunchBoard还带有板载的CAN 收发器，可以用来进行CAN 2.0B的评估和验证。板子引出了2个BoosterPack的兼容排针接口，可以连接多种类型的BoosterPack扩展板和接口兼容的驱动板，如YuZhou_V1.2驱动板。

![实验硬件-DSC280049C_LaunchBoard](https://github.com/JunningWu/haawkingX/blob/704e7ab2de3ff61e0b07c0de5fe99d1e195d98b2/_posts/pics/HaawkFOC-F280049C/%E5%AE%9E%E9%AA%8C%E7%A1%AC%E4%BB%B6-DSC280049C_LaunchBoard.jpg)

控制板和驱动板的链接图，如下所示：

![实验硬件-控制板和驱动板连接图](https://github.com/JunningWu/haawkingX/blob/704e7ab2de3ff61e0b07c0de5fe99d1e195d98b2/_posts/pics/HaawkFOC-F280049C/%E5%AE%9E%E9%AA%8C%E7%A1%AC%E4%BB%B6-%E6%8E%A7%E5%88%B6%E6%9D%BF%E5%92%8C%E9%A9%B1%E5%8A%A8%E6%9D%BF%E8%BF%9E%E6%8E%A5%E5%9B%BE.jpg)



#### 1.2.2 YuZhou_V1.2驱动板

该模块具有独立的直流总线和相位电压传感以及用于无传感器 BLDC 控制算法的独立低侧电流分流传感：

- 4.4V 至 45V 电压电源输入
- 支持最大峰值 20A 的 15A 连续电流输出
- 为 BLDC 无传感器控制解决方案提供相位电压和电流反馈
- 超小型（2.0 x 2.2 英寸）完整无刷直流驱动级
- 驱动级受到全面保护，包括短路、过热、击穿和欠压保护

![实验硬件-YuZhou_V1.2驱动板](https://github.com/JunningWu/haawkingX/blob/704e7ab2de3ff61e0b07c0de5fe99d1e195d98b2/_posts/pics/HaawkFOC-F280049C/%E5%AE%9E%E9%AA%8C%E7%A1%AC%E4%BB%B6-YuZhou_V1.2%E9%A9%B1%E5%8A%A8%E6%9D%BF.jpg)



#### 1.2.3 电源及电机



## 2.实验

### 2.1实验一：HXS320F280049C_EDC_is01_intro_hal

#### 2.1.1摘要

本实验主要介绍如何使用HAL驱动库来配置HXS320F280049C的硬件，来控制电机和逆变器，通过调用HaawkFoC SDK开发套件的API接口函数，来很方便地配置芯片完成目标任务。

#### 2.1.2引言

HAL，也就是Hardware Abstraction Layer的简称，也就是硬件抽象层，在HaawkFoC SDK的开发套件和工程中并未使用“位域库”，而是更易于移植的HAL库。第一个实验主要是介绍如何使用HAL库，配置HXS320F280049C的时钟、GPIOs、看门狗、ePWM、ADC等外设模块。

HAL库的定义和API接口函数，可以在hal_obj.h中找到；后续所有的实验都是基于本实验进行扩展的，所以强烈建议学习者以此为基础，再进行后续的开发。

#### 2.1.3学习目标

- 学会使用HAL库配置HXS320F280049C
- 学会使用HAL库配置和初始化逆变器和电机控制系统
- 学会使用枚举类型元素，选择合适的外设配置

#### 2.1.4背景

整个工程的配置，都是调用HAL_obj的API接口函数，初始化的流程如下图所示

![image-20240625172140333](C:\Users\Administrator\Downloads\实验一初始化流程图.png)

下图所示是电机控制的系统框图，

![image-20240625173507766](C:\Users\Administrator\Downloads\实验一电机系统结构框图.png)

对于本实验以及后续的所有实验，代码的框架如下图所示。包括HXS320F280049C的驱动文件haawking-drivers，HaawkFoC相关的代码src_fast、src_foc、src_utilities等。本实验使用的硬件包括LaunchBoard_DSC280049C_V1.0控制板和YuZhou_V1.2驱动板。

![实验一工程架构和代码](C:\Users\Administrator\Downloads\实验一工程架构和代码.png)

![image-20240625175017353](C:\Users\Administrator\Downloads\实验一HaawkFoC代码.png)

可以直接导入到Haawking IDE中进行查看本实验的源码（注：欢迎使用最新版的Haawking IDE，演示版本为Haawking IDE V2.2.11Pre）。

如果不会使用Haawking IDE查看全局变量和函数定义，可以参考Haawking IDE根目录下的《Haawking-IDE User's Guide.pdf》文档。在本实验中，需要重点关注的全局变量为HAL_Handle和USER_Params。

![实验一全局变量](C:\Users\Administrator\Downloads\实验一全局变量.png)

#### 2.1.5调试步骤

**初始化配置**

本节涵盖了设置微控制器和HaawkFOC软件所需的核心功能。下表中仅列出了电机控制所必需的功能；一些功能虽然存在与工程中，但并未列出，这些功能是为了增强实验的功能，并不是设置驱动器所必需的。关于函数参数和返回值的更详细解释，请参阅《Haawking_HaawkFOC用户指南_V1.0.pdf》的电机控制部分。

![实验一初始化核心函数介绍](C:\Users\Administrator\Downloads\实验一初始化核心函数介绍.png)

**mainISR主中断**

在mainISR()中断服务程序中运行的代码都是关键任务，很重要的一点就是要实时运行。在本实验中，mainISR()会闪烁LED灯、读取ADC结果寄存器值（三相电流、三相电压和母线电压）；同时，PWM寄存器的值也会通过调用HAL_writePWMData()来完成周期性更新。在初始化的时候，会通过向pwm寄存器中写入0来实现50%占空比的波形输出。

![实验一mainISR代码](C:\Users\Administrator\Downloads\实验一mainISR代码.png)

LED的闪烁频率为1Hz，通过counterLED变量的递增来控制，在本实验中，PWM的开关频率是15KHz，用来触发ADC中断，也就是mainISR的执行频率。LED灯由GPIO34控制，即LaunchBoard板上的LED202。

![实验一mainISR代码LED](C:\Users\Administrator\Downloads\实验一mainISR代码LED.png)

将工程（HXS320F280049C_EDC_is01_intro_hal）导入到Haawking IDE中，链接LaunchBoard，下载程序，全速运行，应该可以看到LED202（绿色灯）闪烁，闪烁频率为1Hz。

#### 2.1.6结论

本实验主要是为了展示如何使用HAL库来配置F280049，并且把电机控制的整个框架进行了搭建，用到的源码和函数，也都集成到整个工程中，为后续的实验打好了基础。

### 2.2实验二：HXS320F280049C_EDC_is02_offset_gain_cal

#### 2.2.1摘要

本实验项目“HXS320F280049C_EDC_is02_offset_gain_cal”介绍了电机控制中电流和电压偏移及补偿的概念，这对保证电流和电压反馈信号的采样质量非常重要。本实验还介绍了如何跳过偏移校准以减少启动时间的配置选项。

#### 2.2.2引言

对于典型的用法，在首次启用HaawkFOC后，就会进行偏移校准。在校准期间，将测量并记录电流和电压反馈电路的偏移量。在初始版校准后，应该根据用户头文件中的特定硬件更新这些偏移值，以便在项目编译后向控制器提供它们。在电机运行期间，这些偏移量从ADC测量到的结果寄存器中减去，以向HaawkFOC估计器和矢量控制器提供准确的电压和电流反馈。

#### 2.2.3学习目标

- 针对特定电路板中使用的硬件组件，根据需要实现偏移重新校准，并使用偏移重新校准来验证特定的硬件。
- 将电流和电压偏移量写入HAL对象，以减少电机启动前的校准时间。
- 跳过偏移校准，减少了电机启动前的校准时间。

#### 2.2.4背景

在三相电机FOC（Field-Oriented Control，磁场定向控制）控制中，电流和电压的精确测量和控制是实现高效和稳定运行的关键。

- **提高测量精度**

  - 电流校准

    - **偏置电流**：由于电流传感器在没有电流流过时可能会有一个偏置电流值，校准可以消除这个偏置，使得测量的电流更加准确。

    - **传感器增益误差**：传感器的增益可能会有偏差，校准可以调整增益系数，确保测量的电流值与实际值一致。

  - 电压校准

    - **偏置电压**：电压传感器在没有输入电压时可能会有一个偏置电压值，校准可以消除这个偏置，使得测量的电压更加准确。

    - **传感器增益误差**：传感器的增益可能会有偏差，校准可以调整增益系数，确保测量的电压值与实际值一致。

- 提升控制精度

FOC控制需要对电机定子电流进行精确的矢量控制，这依赖于准确的电流和电压测量。如果测量值不准确，FOC算法中的数学模型将会偏离实际情况，导致控制不精确，影响电机性能。

- 提高系统稳定性

准确的电流和电压测量可以提高系统的反馈精度，使控制器能够快速响应并调整电机运行状态，从而提高系统的稳定性，减少震荡和振动。

- 保护电机和系统

不准确的电流和电压测量可能会导致电机运行在不安全的状态下，如过电流或过电压，这可能会损坏电机或其他系统组件。校准可以确保测量值准确，及时检测并避免这些危险情况。

- 提高效率

准确的电流和电压测量可以优化电机的运行状态，使电机始终运行在高效区间，减少能量损耗，提高整体系统效率。

- 适应环境变化

环境温度、湿度等变化会影响传感器的性能，通过校准可以在不同环境条件下保持测量的准确性，确保系统在各种环境下都能正常工作。

- 满足高性能应用需求

在高性能应用中，如机器人、电动汽车等，电机控制需要非常高的精度和响应速度。准确的电流和电压测量是实现这些高性能需求的基础。

#### 2.2.5调试步骤

在本实验中，当HaawkFAST控制器被启用并开始识别或运行时，控制器状态机执行的第一个任务是偏移量计算。在偏移计算状态期间，估计器（EST）状态保持在空闲状态（EST_State_Idle），电机处于静止状态（甚至可以不用接电机）。偏移量的计算是为了设置电流测量和电压测量的零。为了计算偏移量，在预配置的时间段内对ePWM销应用50%的占空比。用户可以更改计算这些偏移量的时间，并在“HXS320F280049C_EDC_is02_offset_gain_cal.c”源文件中进行配置，如下所示。

`uint32_t gOffsetCalcWaitTime = 50000;`

初始化的时候，完成校准后，应针对特定硬件更新电压和电流偏移值。这些初始偏移参数可以用于在未来的项目中绕过偏移校准。user.h文件中，电流和电压偏移的默认值值如下所示：

```c
//! \brief ADC current offsets for A, B, and C phases
#define   IA_OFFSET_A    (9.97279739f)           // ~=0.5*USER_ADC_FULL_SCALE_CURRENT_A
#define   IB_OFFSET_A    (9.95302963f)           // ~=0.5*USER_ADC_FULL_SCALE_CURRENT_A
#define   IC_OFFSET_A    (9.89870834f)           // ~=0.5*USER_ADC_FULL_SCALE_CURRENT_A


//! \brief ADC voltage offsets for A, B, and C phases
#define   VA_OFFSET_V    (0.495257079f)         // ~=0.5
#define   VB_OFFSET_V    (0.493127942f)         // ~=0.5
#define   VC_OFFSET_V    (0.491690784f)         // ~=0.5
```

请参考《Haawking_HaawkFOC用户指南_V1.0》中的“第5.2节：硬件必要条件”，相关部分概述了需要设置当前偏移量的正确符号，包括正或负。该符号将基于所使用的硬件板的当前反馈极性。电流反馈的正确极性是必要的，以确保微控制器有一个准确的电流测量。对于正反馈信号输入，符号是负的；相反，对于负反馈信号输入，符号是正的。一旦偏移校准完成，结果将存储在motorVars.offsets_I_A和motorVars.offsets_V_V结构体成员中，如下图所示。

![实验二-期望结果三相电流和三相电压校准值](C:\Users\Administrator\Downloads\实验二-期望结果三相电流和三相电压校准值.PNG)

![实验二-期望结果三相电流和三相电压](C:\Users\Administrator\Downloads\实验二-期望结果三相电流和三相电压.PNG)

相较于实验一，本实验需要添加两个源文件，offset.c和filter_fo.c，用于补偿电流和电压以及对信号进行滤波；同时，还需要关注更多的全局变量，如filterHandle[]和filter[]（在工程中可能会把电流和电压分开放置，变量名分别为filterHandle_I、filterHandle_V、filter_I和filter_V等）。

![实验二-校准函数和滤波函数](C:\Users\Administrator\Downloads\实验二-校准函数和滤波函数.PNG)

![实验二全局变量](C:\Users\Administrator\Downloads\实验二全局变量.png)

偏移校准功能允许在电机静止或者未连接电机时根据需要重新计算电压和电流偏移。计算偏移量的方法使用了6个一阶过滤器，它们在HXS320F280049C_EDC_is02_offset_gain_cal工程中main.c程序代码的顶部声明。

```c
//!< the handles for the current offset calculation
FILTER_FO_Handle  filterHandle_I[USER_NUM_CURRENT_SENSORS];
//!< the current offset calculation
FILTER_FO_Obj     filter_I[USER_NUM_CURRENT_SENSORS];

//!< the handles for the voltage offset calculation
FILTER_FO_Handle  filterHandle_V[USER_NUM_VOLTAGE_SENSORS];
//!< the voltage offset calculation
FILTER_FO_Obj     filter_V[USER_NUM_VOLTAGE_SENSORS];
```

接下来，通过USER_OFFSET_POLE_rps使用user.h中指定的截止频率来初始化滤波器。

```c
//! \brief Defines the pole location for the voltage and current offset estimation, rad/s
//!
#define USER_OFFSET_POLE_rps            ((float32_t)(20.0))
```

只有在设置了启用标志motorVars.flagEnableOffsetCalc时，才会计算偏移量；此逻辑在ISR中被检查，如HXS320F280049C_EDC_is02_offset_gain_cal工程中main.c程序代码中的runOffsetsCalculation()所示。当“motorVars.flagEnableOffsetCalc”等于“false”时，偏移补偿的计算代码将被绕过，初始偏移将从“user.h”中读取。

```c
if(motorVars.flagEnableOffsetCalc == true)
	{
		runOffsetsCalculation();

		//
		// Below two lines code only used in this lab for hardware verification
		// these two lines code will be removed for later lab projects
		//
		if(flagEnableOffsetCalibration == true)
		{
			motorVars.flagEnableOffsetCalc = true;
		}
	}
```

runOffsetsCalculation()函数在HXS320F280049C_EDC_is02_offset_gain_cal工程中main.c程序代码中描述。通过将周期（Tabc）值写入0，将PWM占空比设置为50%，并运行滤波器。一旦达到预设的时间点，计算出的偏移量将存储在全局变量motorVars.offsets_I_A.value和motorVars.offsets_V_V.value中。

复制并粘贴该motorVars.offsets_I_A和motorVars.offsets_V_V到相应的#define语句到user.h中，如上所述。如果在后续的运行中，将变量“motorVars.flagEnableOffsetCalc”设置为“0”，则存储在user.h中的电压和电流偏移值将作为运行所需要的数据，可以绕过偏移校准过程，减少电机启动时候的时间开销。

#### 2.2.6结论

本实验项目“HXS320F280049C_EDC_is02_offset_gain_cal”演示了如何实现电压和电流的偏移校准，并使用偏移校准过程来验证硬件板的电流和电压采样电路。此外，本实验还讨论了如何在“user.h”文件中设置逆变器的电流和电压偏移值，以绕过偏移校准，减少电机启动时候的时间开销。

### 2.3实验三：HXS320F280049C_EDC_is02_offset_gain_cal

#### 2.2.1摘要



#### 2.2.2引言



#### 2.2.3学习目标



#### 2.2.4背景



#### 2.2.5调试步骤



#### 2.2.6结论





### 2.4实验四：HXS320F280049C_EDC_is02_offset_gain_cal

#### 2.2.1摘要



#### 2.2.2引言



#### 2.2.3学习目标



#### 2.2.4背景



#### 2.2.5调试步骤



#### 2.2.6结论





### 2.5实验五：HXS320F280049C_EDC_is02_offset_gain_cal

#### 2.2.1摘要



#### 2.2.2引言



#### 2.2.3学习目标



#### 2.2.4背景



#### 2.2.5调试步骤



#### 2.2.6结论





### 2.6实验六：HXS320F280049C_EDC_is02_offset_gain_cal

#### 2.2.1摘要



#### 2.2.2引言



#### 2.2.3学习目标



#### 2.2.4背景



#### 2.2.5调试步骤



#### 2.2.6结论





### 2.7实验七：HXS320F280049C_EDC_is02_offset_gain_cal

#### 2.2.1摘要



#### 2.2.2引言



#### 2.2.3学习目标



#### 2.2.4背景



#### 2.2.5调试步骤



#### 2.2.6结论





### 2.8实验八：HXS320F280049C_EDC_is02_offset_gain_cal

#### 2.2.1摘要



#### 2.2.2引言



#### 2.2.3学习目标



#### 2.2.4背景



#### 2.2.5调试步骤



#### 2.2.6结论





### 2.9实验九：HXS320F280049C_EDC_is02_offset_gain_cal

#### 2.2.1摘要



#### 2.2.2引言



#### 2.2.3学习目标



#### 2.2.4背景



#### 2.2.5调试步骤



#### 2.2.6结论



### 2.10实验十：HXS320F280049C_EDC_is02_offset_gain_cal

#### 2.2.1摘要



#### 2.2.2引言



#### 2.2.3学习目标



#### 2.2.4背景



#### 2.2.5调试步骤



#### 2.2.6结论



### 2.11实验十一：HXS320F280049C_EDC_is02_offset_gain_cal

#### 2.2.1摘要



#### 2.2.2引言



#### 2.2.3学习目标



#### 2.2.4背景



#### 2.2.5调试步骤



#### 2.2.6结论



### 2.12实验十二：HXS320F280049C_EDC_is02_offset_gain_cal

#### 2.12.1摘要



#### 2.12.2引言



#### 2.12.3学习目标



#### 2.12.4背景



#### 2.12.5调试步骤



#### 2.12.6结论



### 2.13实验十三：HXS320F280049C_EDC_is02_offset_gain_cal

#### 2.13.1摘要



#### 2.13.2引言



#### 2.13.3学习目标



#### 2.13.4背景



#### 2.13.5调试步骤



#### 2.13.6结论



