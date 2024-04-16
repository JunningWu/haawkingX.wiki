该指南介绍了一种系统的方法，用于改善和优化运行在[HX2000](http://haawking.com/hx2000) RISC-V DSP芯片的HXS320C28x CPU上应用程序的性能。
本指南假定读者已经熟悉在 HX2000 RISC-V DSP 上进行应用程序开发。

# 1 引言
## 1.1 软件开发流程
* **第一步**：使用Haawking IDE集成开发环境，在HX2000设备上编写、编译和调试应用程序。在此阶段，禁用编译器优化以提供最佳的调试体验，Haawking IDE提供的默认的Odefault编译选项。此阶段的重点是功能和正确性。
* **第二步**：对应用程序进行分析，以确定其中消耗大部分运行时间的代码区域。在某些情况下，可以明确应用程序大部分时间花费在一个或两个中断服务程序（ISR）中。在这种情况下，分析可以帮助确定ISR中哪些函数占据了大部分ISR的运行时间。在**分析方法**章节中，介绍了不同的性能分析方法和工具。
* **第三步**：优化应用程序以满足性能和代码大小的限制。典型步骤包括：
   * 将最常执行的函数和相关数据放入RAM中
   * 启用适当的编译器选项：
      * 利用编译器内部的优化过程的选项 - 优化级别、内联等
      * 利用硬件特性的选项（FPU、TMU、FINTDIV等）
   * 在可能的情况下，使用HX提供的优化库（例如数字控制库DCL）
   * 为编译器提供更多信息以帮助其优化（pragma、restrict等）
   * 使用CLA（Control Law Accelerator，控制定律加速器）
第二步和第三步是需要多次循环迭代的。首先尝试一项优化，测量性能/代码大小，然后重复这个过程。建议设置一个自我检查的应用程序，以便在优化过程中可以检查其正确性。
## 1.2 计算单元
   **HX28x CPU**

HX28x CPU是一款32位定点处理器，它基于RISC-V指令集架构，集成了RISC的特性，采用修改后的哈佛架构使指令和数据获取能够并行执行。

   **FPU**

FPU通过添加寄存器和指令来支持IEEE单精度浮点运算，从而扩展了HX28x定点CPU的功能和特性。

   **TMU**

TMU通过添加指令来加速常见三角和算术运算的执行，如__sin()，__cos()等，从而扩展了HX28x+FPU的功能。

   **FINTDIV**

FINTDIV快速整形除法单元，通过专用的加速指令和算法库，对于32位整型除法和64位整型除法计算进行加速。

   **VCRC**

VCRC模块，通过专用的加速指令和算法库，对8、16、32等CRC校验算法进行加速。

   **CLA**

控制定律加速器是一种32位浮点数数学加速器，在大多数HX2000微控制器上都很常见，如HXS320F28035、HXS320F280049、HXS320F280039、HXS320F28379D。它有助于并发处理快速控制算法。

# 2 初始开发阶段
这一章简要介绍了在使用HX2000系列RISC-V DSP微控制器初始开发阶段，需要考虑的各种因素。
## 2.1 应用程序二进制接口（ABI）
应用程序二进制接口（ABI）是一种定义了二进制接口的标准，用于不同部分编译的程序之间的交互。它规定了诸如函数调用约定、寄存器用途、数据结构布局等方面的规则，以确保不同模块之间的互操作性和二进制兼容性。ABI的定义对于跨编程语言、跨操作系统、跨硬件平台的代码交互至关重要。

RISC-V指令集架构对ABI做了约束，通过-march和-mabi接口提供给编译器。
* HXS320F28027、HXS320F28034、HXS320F280103P：-march=rv32imc，-mabi=ilp32
* HXS320F28035、HXS320F280025、HXS320F280039、HXS320F280049、HXS320F28379D、HXS320F2800137：-march=rv32imfc，-mabi=ilp32f

具体可以参考[RISC-V ABIs](https://wiki.gentoo.org/wiki/RISC-V_ABIs)

## 2.2 位域库（Bitfield）和HAL库（Driverlib）
Bitfield和driverlib 都是在HX2000系列RISC-V DSP微控制器上实现硬件抽象层的两种方法。   
* **Bitfield**
Bitfield是一种使用位字段来直接操作寄存器位的方法。通过定义结构体，并使用位域来表示寄存器中的不同位，可以实现对硬件的直接访问和控制。这种方法的优势在于简单直接，**外设的响应速度快**，对于小型项目或者对扩展性要求不高的应用可能更适用。

* **driverlib**
driverlib是昊芯提供的一个库，用于提供对HX2000系列RISC-V DSP微控制器的应用抽象层驱动库。它包含了一系列的函数和宏定义，用于访问和配置HX2000的外设和寄存器。这种方法的优势在于提供了更高级别的抽象，使得代码更具可读性和可维护性，并且能够更好地利用硬件特性进行应用开发。

## 2.3 Haawking IDE默认配置
### 2.3.1 ABI
正如前文所述，在Haawking IDE中，针对不同的芯片，已经提供了一种默认的ABI配置，但是也允许客户在实际的应用中进行手动修改。

![hx2000-isa-choose](https://github.com/JunningWu/haawkingX/blob/99ee2b99ec9bae26d942b5e84f8ccf1b3d0fff43/_posts/pics/hx28-opt-guide/hx2000-isa-abi-choose.jpg)

如HXS320F280025，默认配置是-march=rv32imfc和-mabi=ilp32f，同时还默认支持昊芯的自定义指令集Haawking ISA extension version 1.2。也允许客户自行修改，比如不用FPU所支持的浮点指令集，以及昊芯自定义的优化指令；修改后的abi就是-march=rv32imc和-mabi=ilp32。

因为HXS320F280025支持FPU浮点计算，对于`3.5f*4.8f`，可以使用一条浮点乘法指令，即fmul.s来完成，单周期；但是如果不使用FPU，定点指令集就需要调用库函数来实现简单的浮点乘法计算，所花费的计算时间相差几个数量级。

对于HX2000系列芯片，下面表格给出了不同芯片型号对应的ABI选项和所支持的自定义指令集版本：
![HX2000-ISA](https://github.com/JunningWu/haawkingX/blob/99ee2b99ec9bae26d942b5e84f8ccf1b3d0fff43/_posts/pics/hx28-opt-guide/hx2000-isa.png)

### 2.3.2 TMU、VCRC、FINTDIV指令集使能

对于HX2000系列芯片的TMU、快速整型除法FINTDIV和VCRC等，可以参考下面的链接，昊芯在RISC-V DSP论坛上提供完整的使用示例和性能对比；这里以HXS320F280025为例，其他支持相关指令集的芯片，使用方法是一样的。

[HX280025 FINTDIV 函数性能及使用指南](http://riscv-dsp.com/forum.php?mod=viewthread&tid=85&extra=page%3D1)

[HX280025 TMU 函数性能及使用指南](http://riscv-dsp.com/forum.php?mod=viewthread&tid=84&extra=page%3D1)

[HX280025 CRC 例程及使用说明](http://riscv-dsp.com/forum.php?mod=viewthread&tid=83&extra=page%3D1)



## 2.4 代码量和性能考量




# 3 性能评估方法
## 3.1 使用内置的read_cycles函数
在Haawking IDE V2.1.3版本之后，都内置了一个可以获取芯片内部pc计数器的函数，read_cycles()，函数原型如下：
```
__always_inline unsigned long read_cycles(void)
{
        unsigned long cycles;
        asm volatile ("csrr %0,0xb00" : "=r"(cycles));
        return cycles;
}
```
在使用的时候，除了需要把头文件`syscalls.h`添加到使用的源文件中，还需要定义三个全局变量，如下，来保存计数器的值。
```
volatile unsigned long start,end,total;
```
在需要测试的代码前后，通过插入如下代码，就可以通过实时刷新窗口，观察到程序执行的时候所需的周期数。
```
start = read_cycles();
adcValue[0] = AdcResult.ADCRESULT0;
end = read_cycles();
total = end - start;
```
在Haawking IDE的实时刷新窗口中，通过观察total变量，就可以准确地查看`adcValue[0] = AdcResult.ADCRESULT0;`执行的时候所需要的周期数，通过换算，就可以得到执行时间。

## 3.2 通过GPIO翻转
除了用3.1小节中的read_cycles()函数之外，还有一种更常用的方法，那就是用GPIO的翻转，来评估程序的执行时间；但是需要借助**示波器或者信号分析仪**。

具体的做法就是，首先对GPIO进行初始化，包括配置成输出模式，然后，在待评估的代码前后，分别翻转GPIO，如下所示：
```
EALLOW;
/*配置GPIO31为IO输出*/
GPIO_setPinConfig(GPIO_31_GPIO31);
GPIO_setDirectionMode(31, GPIO_DIR_MODE_OUT);
GPIO_setPadConfig(31, GPIO_PIN_TYPE_PULLUP);
GPIO_setQualificationMode(31, GPIO_QUAL_SYNC);
GPIO_writePin(31,1);
EDIS;

/*GPIO31翻转*/
GPIO_togglePin(31);
adcValue[0] = AdcResult.ADCRESULT0;
GPIO_togglePin(31);
```

## 3.3 CPU定时器Timer
使用CPUTimer是另外一种常用的方法，来确定代码中任意两点之间的周期数。
```
/*CPUTimer header file (cycle_counter.h)*/
#ifndef _CYCLE_COUNTER_H_
#define _CYCLE_COUNTER_H_

#include <stdint.h>

void     CycleCounter_Init(void);
uint32_t CycleCounter_Read(void);
void     CycleCounter_Stop(void);

#endif
```

```
/* CPUTimer source file (cycle_counter.c)*/
#include "common/inc/cycle_counter.h"
#include "driverlib/cputimer.h"

#define CPUTIMER_MAX_PERIOD (0xFFFFFFFFUL)

void CycleCounter_Init(void)
{
    CPUTimer_clearOverflowFlag(CPUTIMER1_BASE);

    CPUTimer_setPeriod(CPUTIMER1_BASE, CPUTIMER_MAX_PERIOD);

    CPUTimer_setPreScaler(CPUTIMER1_BASE, 0UL);

    CPUTimer_reloadTimerCounter(CPUTIMER1_BASE);

    CPUTimer_stopTimer(CPUTIMER1_BASE);

    CPUTimer_startTimer(CPUTIMER1_BASE);
}

void CycleCounter_Stop(void)
{
    CPUTimer_stopTimer(CPUTIMER1_BASE);
}

uint32_t CycleCounter_Read(void)
{
    return CPUTIMER_MAX_PERIOD - CPUTimer_getTimerCount(CPUTIMER1_BASE);
}
```

```
/*CPUTimer Example*/
CycleCounter_Init();

uint32_t start    = CycleCounter_Read();
uint32_t overhead = CycleCounter_Read() - start;

start = CycleCounter_Read();
adcValue[0] = AdcResult.ADCRESULT0;
uint32_t time = CycleCounter_Read() - start - overhead;
```


# 4 性能调优

# 5 重要提醒





