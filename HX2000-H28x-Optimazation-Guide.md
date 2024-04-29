该指南介绍了一种系统的方法，用于改善和优化运行在[HX2000](http://haawking.com/hx2000) RISC-V DSP芯片的HXS320 H28x CPU上应用程序的性能。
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
   **H28x CPU**

H28x CPU是一款32位定点处理器，它基于RISC-V指令集架构，集成了RISC的特性，采用修改后的哈佛架构使指令和数据获取能够并行执行。

   **FPU**

FPU通过添加寄存器和指令来支持IEEE单精度浮点运算，从而扩展了H28x定点CPU的功能和特性。

   **TMU**

TMU通过添加指令来加速常见三角和算术运算的执行，如__sin()，__cos()等，从而扩展了H28x+FPU的功能。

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

### 2.4.1 float vs double
截止到今天（2024-04），所有HX2000系列的RISC-V DSP芯片，均集成了32位的单精度浮点单元FPU32，当应用程序对double类型进行操作时，需要调用运行时库，这样会存在显著的计算开销。

当前版本的Haawking IDE（V2.2.3版本以后），增加了编译选项`-cl-single-precision-constant`，对于定义的浮点数，如3.5，不需要再手动加上f的后缀（即，3.5f），默认当做单精度浮点数参与计算，如：
```
float a = 3.14;
float c = a * 4.78;
```
在C标准库中的数学函数，例如sqrt，默认是double双精度的版本，因此在调用这些数学函数的时候，如果已知使用的是单精度版本，需要写成sqrtf；否则计算性能会有数量级的差异。

### 2.4.2 Intrinsics
H28x编译器提供了内联函数（intrinsics），这些特殊函数直接映射到H28x/FPU/TMU指令中。内联函数用于表达在C/C++代码中不能轻松表达的操作。

内联函数类似于函数，C/C++的变量可以与内联函数一起使用。内联函数以双下划线开头进行指定。

一个例子是__flip、__flip32和__flip64一组内联函数，用于将源中数据进行位反序，这在FFT等DSP算法中较为常见。编译器将所有3个内联函数映射到适当的H28x自定义指令序列，如下所示：
```
int32_t x;
int32_t y;

...
x = __flip32(y);
```

### 2.4.3 volatile的用法
任何被主函数（main()）和一个或多个中断服务程序（ISRs）读取/写入的全局变量必须被标记为volatile。volatile关键字告诉编译器该变量可能会被程序明显流程之外的某些外部因素修改，例如中断服务程序（ISR）。

这确保编译器保持对全局变量的volatile读取和写入的次数与C/C++代码中的写法完全相同。编译器不会：
   * 消除冗余的读取或写入
   * 重新排序访问

```
/*Main application*/
volatile int flag;
int x;

int main()
{
    flag = 0;
    ...

    if (flag == 1)
        x++;

    ...
}
```

```
/**/
extern int flag;
interrupt void ISR(void)
{
    ...
    flag = 1;
    ...
}
```

同样的，外设寄存器的访问，也是需要用volatile进行修饰的，这是因为：
   * 在访问表示内存映射外设的存储器位置时，必须使用volatile关键字
   * 这些存储器位置的值可能以编译器无法预测的方式更改
   * 这确保编译器保持对存储器的读取和写入与C代码中的写法完全相同
   * 如果缺少volatile修饰符，编译器可能会错误地优化掉或重新排序读取/写入操作
```
static inline void
    GPIO_writePin(uint32_t pin, uint32_t outVal)
    {
        volatile uint32_t *gpioDataReg;
        uint32_t pinMask;

        //
        // Check the arguments.
        //
        ASSERT(GPIO_isPinValid(pin));

        gpioDataReg = (uint32_t *)GPIODATA_BASE +
                      ((pin / 32U) * GPIO_DATA_REGS_STEP);

        pinMask = (uint32_t)1U << (pin % 32U);

        if(outVal == 0U)
        {
            gpioDataReg[GPIO_GPxCLEAR_INDEX] = pinMask;
        }
        else
        {
            gpioDataReg[GPIO_GPxSET_INDEX] = pinMask;
        }
    }
```
### 2.4.4 原子操作
为了保证对数据和外设寄存器访问的原子性，需要对关键代码做特殊处理。
   * 在中断服务程序（ISR）中的原子访问：默认情况下，ISR中的访问是原子性的。在上下文切换期间，硬件会自动设置INTM位（禁止中断）。唯一的例外是，如果应用程序在ISR中重新启用中断以实现中断嵌套。
   * 如果可能的话，应该将原子访问组合在一起，或者创建一个函数来执行序列disable-interrupts/atomic-accesses/enable-interrupts。这样做可以确保原子性操作的连续性，避免在其中间发生中断，从而提高程序的可靠性和稳定性。
   * 对于大于32位的全局变量（例如64位长双精度、结构体）进行写操作，应该在写操作周围禁用/重新启用中断。这确保了写操作更新整个变量后，读取者才能访问它，并且避免了将变量保留在不一致或不完整状态的可能性。
   * 在执行原子操作周围使用以下内联函数来禁用/启用中断：`__disable_interrupts( ); __enable_interrupts( );`，这样可以确保在原子操作期间禁止中断，以防止中断干扰原子操作的执行。
```
    uint16_t val = __disable_interrupts();

    p->Kp = p->sps->Kp;
    p->Ki = p->sps->Ki;
    p->Kd = p->sps->Kd;
    p->Kr = p->sps->Kr;
    p->c1 = p->sps->c1;
    p->c2 = p->sps->c2;
    p->Umax = p->sps->Umax;
    p->Umin = p->sps->Umin;
    DCL_restoreInts(v);

    // If interrupts were originally enabled, re-enable them
    if (0U == (val & 0x1))
        __enable_interrupts();
```
### 2.4.5 未初始化的变量
   * 使用未初始化的变量可能导致未定义的行为
   * 未初始化变量的应用行为可能会随着优化级别的变化而变化，这会使调试变得困难
   * 对于局部变量：
      * 必须在应用程序中明确初始化之后才能使用
   * 对于全局变量：
      * C标准规定，在程序开始运行之前，未显式初始化的全局（extern）和静态变量必须初始化为0
### 2.4.6 中断INTERRUPT
正如前文中所述，在中断服务程序进行上下文切换的时候，芯片会自动关闭中断，保证程序的正确执行；但是如果应用开发人员在中断服务程序中打开了中断使能，如`EINT`，且未进行关中断处理，则会产生异常行为。

如下面的cpuTimer1ISR的一段汇编代码，从地址0x6045e2到地址0x604608中间的一段代码是中断服务程序的函数体，执行这段程序的时候中断开关是默认关闭的；如果中断被应用开发人员使用`EINT`手动打开，且保持打开的状态，则在执行从地址0x60463c到地址0x604648中间的四条操作控制寄存器CSR的指令时，来了中断，就会触发异常，导致应用程序出现未知状态。

```
00604594 <cpuTimer1ISR>:
  604594: 1d 71        	addi	sp, sp, -96
  604596: 4a c0        	sw	s2, 0(sp)
  604598: 4e c2        	sw	s3, 4(sp)
  60459a: 52 c4        	sw	s4, 8(sp)
  60459c: 56 c6        	sw	s5, 12(sp)
  60459e: 73 29 00 30  	csrr	s2, mstatus
  6045a2: f3 29 10 34  	csrr	s3, mepc
  6045a6: 73 2a 00 7c  	csrr	s4, loop
  6045aa: f3 2a 10 7c  	csrr	s5, eallow
  6045ae: 4a c8        	sw	s2, 16(sp)
  6045b0: 4e ca        	sw	s3, 20(sp)
  6045b2: 52 cc        	sw	s4, 24(sp)
  6045b4: 56 ce        	sw	s5, 28(sp)
  6045b6: 02 49        	lw	s2, 0(sp)
  6045b8: 92 49        	lw	s3, 4(sp)
  6045ba: 22 4a        	lw	s4, 8(sp)
  6045bc: b2 4a        	lw	s5, 12(sp)
  6045be: 73 f0 10 7c  	csrci	eallow, 1
  6045c2: 86 ce        	sw	ra, 92(sp)
  6045c4: 96 cc        	sw	t0, 88(sp)
  6045c6: 9a ca        	sw	t1, 84(sp)
  6045c8: 9e c8        	sw	t2, 80(sp)
  6045ca: aa c6        	sw	a0, 76(sp)
  6045cc: ae c4        	sw	a1, 72(sp)
  6045ce: b2 c2        	sw	a2, 68(sp)
  6045d0: b6 c0        	sw	a3, 64(sp)
  6045d2: 3a de        	sw	a4, 60(sp)
  6045d4: 3e dc        	sw	a5, 56(sp)
  6045d6: 42 da        	sw	a6, 52(sp)
  6045d8: 46 d8        	sw	a7, 48(sp)
  6045da: 72 d6        	sw	t3, 44(sp)
  6045dc: 76 d4        	sw	t4, 40(sp)
  6045de: 7a d2        	sw	t5, 36(sp)
  6045e0: 7e d0        	sw	t6, 32(sp)
  6045e2: 83 a5 81 14  	lw	a1, 328(gp)
  6045e6: 03 a6 c1 14  	lw	a2, 332(gp)
  6045ea: b7 06 0c 00  	lui	a3, 192
  6045ee: ae 96        	add	a3, a3, a1
  6045f0: b3 b5 b6 00  	sltu	a1, a3, a1
  6045f4: b2 95        	add	a1, a1, a2
  6045f6: 23 a4 d1 14  	sw	a3, 328(gp)
  6045fa: 23 a6 b1 14  	sw	a1, 332(gp)
  6045fe: 15 65        	lui	a0, 5
  604600: 41 05        	addi	a0, a0, 16
  604602: b7 05 0c 00  	lui	a1, 192
  604606: 91 28        	jal	0x60465a <CPUTimer_setPeriod>
  604608: ef f0 5f af  	jal	0x6040fc <OsTickHandler>
  60460c: f6 40        	lw	ra, 92(sp)
  60460e: e6 42        	lw	t0, 88(sp)
  604610: 56 43        	lw	t1, 84(sp)
  604612: c6 43        	lw	t2, 80(sp)
  604614: 36 45        	lw	a0, 76(sp)
  604616: a6 45        	lw	a1, 72(sp)
  604618: 16 46        	lw	a2, 68(sp)
  60461a: 86 46        	lw	a3, 64(sp)
  60461c: 72 57        	lw	a4, 60(sp)
  60461e: e2 57        	lw	a5, 56(sp)
  604620: 52 58        	lw	a6, 52(sp)
  604622: c2 58        	lw	a7, 48(sp)
  604624: 32 5e        	lw	t3, 44(sp)
  604626: a2 5e        	lw	t4, 40(sp)
  604628: 12 5f        	lw	t5, 36(sp)
  60462a: 82 5f        	lw	t6, 32(sp)
  60462c: 4a c0        	sw	s2, 0(sp)
  60462e: 4e c2        	sw	s3, 4(sp)
  604630: 52 c4        	sw	s4, 8(sp)
  604632: 56 c6        	sw	s5, 12(sp)
  604634: 42 49        	lw	s2, 16(sp)
  604636: d2 49        	lw	s3, 20(sp)
  604638: 62 4a        	lw	s4, 24(sp)
  60463a: f2 4a        	lw	s5, 28(sp)
  60463c: 73 90 1a 7c  	csrw	eallow, s5
  604640: 73 10 0a 7c  	csrw	loop, s4
  604644: 73 90 19 34  	csrw	mepc, s3
  604648: 73 10 09 30  	csrw	mstatus, s2
  60464c: b2 4a        	lw	s5, 12(sp)
  60464e: 22 4a        	lw	s4, 8(sp)
  604650: 92 49        	lw	s3, 4(sp)
  604652: 02 49        	lw	s2, 0(sp)
  604654: 25 61        	addi	sp, sp, 96
  604656: 73 00 20 30  	mret
```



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
本章描述了提高H28x CPU上C代码性能的各种技术。下面描述的一个或多个技术，或者这些技术的组合，可以用来提高性能。这些优化技术的有效性，取决于应用程序的性质，因此在不同的应用程序中可能会有所不同。例如：
* 从RAM执行：通过将频繁执行的函数放入RAM中来提高性能
* 优化级别：提供了编译器优化级别的概述
* 内联：在具有多层函数调用的应用程序中，内联可以提高性能
## 4.1 从RAM执行
HXS320F28系列RISC-V DSP芯片的设计初衷，就是能够在嵌入式控制器的应用中独立运行。芯片上的闪存通常消除了对外部非易失性存储器和启动加载的主处理器的需求。

从RAM执行代码比从闪存执行代码更快。然而，HX2000系列RISC-V DSP微控制器在从闪存执行代码时支持**代码预取**和**数据缓存**，以最小化计算和访存开销。在上电时，代码预取和数据缓存都是被禁用的。应用软件必须启用**代码预取**并适当配置**等待状态**。如果有需要，还可以启用数据缓存。有关详细信息，请参考驱动库中的InitFlash()函数。

HX2000为了方便客户使用该方法，定义了一个宏，如下：
```
#define CODE_SECTION(v) __attribute__((section(v)))
```
其中，v表示将某一函数或者全局变量指定到的SECTION名。使用的时候，可以参考如下格式：
```
volatile int CODE_SECTION(“dmaisr”) array[10];
void CODE_SECTION(“dmaisr”) dma_isr(){    }
```
只需要在函数和变量定义的时候进行属性指定即可，如，想将函数dma_isr放在L0中运行，则可以使用如下方式完成：
```
void CODE_SECTION(“L0”) dma_isr(){    }
```
CODE_SECTION宏已经在驱动中定义，用户可以直接使用；而且，放在RAM中运行的程序代码，在芯片上电初始化的过程中，会由初始化函数_init()完成，客户无需进行手动拷贝。

### 4.1.1 IQmath函数及RAM中运行提高系统性能

什么是定点数学函数库IQMath？

为了降低芯片成本，HX2000系列的DSP芯片，包括DSC2802x系列和DSC2803x系列均是定点CPU，但是在实际的应用系统中，很多时候需要处理一些浮点的数据，比如通过ADC采样得到的电流值，就是浮点数。在进行计算的时候，就需要借助于定点数学函数库IQMath，来完成计算，达到浮点计算的性能和精度。

定点数学函数库IQMath函数，顾名思义，包括一些基本的数学计算函数，如sin、cos、atan、log和exp等。为了充分发挥RISC-V DSP芯片的性能和自定义指令，我们在汇编代码层面对每个数学函数进行优化，并且提供Q1到Q30等不同定标的函数实现，可显著降低算法执行时间和代码存储空间，性能远远优于标准RISC-V MCU，与国际原厂DSP芯片性能不分伯仲。 

举几个具体的例子，如IQatan2PU，根据评估的数据为flash运行-186，ram运行-139，TI RAM运行-117（手册中给的）。再比如，IQsqrt，同样也是，根据评估的数据为flash运行-101，ram运行-70，TI RAM运行-63（手册中给的）。对于正余弦函数，同样，根据评估的数据，IQcos，flash运行-80，ram运行-53，TI RAM-46（手册中给的）；IQsin，flash运行-72，ram运行-49，TI RAM运行-44（手册中给的）

因为IQmath函数库，即`libIQmath.a`，包括的数学函数较多，且每个包括Q0到Q30不同的定标值版本，默认是放在Flash中的.text段；如果想提高系统运行的性能，可以选择将应用程序中用到的程序，通过修改链接文件，即`DSC28034_CDD_link_FLASH.ld`，将IQmath函数放到执行的RAM中。

这里以HXS320F28034CDD的工程为例进行说明。使用Haawking IDE（这里以V2.2.8版本为例）新建一个HXS320F28034CDD的Flash工程，main函数的代码如下:

```
volatile _iq a,b,c;
int main(void)
{
    /*
     * If the user need Flash Pipeline mode to improve performance, The user can uncomment InitFlash();
     * If the system clock goes from low to high, the user needs to configure FBANKWAIT at
     * low clock to suit the control word at high clock.
     * The default FBANKWAIT value is 4.
     * For the configuration of other clocks,Please refer to the following link:
     * http://haawking.com/zyxz
     */
    //InitFlash();
    InitSysCtrl();  //Initializes the System Control registers to a known state.

    a = 345;
    b = _IQ25sin(a);
    c = _IQ26sin(a);

    while(1){
    }

	return 0;
}
```
定义了三个全局变量a、b和c，分别调用了_IQ25sin和_IQ26sin函数来计算不同Q值下的sin值，默认的情况下，这两个函数都会放在Flash中的.text段，如下所示：
```
Disassembly of section .text:

00700150 <_IQ25sin>:
  700150: 01 11        	addi	sp, sp, -32
  700152: 06 ce        	sw	ra, 28(sp)
  700154: 2e cc        	sw	a1, 24(sp)
  700156: 32 ca        	sw	a2, 20(sp)
  700158: 36 c8        	sw	a3, 16(sp)
  70015a: 3a c6        	sw	a4, 12(sp)
  70015c: 3e c4        	sw	a5, 8(sp)
  70015e: 42 c2        	sw	a6, 4(sp)
  700160: 8b 05 a0 42  	abs	a1, a0
  700164: 37 c6 7c 51  	lui	a2, 333772

... ...

007001dc <_IQ26sin>:
  7001dc: 01 11        	addi	sp, sp, -32
  7001de: 06 ce        	sw	ra, 28(sp)
  7001e0: 2e cc        	sw	a1, 24(sp)
  7001e2: 32 ca        	sw	a2, 20(sp)
  7001e4: 36 c8        	sw	a3, 16(sp)
  7001e6: 3a c6        	sw	a4, 12(sp)
  7001e8: 3e c4        	sw	a5, 8(sp)
  7001ea: 42 c2        	sw	a6, 4(sp)
  7001ec: 8b 05 a0 42  	abs	a1, a0
  7001f0: 37 c6 7c 51  	lui	a2, 333772


... ...

00700268 <main>:
  700268:	7179                	addi	sp,sp,-48
  70026a:	d606                	sw	ra,44(sp)
  70026c:	d422                	sw	s0,40(sp)
  70026e:	d202                	sw	zero,36(sp)
  700270:	2259                	jal	7003f6 <InitSysCtrl>
  700272:	6441                	lui	s0,0x10
  700274:	15900513          	li	a0,345
  700278:	00a42023          	sw	a0,0(s0) # 10000 <a>
  70027c:	00042503          	lw	a0,0(s0)
  700280:	3dc1                	jal	700150 <_IQ25sin>
  700282:	65c1                	lui	a1,0x10
  700284:	00a5a223          	sw	a0,4(a1) # 10004 <b>
  700288:	00042503          	lw	a0,0(s0)
  70028c:	3f81                	jal	7001dc <_IQ26sin>
  70028e:	65c1                	lui	a1,0x10
  700290:	00a5a423          	sw	a0,8(a1) # 10008 <c>
  700294:	a001                	j	700294 <main+0x2c>

```
可以通过修改链接文件的方式，把指定的IQmath函数放到ram中运行（也可以将整个IQmath库都放到RAM中，但是会存在RAM空间不够用的情况，建议按函数，单独设置），修改前的链接文件如下所示：
```
  . = 0x0;
  .M0  :
  {
  __global_sp$ = . + 0x800;
  } > PRAMM0

  . = 0x800;
  .M1 : AT(__m1_flash_start)
  {
  __m1_data_start = . ;
  *(M1)
  *(ramconsts)
  __m1_data_end = ALIGN(8);
  } > PRAMM1
   
  /* data segment */
  . = 0x00010000;
  .sdata  0x00010000  : AT( __flash_start )  {
  
    __data_start = .;
    __global_pointer$ = 0x800;
 	*(.data)  *(.data.*)
    *(.srodata.cst16) *(.srodata.cst8) *(.srodata.cst4) *(.srodata.cst2) *(.srodata*)
    *(.sdata .sdata.* .gnu.linkonce.s.*)
    *(L0)
	*(ramfuncs)
    __data_end = ALIGN(8);
  }  > PRAML0
 
  /* bss segment */
 
  .sbss (NOLOAD) : ALIGN(0x80) {
    __bss_start = .;
    *(.sbss .sbss.* .gnu.linkonce.sb.*)
    *(.scommon)

  }  > PRAML0
  /* The uninitialised data sections .NOLOAD is used to avoid the "section '.bss'type changed to PROGBITS"warning   */
  .bss (NOLOAD) : ALIGN(0x8) { *(.bss)  *(.bss.*) *(COMMON)  __bss_end = ALIGN(0x8);} > PRAML0
  
 . = 0x00014000;
  .L1 : AT(__l1_flash_start)
  {
  __l1_data_start = . ;
  *(L1)
  *(ramfuncs1)
  __l1_data_end = ALIGN(8);
  } > PRAML1

  /* text: test code section */
  . = 0x00700000;
  .text.init  : { *(.text.init)  }  > FLASH
  .text  ALIGN(16) : { *(.text) *(.IQmath.*) *(.text*)  *(.rodata .rodata.*)  } > FLASH
  .FLASH_L0_DATA  ALIGN(16):{ __flash_start   =  . ; } > FLASH
  .FLASH_L1_DATA  ALIGN(16):{__l1_flash_start =  __flash_start + (__data_end - __data_start) ;} > FLASH
  .FLASH_M1_DATA  ALIGN(16):{__m1_flash_start = __l1_flash_start + ( __l1_data_end - __l1_data_start ) ; }  > FLASH
 
  . = 0x7A0000;
  .USER_OTP_TABLE  : {*(.User_Otp_Table)}  >  USER_OTP_FILE
  
  /* End of uninitalized data segement */
  _end = .;
```
因为编译器会把未分配段空间的函数，默认放置到.text段中，因此，可以直接将.text段中的`*(.IQmath.*)`删除，而在L0或者L1的段中，添加相应的IQmath函数，如我们想将_IQ25sin函数放到L1中，因此可以在L1的段中添加`*(.IQmath._IQ25sin)`代码，如下所示：
```
  . = 0x0;
  .M0  :
  {
  __global_sp$ = . + 0x800;
  } > PRAMM0

  . = 0x800;
  .M1 : AT(__m1_flash_start)
  {
  __m1_data_start = . ;
  *(M1)
  *(ramconsts)
  __m1_data_end = ALIGN(8);
  } > PRAMM1
   
  /* data segment */
  . = 0x00010000;
  .sdata  0x00010000  : AT( __flash_start )  {
  
    __data_start = .;
    __global_pointer$ = 0x800;
 	*(.data)  *(.data.*)
    *(.srodata.cst16) *(.srodata.cst8) *(.srodata.cst4) *(.srodata.cst2) *(.srodata*)
    *(.sdata .sdata.* .gnu.linkonce.s.*)
    *(L0)
	*(ramfuncs)
    __data_end = ALIGN(8);
  }  > PRAML0
 
  /* bss segment */
 
  .sbss (NOLOAD) : ALIGN(0x80) {
    __bss_start = .;
    *(.sbss .sbss.* .gnu.linkonce.sb.*)
    *(.scommon)

  }  > PRAML0
  /* The uninitialised data sections .NOLOAD is used to avoid the "section '.bss'type changed to PROGBITS"warning   */
  .bss (NOLOAD) : ALIGN(0x8) { *(.bss)  *(.bss.*) *(COMMON)  __bss_end = ALIGN(0x8);} > PRAML0
  
 . = 0x00014000;
  .L1 : AT(__l1_flash_start)
  {
  __l1_data_start = . ;
  *(L1)
  *(ramfuncs1)
  *(.IQmath._IQ25sin)
  __l1_data_end = ALIGN(8);
  } > PRAML1

  /* text: test code section */
  . = 0x00700000;
  .text.init  : { *(.text.init)  }  > FLASH
  .text  ALIGN(16) : { *(.text)  *(.text*)  *(.rodata .rodata.*)  } > FLASH
  .FLASH_L0_DATA  ALIGN(16):{ __flash_start   =  . ; } > FLASH
  .FLASH_L1_DATA  ALIGN(16):{__l1_flash_start =  __flash_start + (__data_end - __data_start) ;} > FLASH
  .FLASH_M1_DATA  ALIGN(16):{__m1_flash_start = __l1_flash_start + ( __l1_data_end - __l1_data_start ) ; }  > FLASH
 
  . = 0x7A0000;
  .USER_OTP_TABLE  : {*(.User_Otp_Table)}  >  USER_OTP_FILE
  
  /* End of uninitalized data segement */
  _end = .;
```
通过查看反汇编文件，可以看到，_IQ25sin已经放到RAM中运行了，而_IQ26sin依然放置在Flash中。
```
Disassembly of section .text:

00700150 <main>:
  700150:	7179                	addi	sp,sp,-48
  700152:	d606                	sw	ra,44(sp)
  700154:	d422                	sw	s0,40(sp)
  700156:	d202                	sw	zero,36(sp)
  700158:	2271                	jal	7002e4 <InitSysCtrl>
  70015a:	6441                	lui	s0,0x10
  70015c:	15900513          	li	a0,345
  700160:	00a42023          	sw	a0,0(s0) # 10000 <a>
  700164:	00042503          	lw	a0,0(s0)
  700168:	ff914097          	auipc	ra,0xff914
  70016c:	ff4080e7          	jalr	-12(ra) # 1415c <_IQ25sin>
  700170:	65c1                	lui	a1,0x10
  700172:	00a5a223          	sw	a0,4(a1) # 10004 <b>
  700176:	00042503          	lw	a0,0(s0)
  70017a:	2e69                	jal	700514 <_IQ26sin>
  70017c:	65c1                	lui	a1,0x10
  70017e:	00a5a423          	sw	a0,8(a1) # 10008 <c>
  700182:	a001                	j	700182 <main+0x32>
```
测试程序的工程，Haawking IDE V2.2.8版本，[Test_IQmath_RunInRAM.zip](https://github.com/JunningWu/haawkingX/blob/9f07f69238efe12651c524c3f3629d5a12bee61a/_posts/pics/hx28-opt-guide/Test_IQmath_RunInRAM.zip);测试结果，如下图所示：
![Test_F28034_RunInRAM](https://github.com/JunningWu/haawkingX/blob/717bc008d908c7c00cbae2131b9e56d05c20219f/_posts/pics/hx28-opt-guide/Test_F28034_RunInRAM.png)

## 4.2 优化等级
Haawking LLVM Compiler V1版本，基于LLVM13进行开发和优化，因此兼容基本的优化选项；同时，昊芯增加了一个Odefault编译选项，优化等级介于O0和O1之间。
* -O0/-Otest：Only essential optimizations (e.g. inlining “always inline” functions)
* -Odefault：Allocates variables to registers;Simplifies expressions, statements;Eliminates unused assignments;Dead code elimination;Expands calls to functions declared __alwaysinline;Simplifies control code (if-else)
* -O1：Optimize quickly while losing minimal debugging information.
* -O2：Apply all optimization. Only apply transformations practically certain to produce better performance.
* -O3：Apply all optimizations including optimizations only likely to have a beneficial effect (e.g. vectorization with runtime legality checks).
* -Os：Same as -O2 but makes choices to minimize code size with minimal performance impact.
* -Oz：Same as -O2 but makes choices to minimize code size regardless of the performance impact.

如果对具体的优化内容和pass有兴趣，可以参考[LLVM Passes](https://llvm.org/docs/Passes.html)

### 4.2.1 示例
对于下面这段简单的示例代码，我们可以看一下O0和O1之间的差别。
```
int foo(int var) {
    return var * 10;
}
int main() {
    int test1, test2;
    test1 = 20;

    test2 = foo(test1);

    return 0;
}
```

当我们采用O0编译选项编译这段代码的时候，可以得到最基本的程序代码，如下所示（编译工具选择Compiler Explorer上面RISC-V rv32gc clang 13.0.1）： 

```assembly
foo(int):                                # @foo(int)
        addi    sp, sp, -16
        sw      ra, 12(sp)                      # 4-byte Folded Spill
        sw      s0, 8(sp)                       # 4-byte Folded Spill
        addi    s0, sp, 16
        sw      a0, -12(s0)
        lw      a0, -12(s0)
        li      a1, 10
        mul     a0, a0, a1
        lw      ra, 12(sp)                      # 4-byte Folded Reload
        lw      s0, 8(sp)                       # 4-byte Folded Reload
        addi    sp, sp, 16
        ret
main:                                   # @main
        addi    sp, sp, -32
        sw      ra, 28(sp)                      # 4-byte Folded Spill
        sw      s0, 24(sp)                      # 4-byte Folded Spill
        addi    s0, sp, 32
        li      a0, 0
        sw      a0, -24(s0)                     # 4-byte Folded Spill
        sw      a0, -12(s0)
        li      a0, 20
        sw      a0, -16(s0)
        lw      a0, -16(s0)
        call    foo(int)
        mv      a1, a0
        lw      a0, -24(s0)                     # 4-byte Folded Reload
        sw      a1, -20(s0)
        lw      ra, 28(sp)                      # 4-byte Folded Reload
        lw      s0, 24(sp)                      # 4-byte Folded Reload
        addi    sp, sp, 32
        ret
```

而当我们使用O1编译的时候，则可以得到优化后的如下代码：

```assembly
foo(int):                                # @foo(int)
        li      a1, 10
        mul     a0, a0, a1
        ret
main:                                   # @main
        li      a0, 0
        ret
```

而当我们使用Haawking IDE中集成的Haawking LLVM Compiler提供的Odefault编译选项编译时，可以得到优化后的代码如下，其优化力度介于O0和O1之间：

```
foo(int):                                # @foo(int)
        addi    sp, sp, -16
        addi    a1, zero, 10
        mul     a1, a0, a1
        sw      a0, 12(sp)
        mv      a0, a1
        addi    sp, sp, 16
        ret
main:                                   # @main
        addi    sp, sp, -16
        sw      ra, 12(sp)                      # 4-byte Folded Spill
        sw      zero, 8(sp)
        addi    a0, zero, 20
        sw      a0, 4(sp)
        addi    a0, zero, 20
        call    foo(int)
        mv      a0, zero
        lw      ra, 12(sp)                      # 4-byte Folded Reload
        addi    sp, sp, 16
        ret
```

为了更加直观地对比三种编译选项的差异，将foo函数的反汇编代码进行汇总，如下表所示：

| 编译选项O0                                                   | 编译选项Odefault                                             | 编译选项O1                                                   |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| foo(int):<br/>        addi    sp, sp, -16<br/>        sw      ra, 12(sp)<br/>        sw      s0, 8(sp)<br/>        addi    s0, sp, 16<br/>        sw      a0, -12(s0)<br/>        lw      a0, -12(s0)<br/>        li      a1, 10<br/>        mul     a0, a0, a1<br/>        lw      ra, 12(sp)<br/>        lw      s0, 8(sp)<br/>        addi    sp, sp, 16<br/>        ret | foo(int):  <br/>        addi    sp, sp, -16<br/>        addi    a1, zero, 10<br/>        mul     a1, a0, a1<br/>        sw      a0, 12(sp)<br/>        mv      a0, a1<br/>        addi    sp, sp, 16<br/>        ret | foo(int):  <br/>        li      a1, 10<br/>        mul     a0, a0, a1<br/>        ret |
| 48Bytes                                                      | 28Bytes                                                      | 12Bytes                                                      |
|                                                              |                                                              |                                                              |

通过Compiler Explorer，可以将有效的pass进行过滤并输出，三种编译选项的pass见下表所示：

| 编译选项O0                                                   | 编译选项Odefault                                             | 编译选项O1                                                   |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| <br /><br /><br /><br /><br />RISCV DAG->DAG Pattern Instruction Selection (amdgpu-isel)<br/><br /><br /><br /><br /><br /><br />Eliminate PHI nodes for register allocation (phi-node-elimination)<br/>Two-Address instruction pass (twoaddressinstruction)<br/>Fast Register Allocator (regallocfast)<br/><br /><br /><br /><br /><br /><br /><br /><br /><br />Prologue/Epilogue Insertion & Frame Finalization (prologepilog)<br/><br /><br /><br />RISCV DAG->DAG Pattern Instruction Selection (amdgpu-isel)<br/><br /><br /><br /><br /><br /><br /><br /><br /><br />Eliminate PHI nodes for register allocation (phi-node-elimination)<br/>Two-Address instruction pass (twoaddressinstruction)<br/>Fast Register Allocator (regallocfast)<br/><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br />Prologue/Epilogue Insertion & Frame Finalization (prologepilog)<br/>Post-RA pseudo instruction expansion pass (postrapseudos) | <br /><br /><br /><br /><br />RISCV DAG->DAG Pattern Instruction Selection (amdgpu-isel)<br/>Slot index numbering (slotindexes)<br/>Merge disjoint stack slots (stack-coloring)<br/>Live Variable Analysis (livevars)<br/>Eliminate PHI nodes for register allocation (phi-node-elimination)<br/>Two-Address instruction pass (twoaddressinstruction)<br/>Slot index numbering (slotindexes)<br/>Live Interval Analysis (liveintervals)<br/>Machine Instruction Scheduler (machine-scheduler)<br/>Virtual Register Rewriter (virtregrewriter)<br/>Machine Copy Propagation Pass (machine-cp)<br/>Prologue/Epilogue Insertion & Frame Finalization (prologepilog)<br/>Post-RA pseudo instruction expansion pass (postrapseudos)<br/>RISCV DAG->DAG Pattern Instruction Selection (amdgpu-isel)<br/>Slot index numbering (slotindexes)<br/>Merge disjoint stack slots (stack-coloring)<br/>Remove dead machine instructions (dead-mi-elimination)<br/>Live Variable Analysis (livevars)<br/>Eliminate PHI nodes for register allocation (phi-node-elimination)<br/>Two-Address instruction pass (twoaddressinstruction)<br/>Slot index numbering (slotindexes)<br/>Live Interval Analysis (liveintervals)<br/>Simple Register Coalescing (simple-register-coalescing)<br/>Greedy Register Allocator (greedy)<br/>Virtual Register Rewriter (virtregrewriter)<br/>Machine Copy Propagation Pass (machine-cp)<br/>Prologue/Epilogue Insertion & Frame Finalization (prologepilog)<br/>Post-RA pseudo instruction expansion pass (postrapseudos) | SROA on foo(int)<br/>SROA on main<br/>GlobalOptPass on [module]<br/>InlinerPass on (main)<br/>RISCV DAG->DAG Pattern Instruction Selection (amdgpu-isel)<br/>Slot index numbering (slotindexes)<br/>Merge disjoint stack slots (stack-coloring)<br/>Live Variable Analysis (livevars)<br/>Eliminate PHI nodes for register allocation (phi-node-elimination)<br/>Two-Address instruction pass (twoaddressinstruction)<br/>Slot index numbering (slotindexes)<br/>Live Interval Analysis (liveintervals)<br/><br /><br /><br />Virtual Register Rewriter (virtregrewriter)<br/>Machine Copy Propagation Pass (machine-cp)<br/><br /><br /><br /><br /><br /><br />RISCV DAG->DAG Pattern Instruction Selection (amdgpu-isel)<br/>Slot index numbering (slotindexes)<br/>Merge disjoint stack slots (stack-coloring)<br/><br /><br /><br />Live Variable Analysis (livevars)<br/>Eliminate PHI nodes for register allocation (phi-node-elimination)<br/>Two-Address instruction pass (twoaddressinstruction)<br/>Slot index numbering (slotindexes)<br/>Live Interval Analysis (liveintervals)<br/>Simple Register Coalescing (simple-register-coalescing)<br/><br /><br />Virtual Register Rewriter (virtregrewriter)<br/>Machine Copy Propagation Pass (machine-cp)<br/><br /><br /><br />Post-RA pseudo instruction expansion pass (postrapseudos) |
|                                                              |                                                              |                                                              |

仅就针对示例中的代码来说，foo函数在不同的编译选项下，代码量差别较大，跟如下一些pass相关，我们在下一节中详细介绍。

### 4.2.2 分析各pass的作用

对于函数foo来说，只有一个int型的入参和一个int型的返回值，因此可以用A0寄存器保存入参和返回值，而不需要借用堆栈来传递参数；同时，对于函数体来说，也只需要一个寄存器A1来保存变量的值（=10），乘法结果可以直接存放在A0寄存器中；可见，1.3节中，O1的代码，相对于O0和Odefault来说，分别有36Bytes和16Bytes的减少，但是完全可以保证程序的正确执行。

#### 4.2.2.1 prologepilog pass

 RISC-V 的 PrologEpilog pass 的作用是生成适用于 RISC-V 目标体系结构的函数 Prolog 和 Epilog 代码，更进一步就是生成 RISC-V 目标体系结构下函数的 Prolog 和 Epilog 代码，以确保正确地保存和恢复寄存器状态，设置和恢复堆栈指针，以及执行其他必要的初始化和清理操作。

- RISC-V 的 Prolog 包括保存调用者保存寄存器 (callee-saved registers)，设置堆栈帧，以及执行其他可能需要的初始化操作。
- RISC-V 的 Epilog 包括清理操作，例如恢复寄存器状态，恢复堆栈指针，以及执行其他可能需要的清理操作。
- 这些操作通常是由目标后端的代码生成器负责生成，它们会生成适用于 RISC-V 目标体系结构的机器代码指令序列

| 编译选项O0                                                   | 编译选项Odefault                                             | 编译选项O1                                                   |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| foo(int):<br/>        addi    sp, sp, -16<br/>        sw      ra, 12(sp)<br/>        sw      s0, 8(sp)<br/>        addi    s0, sp, 16<br/>        sw      a0, -12(s0)<br/>        lw      a0, -12(s0)<br/>        <br /><br />       lw      ra, 12(sp)<br/>        lw      s0, 8(sp)<br/>        addi    sp, sp, 16<br/>        ret | foo(int):  <br/>        addi    sp, sp, -16<br/>        <br /><br />        sw      a0, 12(sp)<br/>        mv      a0, a1<br/>        addi    sp, sp, 16<br/>        ret | foo(int):  <br/>        li      a1, 10<br/>        mul     a0, a0, a1<br/>        ret |

如上表所示，O0编译选项下的很多操作是冗余且重复的，而且是没必要的。例如，将A0寄存器的值，存入堆栈，然后从堆栈中再取出来放到A0，完全可以优化掉而不影响程序执行的正确性。而且这里访问堆栈，是通过S0寄存器来索引的，可能是为了兼容多核处理器，不同线程使用不同的S0FP指针；但是这在单核处理器中是完全不需要的。

 对于Odefault编译选项来说，尽管省去了S0寄存器作为堆栈，但是仍然在计算出返回值（存放在了A1寄存器中）以后，将A0寄存器的压入堆栈，然后再将A1寄存器的返回值复制到A0寄存器中。 

相比较来说，O1的代码，更符合逻辑，也更为简洁，且可以保证执行的正确性。如前所述，对于函数foo来说，A0寄存器可以作为入参和返回值的寄存器，无需占用堆栈空间。

#### 4.2.2.2 sroa pass

 在 LLVM 中，"SROA" 代表 "Scalar Replacement of Aggregates"，是一种通用的优化传递，它在不仅仅限于 RISC-V，可以应用于各种指令集体系结构。SROA 的主要作用是将聚合数据类型（如结构体或数组）拆分成单独的标量数据类型，以提高数据局部性和内存访问效率。 这是一个广为人知的聚合数据类型的标量替代转换。该转换将聚合类型（结构体或数组）的alloca指令分解为适当的情况下，为每个成员创建独立的alloca指令。然后，如果可能，它将这些独立的alloca指令转换为清晰的标量静态单赋值（SSA）形式。 

其主要目的是提高数据局部性，将聚合数据类型拆分成单独的标量数据类型可以更好地利用 CPU 的缓存，因为它允许对数据的局部访问。这可以降低内存访问的延迟，从而提高程序的性能。 

- SROA 传递分析程序中的聚合数据类型（例如结构体或数组），并查找其中的标量成员。标量成员是那些没有嵌套聚合类型的成员。
- 一旦找到这些标量成员，SROA 传递会将聚合数据类型替换为相应数量的标量数据类型。这意味着一个结构体变量可能会被替换为多个独立的变量。
- 同时，SROA 还会更新程序中的相关指令，以正确引用这些新的标量变量。
- 最终，SROA 传递的目标是在不改变程序语义的前提下，提高数据访问效率。

SROA pass比较抽象，理解起来可能有些困难，可以对比SROA pass执行前后，foo函数的IR代码差别，来理解：

| SROA执行前                                                   | SROA执行后                                                   |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| define dso_local i32 @foo(int)(i32 %var) {<br/>entry:<br/>  %var.addr = alloca i32, align 4<br/>  store i32 %var, i32* %var.addr, align 4<br/>  %0 = load i32, i32* %var.addr, align 4<br/>  %mul = mul nsw i32 %0, 10<br/>  ret i32 %mul<br/>} | define dso_local i32 @foo(int)(i32 %var) {<br/>entry:<br/>  %mul = mul nsw i32 %var, 10<br/>  ret i32 %mul<br/>} |
|                                                              |                                                              |

#### 4.2.2.3 GlobalOptPass pass

 在 LLVM 中，"GlobalOptPass"（全局优化传递）是一种优化传递，用于进行全局范围的优化。它的主要作用是在整个程序中执行一系列优化，以减少冗余计算、提高性能和减小生成的机器代码的大小。虽然 "GlobalOptPass" 并不是特定于 RISC-V 指令集的传递，但它可以应用于 RISC-V 架构的代码，以进行各种全局级别的优化。 

"GlobalOptPass" 通过识别和消除程序中的冗余计算，可以减少执行时的计算开销。通过各种代码转换和优化，可以提高程序的执行速度。"GlobalOptPass" 还可以减小生成的机器代码的大小，从而减少内存占用和提高缓存局部性。

- "GlobalOptPass" 在整个程序中分析和优化代码。它可以执行多种传递，包括常量折叠、死代码消除、冗余计算消除、无用代码消除等，以改进代码的质量和性能。
- 该传递可以应用于中间表示（IR），并尝试识别和消除在不同函数和模块之间共享的计算。
- "GlobalOptPass" 的原理是基于静态代码分析，它不依赖于运行时信息，因此适用于编译时优化。

在4.2.1小节提供的示例中，因为test2变量的计算结果，并没有被后续代码使用，属于无效代码，或者死代码（Dead-Code），因此被优化掉，使得main函数中并未调用foo函数。

而对于foo函数来说，在4.2.2.2小节中介绍的A0和A1间传递的部分冗余代码也被优化掉；同时，对堆栈操作的指令也被优化掉，因为foo函数在执行的时候，并不需要访问堆栈。

### 4.2.3 小结

编译器的优化选项和优化pass，是一项极为复杂的软件工程，这里只是针对示例程序foo函数的编译过程介绍了三个相关的pass，但是LLVM的O1编译选项，提供了更多的优化pass；而且，在整个程序的编译过程中，不同的pass，被分类为分析pass和转换pass，共同完成整个程序的编译工作。

简单的来说，LLVM O1编译选项中，常见的有下面这些：

- **Dominator Tree Construction**: 在构建支配树（Dominator Tree）时，Clang 确保正确地理解控制流结构，以便更好地进行其他优化。
- **Loop Canonicalization and Code Motion**: 此传递旨在对循环执行进行规范化，以便后续的循环变换和优化可以更好地应用。
- **Loop Data Prefetching**: 这个传递尝试在循环内引入数据预取（data prefetching）指令，以提高内存访问的性能。
- **Loop Invariant Code Motion**: 此传递检测循环内不变的代码，并将其移动到循环之外，以减少不必要的计算。
- **Loop Unrolling**: 循环展开（Loop Unrolling）尝试将循环内的迭代次数减小，以减少循环控制开销，并可能提高内存局部性。
- **Partial Redundancy Elimination (PRE)**: 部分冗余消除（PRE）是一种常量传播和代码移动的优化，旨在减少冗余计算。
- **Early CSE (Common Subexpression Elimination)**: 早期公共子表达式消除（Early CSE）传递尝试通过删除重复计算来减少不必要的计算。
- **Scalar Replacement of Aggregates (SRA)**: 这个传递试图将聚合数据类型（如结构体）中的标量成员拆分为单独的变量，以提高数据局部性。
- **Loop Unswitching**: 循环分支开关（Loop Unswitching）尝试将条件不依赖于循环迭代的部分移到循环之外，以提高性能。
- **GEP (GetElementPtr) Simplification**: GEP 简化传递尝试简化 `getelementptr` 指令，以减少冗余计算。
- **Dead Code Elimination**: 此传递检测和删除不会影响程序输出的死代码。
- **Control Flow Integrity (CFI) Checks Insertion**: CFI 是一种安全性特性，它帮助检测和防止恶意代码注入。此传递可能会插入 CFI 检查。

完整的LLVM O1优化pass，如下面所示：

```
Pass Arguments:  -tti -targetlibinfo -assumption-cache-tracker -targetpassconfig -machinemoduleinfo -tbaa -scoped-noalias-aa -profile-summary-info -collector-metadata -machine-branch-prob -domtree -basic-aa -aa -objc-arc-contract -pre-isel-intrinsic-lowering -atomic-expand -domtree -basic-aa -loops -loop-simplify -scalar-evolution -canon-freeze -iv-users -loop-reduce -basic-aa -aa -mergeicmps -loops -lazy-branch-prob -lazy-block-freq -expandmemcmp -gc-lowering -shadow-stack-gc-lowering -lower-constant-intrinsics -unreachableblockelim -loops -postdomtree -branch-prob -block-freq -consthoist -replace-with-veclib -partially-inline-libcalls -expandvp -scalarize-masked-mem-intrin -expand-reductions -loops -codegenprepare -domtree -dwarfehprepare -safe-stack -stack-protector -basic-aa -aa -loops -postdomtree -branch-prob -lazy-branch-prob -lazy-block-freq -finalize-isel -lazy-machine-block-freq -early-tailduplication -opt-phis -slotindexes -stack-coloring -localstackalloc -dead-mi-elimination -machinedomtree -machine-loops -machine-block-freq -early-machinelicm -machinedomtree -machine-block-freq -machine-cse -machinepostdomtree -machine-sink -peephole-opt -dead-mi-elimination -riscv-merge-base-offset -riscv-insert-vsetvli -detect-dead-lanes -processimpdefs -unreachable-mbb-elimination -livevars -machinedomtree -machine-loops -phi-node-elimination -twoaddressinstruction -slotindexes -liveintervals -simple-register-coalescing -rename-independent-subregs -machine-scheduler -machine-block-freq -livedebugvars -livestacks -virtregmap -liveregmatrix -edge-bundles -spill-code-placement -lazy-machine-block-freq -machine-opt-remark-emitter -greedy -virtregrewriter -stack-slot-coloring -machine-cp -machinelicm -removeredundantdebugvalues -fixup-statepoint-caller-saved -postra-machine-sink -machine-block-freq -machinedomtree -machinepostdomtree -lazy-machine-block-freq -machine-opt-remark-emitter -shrink-wrap -prologepilog -branch-folder -lazy-machine-block-freq -tailduplication -machine-cp -postrapseudos -machinedomtree -machine-loops -post-RA-sched -gc-analysis -machine-block-freq -machinepostdomtree -block-placement -fentry-insert -xray-instrumentation -patchable-function -branch-relaxation -riscv-make-compressible -funclet-layout -stackmap-liveness -livedebugvalues -riscv-expand-pseudo -riscv-expand-atomic-pseudo -lazy-machine-block-freq -machine-opt-remark-emitter
```

### 4.2.4 优化和调试的关系
在较高级别的优化下，调试（例如单步调试）应用程序变得越来越困难。这是因为在较高级别的优化下，编译器对应用程序进行了转换，以减少其执行时间、内存占用、功耗消耗，或者这些因素的组合。这些转换显著改变了代码的布局，使得调试器难以或无法确定与一组汇编指令相对应的源代码。

最好的方法是在禁用优化的情况下进行初始阶段开发和调试，然后再启用优化。

## 4.3 内联inline
内联是在调用点插入函数代码的过程。其优点包括：
* 节省函数调用的开销。
* 允许优化器在周围代码的上下文中优化函数。
当内联函数被调用时，函数的C/C++源代码副本会被插入到调用点。内联函数扩展可以通过消除函数调用开销来加快执行速度。这对于频繁调用的非常小的函数或者很少调用的较大函数（一两次）尤其有益；否则会显著增加整个应用程序的代码量。

函数内联涉及执行速度和代码大小之间的权衡，因为代码会在每个函数调用点重复。

在Haawking IDE中，有不同的方法来完成函数内联的操作
* 如果项目使用-O3或更高级别进行编译：-O3的副作用是在项目中的所有文件中启用内联，并可能导致代码大小显著增加
* 如果项目使用-O1或-O2进行编译：请在特定函数上使用静态内联（static inline），这些函数会从内联到调用点中受益
* 要强制进行内联，无论优化级别如何，例如Odefault，可以使用__alwaysinline属性

# 5 重要提醒
在开发过程中可能出现的一种情况是，在禁用编译器优化（-Odefault）时应用程序正常工作，但在更高级别的优化（-O1、-O2、-O3）时失败。造成这种情况的典型原因包括：
* 主程序和中断服务程序（ISRs）对共享数据的访问
* 使用volatile限定符
* 原子更新
* 在没有使用volatile的情况下访问内存映射的外设寄存器
* 从C代码中调用asm函数而不遵循C约定
* 未初始化的变量

## 5.1 save-restore
在 RISC-V 架构中，__riscv_save 和 __riscv_restore 库函数可以用于优化函数序言和尾声代码中的寄存器保存和恢复操作，从而减少代码冗余并提高代码的可维护性。
* 减少代码大小: 消除每个函数中重复的寄存器保存和恢复代码。
* 提高可维护性: 集中寄存器保存/恢复逻辑以方便更新。
通过使用 __riscv_save 和 __riscv_restore 库函数，我们可以将寄存器保存和恢复逻辑集中到单独的函数中，从而避免在每个函数的序言和尾声代码中重复这些指令。

编译器中定义如下的函数：
```
__riscv_save_12
__riscv_save_11
__riscv_save_10
__riscv_save_9
__riscv_save_8
__riscv_save_7
__riscv_save_6
__riscv_save_5
__riscv_save_4
__riscv_save_3
__riscv_save_2
__riscv_save_1
__riscv_save_0

__riscv_restore_12
__riscv_restore_11
__riscv_restore_10
__riscv_restore_9
__riscv_restore_8
__riscv_restore_7
__riscv_restore_6
__riscv_restore_5
__riscv_restore_4
__riscv_restore_3
__riscv_restore_2
__riscv_restore_1
__riscv_restore_0
```

**需要注意的是**：如果是生成库，该选项是需要关闭的（Haawking IDE是默认关闭的），否则会出现无法链接到这些共用函数的地址。

## 5.2 中断关键字的差异（INTERRUPT vs __interrupt）
对于中断服务程序，Haawking IDE提供了两种修饰方法，INTERRUPT和__interrupt，前者不支持中断嵌套，后者则支持中断嵌套。

支持中断嵌套的中断服务程序，可以按照如下方式进行代码编写：
```
void __interrupt timer_isr(){
     /*打开中断使能*/
     EINT;

     c = a + b * 5;
     foo();
     
     /*关闭中断使能*/
     DINT;
}
```
如果只有一个中断，或者中断是最高优先级且不允许被嵌套，则可以按照如下方式进行代码编写：
```
void INTERRUPT timer_isr(){
     c = a + b * 5;
     foo();
}
```

关键字INTERRUPT和__interrupt的差异，除了在是否支持嵌套中断方面，还在中断服务程序的prelogue和epilogue代码的差异；支持中断嵌套的时候，需要将mcause、mpec、loop、mstatus等CSR寄存器压入堆栈，会增加代码量和执行时间。
具体的差异，可以从下面的表格中看出来（下面表格中的反汇编代码，因为中断服务程序中有函数调用，因此会将所有的t寄存器和a寄存器压入堆栈）：
| __interrupt                                                  | INTERRUPT                                                    |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| 600196:	7159                	addi	sp,sp,-112<br/>  600198:	c04a                	sw	s2,0(sp)<br/>  60019a:	c24e                	sw	s3,4(sp)<br/>  60019c:	c452                	sw	s4,8(sp)<br/>  60019e:	c656                	sw	s5,12(sp)<br/>  6001a0:	30002973          	csrr	s2,mstatus<br/>  6001a4:	341029f3          	csrr	s3,mepc<br/>  6001a8:	7c002a73          	csrr	s4,0x7c0<br/>  6001ac:	7c102af3          	csrr	s5,0x7c1<br/>  6001b0:	c84a                	sw	s2,16(sp)<br/>  6001b2:	ca4e                	sw	s3,20(sp)<br/>  6001b4:	cc52                	sw	s4,24(sp)<br/>  6001b6:	ce56                	sw	s5,28(sp)<br/>  6001b8:	4902                	lw	s2,0(sp)<br/>  6001ba:	4992                	lw	s3,4(sp)<br/>  6001bc:	4a22                	lw	s4,8(sp)<br/>  6001be:	4ab2                	lw	s5,12(sp)<br/>  6001c0:	7c10f073          	csrci	0x7c1,1<br/>  6001c4:	d686                	sw	ra,108(sp)<br/>  6001c6:	d496                	sw	t0,104(sp)<br/>  6001c8:	d29a                	sw	t1,100(sp)<br/>  6001ca:	d09e                	sw	t2,96(sp)<br/>  6001cc:	cea2                	sw	s0,92(sp)<br/>  6001ce:	ccaa                	sw	a0,88(sp)<br/>  6001d0:	caae                	sw	a1,84(sp)<br/>  6001d2:	c8b2                	sw	a2,80(sp)<br/>  6001d4:	c6b6                	sw	a3,76(sp)<br/>  6001d6:	c4ba                	sw	a4,72(sp)<br/>  6001d8:	c2be                	sw	a5,68(sp)<br/>  6001da:	c0c2                	sw	a6,64(sp)<br/>  6001dc:	de46                	sw	a7,60(sp)<br/>  6001de:	dc72                	sw	t3,56(sp)<br/>  6001e0:	da76                	sw	t4,52(sp)<br/>  6001e2:	d87a                	sw	t5,48(sp)<br/>  6001e4:	d67e                	sw	t6,44(sp) | 600260:	7159                	addi	sp,sp,-112<br/>  600262:	c04a                	sw	s2,0(sp)<br/>  600264:	7c102973          	csrr	s2,0x7c1<br/>  600268:	c24a                	sw	s2,4(sp)<br/>  60026a:	4902                	lw	s2,0(sp)<br/>  60026c:	7c10f073          	csrci	0x7c1,1<br/>  600270:	d686                	sw	ra,108(sp)<br/>  600272:	d496                	sw	t0,104(sp)<br/>  600274:	d29a                	sw	t1,100(sp)<br/>  600276:	d09e                	sw	t2,96(sp)<br/>  600278:	cea2                	sw	s0,92(sp)<br/>  60027a:	ccaa                	sw	a0,88(sp)<br/>  60027c:	caae                	sw	a1,84(sp)<br/>  60027e:	c8b2                	sw	a2,80(sp)<br/>  600280:	c6b6                	sw	a3,76(sp)<br/>  600282:	c4ba                	sw	a4,72(sp)<br/>  600284:	c2be                	sw	a5,68(sp)<br/>  600286:	c0c2                	sw	a6,64(sp)<br/>  600288:	de46                	sw	a7,60(sp)<br/>  60028a:	dc72                	sw	t3,56(sp)<br/>  60028c:	da76                	sw	t4,52(sp)<br/>  60028e:	d87a                	sw	t5,48(sp)<br/>  600290:	d67e                	sw	t6,44(sp) |
|                                                              |                                                              |
|                                                              |                                                              |



如果使用的浮点处理器，如HXS320F280025等，且打开了FPU，中断服务程序中有函数调用，则除上述表格的定点寄存器压入堆栈外，还会将所有的32个浮点寄存器压入堆栈，如下所示：
```
600214:	7151                	addi	sp,sp,-240
  600216:	c04a                	sw	s2,0(sp)
  600218:	c24e                	sw	s3,4(sp)
  60021a:	c452                	sw	s4,8(sp)
  60021c:	c656                	sw	s5,12(sp)
  60021e:	30002973          	csrr	s2,mstatus
  600222:	341029f3          	csrr	s3,mepc
  600226:	7c002a73          	csrr	s4,0x7c0
  60022a:	7c102af3          	csrr	s5,0x7c1
  60022e:	c84a                	sw	s2,16(sp)
  600230:	ca4e                	sw	s3,20(sp)
  600232:	cc52                	sw	s4,24(sp)
  600234:	ce56                	sw	s5,28(sp)
  600236:	4902                	lw	s2,0(sp)
  600238:	4992                	lw	s3,4(sp)
  60023a:	4a22                	lw	s4,8(sp)
  60023c:	4ab2                	lw	s5,12(sp)
  60023e:	7c10f073          	csrci	0x7c1,1
  600242:	d786                	sw	ra,236(sp)
  600244:	d596                	sw	t0,232(sp)
  600246:	d39a                	sw	t1,228(sp)
  600248:	d19e                	sw	t2,224(sp)
  60024a:	cfaa                	sw	a0,220(sp)
  60024c:	cdae                	sw	a1,216(sp)
  60024e:	cbb2                	sw	a2,212(sp)
  600250:	c9b6                	sw	a3,208(sp)
  600252:	c7ba                	sw	a4,204(sp)
  600254:	c5be                	sw	a5,200(sp)
  600256:	c3c2                	sw	a6,196(sp)
  600258:	c1c6                	sw	a7,192(sp)
  60025a:	df72                	sw	t3,188(sp)
  60025c:	dd76                	sw	t4,184(sp)
  60025e:	db7a                	sw	t5,180(sp)
  600260:	d97e                	sw	t6,176(sp)
  600262:	f702                	fsw	ft0,172(sp)
  600264:	f506                	fsw	ft1,168(sp)
  600266:	f30a                	fsw	ft2,164(sp)
  600268:	f10e                	fsw	ft3,160(sp)
  60026a:	ef12                	fsw	ft4,156(sp)
  60026c:	ed16                	fsw	ft5,152(sp)
  60026e:	eb1a                	fsw	ft6,148(sp)
  600270:	e91e                	fsw	ft7,144(sp)
  600272:	e72a                	fsw	fa0,140(sp)
  600274:	e52e                	fsw	fa1,136(sp)
  600276:	e332                	fsw	fa2,132(sp)
  600278:	e136                	fsw	fa3,128(sp)
  60027a:	feba                	fsw	fa4,124(sp)
  60027c:	fcbe                	fsw	fa5,120(sp)
  60027e:	fac2                	fsw	fa6,116(sp)
  600280:	f8c6                	fsw	fa7,112(sp)
  600282:	f6f2                	fsw	ft8,108(sp)
  600284:	f4f6                	fsw	ft9,104(sp)
  600286:	f2fa                	fsw	ft10,100(sp)
  600288:	f0fe                	fsw	ft11,96(sp)
  60028a:	eea2                	fsw	fs0,92(sp)
  60028c:	eca6                	fsw	fs1,88(sp)
  60028e:	eaca                	fsw	fs2,84(sp)
  600290:	e8ce                	fsw	fs3,80(sp)
  600292:	e6d2                	fsw	fs4,76(sp)
  600294:	e4d6                	fsw	fs5,72(sp)
  600296:	e2da                	fsw	fs6,68(sp)
  600298:	e0de                	fsw	fs7,64(sp)
  60029a:	fe62                	fsw	fs8,60(sp)
  60029c:	fc66                	fsw	fs9,56(sp)
  60029e:	fa6a                	fsw	fs10,52(sp)
  6002a0:	f86e                	fsw	fs11,48(sp)
```

因此，如果要优化中断服务程序的计算效率，可以采用内联或者以汇编代码的形式编写中断服务程序的ISR函数（可以消除中断服务程序中的函数调用）。
## 5.3 选IQmath还是Float还是Double

很多人可能在使用DSP芯片或者MCU的时候，根本没有关注过不同计算格式下应用程序差异；或者意识到了应用程序性能变差，大多数情况下也是通过更换更高主频的芯片来解决面对的问题；对不同计算格式之间的差异，并未做深入的了解和研究。

在4.1.1节中，我们介绍了IQ格式和Float格式的差异，IQmath之所以存在，就是为了应用开发人员能够在不带FPU的DSP芯片（如昊芯的HXS320F28027、HXS320F28034等）或者MCU芯片（Cortex-M0或者Cortex-M3的MCU芯片）上可以进行浮点计算。因为芯片本身并不支持浮点指令集，如果直接调用浮点版本的数学函数库，如sin（双精度版本）和sinf（单精度版本），则会调用运行时库（Runtime Library）来完成这些函数，会显著增加计算开销。

下面的例子，我们就以HXS320F28034CDD芯片为例，说明在进行正弦函数计算的时候，IQmath、Float和Double等三种不同函数的计算差异；为了保证计算结果的一致性，选择PI/4作为输入，分别调用_IQ25sin()、sinf()和sin()三个函数。

```
volatile _iq a,b,c;
volatile float af,bf,cf;
volatile double ad,bd,cd;

volatile unsigned long start1 ,end1 ,total1 ;
volatile unsigned long start2 ,end2 ,total2 ;
volatile unsigned long start3 ,end3 ,total3 ;
/*
 * PI/4 = 0.785398
 * 26353583(IQ25) = 0.785398(float) = 0.785398(double)
 */

int main(void)
{
    /*
     * If the user need Flash Pipeline mode to improve performance, The user can uncomment InitFlash();
     * If the system clock goes from low to high, the user needs to configure FBANKWAIT at
     * low clock to suit the control word at high clock.
     * The default FBANKWAIT value is 4.
     * For the configuration of other clocks,Please refer to the following link:
     * http://haawking.com/zyxz
     */
    //InitFlash();
    InitSysCtrl();  //Initializes the System Control registers to a known state.

    a = 26353583;
	start1 = read_cycles();
	b = _IQ25sin(a);
	end1 = read_cycles();
	total1 = end1 - start1;

	af = 0.785398;
	start2 = read_cycles();
	bf = sinf(af);
	end2 = read_cycles();
	total2 = end2 - start2;

	ad = 0.785398;
	start3 = read_cycles();
	bd = sin(ad);
	end3 = read_cycles();
	total3 = end3 - start3;

    while(1){
    }

	return 0;
}

```

我们依然采用Haawking IDE V2.2.8新建一个HXS320F28034CDD的测试工程，源码下载链接为：[Test_F28034_Math_IQ_Foat_Double.zip](https://github.com/JunningWu/haawkingX/blob/6c239795c9b72f422a0e9a4547bb12614f11afcd/_posts/pics/hx28-opt-guide/Test_F28034_Math_IQ_Foat_Double.zip)。

PI/4，用小数表示就是`0.785398`，而用Q25表示，则为`26353583`；我们依然采用3.1小节中介绍的性能评估方法，通过read_cycles()函数来评估三种格式下，正弦函数的计算周期；同时，在Haawking IDE的实时刷新窗口，将IQ格式的计算结果b，以Q25的形式展现出来，具体的计算结果和性能评估如下图所示：

![Test_F28034_Math_IQ_Float_Double](https://github.com/JunningWu/haawkingX/blob/6c239795c9b72f422a0e9a4547bb12614f11afcd/_posts/pics/hx28-opt-guide/Test_F28034_Math_IQ_Float_Double.png)

我们可以看到，在HXS320F28034CDD芯片上，运行_IQ25sin()的周期数是62，sinf()的周期数是872，sin()的周期数是1642。

如果查看反汇编代码，可以看到Double版本的sin()函数，调用了大量的类型转换函数，如__muldf3、__fixdfsi、__SEGGER_RTL_float64_SinCos、__floatsidf等；而Float版本的sinf()函数，则不存在Double类型转换的函数，因此计算周期数相对较少；而_IQ25sin()函数，因为只使用定点指令集，不存在类型转换，因此计算周期数是最少的。

作为对比，我们可以把同样的程序，在HXS320F280025C上面进行评估，采用Haawking IDE V2.2.8新建一个HXS320F280025C的测试工程，源码下载链接为：[Test_F280025C_Math_IQ_Float_Double.zip](https://github.com/JunningWu/haawkingX/blob/6c239795c9b72f422a0e9a4547bb12614f11afcd/_posts/pics/hx28-opt-guide/Test_F280025C_Math_IQ_Float_Double.zip)。测试结果如下图所示：

![Test_F280025_Math_IQ_Float_Double](https://github.com/JunningWu/haawkingX/blob/6c239795c9b72f422a0e9a4547bb12614f11afcd/_posts/pics/hx28-opt-guide/Test_F280025_Math_IQ_Float_Double.png)

为了更好地展示不同芯片上运行不同版本math函数的性能差异，我们把数据汇总到了下面的表格中。

| 芯片型号/计算周期(clk) | IQmath | Float | Double |
| ---------------------- | ------ | ----- | ------ |
| HXS320F28034           | 62     | 872   | 1642   |
| HXS320F280025C         | 59     | 61    | 1589   |

因此，如果想正对某个型号的芯片，把应用程序的性能发挥到最大化，是需要选择合适的数据格式和数据类型的；如果一定要双精度，那只能选择Double；而如果单精度或者IQ格式的计算精度已经满足要求，就可以选择计算周期较少的数学函数，这样不仅能提高应用程序的计算性能，整个系统的代码量也会降低。

这里也给读者提供一个程序优化的小窍门，通过观察反汇编代码或者map文件，查看是否存在诸如__muldf3、__fixdfsi、__SEGGER_RTL_float64_SinCos、__floatsidf等的类型转换的函数，来判断程序中是否存在Double类型的计算，是否符合设计预期。

目前HX2000系列芯片，只支持RV32的指令集，即RV32IMFC，并不支持RV64和D指令集；因此，对于Double类型的计算，都是通过运行时库来完成的。




