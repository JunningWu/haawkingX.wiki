LLVM优化选项解析

## 1.1引言

通常意义上的LLVM编译器，是包括Clang前端的；本文中介绍的LLVM的opt程序，仅只后端代码生成部分的逻辑，其支持不同的优化等级。

LLVM backend的主要功能是code gen，也就是代码生成，其中包括若干个code gen分析换转化pass将LLVM IR转换成特定目标架构的机器 代码，当然我们希望这个机器 代码是最优化的机器代码。

指令经过各个阶段，从LLVM IR到SelectionDAG，再到MachineDAG，再到MachineInstr，最后到MCInst。这其中经过的各个阶段实际是不同的pass，包括Instruction selection（指令选择）、Register allocation（寄存器分配），instruction scheduling已经code emission。不同的target的backend根据需要对不同pass做customization。

### 1.1.1 LLVM IR分类

在进一步介绍之前，需要理清楚在LLVM IR中对不同类型的代码进行如何划分，以及适用范围。程序员比较熟悉Program，但是对于编译器来说，需要将Program（或者工程）做分类，Module、Function、Basic Block和Instruction。

LLVM IR is subdivided into different units. The different units of LLVM IR are as follows 

- Modules
- Functions
- Basic blocks
- Instructions

A module consists of functions that are in turn made up of different basic blocks that contain a sequence of instructions. The different pass managers operate on different levels on LLVM-IR. E.g the difference between them is on what abstraction level they operate. 

The core IR library provides managers for running passes over modules and functions. 

- FunctionPassManager can run over a Module, runs each pass over a Function.
- ModulePassManager must be directly run, runs each pass over the Module.

A Pass is often categorized according to the scope in which it works: 

- A function Pass takes a single function as input and performs its work on this function only.
- A module Pass takes a whole module as input. Such a Pass performs its work on the given module and can be used for intraprocedural operations inside this module.
- A call graph Pass traverses the functions of a call graph in bottom-up order.

### 1.1.2 Pass Manager

#### 1.1.2.1 FunctionPass Manager

`FunctionPassManager` 是 LLVM 中用于管理和执行函数级别 Pass 的类。Pass 是 LLVM 中的一种模块化、可插拔的优化和分析单元。`FunctionPassManager` 允许在编译器的编译过程中应用一系列的函数级别的 Pass，以完成各种优化和分析任务。

以下是 `FunctionPassManager` 的主要特征和用法：

1. **函数级别的优化：** `FunctionPassManager` 用于应用那些只关注单个函数的优化 Pass。这些 Pass 可以包括内联函数、循环优化、常量传播等。
2. **Pass 顺序：** 开发者可以将多个 Pass 添加到 `FunctionPassManager` 中，并指定它们的执行顺序。Pass 将按照添加的顺序依次应用于函数。
3. **Pass 组合：** `FunctionPassManager` 还支持将一组 Pass 作为一个整体进行添加和管理。这有助于组织和复用一系列相关的优化。
4. **Pass 执行：** 通过调用 `run` 方法，可以触发 `FunctionPassManager` 对函数进行 Pass 的执行。

以下是一个简单的示例，演示了如何使用 `FunctionPassManager`：

```
#include "llvm/IR/Function.h"
#include "llvm/IR/PassManager.h"
#include "llvm/IR/Pass.h"
#include "llvm/Passes/PassBuilder.h"
#include "llvm/Passes/PassPlugin.h"

using namespace llvm;

struct MyFunctionPass : public PassInfoMixin<MyFunctionPass> {
  PreservedAnalyses run(Function &F, FunctionAnalysisManager &) {
    // Your function-level optimization logic here.
    return PreservedAnalyses::all();
  }
};

int main() {
  // Create a PassManagerBuilder
  PassBuilder PB;
  
  // Create a FunctionPassManager
  FunctionPassManager FPM;
  
  // Add a function-level pass to the manager
  FPM.addPass(MyFunctionPass());

  // Run the function-level passes on a specific function
  Function *MyFunction = /* obtain a function */;
  FPM.run(*MyFunction);
  
  return 0;
}
```

在这个示例中，`MyFunctionPass` 是一个自定义的函数级别的 Pass。通过创建 `FunctionPassManager`，将 `MyFunctionPass` 添加到其中，然后通过调用 `run` 方法，可以在给定的函数上运行这个 Pass。

需要注意的是，实际使用中可能需要更多的配置和与其他 Pass 的交互。`PassBuilder` 类提供了一些方法来构建和配置 Pass 管理器。

具体的 Pass 使用方式和配置可能因 LLVM 版本而异，因此建议查阅相应版本的 LLVM 文档和源代码。

#### 1.1.2.2  ModulePass Manager 

`ModulePassManager` 是 LLVM 中用于管理和执行模块级别 Pass 的类。与 `FunctionPassManager` 不同，`ModulePassManager` 操作于整个 LLVM 模块（`Module`），而不是单个函数。它允许开发者应用那些关注整个模块的优化和分析 Pass。

以下是 `ModulePassManager` 的一些主要特征和用法：

1. **模块级别的优化：** `ModulePassManager` 主要用于应用那些关注整个模块的优化 Pass。这些 Pass 可以包括全局的优化、模块间的分析等。
2. **Pass 顺序：** 与 `FunctionPassManager` 类似，开发者可以将多个 Pass 添加到 `ModulePassManager` 中，并指定它们的执行顺序。Pass 将按照添加的顺序依次应用于整个模块。
3. **Pass 组合：** `ModulePassManager` 也支持将一组 Pass 作为一个整体进行添加和管理。
4. **Pass 执行：** 通过调用 `run` 方法，可以触发 `ModulePassManager` 对整个模块进行 Pass 的执行。

以下是一个简单的示例，演示了如何使用 `ModulePassManager`：

```
#include "llvm/IR/PassManager.h"
#include "llvm/Passes/PassBuilder.h"
#include "llvm/Passes/PassPlugin.h"

using namespace llvm;

struct MyModulePass : public PassInfoMixin<MyModulePass> {
  PreservedAnalyses run(Module &M, ModuleAnalysisManager &) {
    // Your module-level optimization logic here.
    return PreservedAnalyses::all();
  }
};

int main() {
  // Create a PassManagerBuilder
  PassBuilder PB;
  
  // Create a ModulePassManager
  ModulePassManager MPM;

  // Add a module-level pass to the manager
  MPM.addPass(MyModulePass());

  // Run the module-level passes on a specific module
  Module MyModule(/* obtain a module */);
  MPM.run(MyModule);

  return 0;
}
```

在这个示例中，`MyModulePass` 是一个自定义的模块级别 Pass。通过创建 `ModulePassManager`，将 `MyModulePass` 添加到其中，然后通过调用 `run` 方法，可以在给定的模块上运行这个 Pass。

需要注意的是，实际使用中可能需要更多的配置和与其他 Pass 的交互。`PassBuilder` 类提供了一些方法来构建和配置 Pass 管理器。

具体的 Pass 使用方式和配置可能因 LLVM 版本而异，因此建议查阅相应版本的 LLVM 文档和源代码。

### 1.1.3 Passbuilder

`PassBuilder` 是 LLVM 中的一个类，用于帮助构建和配置 Pass 管理器。它提供了一些方法，使得开发者能够更方便地创建和配置不同类型的 Pass。

以下是一些 `PassBuilder` 的主要功能：

1. **注册和配置 Pass：** `PassBuilder` 提供了方法，允许开发者注册和配置不同类型的 Pass。这包括函数级别的 Pass、模块级别的 Pass，以及其他一些 Pass。
2. **Pass 管理器的配置：** `PassBuilder` 有助于配置 `FunctionPassManager` 和 `ModulePassManager`。它提供了方法来添加不同类型的 Pass 到这些管理器中，并允许配置这些 Pass 的执行顺序。
3. **Pass 的设置：** `PassBuilder` 提供了一些方法，允许开发者设置和配置 Pass 的一些属性，例如是否应该进行内联、是否应该运行循环优化等。
4. **Pass 管理器的创建：** `PassBuilder` 还提供了方法来创建 `FunctionPassManager` 和 `ModulePassManager`，以便于对函数和模块进行优化。

以下是一个简单的示例，演示了如何使用 `PassBuilder` 来注册和配置 Pass：

```
#include "llvm/Passes/PassBuilder.h"
#include "llvm/Passes/PassPlugin.h"
#include "llvm/IR/PassManager.h"

using namespace llvm;

int main() {
  // Create a PassBuilder
  PassBuilder PB;

  // Register a function-level pass
  PB.registerFunctionAnalyses(/* function pass registration here */);

  // Register a module-level pass
  PB.registerModuleAnalyses(/* module pass registration here */);

  // Create a FunctionPassManager
  FunctionPassManager FPM;

  // Add passes to the manager using PassBuilder
  PB.buildFunctionSimplificationPipeline(
      FPM, OptimizationLevel::O2, ThinLTOPhase::None);

  // Create a ModulePassManager
  ModulePassManager MPM;

  // Add passes to the manager using PassBuilder
  PB.buildModuleSimplificationPipeline(
      MPM, OptimizationLevel::O2, ThinLTOPhase::None);

  return 0;
}
```

这个示例展示了如何使用 `PassBuilder` 注册函数级别和模块级别的 Pass，并使用 `PassBuilder` 来构建和配置 `FunctionPassManager` 和 `ModulePassManager`。

需要注意，`PassBuilder` 的具体使用方法和配置可能会因 LLVM 版本而异。建议查阅相应版本的 LLVM 文档和源代码以获取详细的信息。

### 1.1.4 PassPipiline

在 LLVM 中，`PassPipeline` 是一个用于定义和管理 Pass 管道（Pass Pipeline）的类。Pass 管道是一系列按顺序执行的 Pass，用于在编译器的优化过程中对代码进行转换、分析和优化。

`PassPipeline` 提供了一种方便的方式来组织和配置 Pass 的执行顺序。它是通过使用 `PassBuilder` 来构建的，并提供了一些方法来添加不同类型的 Pass，并配置它们的执行顺序。

以下是一个简单的示例，演示了如何使用 `PassPipeline`：

```
#include "llvm/Passes/PassBuilder.h"
#include "llvm/Passes/PassPlugin.h"
#include "llvm/IR/PassManager.h"

using namespace llvm;

int main() {
  // Create a PassBuilder
  PassBuilder PB;

  // Create a PassPipeline
  PassPipeline MyPipeline;

  // Add passes to the pipeline using PassBuilder
  PB.addFunctionToPassPipeline(MyPipeline, /* function pass registration here */);

  // Run the passes in the pipeline on a specific function
  Function *MyFunction = /* obtain a function */;
  PB.runPassPipeline(MyFunction->getContext(), std::move(MyPipeline), MyFunction);

  return 0;
}
```

在这个示例中，`PassPipeline` 被创建，并通过 `PassBuilder` 的方法向其中添加了函数级别的 Pass。然后，通过调用 `runPassPipeline` 方法，可以在给定的函数上运行这个 Pass 管道。

需要注意，具体的 Pass 使用方式和配置可能会因 LLVM 版本而异。建议查阅相应版本的 LLVM 文档和源代码以获取详细的信息。 Pass 管道的创建和配置通常是为了方便地组织和重用一系列相关的 Pass，以提高编译器优化的效果。

LLVM 中的默认 Pass 管道（Pass Pipeline）通常由编译器的优化级别（Optimization Level）和目标平台等因素决定。每个优化级别都会使用不同的 Pass 管道，以在编译过程中应用不同的优化。

以下是 LLVM 中常见的几个优化级别和与之关联的默认 Pass 管道：

1. **O0 - 无优化：** 在这个级别下，只会应用一些基本的必要的 Pass，以保持编译速度。这通常包括一些必要的 IR（Intermediate Representation）优化和分析 Pass。
2. **O1 - 低级别优化：** 这个级别引入了更多的优化，包括一些简单的局部优化，如内联、循环展开等。
3. **O2 - 中级别优化：** 在这个级别，优化更加细致，包括更多的循环优化、内联、常量传播等。
4. **O3 - 高级别优化：** O3 级别引入了更多的全局性和复杂性的优化，以提高代码的性能。这包括高级别的循环优化、内存优化等。

每个优化级别都有其默认的 Pass 管道，这些 Pass 管道在 `PassBuilder` 类中被配置和管理。在 LLVM 的源代码中，这些配置通常位于 `llvm/lib/Passes/PassBuilder.cpp` 文件中。

要查看特定版本的 LLVM 中默认 Pass 管道的实现和配置，建议查阅该版本的 LLVM 文档和源代码。



## 1.2不同优化等级的passpipeline

通过下面的命令，可以查看LLVM OPT不同优化等级下默认的pass。

```
opt.exe -passes='default<O3>' -print-pipeline-passes
```

这里只包括LLVM的优化pass，不包括Clang前端的优化和处理。

而使用下面的命令，可以查看Clang+LLVM的处理和优化。

```
 .\riscv32-haawking-elf-gcc.exe -O0 -mllvm -debug-pass=Structure -S .\test.c -c -o test-O1.txt
```

这里需要注意的是，riscv32-haawking-elf-gcc.exe是基于LLVM 13.0.1版本，因为当前版本的opt不支持print-pipeline-passes命令，因此opt.exe采用的是COMPILER EXPLORER上面LLVM 17.0.1版本。

LLVM 13.0.1和LLVM 17.0.1版本的差别，将在本章节的后半部分介绍。

### 1.2.1 -O0编译选项

我们可以对比一下两者之间的不同。

| -O0 -mllvm -debug-pass=Structure                             | -passes='default<O0>' -print-pipeline-passes                 |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| -tti<br/>-targetlibinfo<br/>-targetpassconfig<br/>-machinemoduleinfo<br/>-collector-metadata<br/>-assumption-cache-tracker<br/>-profile-summary-info<br/>-machine-branch-prob<br/>-pre-isel-intrinsic-lowering<br/>-atomic-expand<br/>-gc-lowering<br/>-shadow-stack-gc-lowering<br/>-lower-constant-intrinsics<br/>-unreachableblockelim<br/>-expandvp<br/>-scalarize-masked-mem-intrin<br/>-expand-reductions<br/>-dwarfehprepare<br/>-safe-stack<br/>-stack-protector<br/>-domtree<br/>-basic-aa<br/>-aa<br/>-loops<br/>-postdomtree<br/>-branch-prob<br/>-lazy-branch-prob<br/>-lazy-block-freq<br/>-finalize-isel<br/>-localstackalloc<br/>-riscv-merge-base-offset<br/>-riscv-insert-vsetvli<br/>-phi-node-elimination<br/>-twoaddressinstruction<br/>-regallocfast<br/>-removeredundantdebugvalues<br/>-fixup-statepoint-caller-saved<br/>-lazy-machine-block-freq<br/>-machine-opt-remark-emitter<br/>-prologepilog<br/>-postrapseudos<br/>-gc-analysis<br/>-fentry-insert<br/>-xray-instrumentation<br/>-patchable-function<br/>-branch-relaxation<br/>-riscv-make-compressible<br/>-funclet-layout<br/>-stackmap-liveness<br/>-livedebugvalues<br/>-riscv-expand-pseudo<br/>-riscv-expand-atomic-pseudo<br/>-lazy-machine-block-freq<br/>-machine-opt-remark-emitter | always-inline<br/>coro-cond(coro-early<br/>cgscc(coro-split)<br/>coro-cleanup<br/>globaldce)<br/>function(annotation-remarks)<br/>verify<br/>print |
|                                                              |                                                              |

### 1.2.2 -O1编译选项





| -O1 -mllvm -debug-pass=Structure                             | -passes='default<O1>' -print-pipeline-passes                 |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| -tti<br/>-targetlibinfo<br/>-assumption-cache-tracker<br/>-targetpassconfig<br/>-machinemoduleinfo<br/>-tbaa<br/>-scoped-noalias-aa<br/>-profile-summary-info<br/>-collector-metadata<br/>-machine-branch-prob<br/>-regalloc-evict<br/>-regalloc-priority<br/>-domtree<br/>-basic-aa<br/>-aa<br/>-objc-arc-contract<br/>-pre-isel-intrinsic-lowering<br/>-expand-large-div-rem<br/>-expand-large-fp-convert<br/>-atomic-expand<br/>-domtree<br/>-loops<br/>-riscv-gather-scatter-lowering<br/>-interleaved-access<br/>-riscv-codegenprepare<br/>-basic-aa<br/>-loop-simplify<br/>-scalar-evolution<br/>-canon-freeze<br/>-iv-users<br/>-loop-reduce<br/>-basic-aa<br/>-aa<br/>-mergeicmps<br/>-loops<br/>-lazy-branch-prob<br/>-lazy-block-freq<br/>-expandmemcmp<br/>-gc-lowering<br/>-shadow-stack-gc-lowering<br/>-lower-constant-intrinsics<br/>-unreachableblockelim<br/>-loops<br/>-postdomtree<br/>-branch-prob<br/>-block-freq<br/>-consthoist<br/>-replace-with-veclib<br/>-partially-inline-libcalls<br/>-expandvp<br/>-scalarize-masked-mem-intrin<br/>-expand-reductions<br/>-loops<br/>-tlshoist<br/>-codegenprepare<br/>-domtree<br/>-dwarfehprepare<br/>-barrier<br/>-callbrprepare<br/>-safe-stack<br/>-stack-protector<br/>-domtree<br/>-basic-aa<br/>-aa<br/>-loops<br/>-postdomtree<br/>-branch-prob<br/>-debug-ata<br/>-lazy-branch-prob<br/>-lazy-block-freq<br/>-riscv-isel<br/>-finalize-isel<br/>-lazy-machine-block-freq<br/>-early-tailduplication<br/>-opt-phis<br/>-slotindexes<br/>-stack-coloring<br/>-localstackalloc<br/>-dead-mi-elimination<br/>-machinedomtree<br/>-machine-loops<br/>-machine-block-freq<br/>-early-machinelicm<br/>-machinedomtree<br/>-machine-block-freq<br/>-machine-cse<br/>-machinepostdomtree<br/>-machine-cycles<br/>-machine-sink<br/>-peephole-opt<br/>-dead-mi-elimination<br/>-machine-trace-metrics<br/>-lazy-machine-block-freq<br/>-machine-combiner<br/>-riscv-prera-expand-pseudo<br/>-riscv-merge-base-offset<br/>-riscv-insert-vsetvli<br/>-riscv-insert-read-write-csr<br/>-detect-dead-lanes<br/>-riscv-init-undef<br/>-processimpdefs<br/>-unreachable-mbb-elimination<br/>-livevars<br/>-phi-node-elimination<br/>-twoaddressinstruction<br/>-machinedomtree<br/>-slotindexes<br/>-liveintervals<br/>-register-coalescer<br/>-rename-independent-subregs<br/>-machine-scheduler<br/>-machine-block-freq<br/>-livedebugvars<br/>-livestacks<br/>-virtregmap<br/>-liveregmatrix<br/>-edge-bundles<br/>-spill-code-placement<br/>-lazy-machine-block-freq<br/>-machine-opt-remark-emitter<br/>-greedy<br/>-virtregrewriter<br/>-regallocscoringpass<br/>-stack-slot-coloring<br/>-machine-cp<br/>-machinelicm<br/>-riscv-copyelim<br/>-removeredundantdebugvalues<br/>-fixup-statepoint-caller-saved<br/>-postra-machine-sink<br/>-machinedomtree<br/>-machine-loops<br/>-machine-block-freq<br/>-machinepostdomtree<br/>-lazy-machine-block-freq<br/>-machine-opt-remark-emitter<br/>-shrink-wrap<br/>-prologepilog<br/>-machine-latecleanup<br/>-branch-folder<br/>-lazy-machine-block-freq<br/>-tailduplication<br/>-machine-cp<br/>-postrapseudos<br/>-kcfi<br/>-machinedomtree<br/>-machine-loops<br/>-post-RA-sched<br/>-gc-analysis<br/>-machine-block-freq<br/>-machinepostdomtree<br/>-block-placement<br/>-fentry-insert<br/>-xray-instrumentation<br/>-patchable-function<br/>-branch-relaxation<br/>-riscv-make-compressible<br/>-funclet-layout<br/>-stackmap-liveness<br/>-livedebugvalues<br/>-machine-sanmd<br/>-machine-outliner<br/>-lazy-machine-block-freq<br/>-machine-opt-remark-emitter<br/>-stack-frame-layout<br/>-riscv-move-merge<br/>-riscv-push-pop-opt<br/>-riscv-expand-pseudo<br/>-riscv-expand-atomic-pseudo<br/>-unpack-mi-bundles<br/>-lazy-machine-block-freq<br/>-machine-opt-remark-emitter | annotation2metadata<br/>forceattrs<br/>inferattrs<br/>coro-early<br/>function<eager-inv>(lower-expect<br/>simplifycfg<bonus-inst-threshold=1;no-forward-switch-cond;no-switch-range-to-icmp;no-switch-to-lookup;keep-loops;no-hoist-common-insts;no-sink-common-insts;speculate-blocks;simplify-cond-branch><br/>sroa<modify-cfg><br/>early-cse<>)<br/>openmp-opt<br/>ipsccp<br/>called-value-propagation<br/>globalopt<br/>function<eager-inv>(mem2reg<br/>instcombine<max-iterations=1000;no-use-loop-info><br/>simplifycfg<bonus-inst-threshold=1;no-forward-switch-cond;switch-range-to-icmp;no-switch-to-lookup;keep-loops;no-hoist-common-insts;no-sink-common-insts;speculate-blocks;simplify-cond-branch>)<br/>require<globals-aa><br/>function(invalidate<aa>)<br/>require<profile-summary><br/>cgscc(devirt<4>(inline<only-mandatory><br/>inline<br/>function-attrs<skip-non-recursive><br/>function<eager-inv;no-rerun>(sroa<modify-cfg><br/>early-cse<memssa><br/>simplifycfg<bonus-inst-threshold=1;no-forward-switch-cond;switch-range-to-icmp;no-switch-to-lookup;keep-loops;no-hoist-common-insts;no-sink-common-insts;speculate-blocks;simplify-cond-branch><br/>instcombine<max-iterations=1000;no-use-loop-info><br/>libcalls-shrinkwrap<br/>simplifycfg<bonus-inst-threshold=1;no-forward-switch-cond;switch-range-to-icmp;no-switch-to-lookup;keep-loops;no-hoist-common-insts;no-sink-common-insts;speculate-blocks;simplify-cond-branch><br/>reassociate<br/>loop-mssa(loop-instsimplify<br/>loop-simplifycfg<br/>licm<no-allowspeculation><br/>loop-rotate<header-duplication;no-prepare-for-lto><br/>licm<allowspeculation><br/>simple-loop-unswitch<no-nontrivial;trivial>)<br/>simplifycfg<bonus-inst-threshold=1;no-forward-switch-cond;switch-range-to-icmp;no-switch-to-lookup;keep-loops;no-hoist-common-insts;no-sink-common-insts;speculate-blocks;simplify-cond-branch><br/>instcombine<max-iterations=1000;no-use-loop-info><br/>loop(loop-idiom<br/>indvars<br/>loop-deletion<br/>loop-unroll-full)<br/>sroa<modify-cfg><br/>memcpyopt<br/>sccp<br/>bdce<br/>instcombine<max-iterations=1000;no-use-loop-info><br/>coro-elide<br/>adce<br/>simplifycfg<bonus-inst-threshold=1;no-forward-switch-cond;switch-range-to-icmp;no-switch-to-lookup;keep-loops;no-hoist-common-insts;no-sink-common-insts;speculate-blocks;simplify-cond-branch><br/>instcombine<max-iterations=1000;no-use-loop-info>)<br/>function-attrs<br/>function(require<should-not-run-function-passes>)<br/>coro-split))<br/>deadargelim<br/>coro-cleanup<br/>globalopt<br/>globaldce<br/>elim-avail-extern<br/>rpo-function-attrs<br/>recompute-globalsaa<br/>function<eager-inv>(float2int<br/>lower-constant-intrinsics<br/>loop(loop-rotate<header-duplication;no-prepare-for-lto><br/>loop-deletion)<br/>loop-distribute<br/>inject-tli-mappings<br/>loop-vectorize<no-interleave-forced-only;vectorize-forced-only;><br/>loop-load-elim<br/>instcombine<max-iterations=1000;no-use-loop-info><br/>simplifycfg<bonus-inst-threshold=1;forward-switch-cond;switch-range-to-icmp;switch-to-lookup;no-keep-loops;hoist-common-insts;sink-common-insts;speculate-blocks;simplify-cond-branch><br/>vector-combine<br/>instcombine<max-iterations=1000;no-use-loop-info><br/>loop-unroll<O1><br/>transform-warning<br/>sroa<preserve-cfg><br/>instcombine<max-iterations=1000;no-use-loop-info><br/>loop-mssa(licm<allowspeculation>)<br/>alignment-from-assumptions<br/>loop-sink<br/>instsimplify<br/>div-rem-pairs<br/>tailcallelim<br/>simplifycfg<bonus-inst-threshold=1;no-forward-switch-cond;switch-range-to-icmp;no-switch-to-lookup;keep-loops;no-hoist-common-insts;no-sink-common-insts;speculate-blocks;simplify-cond-branch>)<br/>globaldce<br/>constmerge<br/>cg-profile<br/>rel-lookup-table-converter<br/>function(annotation-remarks)<br/>verify<br/>print |
|                                                              |                                                              |

### 1.2.3 -O2编译选项



| -O2 -mllvm -debug-pass=Structure                             | -passes='default<O2>' -print-pipeline-passes                 |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| -tti<br/>-targetlibinfo<br/>-assumption-cache-tracker<br/>-targetpassconfig<br/>-machinemoduleinfo<br/>-tbaa<br/>-scoped-noalias-aa<br/>-profile-summary-info<br/>-collector-metadata<br/>-machine-branch-prob<br/>-domtree<br/>-basic-aa<br/>-aa<br/>-objc-arc-contract<br/>-pre-isel-intrinsic-lowering<br/>-atomic-expand<br/>-domtree<br/>-basic-aa<br/>-loops<br/>-loop-simplify<br/>-scalar-evolution<br/>-canon-freeze<br/>-iv-users<br/>-loop-reduce<br/>-basic-aa<br/>-aa<br/>-mergeicmps<br/>-loops<br/>-lazy-branch-prob<br/>-lazy-block-freq<br/>-expandmemcmp<br/>-gc-lowering<br/>-shadow-stack-gc-lowering<br/>-lower-constant-intrinsics<br/>-unreachableblockelim<br/>-loops<br/>-postdomtree<br/>-branch-prob<br/>-block-freq<br/>-consthoist<br/>-replace-with-veclib<br/>-partially-inline-libcalls<br/>-expandvp<br/>-scalarize-masked-mem-intrin<br/>-expand-reductions<br/>-loops<br/>-codegenprepare<br/>-domtree<br/>-dwarfehprepare<br/>-safe-stack<br/>-stack-protector<br/>-basic-aa<br/>-aa<br/>-loops<br/>-postdomtree<br/>-branch-prob<br/>-lazy-branch-prob<br/>-lazy-block-freq<br/>-finalize-isel<br/>-lazy-machine-block-freq<br/>-early-tailduplication<br/>-opt-phis<br/>-slotindexes<br/>-stack-coloring<br/>-localstackalloc<br/>-dead-mi-elimination<br/>-machinedomtree<br/>-machine-loops<br/>-machine-block-freq<br/>-early-machinelicm<br/>-machinedomtree<br/>-machine-block-freq<br/>-machine-cse<br/>-machinepostdomtree<br/>-machine-sink<br/>-peephole-opt<br/>-dead-mi-elimination<br/>-riscv-merge-base-offset<br/>-riscv-insert-vsetvli<br/>-detect-dead-lanes<br/>-processimpdefs<br/>-unreachable-mbb-elimination<br/>-livevars<br/>-machinedomtree<br/>-machine-loops<br/>-phi-node-elimination<br/>-twoaddressinstruction<br/>-slotindexes<br/>-liveintervals<br/>-simple-register-coalescing<br/>-rename-independent-subregs<br/>-machine-scheduler<br/>-machine-block-freq<br/>-livedebugvars<br/>-livestacks<br/>-virtregmap<br/>-liveregmatrix<br/>-edge-bundles<br/>-spill-code-placement<br/>-lazy-machine-block-freq<br/>-machine-opt-remark-emitter<br/>-greedy<br/>-virtregrewriter<br/>-stack-slot-coloring<br/>-machine-cp<br/>-machinelicm<br/>-removeredundantdebugvalues<br/>-fixup-statepoint-caller-saved<br/>-postra-machine-sink<br/>-machine-block-freq<br/>-machinedomtree<br/>-machinepostdomtree<br/>-lazy-machine-block-freq<br/>-machine-opt-remark-emitter<br/>-shrink-wrap<br/>-prologepilog<br/>-branch-folder<br/>-lazy-machine-block-freq<br/>-tailduplication<br/>-machine-cp<br/>-postrapseudos<br/>-machinedomtree<br/>-machine-loops<br/>-post-RA-sched<br/>-gc-analysis<br/>-machine-block-freq<br/>-machinepostdomtree<br/>-block-placement<br/>-fentry-insert<br/>-xray-instrumentation<br/>-patchable-function<br/>-branch-relaxation<br/>-riscv-make-compressible<br/>-funclet-layout<br/>-stackmap-liveness<br/>-livedebugvalues<br/>-riscv-expand-pseudo<br/>-riscv-expand-atomic-pseudo<br/>-lazy-machine-block-freq<br/>-machine-opt-remark-emitter | annotation2metadata<br/>forceattrs<br/>inferattrs<br/>coro-early<br/>function<eager-inv>(lower-expect<br/>simplifycfg<bonus-inst-threshold=1;no-forward-switch-cond;no-switch-range-to-icmp;no-switch-to-lookup;keep-loops;no-hoist-common-insts;no-sink-common-insts;speculate-blocks;simplify-cond-branch><br/>sroa<modify-cfg><br/>early-cse<>)<br/>openmp-opt<br/>ipsccp<br/>called-value-propagation<br/>globalopt<br/>function<eager-inv>(mem2reg<br/>instcombine<max-iterations=1000;no-use-loop-info><br/>simplifycfg<bonus-inst-threshold=1;no-forward-switch-cond;switch-range-to-icmp;no-switch-to-lookup;keep-loops;no-hoist-common-insts;no-sink-common-insts;speculate-blocks;simplify-cond-branch>)<br/>require<globals-aa><br/>function(invalidate<aa>)<br/>require<profile-summary><br/>cgscc(devirt<4>(inline<only-mandatory><br/>inline<br/>function-attrs<skip-non-recursive><br/>openmp-opt-cgscc<br/>function<eager-inv;no-rerun>(sroa<modify-cfg><br/>early-cse<memssa><br/>speculative-execution<br/>jump-threading<br/>correlated-propagation<br/>simplifycfg<bonus-inst-threshold=1;no-forward-switch-cond;switch-range-to-icmp;no-switch-to-lookup;keep-loops;no-hoist-common-insts;no-sink-common-insts;speculate-blocks;simplify-cond-branch><br/>instcombine<max-iterations=1000;no-use-loop-info><br/>aggressive-instcombine<br/>constraint-elimination<br/>libcalls-shrinkwrap<br/>tailcallelim<br/>simplifycfg<bonus-inst-threshold=1;no-forward-switch-cond;switch-range-to-icmp;no-switch-to-lookup;keep-loops;no-hoist-common-insts;no-sink-common-insts;speculate-blocks;simplify-cond-branch><br/>reassociate<br/>loop-mssa(loop-instsimplify<br/>loop-simplifycfg<br/>licm<no-allowspeculation><br/>loop-rotate<header-duplication;no-prepare-for-lto><br/>licm<allowspeculation><br/>simple-loop-unswitch<no-nontrivial;trivial>)<br/>simplifycfg<bonus-inst-threshold=1;no-forward-switch-cond;switch-range-to-icmp;no-switch-to-lookup;keep-loops;no-hoist-common-insts;no-sink-common-insts;speculate-blocks;simplify-cond-branch><br/>instcombine<max-iterations=1000;no-use-loop-info><br/>loop(loop-idiom<br/>indvars<br/>loop-deletion<br/>loop-unroll-full)<br/>sroa<modify-cfg><br/>vector-combine<br/>mldst-motion<no-split-footer-bb><br/>gvn<><br/>sccp<br/>bdce<br/>instcombine<max-iterations=1000;no-use-loop-info><br/>jump-threading<br/>correlated-propagation<br/>adce<br/>memcpyopt<br/>dse<br/>move-auto-init<br/>loop-mssa(licm<allowspeculation>)<br/>coro-elide<br/>simplifycfg<bonus-inst-threshold=1;no-forward-switch-cond;switch-range-to-icmp;no-switch-to-lookup;keep-loops;hoist-common-insts;sink-common-insts;speculate-blocks;simplify-cond-branch><br/>instcombine<max-iterations=1000;no-use-loop-info>)<br/>function-attrs<br/>function(require<should-not-run-function-passes>)<br/>coro-split))<br/>deadargelim<br/>coro-cleanup<br/>globalopt<br/>globaldce<br/>elim-avail-extern<br/>rpo-function-attrs<br/>recompute-globalsaa<br/>function<eager-inv>(float2int<br/>lower-constant-intrinsics<br/>loop(loop-rotate<header-duplication;no-prepare-for-lto><br/>loop-deletion)<br/>loop-distribute<br/>inject-tli-mappings<br/>loop-vectorize<no-interleave-forced-only;no-vectorize-forced-only;><br/>loop-load-elim<br/>instcombine<max-iterations=1000;no-use-loop-info><br/>simplifycfg<bonus-inst-threshold=1;forward-switch-cond;switch-range-to-icmp;switch-to-lookup;no-keep-loops;hoist-common-insts;sink-common-insts;speculate-blocks;simplify-cond-branch><br/>slp-vectorizer<br/>vector-combine<br/>instcombine<max-iterations=1000;no-use-loop-info><br/>loop-unroll<O2><br/>transform-warning<br/>sroa<preserve-cfg><br/>instcombine<max-iterations=1000;no-use-loop-info><br/>loop-mssa(licm<allowspeculation>)<br/>alignment-from-assumptions<br/>loop-sink<br/>instsimplify<br/>div-rem-pairs<br/>tailcallelim<br/>simplifycfg<bonus-inst-threshold=1;no-forward-switch-cond;switch-range-to-icmp;no-switch-to-lookup;keep-loops;no-hoist-common-insts;no-sink-common-insts;speculate-blocks;simplify-cond-branch>)<br/>globaldce<br/>constmerge<br/>cg-profile<br/>rel-lookup-table-converter<br/>function(annotation-remarks)<br/>verify<br/>print |
|                                                              |                                                              |





### 1.2.4 LLVM 13 VS 17 -O0

使用的命令为：-O0 -mllvm -debug-pass=Structure

| LLVM 13.0.1                                                  | LLVM 17.0.1                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| -tti<br/>-targetlibinfo<br/>-targetpassconfig<br/>-machinemoduleinfo<br/>-collector-metadata<br/>-assumption-cache-tracker<br/>-profile-summary-info<br/>-machine-branch-prob<br/>-pre-isel-intrinsic-lowering<br/>-atomic-expand<br/>-gc-lowering<br/>-shadow-stack-gc-lowering<br/>-lower-constant-intrinsics<br/>-unreachableblockelim<br/>-expandvp<br/>-scalarize-masked-mem-intrin<br/>-expand-reductions<br/>-dwarfehprepare<br/>-safe-stack<br/>-stack-protector<br/>-domtree<br/>-basic-aa<br/>-aa<br/>-loops<br/>-postdomtree<br/>-branch-prob<br/>-lazy-branch-prob<br/>-lazy-block-freq<br/>-finalize-isel<br/>-localstackalloc<br/>-riscv-merge-base-offset<br/>-riscv-insert-vsetvli<br/>-phi-node-elimination<br/>-twoaddressinstruction<br/>-regallocfast<br/>-removeredundantdebugvalues<br/>-fixup-statepoint-caller-saved<br/>-lazy-machine-block-freq<br/>-machine-opt-remark-emitter<br/>-prologepilog<br/>-postrapseudos<br/>-gc-analysis<br/>-fentry-insert<br/>-xray-instrumentation<br/>-patchable-function<br/>-branch-relaxation<br/>-riscv-make-compressible<br/>-funclet-layout<br/>-stackmap-liveness<br/>-livedebugvalues<br/>-riscv-expand-pseudo<br/>-riscv-expand-atomic-pseudo<br/>-lazy-machine-block-freq<br/>-machine-opt-remark-emitter | -tti<br/>-targetlibinfo<br/>-targetpassconfig<br/>-machinemoduleinfo<br/>-collector-metadata<br/>-assumption-cache-tracker<br/>-profile-summary-info<br/>-machine-branch-prob<br/>-pre-isel-intrinsic-lowering<br/>-expand-large-div-rem<br/>-expand-large-fp-convert<br/>-atomic-expand<br/>-gc-lowering<br/>-shadow-stack-gc-lowering<br/>-lower-constant-intrinsics<br/>-unreachableblockelim<br/>-expandvp<br/>-scalarize-masked-mem-intrin<br/>-expand-reductions<br/>-dwarfehprepare<br/>-callbrprepare<br/>-safe-stack<br/>-stack-protector<br/>-debug-ata<br/>-riscv-isel<br/>-finalize-isel<br/>-localstackalloc<br/>-riscv-prera-expand-pseudo<br/>-riscv-insert-vsetvli<br/>-riscv-insert-read-write-csr<br/>-phi-node-elimination<br/>-twoaddressinstruction<br/>-regallocfast<br/>-removeredundantdebugvalues<br/>-fixup-statepoint-caller-saved<br/>-lazy-machine-block-freq<br/>-machine-opt-remark-emitter<br/>-prologepilog<br/>-postrapseudos<br/>-kcfi<br/>-gc-analysis<br/>-fentry-insert<br/>-xray-instrumentation<br/>-patchable-function<br/>-branch-relaxation<br/>-riscv-make-compressible<br/>-funclet-layout<br/>-stackmap-liveness<br/>-livedebugvalues<br/>-machine-sanmd<br/>-lazy-machine-block-freq<br/>-machine-opt-remark-emitter<br/>-stack-frame-layout<br/>-riscv-expand-pseudo<br/>-riscv-expand-atomic-pseudo<br/>-unpack-mi-bundles<br/>-lazy-machine-block-freq<br/>-machine-opt-remark-emitter |
|                                                              |                                                              |

LLVM 17.0.1结构化显示

```
Target Transform Information
Target Library Information
Target Pass Configuration
Machine Module Information
Create Garbage Collector Module Metadata
Assumption Cache Tracker
Profile summary info
Machine Branch Probability Analysis
  ModulePass Manager
    Pre-ISel Intrinsic Lowering
    FunctionPass Manager
      Expand large div/rem
      Expand large fp convert
      Expand Atomic instructions
      Lower Garbage Collection Instructions
      Shadow Stack GC Lowering
      Lower constant intrinsics
      Remove unreachable blocks from the CFG
      Expand vector predication intrinsics
      Scalarize Masked Memory Intrinsics
      Expand reduction intrinsics
      Exception handling preparation
      Prepare callbr
      Safe Stack instrumentation pass
      Insert stack protectors
      Assignment Tracking Analysis
      RISC-V DAG->DAG Pattern Instruction Selection
      Finalize ISel and expand pseudo-instructions
      Local Stack Slot Allocation
      RISC-V Pre-RA pseudo instruction expansion pass
      RISC-V Insert VSETVLI pass
      RISC-V Insert Read/Write CSR Pass
      Eliminate PHI nodes for register allocation
      Two-Address instruction pass
      Fast Register Allocator
      Remove Redundant DEBUG_VALUE analysis
      Fixup Statepoint Caller Saved
      Lazy Machine Block Frequency Analysis
      Machine Optimization Remark Emitter
      Prologue/Epilogue Insertion & Frame Finalization
      Post-RA pseudo instruction expansion pass
      Insert KCFI indirect call checks
      Analyze Machine Code For Garbage Collection
      Insert fentry calls
      Insert XRay ops
      Implement the 'patchable-function' attribute
      Branch relaxation pass
      RISC-V Make Compressible
      Contiguously Lay Out Funclets
      StackMap Liveness Analysis
      Live DEBUG_VALUE analysis
      Machine Sanitizer Binary Metadata
      Lazy Machine Block Frequency Analysis
      Machine Optimization Remark Emitter
      Stack Frame Layout Analysis
      RISC-V pseudo instruction expansion pass
      RISC-V atomic pseudo instruction expansion pass
      Unpack machine instruction bundles
      Lazy Machine Block Frequency Analysis
      Machine Optimization Remark Emitter
      RISC-V Assembly Printer
      Free MachineFunction
```



LLVM 13.0.1结构化显示

```
Target Transform Information
Target Library Information
Target Pass Configuration
Machine Module Information
Create Garbage Collector Module Metadata
Assumption Cache Tracker
Profile summary info
Machine Branch Probability Analysis
  ModulePass Manager
    Pre-ISel Intrinsic Lowering
    FunctionPass Manager
      Expand Atomic instructions
      Lower Garbage Collection Instructions
      Shadow Stack GC Lowering
      Lower constant intrinsics
      Remove unreachable blocks from the CFG
      Expand vector predication intrinsics
      Scalarize Masked Memory Intrinsics
      Expand reduction intrinsics
      Exception handling preparation
      Safe Stack instrumentation pass
      Insert stack protectors
      Dominator Tree Construction
      Basic Alias Analysis (stateless AA impl)
      Function Alias Analysis Results
      Natural Loop Information
      Post-Dominator Tree Construction
      Branch Probability Analysis
      Lazy Branch Probability Analysis
      Lazy Block Frequency Analysis
      RISCV DAG->DAG Pattern Instruction Selection
      Finalize ISel and expand pseudo-instructions
      Local Stack Slot Allocation
      RISCV Merge Base Offset
      RISCV Insert VSETVLI pass
      Eliminate PHI nodes for register allocation
      Two-Address instruction pass
      Fast Register Allocator
      Remove Redundant DEBUG_VALUE analysis
      Fixup Statepoint Caller Saved
      Lazy Machine Block Frequency Analysis
      Machine Optimization Remark Emitter
      Prologue/Epilogue Insertion & Frame Finalization
      Post-RA pseudo instruction expansion pass
      Analyze Machine Code For Garbage Collection
      Insert fentry calls
      Insert XRay ops
      Implement the 'patchable-function' attribute
      Branch relaxation pass
      RISCV Make Compressible
      Contiguously Lay Out Funclets
      StackMap Liveness Analysis
      Live DEBUG_VALUE analysis
      RISCV pseudo instruction expansion pass
      RISCV atomic pseudo instruction expansion pass
      Lazy Machine Block Frequency Analysis
      Machine Optimization Remark Emitter
      RISCV Assembly Printer
      Free MachineFunction
```



### 1.2.5 LLVM 13 VS 17 -O1

使用的命令为：-O1 -mllvm -debug-pass=Structure

| LLVM 13.0.1                                                  | LLVM 17.0.1                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| -tti<br/>-targetlibinfo<br/>-assumption-cache-tracker<br/>-targetpassconfig<br/>-machinemoduleinfo<br/>-tbaa<br/>-scoped-noalias-aa<br/>-profile-summary-info<br/>-collector-metadata<br/>-machine-branch-prob<br/>-domtree<br/>-basic-aa<br/>-aa<br/>-objc-arc-contract<br/>-pre-isel-intrinsic-lowering<br/>-atomic-expand<br/>-domtree<br/>-basic-aa<br/>-loops<br/>-loop-simplify<br/>-scalar-evolution<br/>-canon-freeze<br/>-iv-users<br/>-loop-reduce<br/>-basic-aa<br/>-aa<br/>-mergeicmps<br/>-loops<br/>-lazy-branch-prob<br/>-lazy-block-freq<br/>-expandmemcmp<br/>-gc-lowering<br/>-shadow-stack-gc-lowering<br/>-lower-constant-intrinsics<br/>-unreachableblockelim<br/>-loops<br/>-postdomtree<br/>-branch-prob<br/>-block-freq<br/>-consthoist<br/>-replace-with-veclib<br/>-partially-inline-libcalls<br/>-expandvp<br/>-scalarize-masked-mem-intrin<br/>-expand-reductions<br/>-loops<br/>-codegenprepare<br/>-domtree<br/>-dwarfehprepare<br/>-safe-stack<br/>-stack-protector<br/>-basic-aa<br/>-aa<br/>-loops<br/>-postdomtree<br/>-branch-prob<br/>-lazy-branch-prob<br/>-lazy-block-freq<br/>-finalize-isel<br/>-lazy-machine-block-freq<br/>-early-tailduplication<br/>-opt-phis<br/>-slotindexes<br/>-stack-coloring<br/>-localstackalloc<br/>-dead-mi-elimination<br/>-machinedomtree<br/>-machine-loops<br/>-machine-block-freq<br/>-early-machinelicm<br/>-machinedomtree<br/>-machine-block-freq<br/>-machine-cse<br/>-machinepostdomtree<br/>-machine-sink<br/>-peephole-opt<br/>-dead-mi-elimination<br/>-riscv-merge-base-offset<br/>-riscv-insert-vsetvli<br/>-detect-dead-lanes<br/>-processimpdefs<br/>-unreachable-mbb-elimination<br/>-livevars<br/>-machinedomtree<br/>-machine-loops<br/>-phi-node-elimination<br/>-twoaddressinstruction<br/>-slotindexes<br/>-liveintervals<br/>-simple-register-coalescing<br/>-rename-independent-subregs<br/>-machine-scheduler<br/>-machine-block-freq<br/>-livedebugvars<br/>-livestacks<br/>-virtregmap<br/>-liveregmatrix<br/>-edge-bundles<br/>-spill-code-placement<br/>-lazy-machine-block-freq<br/>-machine-opt-remark-emitter<br/>-greedy<br/>-virtregrewriter<br/>-stack-slot-coloring<br/>-machine-cp<br/>-machinelicm<br/>-removeredundantdebugvalues<br/>-fixup-statepoint-caller-saved<br/>-postra-machine-sink<br/>-machine-block-freq<br/>-machinedomtree<br/>-machinepostdomtree<br/>-lazy-machine-block-freq<br/>-machine-opt-remark-emitter<br/>-shrink-wrap<br/>-prologepilog<br/>-branch-folder<br/>-lazy-machine-block-freq<br/>-tailduplication<br/>-machine-cp<br/>-postrapseudos<br/>-machinedomtree<br/>-machine-loops<br/>-post-RA-sched<br/>-gc-analysis<br/>-machine-block-freq<br/>-machinepostdomtree<br/>-block-placement<br/>-fentry-insert<br/>-xray-instrumentation<br/>-patchable-function<br/>-branch-relaxation<br/>-riscv-make-compressible<br/>-funclet-layout<br/>-stackmap-liveness<br/>-livedebugvalues<br/>-riscv-expand-pseudo<br/>-riscv-expand-atomic-pseudo<br/>-lazy-machine-block-freq<br/>-machine-opt-remark-emitter | -tti<br/>-targetlibinfo<br/>-assumption-cache-tracker<br/>-targetpassconfig<br/>-machinemoduleinfo<br/>-tbaa<br/>-scoped-noalias-aa<br/>-profile-summary-info<br/>-collector-metadata<br/>-machine-branch-prob<br/>-regalloc-evict<br/>-regalloc-priority<br/>-domtree<br/>-basic-aa<br/>-aa<br/>-objc-arc-contract<br/>-pre-isel-intrinsic-lowering<br/>-expand-large-div-rem<br/>-expand-large-fp-convert<br/>-atomic-expand<br/>-domtree<br/>-loops<br/>-riscv-gather-scatter-lowering<br/>-interleaved-access<br/>-riscv-codegenprepare<br/>-basic-aa<br/>-loop-simplify<br/>-scalar-evolution<br/>-canon-freeze<br/>-iv-users<br/>-loop-reduce<br/>-basic-aa<br/>-aa<br/>-mergeicmps<br/>-loops<br/>-lazy-branch-prob<br/>-lazy-block-freq<br/>-expandmemcmp<br/>-gc-lowering<br/>-shadow-stack-gc-lowering<br/>-lower-constant-intrinsics<br/>-unreachableblockelim<br/>-loops<br/>-postdomtree<br/>-branch-prob<br/>-block-freq<br/>-consthoist<br/>-replace-with-veclib<br/>-partially-inline-libcalls<br/>-expandvp<br/>-scalarize-masked-mem-intrin<br/>-expand-reductions<br/>-loops<br/>-tlshoist<br/>-codegenprepare<br/>-domtree<br/>-dwarfehprepare<br/>-barrier<br/>-callbrprepare<br/>-safe-stack<br/>-stack-protector<br/>-domtree<br/>-basic-aa<br/>-aa<br/>-loops<br/>-postdomtree<br/>-branch-prob<br/>-debug-ata<br/>-lazy-branch-prob<br/>-lazy-block-freq<br/>-riscv-isel<br/>-finalize-isel<br/>-lazy-machine-block-freq<br/>-early-tailduplication<br/>-opt-phis<br/>-slotindexes<br/>-stack-coloring<br/>-localstackalloc<br/>-dead-mi-elimination<br/>-machinedomtree<br/>-machine-loops<br/>-machine-block-freq<br/>-early-machinelicm<br/>-machinedomtree<br/>-machine-block-freq<br/>-machine-cse<br/>-machinepostdomtree<br/>-machine-cycles<br/>-machine-sink<br/>-peephole-opt<br/>-dead-mi-elimination<br/>-machine-trace-metrics<br/>-lazy-machine-block-freq<br/>-machine-combiner<br/>-riscv-prera-expand-pseudo<br/>-riscv-merge-base-offset<br/>-riscv-insert-vsetvli<br/>-riscv-insert-read-write-csr<br/>-detect-dead-lanes<br/>-riscv-init-undef<br/>-processimpdefs<br/>-unreachable-mbb-elimination<br/>-livevars<br/>-phi-node-elimination<br/>-twoaddressinstruction<br/>-machinedomtree<br/>-slotindexes<br/>-liveintervals<br/>-register-coalescer<br/>-rename-independent-subregs<br/>-machine-scheduler<br/>-machine-block-freq<br/>-livedebugvars<br/>-livestacks<br/>-virtregmap<br/>-liveregmatrix<br/>-edge-bundles<br/>-spill-code-placement<br/>-lazy-machine-block-freq<br/>-machine-opt-remark-emitter<br/>-greedy<br/>-virtregrewriter<br/>-regallocscoringpass<br/>-stack-slot-coloring<br/>-machine-cp<br/>-machinelicm<br/>-riscv-copyelim<br/>-removeredundantdebugvalues<br/>-fixup-statepoint-caller-saved<br/>-postra-machine-sink<br/>-machinedomtree<br/>-machine-loops<br/>-machine-block-freq<br/>-machinepostdomtree<br/>-lazy-machine-block-freq<br/>-machine-opt-remark-emitter<br/>-shrink-wrap<br/>-prologepilog<br/>-machine-latecleanup<br/>-branch-folder<br/>-lazy-machine-block-freq<br/>-tailduplication<br/>-machine-cp<br/>-postrapseudos<br/>-kcfi<br/>-machinedomtree<br/>-machine-loops<br/>-post-RA-sched<br/>-gc-analysis<br/>-machine-block-freq<br/>-machinepostdomtree<br/>-block-placement<br/>-fentry-insert<br/>-xray-instrumentation<br/>-patchable-function<br/>-branch-relaxation<br/>-riscv-make-compressible<br/>-funclet-layout<br/>-stackmap-liveness<br/>-livedebugvalues<br/>-machine-sanmd<br/>-machine-outliner<br/>-lazy-machine-block-freq<br/>-machine-opt-remark-emitter<br/>-stack-frame-layout<br/>-riscv-move-merge<br/>-riscv-push-pop-opt<br/>-riscv-expand-pseudo<br/>-riscv-expand-atomic-pseudo<br/>-unpack-mi-bundles<br/>-lazy-machine-block-freq<br/>-machine-opt-remark-emitter |
|                                                              |                                                              |

LLVM 17.0.1结构化显示

```
Target Transform Information
Target Library Information
Assumption Cache Tracker
Target Pass Configuration
Machine Module Information
Type-Based Alias Analysis
Scoped NoAlias Alias Analysis
Profile summary info
Create Garbage Collector Module Metadata
Machine Branch Probability Analysis
Default Regalloc Eviction Advisor
Default Regalloc Priority Advisor
  ModulePass Manager
    FunctionPass Manager
      Dominator Tree Construction
      Basic Alias Analysis (stateless AA impl)
      Function Alias Analysis Results
      ObjC ARC contraction
    Pre-ISel Intrinsic Lowering
    FunctionPass Manager
      Expand large div/rem
      Expand large fp convert
      Expand Atomic instructions
      Dominator Tree Construction
      Natural Loop Information
      RISC-V gather/scatter lowering
      Interleaved Access Pass
      RISC-V CodeGenPrepare
      Basic Alias Analysis (stateless AA impl)
      Canonicalize natural loops
      Scalar Evolution Analysis
      Loop Pass Manager
        Canonicalize Freeze Instructions in Loops
        Induction Variable Users
        Loop Strength Reduction
      Basic Alias Analysis (stateless AA impl)
      Function Alias Analysis Results
      Merge contiguous icmps into a memcmp
      Natural Loop Information
      Lazy Branch Probability Analysis
      Lazy Block Frequency Analysis
      Expand memcmp() to load/stores
      Lower Garbage Collection Instructions
      Shadow Stack GC Lowering
      Lower constant intrinsics
      Remove unreachable blocks from the CFG
      Natural Loop Information
      Post-Dominator Tree Construction
      Branch Probability Analysis
      Block Frequency Analysis
      Constant Hoisting
      Replace intrinsics with calls to vector library
      Partially inline calls to library functions
      Expand vector predication intrinsics
      Scalarize Masked Memory Intrinsics
      Expand reduction intrinsics
      Natural Loop Information
      TLS Variable Hoist
      CodeGen Prepare
      Dominator Tree Construction
      Exception handling preparation
    A No-Op Barrier Pass
    FunctionPass Manager
      Prepare callbr
      Safe Stack instrumentation pass
      Insert stack protectors
      Dominator Tree Construction
      Basic Alias Analysis (stateless AA impl)
      Function Alias Analysis Results
      Natural Loop Information
      Post-Dominator Tree Construction
      Branch Probability Analysis
      Assignment Tracking Analysis
      Lazy Branch Probability Analysis
      Lazy Block Frequency Analysis
      RISC-V DAG->DAG Pattern Instruction Selection
      Finalize ISel and expand pseudo-instructions
      Lazy Machine Block Frequency Analysis
      Early Tail Duplication
      Optimize machine instruction PHIs
      Slot index numbering
      Merge disjoint stack slots
      Local Stack Slot Allocation
      Remove dead machine instructions
      MachineDominator Tree Construction
      Machine Natural Loop Construction
      Machine Block Frequency Analysis
      Early Machine Loop Invariant Code Motion
      MachineDominator Tree Construction
      Machine Block Frequency Analysis
      Machine Common Subexpression Elimination
      MachinePostDominator Tree Construction
      Machine Cycle Info Analysis
      Machine code sinking
      Peephole Optimizations
      Remove dead machine instructions
      Machine Trace Metrics
      Lazy Machine Block Frequency Analysis
      Machine InstCombiner
      RISC-V Pre-RA pseudo instruction expansion pass
      RISC-V Merge Base Offset
      RISC-V Insert VSETVLI pass
      RISC-V Insert Read/Write CSR Pass
      Detect Dead Lanes
      RISC-V init undef pass
      Process Implicit Definitions
      Remove unreachable machine basic blocks
      Live Variable Analysis
      Eliminate PHI nodes for register allocation
      Two-Address instruction pass
      MachineDominator Tree Construction
      Slot index numbering
      Live Interval Analysis
      Register Coalescer
      Rename Disconnected Subregister Components
      Machine Instruction Scheduler
      Machine Block Frequency Analysis
      Debug Variable Analysis
      Live Stack Slot Analysis
      Virtual Register Map
      Live Register Matrix
      Bundle Machine CFG Edges
      Spill Code Placement Analysis
      Lazy Machine Block Frequency Analysis
      Machine Optimization Remark Emitter
      Greedy Register Allocator
      Virtual Register Rewriter
      Register Allocation Pass Scoring
      Stack Slot Coloring
      Machine Copy Propagation Pass
      Machine Loop Invariant Code Motion
      RISC-V Redundant Copy Elimination
      Remove Redundant DEBUG_VALUE analysis
      Fixup Statepoint Caller Saved
      PostRA Machine Sink
      MachineDominator Tree Construction
      Machine Natural Loop Construction
      Machine Block Frequency Analysis
      MachinePostDominator Tree Construction
      Lazy Machine Block Frequency Analysis
      Machine Optimization Remark Emitter
      Shrink Wrapping analysis
      Prologue/Epilogue Insertion & Frame Finalization
      Machine Late Instructions Cleanup Pass
      Control Flow Optimizer
      Lazy Machine Block Frequency Analysis
      Tail Duplication
      Machine Copy Propagation Pass
      Post-RA pseudo instruction expansion pass
      Insert KCFI indirect call checks
      MachineDominator Tree Construction
      Machine Natural Loop Construction
      Post RA top-down list latency scheduler
      Analyze Machine Code For Garbage Collection
      Machine Block Frequency Analysis
      MachinePostDominator Tree Construction
      Branch Probability Basic Block Placement
      Insert fentry calls
      Insert XRay ops
      Implement the 'patchable-function' attribute
      Branch relaxation pass
      RISC-V Make Compressible
      Contiguously Lay Out Funclets
      StackMap Liveness Analysis
      Live DEBUG_VALUE analysis
      Machine Sanitizer Binary Metadata
    Machine Outliner
    FunctionPass Manager
      Lazy Machine Block Frequency Analysis
      Machine Optimization Remark Emitter
      Stack Frame Layout Analysis
      RISC-V Zcmp move merging pass
      RISC-V Zcmp Push/Pop optimization pass
      RISC-V pseudo instruction expansion pass
      RISC-V atomic pseudo instruction expansion pass
      Unpack machine instruction bundles
      Lazy Machine Block Frequency Analysis
      Machine Optimization Remark Emitter
      RISC-V Assembly Printer
      Free MachineFunction
```



LLVM 13.0.1结构化显示

```
Target Transform Information
Target Library Information
Assumption Cache Tracker
Target Pass Configuration
Machine Module Information
Type-Based Alias Analysis
Scoped NoAlias Alias Analysis
Profile summary info
Create Garbage Collector Module Metadata
Machine Branch Probability Analysis
  ModulePass Manager
    FunctionPass Manager
      Dominator Tree Construction
      Basic Alias Analysis (stateless AA impl)
      Function Alias Analysis Results
      ObjC ARC contraction
    Pre-ISel Intrinsic Lowering
    FunctionPass Manager
      Expand Atomic instructions
      Dominator Tree Construction
      Basic Alias Analysis (stateless AA impl)
      Natural Loop Information
      Canonicalize natural loops
      Scalar Evolution Analysis
      Loop Pass Manager
        Canonicalize Freeze Instructions in Loops
        Induction Variable Users
        Loop Strength Reduction
      Basic Alias Analysis (stateless AA impl)
      Function Alias Analysis Results
      Merge contiguous icmps into a memcmp
      Natural Loop Information
      Lazy Branch Probability Analysis
      Lazy Block Frequency Analysis
      Expand memcmp() to load/stores
      Lower Garbage Collection Instructions
      Shadow Stack GC Lowering
      Lower constant intrinsics
      Remove unreachable blocks from the CFG
      Natural Loop Information
      Post-Dominator Tree Construction
      Branch Probability Analysis
      Block Frequency Analysis
      Constant Hoisting
      Replace intrinsics with calls to vector library
      Partially inline calls to library functions
      Expand vector predication intrinsics
      Scalarize Masked Memory Intrinsics
      Expand reduction intrinsics
      Natural Loop Information
      CodeGen Prepare
      Dominator Tree Construction
      Exception handling preparation
      Safe Stack instrumentation pass
      Insert stack protectors
      Basic Alias Analysis (stateless AA impl)
      Function Alias Analysis Results
      Natural Loop Information
      Post-Dominator Tree Construction
      Branch Probability Analysis
      Lazy Branch Probability Analysis
      Lazy Block Frequency Analysis
      RISCV DAG->DAG Pattern Instruction Selection
      Finalize ISel and expand pseudo-instructions
      Lazy Machine Block Frequency Analysis
      Early Tail Duplication
      Optimize machine instruction PHIs
      Slot index numbering
      Merge disjoint stack slots
      Local Stack Slot Allocation
      Remove dead machine instructions
      MachineDominator Tree Construction
      Machine Natural Loop Construction
      Machine Block Frequency Analysis
      Early Machine Loop Invariant Code Motion
      MachineDominator Tree Construction
      Machine Block Frequency Analysis
      Machine Common Subexpression Elimination
      MachinePostDominator Tree Construction
      Machine code sinking
      Peephole Optimizations
      Remove dead machine instructions
      RISCV Merge Base Offset
      RISCV Insert VSETVLI pass
      Detect Dead Lanes
      Process Implicit Definitions
      Remove unreachable machine basic blocks
      Live Variable Analysis
      MachineDominator Tree Construction
      Machine Natural Loop Construction
      Eliminate PHI nodes for register allocation
      Two-Address instruction pass
      Slot index numbering
      Live Interval Analysis
      Simple Register Coalescing
      Rename Disconnected Subregister Components
      Machine Instruction Scheduler
      Machine Block Frequency Analysis
      Debug Variable Analysis
      Live Stack Slot Analysis
      Virtual Register Map
      Live Register Matrix
      Bundle Machine CFG Edges
      Spill Code Placement Analysis
      Lazy Machine Block Frequency Analysis
      Machine Optimization Remark Emitter
      Greedy Register Allocator
      Virtual Register Rewriter
      Stack Slot Coloring
      Machine Copy Propagation Pass
      Machine Loop Invariant Code Motion
      Remove Redundant DEBUG_VALUE analysis
      Fixup Statepoint Caller Saved
      PostRA Machine Sink
      Machine Block Frequency Analysis
      MachineDominator Tree Construction
      MachinePostDominator Tree Construction
      Lazy Machine Block Frequency Analysis
      Machine Optimization Remark Emitter
      Shrink Wrapping analysis
      Prologue/Epilogue Insertion & Frame Finalization
      Control Flow Optimizer
      Lazy Machine Block Frequency Analysis
      Tail Duplication
      Machine Copy Propagation Pass
      Post-RA pseudo instruction expansion pass
      MachineDominator Tree Construction
      Machine Natural Loop Construction
      Post RA top-down list latency scheduler
      Analyze Machine Code For Garbage Collection
      Machine Block Frequency Analysis
      MachinePostDominator Tree Construction
      Branch Probability Basic Block Placement
      Insert fentry calls
      Insert XRay ops
      Implement the 'patchable-function' attribute
      Branch relaxation pass
      RISCV Make Compressible
      Contiguously Lay Out Funclets
      StackMap Liveness Analysis
      Live DEBUG_VALUE analysis
      RISCV pseudo instruction expansion pass
      RISCV atomic pseudo instruction expansion pass
      Lazy Machine Block Frequency Analysis
      Machine Optimization Remark Emitter
      RISCV Assembly Printer
      Free MachineFunction
```



### 1.2.6 LLVM 13 VS 17 -O2



| LLVM 13.0.1                                                  | LLVM 17.0.1                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| -tti<br/>-targetlibinfo<br/>-assumption-cache-tracker<br/>-targetpassconfig<br/>-machinemoduleinfo<br/>-tbaa<br/>-scoped-noalias-aa<br/>-profile-summary-info<br/>-collector-metadata<br/>-machine-branch-prob<br/>-domtree<br/>-basic-aa<br/>-aa<br/>-objc-arc-contract<br/>-pre-isel-intrinsic-lowering<br/>-atomic-expand<br/>-domtree<br/>-basic-aa<br/>-loops<br/>-loop-simplify<br/>-scalar-evolution<br/>-canon-freeze<br/>-iv-users<br/>-loop-reduce<br/>-basic-aa<br/>-aa<br/>-mergeicmps<br/>-loops<br/>-lazy-branch-prob<br/>-lazy-block-freq<br/>-expandmemcmp<br/>-gc-lowering<br/>-shadow-stack-gc-lowering<br/>-lower-constant-intrinsics<br/>-unreachableblockelim<br/>-loops<br/>-postdomtree<br/>-branch-prob<br/>-block-freq<br/>-consthoist<br/>-replace-with-veclib<br/>-partially-inline-libcalls<br/>-expandvp<br/>-scalarize-masked-mem-intrin<br/>-expand-reductions<br/>-loops<br/>-codegenprepare<br/>-domtree<br/>-dwarfehprepare<br/>-safe-stack<br/>-stack-protector<br/>-basic-aa<br/>-aa<br/>-loops<br/>-postdomtree<br/>-branch-prob<br/>-lazy-branch-prob<br/>-lazy-block-freq<br/>-finalize-isel<br/>-lazy-machine-block-freq<br/>-early-tailduplication<br/>-opt-phis<br/>-slotindexes<br/>-stack-coloring<br/>-localstackalloc<br/>-dead-mi-elimination<br/>-machinedomtree<br/>-machine-loops<br/>-machine-block-freq<br/>-early-machinelicm<br/>-machinedomtree<br/>-machine-block-freq<br/>-machine-cse<br/>-machinepostdomtree<br/>-machine-sink<br/>-peephole-opt<br/>-dead-mi-elimination<br/>-riscv-merge-base-offset<br/>-riscv-insert-vsetvli<br/>-detect-dead-lanes<br/>-processimpdefs<br/>-unreachable-mbb-elimination<br/>-livevars<br/>-machinedomtree<br/>-machine-loops<br/>-phi-node-elimination<br/>-twoaddressinstruction<br/>-slotindexes<br/>-liveintervals<br/>-simple-register-coalescing<br/>-rename-independent-subregs<br/>-machine-scheduler<br/>-machine-block-freq<br/>-livedebugvars<br/>-livestacks<br/>-virtregmap<br/>-liveregmatrix<br/>-edge-bundles<br/>-spill-code-placement<br/>-lazy-machine-block-freq<br/>-machine-opt-remark-emitter<br/>-greedy<br/>-virtregrewriter<br/>-stack-slot-coloring<br/>-machine-cp<br/>-machinelicm<br/>-removeredundantdebugvalues<br/>-fixup-statepoint-caller-saved<br/>-postra-machine-sink<br/>-machine-block-freq<br/>-machinedomtree<br/>-machinepostdomtree<br/>-lazy-machine-block-freq<br/>-machine-opt-remark-emitter<br/>-shrink-wrap<br/>-prologepilog<br/>-branch-folder<br/>-lazy-machine-block-freq<br/>-tailduplication<br/>-machine-cp<br/>-postrapseudos<br/>-machinedomtree<br/>-machine-loops<br/>-post-RA-sched<br/>-gc-analysis<br/>-machine-block-freq<br/>-machinepostdomtree<br/>-block-placement<br/>-fentry-insert<br/>-xray-instrumentation<br/>-patchable-function<br/>-branch-relaxation<br/>-riscv-make-compressible<br/>-funclet-layout<br/>-stackmap-liveness<br/>-livedebugvalues<br/>-riscv-expand-pseudo<br/>-riscv-expand-atomic-pseudo<br/>-lazy-machine-block-freq<br/>-machine-opt-remark-emitter | -tti<br/>-targetlibinfo<br/>-assumption-cache-tracker<br/>-targetpassconfig<br/>-machinemoduleinfo<br/>-tbaa<br/>-scoped-noalias-aa<br/>-profile-summary-info<br/>-collector-metadata<br/>-machine-branch-prob<br/>-regalloc-evict<br/>-regalloc-priority<br/>-domtree<br/>-basic-aa<br/>-aa<br/>-objc-arc-contract<br/>-pre-isel-intrinsic-lowering<br/>-expand-large-div-rem<br/>-expand-large-fp-convert<br/>-atomic-expand<br/>-domtree<br/>-loops<br/>-riscv-gather-scatter-lowering<br/>-interleaved-access<br/>-riscv-codegenprepare<br/>-basic-aa<br/>-loop-simplify<br/>-scalar-evolution<br/>-canon-freeze<br/>-iv-users<br/>-loop-reduce<br/>-basic-aa<br/>-aa<br/>-mergeicmps<br/>-loops<br/>-lazy-branch-prob<br/>-lazy-block-freq<br/>-expandmemcmp<br/>-gc-lowering<br/>-shadow-stack-gc-lowering<br/>-lower-constant-intrinsics<br/>-unreachableblockelim<br/>-loops<br/>-postdomtree<br/>-branch-prob<br/>-block-freq<br/>-consthoist<br/>-replace-with-veclib<br/>-partially-inline-libcalls<br/>-expandvp<br/>-scalarize-masked-mem-intrin<br/>-expand-reductions<br/>-loops<br/>-tlshoist<br/>-codegenprepare<br/>-domtree<br/>-dwarfehprepare<br/>-barrier<br/>-callbrprepare<br/>-safe-stack<br/>-stack-protector<br/>-domtree<br/>-basic-aa<br/>-aa<br/>-loops<br/>-postdomtree<br/>-branch-prob<br/>-debug-ata<br/>-lazy-branch-prob<br/>-lazy-block-freq<br/>-riscv-isel<br/>-finalize-isel<br/>-lazy-machine-block-freq<br/>-early-tailduplication<br/>-opt-phis<br/>-slotindexes<br/>-stack-coloring<br/>-localstackalloc<br/>-dead-mi-elimination<br/>-machinedomtree<br/>-machine-loops<br/>-machine-block-freq<br/>-early-machinelicm<br/>-machinedomtree<br/>-machine-block-freq<br/>-machine-cse<br/>-machinepostdomtree<br/>-machine-cycles<br/>-machine-sink<br/>-peephole-opt<br/>-dead-mi-elimination<br/>-machine-trace-metrics<br/>-lazy-machine-block-freq<br/>-machine-combiner<br/>-riscv-prera-expand-pseudo<br/>-riscv-merge-base-offset<br/>-riscv-insert-vsetvli<br/>-riscv-insert-read-write-csr<br/>-detect-dead-lanes<br/>-riscv-init-undef<br/>-processimpdefs<br/>-unreachable-mbb-elimination<br/>-livevars<br/>-phi-node-elimination<br/>-twoaddressinstruction<br/>-machinedomtree<br/>-slotindexes<br/>-liveintervals<br/>-register-coalescer<br/>-rename-independent-subregs<br/>-machine-scheduler<br/>-machine-block-freq<br/>-livedebugvars<br/>-livestacks<br/>-virtregmap<br/>-liveregmatrix<br/>-edge-bundles<br/>-spill-code-placement<br/>-lazy-machine-block-freq<br/>-machine-opt-remark-emitter<br/>-greedy<br/>-virtregrewriter<br/>-regallocscoringpass<br/>-stack-slot-coloring<br/>-machine-cp<br/>-machinelicm<br/>-riscv-copyelim<br/>-removeredundantdebugvalues<br/>-fixup-statepoint-caller-saved<br/>-postra-machine-sink<br/>-machinedomtree<br/>-machine-loops<br/>-machine-block-freq<br/>-machinepostdomtree<br/>-lazy-machine-block-freq<br/>-machine-opt-remark-emitter<br/>-shrink-wrap<br/>-prologepilog<br/>-machine-latecleanup<br/>-branch-folder<br/>-lazy-machine-block-freq<br/>-tailduplication<br/>-machine-cp<br/>-postrapseudos<br/>-kcfi<br/>-machinedomtree<br/>-machine-loops<br/>-post-RA-sched<br/>-gc-analysis<br/>-machine-block-freq<br/>-machinepostdomtree<br/>-block-placement<br/>-fentry-insert<br/>-xray-instrumentation<br/>-patchable-function<br/>-branch-relaxation<br/>-riscv-make-compressible<br/>-machine-cp<br/>-funclet-layout<br/>-stackmap-liveness<br/>-livedebugvalues<br/>-machine-sanmd<br/>-machine-outliner<br/>-lazy-machine-block-freq<br/>-machine-opt-remark-emitter<br/>-stack-frame-layout<br/>-riscv-move-merge<br/>-riscv-push-pop-opt<br/>-riscv-expand-pseudo<br/>-riscv-expand-atomic-pseudo<br/>-unpack-mi-bundles<br/>-lazy-machine-block-freq<br/>-machine-opt-remark-emitter |
|                                                              |                                                              |

LLVM 17.0.1

```
Target Transform Information
Target Library Information
Assumption Cache Tracker
Target Pass Configuration
Machine Module Information
Type-Based Alias Analysis
Scoped NoAlias Alias Analysis
Profile summary info
Create Garbage Collector Module Metadata
Machine Branch Probability Analysis
Default Regalloc Eviction Advisor
Default Regalloc Priority Advisor
  ModulePass Manager
    FunctionPass Manager
      Dominator Tree Construction
      Basic Alias Analysis (stateless AA impl)
      Function Alias Analysis Results
      ObjC ARC contraction
    Pre-ISel Intrinsic Lowering
    FunctionPass Manager
      Expand large div/rem
      Expand large fp convert
      Expand Atomic instructions
      Dominator Tree Construction
      Natural Loop Information
      RISC-V gather/scatter lowering
      Interleaved Access Pass
      RISC-V CodeGenPrepare
      Basic Alias Analysis (stateless AA impl)
      Canonicalize natural loops
      Scalar Evolution Analysis
      Loop Pass Manager
        Canonicalize Freeze Instructions in Loops
        Induction Variable Users
        Loop Strength Reduction
      Basic Alias Analysis (stateless AA impl)
      Function Alias Analysis Results
      Merge contiguous icmps into a memcmp
      Natural Loop Information
      Lazy Branch Probability Analysis
      Lazy Block Frequency Analysis
      Expand memcmp() to load/stores
      Lower Garbage Collection Instructions
      Shadow Stack GC Lowering
      Lower constant intrinsics
      Remove unreachable blocks from the CFG
      Natural Loop Information
      Post-Dominator Tree Construction
      Branch Probability Analysis
      Block Frequency Analysis
      Constant Hoisting
      Replace intrinsics with calls to vector library
      Partially inline calls to library functions
      Expand vector predication intrinsics
      Scalarize Masked Memory Intrinsics
      Expand reduction intrinsics
      Natural Loop Information
      TLS Variable Hoist
      CodeGen Prepare
      Dominator Tree Construction
      Exception handling preparation
    A No-Op Barrier Pass
    FunctionPass Manager
      Prepare callbr
      Safe Stack instrumentation pass
      Insert stack protectors
      Dominator Tree Construction
      Basic Alias Analysis (stateless AA impl)
      Function Alias Analysis Results
      Natural Loop Information
      Post-Dominator Tree Construction
      Branch Probability Analysis
      Assignment Tracking Analysis
      Lazy Branch Probability Analysis
      Lazy Block Frequency Analysis
      RISC-V DAG->DAG Pattern Instruction Selection
      Finalize ISel and expand pseudo-instructions
      Lazy Machine Block Frequency Analysis
      Early Tail Duplication
      Optimize machine instruction PHIs
      Slot index numbering
      Merge disjoint stack slots
      Local Stack Slot Allocation
      Remove dead machine instructions
      MachineDominator Tree Construction
      Machine Natural Loop Construction
      Machine Block Frequency Analysis
      Early Machine Loop Invariant Code Motion
      MachineDominator Tree Construction
      Machine Block Frequency Analysis
      Machine Common Subexpression Elimination
      MachinePostDominator Tree Construction
      Machine Cycle Info Analysis
      Machine code sinking
      Peephole Optimizations
      Remove dead machine instructions
      Machine Trace Metrics
      Lazy Machine Block Frequency Analysis
      Machine InstCombiner
      RISC-V Pre-RA pseudo instruction expansion pass
      RISC-V Merge Base Offset
      RISC-V Insert VSETVLI pass
      RISC-V Insert Read/Write CSR Pass
      Detect Dead Lanes
      RISC-V init undef pass
      Process Implicit Definitions
      Remove unreachable machine basic blocks
      Live Variable Analysis
      Eliminate PHI nodes for register allocation
      Two-Address instruction pass
      MachineDominator Tree Construction
      Slot index numbering
      Live Interval Analysis
      Register Coalescer
      Rename Disconnected Subregister Components
      Machine Instruction Scheduler
      Machine Block Frequency Analysis
      Debug Variable Analysis
      Live Stack Slot Analysis
      Virtual Register Map
      Live Register Matrix
      Bundle Machine CFG Edges
      Spill Code Placement Analysis
      Lazy Machine Block Frequency Analysis
      Machine Optimization Remark Emitter
      Greedy Register Allocator
      Virtual Register Rewriter
      Register Allocation Pass Scoring
      Stack Slot Coloring
      Machine Copy Propagation Pass
      Machine Loop Invariant Code Motion
      RISC-V Redundant Copy Elimination
      Remove Redundant DEBUG_VALUE analysis
      Fixup Statepoint Caller Saved
      PostRA Machine Sink
      MachineDominator Tree Construction
      Machine Natural Loop Construction
      Machine Block Frequency Analysis
      MachinePostDominator Tree Construction
      Lazy Machine Block Frequency Analysis
      Machine Optimization Remark Emitter
      Shrink Wrapping analysis
      Prologue/Epilogue Insertion & Frame Finalization
      Machine Late Instructions Cleanup Pass
      Control Flow Optimizer
      Lazy Machine Block Frequency Analysis
      Tail Duplication
      Machine Copy Propagation Pass
      Post-RA pseudo instruction expansion pass
      Insert KCFI indirect call checks
      MachineDominator Tree Construction
      Machine Natural Loop Construction
      Post RA top-down list latency scheduler
      Analyze Machine Code For Garbage Collection
      Machine Block Frequency Analysis
      MachinePostDominator Tree Construction
      Branch Probability Basic Block Placement
      Insert fentry calls
      Insert XRay ops
      Implement the 'patchable-function' attribute
      Branch relaxation pass
      RISC-V Make Compressible
      Machine Copy Propagation Pass
      Contiguously Lay Out Funclets
      StackMap Liveness Analysis
      Live DEBUG_VALUE analysis
      Machine Sanitizer Binary Metadata
    Machine Outliner
    FunctionPass Manager
      Lazy Machine Block Frequency Analysis
      Machine Optimization Remark Emitter
      Stack Frame Layout Analysis
      RISC-V Zcmp move merging pass
      RISC-V Zcmp Push/Pop optimization pass
      RISC-V pseudo instruction expansion pass
      RISC-V atomic pseudo instruction expansion pass
      Unpack machine instruction bundles
      Lazy Machine Block Frequency Analysis
      Machine Optimization Remark Emitter
      RISC-V Assembly Printer
      Free MachineFunction
```





LLVM 13.0.1

```
Target Transform Information
Target Library Information
Assumption Cache Tracker
Target Pass Configuration
Machine Module Information
Type-Based Alias Analysis
Scoped NoAlias Alias Analysis
Profile summary info
Create Garbage Collector Module Metadata
Machine Branch Probability Analysis
  ModulePass Manager
    FunctionPass Manager
      Dominator Tree Construction
      Basic Alias Analysis (stateless AA impl)
      Function Alias Analysis Results
      ObjC ARC contraction
    Pre-ISel Intrinsic Lowering
    FunctionPass Manager
      Expand Atomic instructions
      Dominator Tree Construction
      Basic Alias Analysis (stateless AA impl)
      Natural Loop Information
      Canonicalize natural loops
      Scalar Evolution Analysis
      Loop Pass Manager
        Canonicalize Freeze Instructions in Loops
        Induction Variable Users
        Loop Strength Reduction
      Basic Alias Analysis (stateless AA impl)
      Function Alias Analysis Results
      Merge contiguous icmps into a memcmp
      Natural Loop Information
      Lazy Branch Probability Analysis
      Lazy Block Frequency Analysis
      Expand memcmp() to load/stores
      Lower Garbage Collection Instructions
      Shadow Stack GC Lowering
      Lower constant intrinsics
      Remove unreachable blocks from the CFG
      Natural Loop Information
      Post-Dominator Tree Construction
      Branch Probability Analysis
      Block Frequency Analysis
      Constant Hoisting
      Replace intrinsics with calls to vector library
      Partially inline calls to library functions
      Expand vector predication intrinsics
      Scalarize Masked Memory Intrinsics
      Expand reduction intrinsics
      Natural Loop Information
      CodeGen Prepare
      Dominator Tree Construction
      Exception handling preparation
      Safe Stack instrumentation pass
      Insert stack protectors
      Basic Alias Analysis (stateless AA impl)
      Function Alias Analysis Results
      Natural Loop Information
      Post-Dominator Tree Construction
      Branch Probability Analysis
      Lazy Branch Probability Analysis
      Lazy Block Frequency Analysis
      RISCV DAG->DAG Pattern Instruction Selection
      Finalize ISel and expand pseudo-instructions
      Lazy Machine Block Frequency Analysis
      Early Tail Duplication
      Optimize machine instruction PHIs
      Slot index numbering
      Merge disjoint stack slots
      Local Stack Slot Allocation
      Remove dead machine instructions
      MachineDominator Tree Construction
      Machine Natural Loop Construction
      Machine Block Frequency Analysis
      Early Machine Loop Invariant Code Motion
      MachineDominator Tree Construction
      Machine Block Frequency Analysis
      Machine Common Subexpression Elimination
      MachinePostDominator Tree Construction
      Machine code sinking
      Peephole Optimizations
      Remove dead machine instructions
      RISCV Merge Base Offset
      RISCV Insert VSETVLI pass
      Detect Dead Lanes
      Process Implicit Definitions
      Remove unreachable machine basic blocks
      Live Variable Analysis
      MachineDominator Tree Construction
      Machine Natural Loop Construction
      Eliminate PHI nodes for register allocation
      Two-Address instruction pass
      Slot index numbering
      Live Interval Analysis
      Simple Register Coalescing
      Rename Disconnected Subregister Components
      Machine Instruction Scheduler
      Machine Block Frequency Analysis
      Debug Variable Analysis
      Live Stack Slot Analysis
      Virtual Register Map
      Live Register Matrix
      Bundle Machine CFG Edges
      Spill Code Placement Analysis
      Lazy Machine Block Frequency Analysis
      Machine Optimization Remark Emitter
      Greedy Register Allocator
      Virtual Register Rewriter
      Stack Slot Coloring
      Machine Copy Propagation Pass
      Machine Loop Invariant Code Motion
      Remove Redundant DEBUG_VALUE analysis
      Fixup Statepoint Caller Saved
      PostRA Machine Sink
      Machine Block Frequency Analysis
      MachineDominator Tree Construction
      MachinePostDominator Tree Construction
      Lazy Machine Block Frequency Analysis
      Machine Optimization Remark Emitter
      Shrink Wrapping analysis
      Prologue/Epilogue Insertion & Frame Finalization
      Control Flow Optimizer
      Lazy Machine Block Frequency Analysis
      Tail Duplication
      Machine Copy Propagation Pass
      Post-RA pseudo instruction expansion pass
      MachineDominator Tree Construction
      Machine Natural Loop Construction
      Post RA top-down list latency scheduler
      Analyze Machine Code For Garbage Collection
      Machine Block Frequency Analysis
      MachinePostDominator Tree Construction
      Branch Probability Basic Block Placement
      Insert fentry calls
      Insert XRay ops
      Implement the 'patchable-function' attribute
      Branch relaxation pass
      RISCV Make Compressible
      Contiguously Lay Out Funclets
      StackMap Liveness Analysis
      Live DEBUG_VALUE analysis
      RISCV pseudo instruction expansion pass
      RISCV atomic pseudo instruction expansion pass
      Lazy Machine Block Frequency Analysis
      Machine Optimization Remark Emitter
      RISCV Assembly Printer
      Free MachineFunction
```



## 1.3优化pass简介

### 1.3.1 always-inline

LLVM 中的 `always-inline` 是一种函数属性，它指示编译器尝试始终内联（inline）特定的函数，即使在正常情况下可能不会进行内联。内联是一种编译优化技术，它将函数调用的地方替换为函数体的内容，以减少函数调用的开销。

```
__attribute__((always_inline)) void inline_me() {
    // 函数体
}

int main() {
    inline_me(); // 这里的函数调用可能会被内联
    return 0;
}
```

`always-inline` 属性的作用是强制编译器尽可能内联被标记的函数，无论内联是否有益于性能。这通常用于那些很小且频繁调用的函数，以减少函数调用的开销，但在某些情况下，过度内联可能导致代码膨胀，因此需要谨慎使用。

### 1.3.2  Pre-ISel Intrinsic Lowering（-pre-isel-intrinsic-lowering）

 "Pre-ISel Intrinsic Lowering" 是 LLVM 中的一种优化过程，主要用于将一些高级抽象操作（通常是 LLVM IR 中的特殊指令，称为内部函数或内联汇编操作）转化为更低级别的操作，以便更好地与目标体系结构的特性相匹配。这个过程通常发生在指令选择（ISel，Instruction Selection）之前，因此称为 "Pre-ISel Intrinsic Lowering"。 

- Pre-ISel Intrinsic Lowering 阶段会分析 LLVM IR 中的内部函数或内联汇编操作，然后尝试将其映射到目标体系结构的特定操作或指令序列。
- 这个过程可能涉及到目标体系结构的特定操作的识别，以及如何使用这些操作来实现高级别操作的转化。
- Pre-ISel Intrinsic Lowering 可能还会考虑目标体系结构的寄存器分配、指令调度等问题，以生成高效的机器代码。
- 这个阶段通常会考虑到目标体系结构的特性，例如支持的指令集、寄存器文件结构、内存访问模式等。



### 1.3.3  Dominator Tree Construction（-domtree）

支配树（Dominator Tree）是在编译器优化和程序分析中常用的数据结构，用于表示程序中的支配关系。支配关系指的是在控制流图（Control Flow Graph，CFG）中，一个节点支配另一个节点表示在所有可能的执行路径上，支配节点必然在被支配节点之前执行。支配树的构建是一个关键的编译器分析步骤，它有助于优化、代码生成和其他编译器任务。

支配树的构建通常涉及以下步骤：

1. **计算支配信息**：首先，需要计算每个节点在控制流图中的直接支配节点。这可以使用不同的算法来完成，其中最常见的算法是使用支配关系前向和反向迭代的方式。支配节点通常包括节点本身，以及控制流图中所有进入该节点的路径上的其他节点。
2. **构建支配树**：一旦计算了直接支配关系，就可以开始构建支配树。支配树是一个树状结构，其中每个节点表示一个基本块（CFG 中的节点），并且树中的边表示支配关系。根节点通常表示程序的入口块，而叶节点表示程序的出口块。
3. **支配树的性质**：支配树具有一些重要的性质。首先，支配树是一个有向树，其中每个节点的子节点是其直接支配的基本块。其次，支配树的根节点是程序的入口块。最后，任何节点的所有后代都支配了该节点的所有子节点。
4. **应用**：支配树的构建和分析对于许多编译器优化是至关重要的。例如，循环优化、常量传播、数据流分析等都可以受益于支配树信息。支配树还用于控制流图简化，帮助生成更有效的机器代码。

支配树的构建是编译器中的一个关键步骤，它有助于理解程序的控制流和数据流，从而进行各种优化。支配树的构建算法通常会使用深度优先搜索（DFS）或其他图算法来实现。在 LLVM 中，也有支配树的构建算法和工具，用于支持各种优化和分析。

### 1.3.4  Post-Dominator Tree Construction（-postdomtree）

后支配树（Post-Dominator Tree）是支配树（Dominator Tree）的一个相关概念，用于在编译器中分析程序的控制流和支配关系。支配树和后支配树都是编译器中用于优化和分析的关键数据结构。

支配树（Dominator Tree）表示程序中的支配关系，其中一个节点支配另一个节点表示在所有可能的执行路径上，支配节点必然在被支配节点之前执行。支配树的根节点通常是程序的入口块，而叶节点通常是程序的出口块。

后支配树（Post-Dominator Tree）表示程序中的后支配关系，其中一个节点后支配另一个节点表示在所有可能的执行路径上，支配节点必然在被支配节点之后执行。后支配树的根节点通常是程序的出口块，而叶节点通常是程序的入口块。

后支配树的构建涉及以下步骤：

1. **计算后支配关系**：首先，需要计算每个节点在控制流图中的后支配节点。后支配关系可以使用不同的算法计算，通常需要进行后向遍历。
2. **构建后支配树**：一旦计算了后支配关系，就可以构建后支配树。后支配树是一个有向树，其中每个节点表示一个基本块，并且树中的边表示后支配关系。
3. **后支配树的性质**：后支配树具有一些重要的性质。与支配树不同，后支配树的根节点是程序的出口块，而叶节点是程序的入口块。它表示了基本块的执行顺序。

后支配树通常用于各种编译器分析和优化，包括控制流分析、循环优化、常量传播等。它有助于理解程序的控制流和执行顺序，从而进行更好的优化和代码生成。

### 1.3.5 MachineDominator Tree Construction（-machinedomtree）

MachineDominator Tree Construction 是编译器中的一项关键任务，用于构建与目标体系结构相关的支配树（Dominator Tree）。支配树是一种用于分析程序控制流和支配关系的数据结构，而 MachineDominator Tree Construction 则侧重于与目标硬件体系结构相关的机器级别细节。

以下是关于 MachineDominator Tree Construction 的一些关键概念：

1. **支配关系**：在编译器中，支配关系表示一个基本块支配另一个基本块，即在所有可能的执行路径上，支配块必然在被支配块之前执行。支配关系是一种重要的控制流关系，用于分析程序的结构和执行顺序。
2. **支配树**：支配树是支配关系的一种树状表示。它是一个有向树，其中每个节点代表一个基本块，树中的边表示支配关系。
3. **目标体系结构相关性**：MachineDominator Tree Construction 考虑了目标硬件体系结构的特性，例如寄存器分配、指令调度和内存访问模式。这有助于生成与目标体系结构最佳匹配的支配树。

MachineDominator Tree Construction 的构建过程包括：

- **计算支配关系**：首先，需要计算每个基本块在控制流图中的支配关系。支配关系可以使用不同的算法计算，通常需要进行前向遍历。
- **构建支配树**：一旦计算了支配关系，就可以构建支配树。支配树是一种有向树，其中每个节点表示一个基本块，并且树中的边表示支配关系。
- **机器级别优化**：MachineDominator Tree Construction 需要考虑与目标体系结构相关的机器级别细节。这包括了解目标体系结构的寄存器文件、指令调度、内存访问模式等，以进行相应的硬件相关优化。

MachineDominator Tree Construction 有助于编译器在生成机器码时更好地理解程序的控制流结构，从而支持更好的优化和代码生成。支配树和相关的数据结构在编译器中扮演着关键的角色，用于各种优化和分析任务。

### 1.3.6  MachinePostDominator Tree Construction（-machinepostdomtree）

MachinePostDominator Tree Construction 是编译器中的一个任务，用于构建与目标硬件体系结构相关的后支配树（Post-Dominator Tree）。后支配树是一种数据结构，用于分析程序的控制流和后支配关系，特别关注与目标硬件体系结构相关的机器级别细节。

以下是关于 MachinePostDominator Tree Construction 的一些关键概念：

1. **后支配关系**：后支配关系表示在程序的控制流图中，一个基本块后支配另一个基本块，这意味着无论如何执行，被支配块必然在支配块之后执行。后支配关系在分析程序的执行顺序和控制流中发挥重要作用。
2. **后支配树**：后支配树是后支配关系的一种树状表示。它是一个有向树，其中每个节点表示一个基本块，树中的边表示后支配关系。
3. **目标体系结构相关性**：MachinePostDominator Tree Construction 考虑了与目标硬件体系结构相关的机器级别细节，例如寄存器分配、指令调度和内存访问模式。这有助于生成与目标体系结构最佳匹配的后支配树。

MachinePostDominator Tree Construction 的构建过程包括：

- **计算后支配关系**：首先，需要计算每个基本块在控制流图中的后支配关系。后支配关系可以使用不同的算法计算，通常需要进行后向遍历。
- **构建后支配树**：一旦计算了后支配关系，就可以构建后支配树。后支配树是一种有向树，其中每个节点表示一个基本块，树中的边表示后支配关系。
- **机器级别优化**：MachinePostDominator Tree Construction 需要考虑与目标体系结构相关的机器级别细节。这包括了解目标体系结构的寄存器文件、指令调度、内存访问模式等，以进行相应的硬件相关优化。

MachinePostDominator Tree Construction 有助于编译器更好地理解程序的控制流结构，从而支持更好的优化和代码生成。后支配树和相关的数据结构在编译器中扮演着关键的角色，用于各种优化和分析任务。



### 1.3.7  Machine Copy Propagation Pass （-machine-cp）

Machine Copy Propagation Pass 是编译器中的一项优化传递，用于执行机器级别的复制传播优化。复制传播是一种编译器优化技术，它的目标是删除程序中不必要的变量复制操作，从而减少冗余的内存操作和提高代码的执行效率。Machine Copy Propagation Pass 是专门针对目标体系结构和机器码的复制传播优化。

以下是 Machine Copy Propagation Pass 的一般工作流程：

1. **标识复制操作**：Pass 首先会标识程序中的所有复制操作，这些操作涉及将一个变量的值复制到另一个变量中，通常使用赋值语句。
2. **分析数据流**：Pass 会执行数据流分析，以确定哪些复制操作的结果未来是否被使用。如果一个变量的复制结果不会在后续的代码中被使用，那么这个复制操作就可以被消除。
3. **复制传播**：一旦标识了可以被消除的复制操作，Pass 将尝试在程序中进行复制传播。这通常涉及将复制源的值直接用于复制目标，以避免实际的复制操作。
4. **生成优化的机器码**：最终，Pass 将生成经过复制传播优化的机器码，其中不必要的复制操作已被移除，从而提高了代码的执行效率。

Machine Copy Propagation Pass 需要考虑目标体系结构的特性，如寄存器文件和内存访问模式，以确保生成的机器码在目标体系结构上能够获得最佳性能。这项优化有助于减少内存操作，提高程序的性能，并减少内存占用。



### 1.3.8  Loop Pass Manager 

循环（Loop）是程序中的一种常见结构，它是一段代码块，其中的一部分被重复执行多次。编译器中的循环优化非常重要，因为循环经常占用程序的大部分执行时间。Loop Pass Manager（循环优化传递管理器）是 LLVM 编译器中的一个组件，用于管理和执行与循环相关的一系列优化传递。这些优化传递有助于改进程序的性能，减少循环中的计算开销，并提高代码的并行性。

Loop Pass Manager 的主要职责包括：

1. **循环分析**：Loop Pass Manager 可以分析程序中的循环结构，确定循环的嵌套关系、迭代次数、依赖关系和其他信息。
2. **循环变换**：通过应用不同的循环变换，如循环展开、循环合并、循环分割等，Loop Pass Manager 可以改善循环的性能和效率。
3. **循环并行化**：Loop Pass Manager 有助于识别可以并行执行的循环，以提高程序的并行性。
4. **循环不变代码外提**：将循环中的不变计算提取到循环外，以减少循环内的计算负载。
5. **自动矢量化**：Loop Pass Manager 可以自动识别适合进行矢量化的循环，并将其转换为矢量指令以提高执行速度。
6. **依赖分析**：Loop Pass Manager 还可以执行依赖分析，以确保循环变换和优化不会引入数据竞争或破坏程序的语义。

Loop Pass Manager 在 LLVM 编译器中起到关键作用，它协调和管理多个循环优化传递的执行，确保它们按照正确的顺序和策略应用于程序中的循环。这有助于提高编译器的能力，以优化循环结构并生成更高效的机器代码。

#### 1.3.8.1  Canonicalize Freeze Instructions in Loops 

"Canonicalize Freeze Instructions in Loops" 是 LLVM 中的一种优化操作，它旨在规范化（canonicalize）循环中的 "Freeze" 指令。在 LLVM 中，Freeze 指令用于将其操作数的值冻结，以确保在循环中的迭代中不会发生变化。这是一种在循环优化中常见的操作，用于提高编译后代码的质量和性能。

Canonicalize Freeze Instructions 意味着将 Freeze 指令应用到合适的位置，并将其放置在循环的合适位置，以最大程度地提高性能和可读性。这通常包括以下步骤：

1. **识别 Freeze 机会**：首先，需要识别在循环中的哪些位置应该使用 Freeze 操作。通常，这涉及到分析循环中的数据流和依赖关系，以确定哪些值需要被冻结。
2. **插入 Freeze 操作**：一旦确定了 Freeze 的位置，就需要将 Freeze 操作插入到循环的相应位置。这可以涉及到在循环的入口块或其他合适位置插入 Freeze 操作。
3. **检查和验证**：在插入 Freeze 操作后，需要进行检查和验证，以确保其正确性和性能提升。这可能需要进行数据依赖分析和性能测试。
4. **进一步优化**：一旦 Freeze 操作被插入并验证，可以进一步进行其他循环优化，以提高性能，如循环展开、自动矢量化等。

总之，Canonicalize Freeze Instructions in Loops 是 LLVM 中的一项循环优化操作，旨在提高循环中 Freeze 操作的正确性和性能。通过将 Freeze 操作应用于适当的位置，并进行进一步的循环优化，可以改进编译后代码的质量和性能。这对于高性能计算和嵌入式系统等领域特别有用。

#### 1.3.8.2 Induction Variable Users

"Induction Variable Users" 是编译器领域中的一个术语，它指的是在循环中使用或依赖归纳变量（Induction Variable）的代码块或指令。归纳变量是循环中的一个特殊变量，通常用于表示循环迭代的次数，它在循环的每个迭代中递增或递减。编译器通常需要分析和了解哪些代码块或指令使用了归纳变量，以进行各种循环优化。

以下是有关 Induction Variable Users 的一些关键信息：

1. **归纳变量**：归纳变量通常是循环计数器，用于追踪循环的当前迭代次数。它可以是循环变量，如 `i`，`j`，`k` 等。
2. **使用分析**：编译器需要进行使用分析，以确定在循环内的哪些代码块或指令使用了归纳变量的值。这些使用通常涉及对归纳变量的读取或写入操作。
3. **循环优化**：了解哪些代码依赖于归纳变量对于循环优化非常重要。这有助于编译器决定是否可以应用特定的优化，如循环展开、循环变量合并、自动矢量化等。
4. **提高性能**：通过有效地分析和优化 Induction Variable Users，编译器可以生成更高效的机器代码，从而提高程序的性能。

示例：考虑以下简单的 C 代码：

```
int sum = 0;
for (int i = 0; i < 10; i++) {
    sum += i;
}
```

在这个循环中，`i` 是归纳变量，而 `sum += i` 是一个归纳变量用户，因为它依赖于 `i` 的值。编译器需要了解这个依赖关系，以优化循环或生成更高效的代码。

总之，Induction Variable Users 是编译器中的一个概念，用于指代在循环中使用或依赖归纳变量的代码块或指令。了解这些用户是循环优化的关键一部分。

#### 1.3.8.3  Loop Strength Reduction 

"Loop Strength Reduction"（LSR）是编译器中的一种循环优化技术，旨在减少循环中的计算开销，特别是在循环中的归纳变量的计算。这项优化旨在提高代码的性能和效率，减少计算冗余，以便更好地利用现代计算机体系结构。

Loop Strength Reduction 的主要思想是将昂贵的计算操作替换为等效但更便宜的计算操作。这通常包括以下几个步骤：

1. **识别归纳变量**：首先，编译器需要识别循环中的归纳变量。归纳变量是在循环的每个迭代中递增或递减的变量，通常用于迭代计数或数组索引。
2. **分析计算开销**：编译器会分析循环中的计算操作，尤其是那些涉及归纳变量的计算。它会确定哪些计算操作在循环中昂贵，并且可以被替代。
3. **计算变换**：一旦昂贵的计算操作被识别，编译器会尝试进行计算变换，将这些操作替换为更便宜的操作。这可能涉及到代数等价关系的应用。
4. **生成优化的代码**：最后，编译器会生成经过优化的机器代码，其中昂贵的计算操作已被替换为更有效的操作。这有助于提高代码的性能。

示例：

考虑以下 C 代码片段：

```
int sum = 0;
for (int i = 0; i < 100; i++) {
    sum += i * 5;
}
```

在这个循环中，`sum += i * 5` 是一个昂贵的计算操作，因为它需要进行乘法。Loop Strength Reduction 可能会将这个操作替换为更便宜的操作，比如 `sum += 5;`，从而减少计算开销。

Loop Strength Reduction 是一项重要的循环优化技术，用于改善程序的性能和效率，特别是在循环中的计算密集型操作。这有助于确保编译后的代码更好地利用计算机硬件资源。

### 1.3.9  Natural Loop Information (-loops)

自然循环信息（Natural Loop Information）是编译器中用于分析和优化循环结构的一种数据结构。自然循环是指在控制流图（Control Flow Graph，CFG）中的循环结构，其中一个基本块（循环头，loop header）通过一系列有向边（控制依赖边）链接到自身或循环中的其他基本块。自然循环信息有助于编译器理解和分析程序中的循环结构，以进行各种循环优化。

以下是有关自然循环信息的关键概念：

1. **循环头**：自然循环的核心是循环头，它是自然循环的入口点，通常是一个条件分支的目标块。循环头的执行会导致控制流返回到自身或循环中的其他块。
2. **循环体**：自然循环包括循环头和所有由循环头可达的基本块，这些块一起形成了自然循环的循环体。
3. **控制依赖边**：循环头与自然循环体中的其他块之间存在控制依赖关系，这些依赖关系决定了循环的执行。

自然循环信息的收集和分析对于执行各种循环优化非常重要。编译器通常使用算法（如深度优先搜索）来标识自然循环的头和体，以构建循环结构的信息。一旦编译器了解了自然循环的结构，它可以执行以下操作：

- **循环不变代码外提**：将循环内的不变计算提取到循环外，以减少计算开销。
- **循环展开**：将循环中的迭代次数乘以某个常数以减少循环开销。
- **自动矢量化**：将循环中的计算转化为矢量化指令以提高性能。
- **循环变量合并**：合并具有相同循环结构的多个循环。
- **循环分析**：执行数据流分析以理解循环中的数据依赖关系。

自然循环信息是编译器中用于实现这些优化的关键数据结构之一。通过了解和分析自然循环，编译器可以生成更高效的机器代码，提高程序的性能。

### 1.3.9  Machine Natural Loop Construction(-machine-loops) 

机器自然循环（Machine Natural Loop）是与目标体系结构相关的循环分析和优化的一个概念。与通用自然循环类似，机器自然循环是用于分析和优化控制流图（Control Flow Graph，CFG）中的循环结构，但它更侧重于与目标硬件体系结构相关的机器级别细节。机器自然循环的构建涉及以下关键步骤：

1. **识别循环头**：首先，编译器需要确定机器自然循环的循环头。循环头是控制循环的基本块，通常是一个条件分支的目标块，导致控制流返回到自身或循环中的其他块。
2. **标记自然循环体**：机器自然循环包括循环头和所有由循环头可达的基本块，这些块一起构成自然循环的循环体。
3. **控制依赖关系分析**：分析机器自然循环中的控制依赖关系，以了解循环的执行方式和条件。
4. **硬件相关的优化**：机器自然循环通常需要考虑与目标体系结构相关的机器级别细节。这包括了解目标体系结构的寄存器文件、指令调度、内存访问模式等，以进行相应的硬件相关优化。

机器自然循环的构建和分析是与目标体系结构相关的循环优化的一部分，旨在生成更高效的机器代码。这有助于确保编译后的代码能够充分利用目标硬件的特性，以获得更好的性能。在 LLVM 和其他编译器中，机器自然循环信息通常用于引导与目标体系结构相关的代码生成和优化决策。

### 1.3.10 Machine Loop Invariant Code Motion（-machinelicm）

"Machine Loop Invariant Code Motion"（机器级别循环不变代码移动）是一种与编译器和目标体系结构相关的优化技术，旨在将循环内的不变计算移动到循环外，以减少计算的冗余。这项优化可以提高代码的性能，尤其是在涉及重复计算的循环中。

Machine Loop Invariant Code Motion 的核心思想是：

1. **识别不变计算**：首先，编译器需要识别循环内的那些计算是不变的，即它们的值在每次循环迭代中都是相同的。
2. **移动计算**：一旦不变计算被确定，编译器将尝试将这些计算移动到循环外，以便它们只在循环外计算一次，而不是在每次迭代中都进行计算。
3. **更新数据流分析**：在进行代码移动后，编译器需要更新数据流分析和其他依赖于循环结构的分析，以确保它们正确地反映出代码的变化。

Machine Loop Invariant Code Motion 可以提高代码的性能，因为它减少了不必要的计算。特别是在嵌套循环中，循环内的计算可能会在每次迭代中重复执行，这可能会导致性能下降。将这些计算移到循环外可以显着减少计算开销。

这项优化需要考虑目标体系结构的特性，例如寄存器文件、指令调度和内存访问模式，以确保生成的代码在目标体系结构上能够获得最佳性能。在编译器中，Machine Loop Invariant Code Motion 通常是与其他循环优化技术一起使用的，以提高编译后代码的性能和效率。

### 1.3.11 Early Machine Loop Invariant Code Motion（-early-machinelicm）

"Early Machine Loop Invariant Code Motion" 是编译器中的一种循环优化技术，专注于尽早将循环内的不变计算移动到循环外以减少计算开销。与传统的循环不变代码移动（Loop Invariant Code Motion）不同，它旨在在编译器的早期阶段执行，通常在高级优化之前，以最大程度地减少计算冗余。

以下是关于 Early Machine Loop Invariant Code Motion 的一些关键概念：

1. **尽早执行**：与传统的循环不变代码移动相比，Early Machine Loop Invariant Code Motion 更早地执行，通常在控制流图构建之后的早期阶段。这有助于减少编译器中间表示的冗余。
2. **循环不变性分析**：该技术执行循环不变性分析，以确定哪些计算在循环内是不变的。不变性分析通常涉及数据流分析，以了解数据依赖关系。
3. **代码移动**：一旦确定了不变计算，它们将被移动到循环外，以减少循环内的计算冗余。这通常包括将计算提取到循环外的前导基本块。
4. **硬件相关优化**：Early Machine Loop Invariant Code Motion 需要考虑目标体系结构的特性，以生成与硬件最佳匹配的代码。这可能涉及与寄存器分配、指令调度等相关的优化。

早期的机器级别循环不变代码移动有助于生成更高效的机器代码，并减少在循环内执行不必要计算的成本。这可以改善程序的性能和效率。在编译器中，Early Machine Loop Invariant Code Motion 通常是与其他早期优化技术一起使用的，以在编译器的早期阶段改进代码。



### 1.3.12  Remove unreachable blocks from the CFG 

"Remove unreachable blocks from the CFG" 是编译器中的一项关键优化，其目标是从控制流图（Control Flow Graph，CFG）中删除不可达的基本块（blocks）。不可达的基本块是那些在程序执行过程中永远无法到达的基本块，这些基本块通常会增加程序的大小并降低编译后代码的质量。因此，从 CFG 中删除它们是一种重要的优化。

以下是执行此优化的一般步骤：

1. **标识不可达块**：首先，编译器会执行不可达块的标识过程，通常使用深度优先搜索（DFS）或其他遍历算法。这个过程有助于确定哪些基本块是不可达的。
2. **标记不可达块**：一旦不可达块被确定，它们会被标记为需要删除。
3. **删除不可达块**：标记为不可达的基本块会被从 CFG 中删除，这通常涉及到更新控制流图的连接关系。
4. **更新数据流分析**：在进行删除操作后，需要更新数据流分析和其他编译器分析，以确保它们反映出不可达块的移除。

示例：

考虑以下 C 代码的控制流图：

```
int foo(int x) {
    if (x > 0) {
        return x;
    } else {
        return -x;
    }
}
```

在这个示例中，如果编译器能够进行条件分析，它可能会发现不可达块，因为 `x` 不能同时大于 0 和小于等于 0。因此，在编译过程中，不可达的 `else` 块可以被删除，以减小生成的机器代码的大小。

这项优化有助于生成更精简、高效的代码，减少不必要的计算和跳转，提高程序的性能。在编译器中，删除不可达块通常是在控制流分析的一部分执行的。

### 1.3.13 Optimize machine instruction PHIs（-opt-phis）

"Optimize machine instruction PHIs" 意味着优化机器级指令中的 PHI 节点。PHI 节点是控制流图（Control Flow Graph，CFG）中的一种特殊节点，通常用于合并不同的控制流路径。在编译器中，PHI 节点的优化是为了提高代码的效率和性能。

以下是一些可能的优化机器指令 PHI 节点的方法：

1. **精简 PHI 节点**：有时候，编译器可以识别出某些 PHI 节点的值在实际执行中是相同的，因此可以将这些 PHI 节点合并成一个，从而减少指令的数量。
2. **复制传播**：如果 PHI 节点的输入值在后续的基本块中没有被修改，编译器可以执行复制传播优化，将输入值复制到使用该 PHI 节点的位置，从而减少 PHI 节点的需求。
3. **寄存器分配和调度**：在目标体系结构中，寄存器分配和指令调度可以对 PHI 节点进行优化，以减少寄存器的使用和提高指令的调度效率。
4. **死代码消除**：如果 PHI 节点的结果值在后续的基本块中没有被使用，编译器可以执行死代码消除，从而消除这些不必要的 PHI 节点。
5. **循环优化**：对于在循环内的 PHI 节点，编译器可以应用循环优化技术，如循环展开或循环不变代码外提，以提高循环的性能。
6. **内存优化**：如果 PHI 节点涉及内存操作，编译器可以执行内存相关的优化，如内存复制传播或内存访问合并，以减少内存操作的次数。

这些优化方法可能会因编译器、目标体系结构和具体程序的特点而异。通过优化 PHI 节点，编译器可以生成更高效的机器代码，提高程序的性能和效率。在编译器中，优化 PHI 节点通常是与其他优化技术一起使用的，以提高生成的代码的质量。

### 1.3.14 Eliminate PHI nodes for register allocation（-phi-node-elimination）

"Eliminate PHI nodes for register allocation" 是编译器中寄存器分配的一个步骤，通常在编译器的中间表示中进行。PHI 节点通常出现在将高级代码编译为中间代码的过程中，与控制流或基本块相关，尤其是在像LLVM这样的编译器中。

寄存器分配是将变量和值分配给物理寄存器或内存位置的过程。在此过程中消除PHI节点对于优化和减少寄存器分配阶段的复杂性至关重要。此优化步骤通常涉及以下几个关键概念：

1. **消除死代码**：编译器识别并消除不再需要的PHI节点，这通常是通过死代码消除等优化实现的。这些节点可能与不再使用的变量相关联。
2. **值传播**：在某些情况下，PHI节点计算的值可以直接传播到其后继块中的使用位置，从而消除了PHI节点的需求。此优化降低了在寄存器分配期间管理PHI节点的开销。
3. **简化寄存器分配**：PHI节点可能会增加寄存器分配过程的复杂性，因为它们引入了寄存器分配时的额外决策点。通过消除它们，寄存器分配变得更加简单和高效。
4. **减少寄存器使用**：消除PHI节点可以减少寄存器分配所需的寄存器数量，有可能为其他变量或计算释放寄存器。
5. **改进代码生成**：没有PHI节点会导致更高效的代码生成，因为在从中间代码转换为机器代码时需要做的决策和约束更少。

这种优化是编译器中更广泛的优化框架的一部分，旨在使代码生成阶段更高效。在降低与PHI节点相关的开销的同时，必须维护程序的正确性。像这样的编译器优化有助于改善生成的代码的性能和资源利用。

### 1.3.15 Remove dead machine instructions（-dead-mi-elimination）

"Remove dead machine instructions" 意味着从机器级别的指令序列中删除不会影响程序执行结果的指令，以减少指令序列的冗余和提高程序的性能和效率。这是编译器中的一项关键优化任务。

以下是一些常见的方法和情况，其中可以删除死机器指令：

1. **未使用的变量**：如果机器指令包含了对未使用的变量的操作，这些操作可以被删除。
2. **死代码**：如果指令不会影响程序的输出，即使它们执行了，那么这些指令可以被标记为死代码并删除。
3. **条件不满足的分支**：如果机器指令包含了条件分支，但条件永远不会为真或为假，那么与不满足条件的分支相关的指令可以被删除。
4. **无效或冗余计算**：如果机器指令中包含了重复的计算，可以删除其中一些计算以减少冗余。
5. **无效的内存访问**：如果指令包含了无效的内存读取或写入，这些指令可以被删除。
6. **无效的跳转和分支**：如果指令包含无效的跳转或分支目标，这些跳转和分支可以被删除。

删除死机器指令是一种关键的编译器优化，可以减少程序的执行时间和内存占用。编译器通常使用静态分析和数据流分析技术来识别和删除死代码。这有助于生成更高效的机器代码，提高程序的性能。

### 1.3.16 Remove Redundant DEBUG_VALUE analysis

"Remove Redundant DEBUG_VALUE analysis"通常指的是在LLVM和其他编译器优化中，删除冗余或不必要的DEBUG_VALUE元数据的操作。DEBUG_VALUE元数据用于将调试信息（如变量名称、行号或变量值）与特定的程序位置或机器指令相关联，这对于调试和源代码级程序理解至关重要。

删除冗余DEBUG_VALUE分析涉及识别并消除不提供额外有用调试信息的DEBUG_VALUE元数据，可以安全地删除。这种优化有助于减小调试信息的大小，并可以使调试工具更高效，而不影响程序的功能。

优化过程可能包括以下步骤：

1. **识别**：编译器识别不会为调试提供额外信息的DEBUG_VALUE元数据。这可能包括未使用的变量或在连续指令中为相同变量提供相同值的DEBUG_VALUE条目。
2. **分析**：编译器分析控制流和变量生存周期，以确定某些DEBUG_VALUE条目是否是冗余的。例如，如果一个变量的值在设置一次后未更改，并在后续指令中使用，那么额外的DEBUG_VALUE条目可能是冗余的。
3. **修剪**：编译器从中间表示中修剪或删除已识别的冗余DEBUG_VALUE条目，从而减小调试信息的大小。

需要注意的是，尽管删除冗余DEBUG_VALUE分析可以使调试信息更简明，更易于处理，但必须谨慎执行，以确保保留必要的调试信息。不正确地删除调试信息可能会妨碍调试过程。因此，这种优化应谨慎应用，以保持必要的调试支持水平，同时提高调试工具的效率。

### 1.3.17 Peephole Optimizations（-peephole-opt）

"Peephole Optimizations" 是一类局部或窄范围的编译器优化，它们侧重于通过检查和转换小的、连续的机器代码指令序列来改进代码质量和性能。这些优化应用于指令的“窥视孔”或“窗口”，通常涵盖一定数量的相邻指令。Peephole 优化的主要目标是识别和消除可以简化、替换或优化以获得更好的代码生成的指令模式或序列。

常见类型的 Peephole 优化包括：

1. **常量折叠**：识别执行常量操作的指令序列并用操作的结果替换它们。例如，如果使用值为0，则将 "ADD R1, R2, 0" 转换为 "MOV R1, R2"。
2. **死代码消除**：删除不对程序输出产生贡献的指令，如对永远不会使用的变量的赋值。
3. **强度削减**：将更昂贵的操作替换为较便宜的操作。例如，将除以2的幂次方的除法替换为右移操作。
4. **加载和存储优化**：组合加载和存储操作，消除冗余加载或优化内存访问以减少缓存未命中。
5. **指令重新排序**：更改指令的顺序以提高指令级并行性或利用流水线处理。
6. **寄存器分配优化**：为寄存器分配值并消除冗余的寄存器到寄存器的复制。
7. **消除冗余计算**：识别和消除冗余计算，特别是在循环内。

Peephole 优化相对简单，可以快速应用，因此它们是改进代码质量和性能的不错选择，尤其是在局部水平。然而，它们受限于在它们检查的小指令窗口内进行更改，可能无法捕捉更大规模的优化。这些局部优化通常与现代编译器中的更全局和更激进的优化技术结合使用，以实现更好的整体性能。

### 1.3.18 Machine Block Frequency Analysis（-machine-block-freq）

"Machine Block Frequency Analysis" 是编译器中的一个分析步骤，用于评估机器级基本块的执行频率。在计算机体系结构中，基本块是一组连续的机器指令，它们在程序的控制流图中形成一个基本执行单元。基本块频率分析有助于编译器优化和代码生成的决策，以提高程序的性能和效率。

以下是关于 Machine Block Frequency Analysis 的一些关键概念和步骤：

1. **基本块执行频率**：每个基本块都有一个关联的执行频率，表示该基本块在程序的执行过程中有多频繁执行。这可以根据程序的控制流图和程序分析得出。
2. **机器级别分析**：Machine Block Frequency Analysis 针对特定的目标体系结构进行分析，因为不同的体系结构可能会对指令执行时间产生不同的影响。
3. **控制流图**：编译器使用程序的控制流图来表示基本块之间的执行顺序和条件分支。频率分析通常涉及构建和分析控制流图。
4. **热点分析**：频率分析还可以帮助识别程序中的热点代码区域，即执行频率高的基本块，这些区域通常是性能优化的关键目标。
5. **分支频率**：分支指令的频率信息对于决策是否进行分支预测和分支目标的选择至关重要。
6. **指令调度**：基于频率分析的信息，编译器可以进行指令调度，以最大程度地利用流水线和硬件资源。
7. **资源分配**：分析执行频率有助于合理分配处理器资源，以最大程度地减少资源争用。

Machine Block Frequency Analysis 通常是编译器中的前期分析步骤，其结果可以用于更高级别的优化决策，如代码重排、资源分配和指令调度。通过了解程序中基本块的执行频率，编译器可以更好地优化生成的机器代码，从而提高程序的性能和效率。

### 1.3.19 Lazy Machine Block Frequency Analysis（-lazy-machine-block-freq）

"Lazy Machine Block Frequency Analysis" 是一种延迟计算机器基本块频率的分析方法。在编译器优化中，频率分析用于评估基本块的执行频率，以指导代码生成和其他优化决策。Lazy Machine Block Frequency Analysis 是一种在需要时计算基本块频率的方法，而不是在编译器的早期阶段立即计算所有基本块的频率。这种延迟计算的方法有助于减少分析的复杂性和计算成本。

Lazy Machine Block Frequency Analysis 的关键特点包括：

1. **按需计算**：与即时计算所有基本块频率的方法不同，Lazy 分析在需要时计算每个基本块的频率。这意味着只有在进行优化或决策时才计算特定基本块的频率。
2. **缓存和记忆**：Lazy 分析通常会使用缓存和记忆机制，以便在计算频率后将其存储，以便在未来的计算中重复使用。这有助于减少多次计算相同基本块频率的开销。
3. **避免不必要的计算**：Lazy 分析可以避免计算那些对于当前优化或决策不重要的基本块频率，从而减少计算成本。
4. **提高性能**：Lazy 分析可以提高编译器的性能，因为它避免了早期阶段不必要的频率计算，将计算焦点放在最需要的部分。
5. **灵活性**：Lazy 分析使编译器更加灵活，可以根据需要选择计算哪些基本块的频率，以满足不同的优化目标。

Lazy Machine Block Frequency Analysis 是一种资源有效的方式来处理频率信息，以帮助编译器进行优化。它可用于各种编译器阶段，如指令调度、资源分配和代码生成，以指导决策并提高程序的性能。

### 1.3.20 Block Frequency Analysis（-block-freq）

块频率分析（Block Frequency Analysis）是编译器中的一项分析工作，用于评估程序中不同基本块的执行频率。基本块是一组连续的机器指令，通常在控制流图中形成一个基本执行单元。通过了解每个基本块的执行频率，编译器可以更好地优化生成的机器代码，以提高程序的性能和效率。

以下是关于块频率分析的一些关键概念：

1. **基本块执行频率**：每个基本块都有一个关联的执行频率，表示该基本块在程序的执行过程中有多频繁执行。这通常是通过控制流图的分析和程序分析得出的。
2. **控制流图**：编译器使用程序的控制流图来表示基本块之间的执行顺序和条件分支。频率分析通常涉及构建和分析控制流图。
3. **热点分析**：频率分析还可以帮助识别程序中的热点代码区域，即执行频率高的基本块，这些区域通常是性能优化的关键目标。
4. **分支频率**：分支指令的频率信息对于决策是否进行分支预测和分支目标的选择至关重要。
5. **指令调度**：基于频率分析的信息，编译器可以进行指令调度，以最大程度地利用流水线和硬件资源。
6. **资源分配**：分析执行频率有助于合理分配处理器资源，以最大程度地减少资源争用。
7. **代码生成**：了解基本块的频率有助于生成更有效的机器代码，使高频率的基本块更容易访问。

块频率分析通常是编译器中的前期分析步骤，其结果可以用于更高级别的优化决策，如代码重排、资源分配和指令调度。通过了解每个基本块的执行频率，编译器可以更好地优化生成的机器代码，从而提高程序的性能和效率。



### 1.3.21 Lazy Block Frequency Analysis（-lazy-block-freq）

"Lazy Block Frequency Analysis" 是一种延迟计算基本块频率的分析方法，通常应用于编译器优化和代码生成。这个方法与即时计算程序中所有基本块的频率不同，而是根据需要计算特定基本块的频率，以减少分析的复杂性和计算成本。

Lazy Block Frequency Analysis 的关键特点包括：

1. **按需计算**：与即时计算所有基本块频率的方法不同，Lazy 分析仅在需要时计算特定基本块的频率。这意味着只有在进行优化、代码生成或其他需要频率信息的决策时才进行计算。
2. **缓存和记忆**：Lazy 分析通常会使用缓存和记忆机制，以便在计算频率后将其存储，以便在未来的计算中重复使用。这有助于减少多次计算相同基本块频率的开销。
3. **避免不必要的计算**：Lazy 分析可以避免计算那些对于当前优化或决策不重要的基本块频率，从而减少计算成本。
4. **提高性能**：Lazy 分析可以提高编译器的性能，因为它避免了早期阶段不必要的频率计算，将计算焦点放在最需要的部分。
5. **灵活性**：Lazy 分析使编译器更加灵活，可以根据需要选择计算哪些基本块的频率，以满足不同的优化目标。

Lazy Block Frequency Analysis 可用于各种编译器阶段，如指令调度、资源分配和代码生成，以指导决策并提高程序的性能。这种延迟计算的方法有助于减少计算开销，同时保留了频率信息的有效性，以帮助编译器更有效地优化生成的代码。

### 1.3.22 Machine Copy Propagation Pass（-machine-cp）

"Machine Copy Propagation Pass" 是 LLVM 编译器的一种优化 Pass，它专注于执行机器级别的复制传播优化。这个 Pass 用于改进生成的机器代码，以减少不必要的寄存器复制操作，提高程序的性能和效率。

机器级别的复制传播优化旨在识别和消除不必要的寄存器值复制操作，以减少指令的数量和寄存器的使用，从而减少程序的运行时间。这些优化通常通过在机器代码中识别出类似于以下形式的指令序列来实现：

1. 在一个寄存器中将一个值加载或计算。
2. 将该值复制到另一个寄存器中。
3. 然后，只有新的寄存器被用于后续的计算，而旧的寄存器不再使用。

Machine Copy Propagation Pass 会分析机器代码并进行如下操作：

1. 识别冗余的寄存器复制操作。
2. 确定复制的源寄存器和目标寄存器。
3. 将复制的源寄存器替换为目标寄存器，以减少复制操作。
4. 确保这种替代不会引入错误，例如数据依赖关系等。

这个 Pass 的主要目标是减少寄存器之间的复制操作，从而减少程序的运行时开销。这有助于提高程序的性能，特别是在需要大量寄存器操作的情况下，如计算密集型代码中。

Machine Copy Propagation Pass 是编译器中的一部分，用于生成更高效的机器代码。这是一个局部优化，通常与其他编译器 Pass 结合使用，以实现更全局和综合的性能优化。

### 1.3.23 Machine Common Subexpression Elimination（）

"Machine Common Subexpression Elimination"（机器级公共子表达式消除）是一种编译器优化技术，旨在识别并消除机器级别代码中的公共子表达式。这个优化技术有助于减少程序中的冗余计算，提高代码生成的效率和性能。

在编译器中，公共子表达式是一组指令或表达式，它们在不同的程序位置多次出现，但计算的结果是相同的。这种冗余计算可以导致不必要的开销和性能下降。Machine Common Subexpression Elimination 通过执行以下步骤来减少这种冗余计算：

1. **识别公共子表达式**：分析机器代码以确定是否存在相同的计算在不同位置重复出现。
2. **替代公共子表达式**：一旦识别到公共子表达式，编译器将选择其中一个计算并将其结果存储在一个临时寄存器中。然后，它会将这个临时寄存器的值用于替代所有其他相同的计算。
3. **更新代码**：编译器会更新机器代码，以引用新的临时寄存器而不是重复计算。

这个优化技术有助于减少程序的执行时间，因为它减少了重复计算的次数。它特别适用于计算密集型应用程序，其中相同的计算可能会多次出现。Machine Common Subexpression Elimination 通常是编译器的一个局部优化 Pass，与其他优化技术一起使用，以改善生成的机器代码的性能和效率。

### 1.3.24 Control Flow Optimizer（）

"Control Flow Optimizer" 是编译器中的一个组件或模块，负责对程序的控制流进行优化。控制流是程序中代码的执行顺序，包括条件分支、循环和函数调用。控制流优化旨在改进程序的性能、可读性和资源利用率。

控制流优化的主要任务包括：

1. **分支预测优化**：控制流优化器可以分析程序的条件分支，以帮助编译器更好地预测分支的方向，从而减少分支预测错误的概率。
2. **循环优化**：循环是程序中常见的控制流结构。控制流优化器可以进行循环展开、循环合并、循环变量优化等操作，以提高循环的性能。
3. **消除死代码**：控制流优化可以识别和消除不会被执行的代码，从而减少程序的冗余和提高执行效率。
4. **函数内联**：通过内联函数调用，控制流优化可以减少函数调用的开销，从而提高程序的性能。
5. **控制流图优化**：控制流优化器可以改进控制流图的结构，使其更紧凑和可读性更好。
6. **优化跳转表**：跳转表是一种常见的控制流结构，控制流优化可以改进跳转表的性能。
7. **异常处理优化**：异常处理是控制流的一部分，控制流优化可以优化异常处理代码，减少异常处理开销。
8. **函数间跳转优化**：优化函数间的跳转，减少函数调用和返回的开销。

控制流优化是编译器中的一个关键组件，旨在提高程序的性能和资源利用率。它通常与其他编译器优化技术一起使用，以生成更高效的机器代码。不同编译器和编程语言可能采用不同的控制流优化策略和技术。

### 1.3.25 Machine Optimization Remark Emitter（-machine-opt-remark-emitter）

"Machine Optimization Remark Emitter" 是 LLVM 编译器中的一个组件，用于生成机器级别的优化备注（remarks）。这些优化备注是编译器生成的信息，用于记录编译器优化的过程和结果。这些备注通常用于调试、性能分析和编译器优化的评估。

Machine Optimization Remark Emitter 的主要功能包括：

1. **生成优化备注**：在编译器的优化流程中，Machine Optimization Remark Emitter 会生成各种类型的优化备注，记录关于代码优化的信息。这些信息可以包括已经应用的优化、未能应用的优化、代码变换、性能改进等。
2. **记录优化决策**：Emitter 会记录编译器在代码生成过程中所做的优化决策，这有助于开发人员了解编译器如何处理源代码，并可以用于后续的分析和调试。
3. **性能分析**：优化备注对于性能分析非常有用，因为它们提供了有关编译器如何改进程序性能的信息。这些信息可以帮助开发人员识别性能瓶颈和优化机会。
4. **调试和反馈**：开发人员可以使用优化备注来调试编译器的优化问题，查看哪些优化被应用，哪些未能应用，以及为什么。这有助于改进编译器的性能和质量。

Machine Optimization Remark Emitter 是 LLVM 编译器中的一个重要工具，它可以用于生成丰富的机器级别的优化信息，以帮助开发人员更好地理解编译器的行为并进行性能分析。这对于优化程序以提高性能和效率非常有帮助。

### 1.3.26 Branch Related Passes

#### 1.3.26.1 Lazy Branch Probability Analysis（-lazy-branch-prob）

"Lazy Branch Probability Analysis" 是一种编译器分析技术，用于估计程序中分支指令（如条件分支或跳转）的执行概率，以帮助优化编译器生成更高效的代码。Lazy Branch Probability Analysis 采用一种延迟计算的方法，只在需要时进行分支概率估计，以降低分析的成本。

Lazy Branch Probability Analysis 的关键特点包括：

1. **按需计算**：与即时计算所有分支概率的方法不同，Lazy 分析仅在需要时计算特定分支的执行概率。这减少了不必要的分析和计算成本。
2. **缓存和记忆**：Lazy 分析通常使用缓存和记忆机制，以便在计算分支概率后将其存储，以便在未来的计算中重复使用。这有助于减少多次计算相同分支的概率的开销。
3. **分支概率信息**：Lazy 分析的主要目标是估计分支指令的概率，即分支是否被执行以及执行的频率。这有助于编译器更好地进行分支预测，从而减少分支预测错误的概率。
4. **指令调度和优化**：分支概率信息对于指令调度、资源分配和代码生成等编译器优化步骤非常重要，因为它可以帮助编译器做出更明智的决策。

Lazy Branch Probability Analysis 通常用于编译器的前端和后端阶段，以提高生成的代码的性能和效率。这种延迟计算的方法有助于减少计算开销，同时保留了分支概率信息的有效性，以帮助编译器更好地优化生成的代码。分支概率信息对于分支预测、指令调度和其他编译器优化非常重要。

#### 1.3.26.2 Branch Probability Analysis（-branch-prob）

分支概率分析（Branch Probability Analysis）是编译器中的一个重要分析技术，用于评估程序中条件分支的执行概率。条件分支通常包括if语句、switch语句和循环中的条件判断等。分支概率分析的目标是估计在程序执行时每个条件分支被执行的频率，以帮助编译器更好地进行分支预测和生成更有效的机器代码。

以下是关于分支概率分析的一些关键概念：

1. **分支概率**：分支概率是一个百分比或概率值，表示条件分支被执行的可能性。例如，一个分支概率为70%表示该分支在大多数情况下会被执行。
2. **分支频率**：分支频率是指条件分支被执行的次数。分支概率可以根据分支频率来估算。
3. **控制流图**：编译器通常使用程序的控制流图来表示条件分支和程序的执行流程。分支概率分析通常涉及构建和分析控制流图。
4. **分支目标预测**：分支概率分析对于决定是否进行分支预测以及分支预测目标的选择至关重要。分支概率信息可以帮助编译器决定如何更好地优化分支预测。
5. **代码生成**：分支概率分析还可以影响生成的机器代码，以便更好地利用分支指令的硬件支持。
6. **循环优化**：分支概率信息对于循环中的条件分支优化非常重要，因为它可以帮助编译器更好地执行循环展开、循环合并和循环优化等操作。

分支概率分析通常是编译器的前期分析步骤，其结果可以用于更高级别的优化决策，如指令调度、资源分配和代码生成。通过了解条件分支的执行概率，编译器可以更好地优化生成的机器代码，以提高程序的性能和效率。

#### 1.3.26.3 Branch Probability Basic Block Placement（-branch-folder）

"Branch Probability Basic Block Placement" 是编译器中的一种优化技术，它涉及对基本块（Basic Block）的布局进行调整，以改善程序的性能，减少分支预测错误的概率。这个优化技术侧重于在控制流图中重新排列基本块的顺序，以根据分支概率信息来更好地组织代码。

关键概念和步骤包括：

1. **分支概率信息**：首先，进行分支概率分析，以估计每个条件分支的执行概率。这可以通过静态分析或基于程序的运行时信息来获取。
2. **基本块布局**：分支概率基本块布局会重新排列控制流图中的基本块，使得高概率执行的路径更有可能被顺序执行，从而减少分支预测错误的可能性。
3. **热路径布局**：基于分支概率信息，将那些具有高概率执行路径的基本块放置在紧邻彼此的位置，以减少分支预测错误的概率。
4. **冷路径布局**：将那些执行概率较低的基本块放置在远离热路径的位置，从而减少对这些冷路径的分支预测和执行开销。
5. **性能提升**：通过更好地组织基本块的布局，可以减少不必要的分支预测错误，从而提高程序的性能和效率。
6. **指令调度和资源分配**：基于新的基本块布局，编译器可以执行指令调度和资源分配，以最大程度地减少资源争用并提高执行效率。

分支概率基本块布局是一种与控制流优化密切相关的技术，有助于改进生成的机器代码的性能。它通常是编译器中的一个局部优化 Pass，与其他优化技术一起使用，以实现更全局和综合的性能优化。这有助于降低分支预测错误的概率，提高程序的执行效率。

#### 1.3.26.4 Branch Relaxation Pass（-branch-relaxation）

"Branch Relaxation Pass"（分支放宽优化）是编译器中的一种优化技术，旨在改善分支指令的执行效率和降低分支预测错误的概率。这个优化技术特别适用于处理复杂的条件分支和分支目标。

分支放宽优化通常包括以下方面的工作：

1. **复杂分支优化**：有些分支指令可能非常复杂，包括多个条件、嵌套分支和逻辑运算。分支放宽优化可以尝试简化这些复杂分支，将其分解为更简单的条件分支或将多个分支合并为一个。
2. **分支目标重定向**：当编译器无法有效地预测分支目标时，分支放宽优化可以尝试重新定向分支目标，使其更容易预测，从而减少分支预测错误的概率。
3. **延迟分支**：分支放宽优化可以引入分支延迟，即在分支条件被计算之前执行其他指令，从而提高指令流水线的吞吐量。
4. **性能统计**：这种优化通常需要收集分支执行的统计信息，以确定哪些分支需要进行放宽优化，并如何进行放宽。这包括估计分支概率、分支频率和分支目标的可预测性。
5. **指令调度**：分支放宽优化可以影响指令调度策略，以更好地适应放宽后的分支指令。
6. **资源分配**：优化后的分支指令可能需要更少的资源或有不同的资源需求，因此需要进行资源分配的调整。

分支放宽优化是一种复杂的编译器优化，通常需要深入了解硬件体系结构和分支预测机制，以有效地改进程序的性能。这种优化技术旨在减少分支开销，提高程序的性能，并降低分支预测错误的概率。

#### 1.3.26.5  Machine Branch Probability Analysis（-machine-branch-prob）

"Machine Branch Probability Analysis" 是一种针对机器代码级别的分支概率分析技术，用于估计程序中分支指令的执行概率。这种技术旨在帮助编译器和优化器更好地优化生成的机器代码，以降低分支预测错误的概率，提高程序的性能。

Machine Branch Probability Analysis 主要包括以下方面：

1. **分支概率估算**：通过分析程序的控制流图和执行路径，Machine Branch Probability Analysis 估计每个分支指令（如条件分支或跳转指令）被执行的概率。这有助于编译器了解哪些分支是高概率分支，哪些是低概率分支。
2. **分支目标预测**：了解分支概率有助于编译器更好地进行分支目标预测。分支目标预测是指编译器尝试猜测分支指令将转移到哪个目标地址，以减少分支预测错误。
3. **分支频率信息**：Machine Branch Probability Analysis 还可以提供有关分支指令执行频率的信息。这有助于指导编译器在代码生成和指令调度中做出更明智的决策。
4. **性能优化**：基于分支概率信息，编译器可以执行优化，如基本块布局、循环展开和分支放宽，以提高程序的性能。
5. **资源分配**：分支概率信息对于资源分配非常重要，因为它有助于编译器合理分配处理器资源，以减少资源争用和提高执行效率。

Machine Branch Probability Analysis 通常是编译器的一个关键组件，与其他编译器优化技术一起使用，以生成更高效的机器代码。通过了解分支指令的执行概率和频率，编译器可以更好地进行分支预测、指令调度和资源分配，从而提高程序的性能和效率。

### 1.3.27 RISC-V Related Pass

#### 1.3.27.1 RISCV DAG->DAG Pattern Instruction Selection

"RISCV DAG->DAG Pattern Instruction Selection" 是 LLVM 中与 RISC-V 架构相关的一项编译器优化工作，特别是在代码生成阶段。这一过程涉及将 DAG（有向无环图，通常表示高级 IR 到低级 IR 的转换）到 DAG 的模式匹配，以生成最终的指令序列。

具体来说，这个优化步骤有以下几个关键方面：

1. **DAG 到 DAG 转换**：在编译过程中，源代码首先被转化为抽象语法树（AST），然后进一步转化为数据流图（DAG）。DAG 表示了程序中的计算和数据依赖关系。
2. **模式匹配**：RISC-V DAG->DAG Pattern Instruction Selection 阶段涉及对 DAG 进行模式匹配。模式通常表示了一组抽象操作，可以被翻译成特定的 RISC-V 指令序列。这个阶段的目标是查找 DAG 中与模式匹配的部分，以生成对应的指令。
3. **指令生成**：一旦找到匹配的模式，编译器将生成相应的 RISC-V 指令序列。这些指令将用于实际的机器代码生成。
4. **优化**：除了指令选择，这个阶段还可以包括一些局部优化，以改善生成的指令序列的性能和效率。

RISC-V DAG->DAG Pattern Instruction Selection 是 RISC-V 架构编译器的一部分，旨在将高级源代码转化为针对 RISC-V 处理器的机器代码。这个过程通常涉及从高级语言表示到底层机器指令的多个阶段，其中模式匹配和指令生成是其中的关键步骤。这有助于确保生成的机器代码能够充分利用 RISC-V 处理器的特性，同时提供高性能和效率。

#### 1.3.27.2 RISCV Merge Base Offset（-riscv-merge-base-offset）





#### 1.3.27.3 RISCV Insert VSETVLI pass（-riscv-insert-vsetvli）



#### 1.3.27.4 RISCV Make Compressible（-riscv-make-compressible）



#### 1.3.27.5 RISCV pseudo instruction expansion pass（-riscv-expand-pseudo）

"RISCV pseudo instruction expansion pass" 是 LLVM 编译器中的一个 Pass，专门用于处理 RISC-V 架构的伪指令扩展。在 RISC-V 架构中，伪指令是一种便于编程和代码编写的抽象指令，通常会在代码生成的过程中被扩展为实际的基本指令。

这个 Pass 的主要功能是将伪指令转化为一个或多个实际的 RISC-V 基本指令，以便进行后续的代码生成和优化。这个过程有助于编译器生成与 RISC-V 架构兼容的可执行代码。

一些伪指令可能包含高级抽象操作，而扩展这些伪指令通常需要在低级机器代码级别上执行多个基本指令。这个 Pass 负责将这些高级操作转化为等效的基本指令序列，以确保程序在 RISC-V 处理器上正确执行。

总之，"RISCV pseudo instruction expansion pass" 是一个用于将 RISC-V 架构中的伪指令扩展为等效的基本指令序列的编译器 Pass。这有助于确保生成的机器代码能够在 RISC-V 处理器上正确运行。

#### 1.3.27.6 RISCV atomic pseudo instruction expansion pass（-riscv-expand-atomic-pseudo）

"RISCV atomic pseudo instruction expansion pass" 是 LLVM 编译器中的一个 Pass，用于处理 RISC-V 架构中的原子伪指令扩展。RISC-V 架构支持原子操作，以确保多线程并发执行时对共享内存的访问是原子的，从而避免竞态条件和数据不一致。

这个 Pass 的主要功能是将原子伪指令转化为一个或多个实际的 RISC-V 基本指令，以确保在多线程环境下正确执行原子操作。这种扩展是必要的，因为原子操作通常包含多个步骤，涉及到内存的读取、计算和写入，需要在执行期间保持原子性。

一些原子伪指令是高级抽象操作，而它们的扩展通常需要在底层机器代码级别上执行多个基本指令。这个 Pass 负责将这些高级原子操作转化为等效的基本指令序列，以确保原子性操作。

总之，"RISCV atomic pseudo instruction expansion pass" 是一个用于将 RISC-V 架构中的原子伪指令扩展为等效的基本指令序列的编译器 Pass。这有助于确保在多线程环境下正确执行原子操作，防止竞态条件和数据不一致。这些原子操作对于多线程编程和并发控制非常重要。

#### 1.3.27.7 RISCV Assembly Printer（）

RISC-V Assembly Printer（RISC-V 汇编打印机）是一个用于将RISC-V指令集架构的机器码或汇编代码转化为可阅读的文本形式的工具或组件。这个工具通常用于将机器码或二进制指令以可读的汇编语言形式呈现，以便程序员、调试器和开发人员能够更容易地理解和分析程序的执行。

RISC-V Assembly Printer 的功能通常包括：

1. **反汇编**：将二进制机器码转化为可读的汇编语言，以帮助程序员理解程序的执行路径。
2. **语法高亮**：为汇编代码提供语法高亮，以区分不同的指令、寄存器和操作数。
3. **注释支持**：允许在汇编代码中包含注释，以提供关于代码目的和功能的额外信息。
4. **格式化**：以人类可读的方式格式化代码，使其更易于阅读和理解。
5. **生成可执行汇编代码**：生成可供程序员修改和调试的汇编代码。
6. **调试信息**：在汇编代码中包含源代码行号、变量名等调试信息，以帮助调试器进行源代码级别的调试。

RISC-V Assembly Printer 在开发和调试过程中非常有用，因为它使程序员能够更轻松地分析和理解程序的行为，以及进行代码审查和调试。它还可以用于反汇编二进制文件，以还原程序的源代码，或者用于从汇编代码生成二进制可执行文件。

### 1.3.28 Machine code sinking（-machine-sink）

"Machine code sinking" 是编译器优化中的一种技术，用于提高生成的机器代码的性能和效率。这项优化旨在将计算和操作移动到程序的更远位置，从而减少指令流水线的停顿和提高执行效率。

具体来说，"Machine code sinking" 包括以下关键概念和步骤：

1. **指令移动**：在分析程序的控制流图时，编译器识别可以被移动到较远位置的指令。这些指令可能是计算密集型或具有延迟操作的指令。
2. **降低指令流水线停顿**：将这些指令移动到更远的位置可以减少指令流水线的停顿，因为在执行这些指令之前，CPU 可以继续执行其他指令。
3. **资源分配优化**："Machine code sinking" 还可以涉及资源分配的优化。将指令移到更远的位置可能需要重新分配处理器资源，以确保没有资源争用。
4. **指令调度**：编译器通常需要重新安排指令的顺序，以确保数据依赖关系和控制依赖关系得到满足，同时充分利用 CPU 的功能单元。
5. **性能改进**："Machine code sinking" 的目标是提高程序的性能和效率，通过减少指令流水线停顿来加速程序的执行。

这项优化技术通常在编译器的代码生成阶段进行，以确保生成的机器代码能够更好地利用目标体系结构的特性，从而提高程序的性能。通过将计算和操作移到更远的位置，"Machine code sinking" 可以降低指令流水线的停顿，减少性能瓶颈，并改善程序的执行效率。

### 1.3.29 Machine Instruction Scheduler（-machine-scheduler）

Machine Instruction Scheduler（机器指令调度器）是编译器优化中的一个关键组件，它负责对生成的机器指令进行重新排序，以充分利用计算机硬件的功能单元，减少指令流水线停顿，提高程序的执行效率。

机器指令调度器的主要功能包括：

1. **指令重排**：分析指令之间的数据依赖关系和控制依赖关系，然后重新排列指令的执行顺序，以最大程度地减少指令之间的等待时间，从而加速程序的执行。
2. **资源分配**：考虑计算机硬件的功能单元，如整数单元、浮点单元和存储单元，以确保指令被分配到适当的资源上，以避免资源争用。
3. **分支目标预测**：通过合理的指令调度，帮助改进分支目标预测，以减少分支预测错误。
4. **延迟槽填充**：在分支指令之后填充延迟槽，以充分利用流水线中的空闲周期。
5. **指令选择**：根据目标体系结构的特性，选择最合适的指令序列。
6. **性能优化**：指令调度器的主要目标是提高程序的性能和效率，通过合理地调度指令以减少资源争用和提高硬件资源的利用率。

机器指令调度器通常在编译器的代码生成阶段工作，以确保生成的机器代码在目标体系结构上能够达到最佳性能。不同的目标体系结构和硬件架构可能需要不同的指令调度策略。这使得指令调度是一个复杂的编译器优化领域，需要深入了解目标体系结构和硬件特性，以制定最佳的调度策略。

### 1.3.30 Bundle Machine CFG Edges

"Bundle Machine CFG Edges" 是编译器中一种与优化和代码生成有关的操作，通常用于改善生成的机器代码的性能和效率。这个操作主要涉及优化控制流图（Control Flow Graph，CFG）中的边缘以减少分支开销，从而提高程序的执行效率。

具体来说，"Bundle Machine CFG Edges" 包括以下关键概念和步骤：

1. **控制流图分析**：首先，编译器分析程序的控制流图，该图表示程序中不同基本块之间的控制依赖关系和跳转条件。
2. **边缘合并**：在控制流图中，存在一些相邻的基本块之间的边缘可能可以合并。这意味着编译器可以将多个条件分支合并为一个，减少分支指令的数量。
3. **跳转条件优化**：合并边缘可能需要优化条件跳转的计算，以确保适当的控制流。
4. **控制流优化**：合并边缘还可以涉及控制流优化，以简化程序的控制流路径。
5. **性能改进**：通过减少分支开销，"Bundle Machine CFG Edges" 旨在提高程序的性能和执行效率。

这种操作通常在编译器的中间或后端阶段执行，以确保生成的机器代码能够更好地利用目标体系结构的特性。通过优化控制流图中的边缘，可以减少分支预测错误和分支指令的执行开销，从而提高程序的性能。

### 1.3.31 PostRA Machine Sink（-postra-machine-sink）

"PostRA Machine Sink" 是 LLVM 编译器中的一个优化步骤，用于在寄存器分配（Register Allocation，RA）后，进一步优化生成的机器代码。具体来说，它是一种寄存器分配后的机器指令调度优化，旨在提高程序的性能和执行效率。

这个优化步骤的主要任务是将机器指令重新排序，以减少流水线停顿、降低资源争用，以及最大程度地利用目标处理器的功能单元。这有助于改善生成的机器代码的性能，并提高程序的执行效率。

主要特点和步骤包括：

1. **指令重排**：分析已经分配了寄存器的机器指令，然后重新排列这些指令以最大程度地减少流水线停顿和资源争用。
2. **资源分配优化**：考虑目标处理器的硬件资源，包括整数单元、浮点单元等，以确保指令被分配到适当的资源上，避免资源争用。
3. **分支目标预测**：通过合理的指令调度，帮助改进分支目标预测，以减少分支预测错误。
4. **延迟槽填充**：在分支指令之后填充延迟槽，以充分利用流水线中的空闲周期。
5. **指令选择**：根据目标体系结构的特性，选择最合适的指令序列。
6. **性能改进**："PostRA Machine Sink" 的目标是提高程序的性能和效率，通过合理地调度指令以减少资源争用和提高硬件资源的利用率。

这种优化通常在寄存器分配之后执行，以确保生成的机器代码能够更好地利用目标体系结构的特性，从而提高程序的性能。通过将计算和操作移到更远的位置，"PostRA Machine Sink" 可以降低指令流水线的停顿，减少性能瓶颈，并改善程序的执行效率。

### 1.3.32 Analyze Machine Code For Garbage Collection

"Analyze Machine Code For Garbage Collection" 意味着分析机器代码以确定垃圾收集（Garbage Collection）的机会和需求。垃圾收集是一种内存管理技术，用于自动回收不再需要的内存对象，以减少内存泄漏和提高程序的内存利用率。

在分析机器代码以进行垃圾收集时，可以考虑以下几个方面：

1. **对象生存时间分析**：分析每个对象的生存时间，以确定哪些对象是临时对象，哪些对象可能会长时间存在。这有助于垃圾收集器更好地了解何时回收对象。
2. **内存分配模式**：了解内存分配模式，包括对象的大小和分配方式，有助于选择合适的垃圾收集算法。例如，针对小对象和大对象可以使用不同的策略。
3. **根集分析**：确定程序中的根集，即可以从程序堆栈、寄存器和全局变量访问到的对象引用。这些根集对象不应被回收。
4. **引用关系分析**：分析对象之间的引用关系，以构建对象图，这有助于垃圾收集器识别可达对象和不可达对象。
5. **对象标记和回收策略**：选择适当的垃圾收集策略，如标记-清除、复制、标记-整理等，根据机器代码的特性和需求。
6. **垃圾收集器集成**：将垃圾收集器的逻辑集成到机器代码中，以定期识别和回收不再使用的对象。
7. **性能监测**：在分析机器代码的同时，监测垃圾收集器的性能，以确保它不会成为程序的性能瓶颈。

在嵌入式系统、实时系统和性能敏感的应用中，对机器代码进行垃圾收集分析至关重要，以确保高效的内存管理和避免不必要的垃圾收集开销。这通常需要深入了解目标体系结构、应用程序特性和垃圾收集算法，以执行有效的分析和优化。

### 1.3.33 Machine Module Information（-machinemoduleinfo）

"Machine Module Information" 可能是指 LLVM 编译器中的一个模块（Module）级别的信息或数据结构，用于描述和存储与目标机器相关的信息。这些信息通常包括与目标体系结构、硬件特性和机器代码生成相关的数据。

在 LLVM 中，编译器通常会创建一个抽象的中间表示（Intermediate Representation，IR），其中包含与源代码无关的信息。然后，这个 IR 将被进一步转化为与目标机器相关的机器代码。"Machine Module Information" 可能用于在这两个层次之间传递和存储信息，以便在生成机器代码时进行参考和优化。

"Machine Module Information" 可能包括以下内容：

1. **目标机器信息**：描述目标机器的架构、寄存器文件、指令集和特性。
2. **调度信息**：有关指令调度和资源分配的信息，以帮助编译器在生成机器代码时优化指令顺序。
3. **数据布局信息**：关于数据布局和内存对齐的信息，以确保生成的机器代码与目标机器的内存模型兼容。
4. **栈帧信息**：描述函数调用和栈帧设置的信息，以便在生成代码时正确地设置和管理栈帧。
5. **全局变量信息**：与全局变量的存储、布局和访问相关的信息。
6. **链接信息**：与目标机器的链接和可执行文件格式相关的信息。

"Machine Module Information" 的确切内容和结构可能取决于编译器的实现和目标机器的特性。这些信息在编译器的各个阶段，特别是代码生成阶段，起着关键作用，以确保生成的机器代码在目标机器上正确运行并具有良好的性能。这些信息通常用于指导编译器的优化和代码生成决策。

### 1.3.34 Post-RA pseudo instruction expansion pass（-postrapseudos）

"Post-RA pseudo instruction expansion pass" 是 LLVM（低级虚拟机）编译器基础设施中的一个步骤，发生在寄存器分配（RA）之后。它涉及将伪指令扩展或转化为实际的机器指令。

在这个步骤中会发生以下操作：

1. **寄存器分配（RA）**：在 "Post-RA pseudo instruction expansion pass" 之前，编译器已经执行了寄存器分配，将虚拟寄存器分配给物理寄存器。
2. **伪指令**：伪指令是对代码中某些操作的抽象、高级表示。这些伪指令可能无法直接映射到单个机器指令，可能代表复杂的操作。
3. **扩展**：在这个步骤中，编译器将这些伪指令扩展或转化为实际的机器指令序列。这些机器指令是特定于目标体系结构的，代表执行所需的低级操作。
4. **优化**：在某些情况下，这个步骤也可能对扩展的机器代码应用进一步的优化，以提高代码质量和性能。

"Post-RA pseudo instruction expansion pass" 的目的是弥合高级、与体系结构无关的代码表示和底层、特定于目标的机器代码之间的差距。它确保编译器生成的代码既高效，又正确地反映了目标体系结构的功能。

这个步骤特别重要，因为它确保代码以一种形式存在，可以直接在目标硬件上执行，考虑了目标体系结构的具体指令和寻址模式。它在编译过程的最后步骤中发挥了关键作用，并有助于在目标平台上高效执行编译后的代码。



### 1.3.35 Post RA top-down list latency scheduler（-post-RA-sched）

"Post RA top-down list latency scheduler" 是 LLVM 编译器中的一个优化步骤，它发生在寄存器分配（RA，Register Allocation）后，旨在进一步优化生成的机器代码以提高程序的性能。

这个步骤的核心任务是通过考虑指令的延迟（latency）和资源的可用性，重新排序和调度生成的机器指令，以减少流水线停顿，提高程序的执行效率。这个调度过程是基于顶部（top-down）的，意味着从程序的入口点向下分析代码来确定指令的执行顺序。

主要特点和步骤包括：

1. **指令重排**：根据指令之间的数据依赖关系和控制依赖关系，重新排列指令的执行顺序，以最大程度地减少指令之间的等待时间，从而加速程序的执行。
2. **资源分配优化**：考虑目标处理器的硬件资源，如整数单元、浮点单元等，以确保指令被分配到适当的资源上，避免资源争用。
3. **延迟槽填充**：在分支指令之后填充延迟槽，以充分利用流水线中的空闲周期。
4. **指令选择**：根据目标体系结构的特性，选择最合适的指令序列。
5. **性能改进**："Post RA top-down list latency scheduler" 的目标是提高程序的性能和效率，通过合理地调度指令以减少资源争用和提高硬件资源的利用率。

这种调度步骤通常在编译器的中间或后端阶段执行，以确保生成的机器代码能够更好地利用目标体系结构的特性。通过将计算和操作移到更远的位置，"Post RA top-down list latency scheduler" 可以降低指令流水线的停顿，减少性能瓶颈，并改善程序的执行效率。

### 1.3.36 Detect Dead Lanes（-detect-dead-lanes）

"Detect Dead Lanes" 是一个与矢量处理器和SIMD（单指令多数据）并行性相关的概念。在这个背景下，"通道" 指的是向量或SIMD指令中的个别元素。

检测死亡通道意味着识别和消除向量或SIMD指令中不会对最终结果产生影响的计算或操作。死亡通道可能发生在向量中的某些元素不影响计算结果的情况下，但处理器仍然对这些元素执行操作，这可能会浪费计算资源。

检测死亡通道通常涉及对代码的静态或动态分析，以确定某些通道何时可以确定为不会影响结果。一旦检测到，编译器或硬件可以优化代码，跳过对这些通道的不必要操作。这种优化有助于减少计算量，可以更好地利用资源，并改善矢量和SIMD处理的性能。

检测和消除死亡通道是在矢量化和SIMD并行性的背景下的一种重要的优化技术，以有效利用可用的硬件资源，并提高程序的整体执行效率。

### 1.3.37 Finalize ISel and expand pseudo-instructions（-finalize-isel）

"Finalize ISel and expand pseudo-instructions" 是编译器中的两个关键步骤，通常发生在代码生成阶段，特别是在选择指令阶段 (ISel，Instruction Selection) 之后。这些步骤涉及确保生成的机器代码在目标体系结构上正确、高效地执行。

1. **Finalize ISel (指令选择完成)**: 在 ISel 阶段，编译器根据源代码中的中间表示（IR）和目标体系结构的特性选择适当的机器指令。 "Finalize ISel" 阶段用于完成指令选择的最后步骤，通常包括以下任务：

   - 解决剩余的指令选择问题。
   - 确保所有源代码的操作都有对应的目标机器指令。
   - 处理特殊情况和边界情况。

   "Finalize ISel" 旨在确保生成的指令序列完整、合法和准确。

2. **Expand Pseudo-Instructions (扩展伪指令)**: 在编译过程中，伪指令（Pseudo-Instructions）是一种高级表示，通常用于描述高级编程语言中的操作或不直接映射到目标机器指令的操作。 "Expand Pseudo-Instructions" 阶段涉及将这些伪指令扩展成实际的目标机器指令。

   - 这包括将伪指令翻译成目标机器指令的序列。
   - 处理伪指令中的控制流和数据操作，以确保正确的执行。
   - 优化扩展后的指令序列，以提高代码质量和性能。

   扩展伪指令的过程旨在将高级源代码中的抽象操作映射到目标机器的具体操作。

通过 "Finalize ISel and expand pseudo-instructions" 这两个步骤，编译器确保了生成的机器代码是完整、合法、高效且准确的，以便在目标体系结构上正确运行和获得最佳性能。这些步骤是代码生成阶段的关键组成部分。

### 1.3.38 Prologue/Epilogue Insertion & Frame Finalization（-prologepilog）

"Prologue/Epilogue Insertion & Frame Finalization" 是编译器代码生成阶段中的两个关键步骤，通常发生在函数调用和返回时，涉及设置和恢复函数的执行环境以及最终化函数的栈帧（stack frame）。

1. **Prologue/Epilogue Insertion (序言/尾声插入)**:
   - **Prologue** 是函数开头的代码，用于设置函数的执行环境，通常包括保存寄存器状态、分配栈空间等。
   - **Epilogue** 是函数结尾的代码，用于清理函数的执行环境，通常包括恢复寄存器状态、释放栈空间等。
   - 插入 Prologue 和 Epilogue 代码确保函数的正确执行和返回。
2. **Frame Finalization (栈帧最终化)**:
   - 在函数中，栈帧是用于存储局部变量和其他与函数执行相关的数据的一块内存区域。
   - Frame Finalization 阶段涉及确定栈帧的最终大小、局部变量的偏移、参数传递方式等。
   - 它还可能包括栈帧的对齐和布局，以确保访问栈上的数据是高效的。

这两个步骤通常在函数的编译期间执行，以确保函数的正确性和性能。它们与函数调用、参数传递、栈管理和寄存器状态恢复等相关，这些都是编译器和目标机器体系结构之间的细节。

最终，"Prologue/Epilogue Insertion & Frame Finalization" 是编译器在将高级源代码转化为目标机器代码时所需的关键步骤，以确保生成的代码在目标体系结构上正确执行，并且在函数调用和返回时维护正确的执行环境。

### 1.3.39 Register Related Passes

#### 1.3.39.1 Simple Register Coalescing(-simple-register-coalescing)

"Simple Register Coalescing" 是编译器中的寄存器优化技术，用于减少程序中的寄存器分配冗余，从而提高生成的机器代码的性能和效率。这个技术的目标是合并或共享分配给不同虚拟寄存器的物理寄存器，以减少寄存器之间的数据传输和提高指令级并行性。

"Simple Register Coalescing" 主要包括以下步骤和特点：

1. **寄存器分配后的优化**：这个过程通常发生在寄存器分配之后。在寄存器分配过程中，虚拟寄存器被映射到物理寄存器，但这可能会导致一些额外的寄存器传输操作。"Simple Register Coalescing" 旨在消除这些额外的传输。
2. **合并寄存器**：该技术尝试合并或共享被分配给不同虚拟寄存器的物理寄存器。这可以减少寄存器之间的数据传输，减小寄存器之间的依赖关系，并减少指令的执行开销。
3. **数据流分析**：为了确定哪些寄存器可以安全地合并，编译器执行数据流分析，以了解哪些变量在同一时间点是否都需要被激活。
4. **优化约束**：在合并寄存器时，编译器必须遵循寄存器间的数据依赖关系，以确保程序的正确性。这可能涉及到考虑指令的执行顺序以及硬件约束。

"Simple Register Coalescing" 通常用于提高生成的机器代码的性能和效率，特别是在寄存器稀缺的情况下。这种优化技术有助于减少寄存器间数据传输的次数，提高指令级并行性，减少存储器访问，从而提高程序的执行速度。然而，它的实现可能涉及到复杂的数据流分析和约束优化，因此在编译器中有多种不同的方法和策略来执行这个任务。

#### 1.3.39.2 Rename Disconnected Subregister Components(-rename-independent-subregs)

"Rename Disconnected Subregister Components" 是编译器中的一项寄存器分配（Register Allocation）优化技术，用于改进程序中虚拟寄存器和物理寄存器之间的映射，以减少数据传输和提高指令级并行性。

在某些情况下，寄存器分配可能导致虚拟寄存器的部分子寄存器（Subregister Components）没有被正确映射到物理寄存器的子寄存器上。这可能会导致额外的寄存器传输操作和性能损失。"Rename Disconnected Subregister Components" 的目标是解决这个问题，确保虚拟寄存器的所有子寄存器都正确映射到物理寄存器。

主要步骤和特点包括：

1. **识别未连接的子寄存器**：首先，编译器识别哪些虚拟寄存器的子寄存器没有正确映射到物理寄存器的子寄存器上。这些未连接的子寄存器通常是因为寄存器分配过程中的某些约束或决策导致的。
2. **重新映射子寄存器**：在识别未连接的子寄存器后，编译器尝试重新映射这些子寄存器，以确保它们都正确地连接到物理寄存器的子寄存器上。这可能涉及更改虚拟寄存器的寄存器分配，以适应正确的映射。
3. **数据流分析**：为了确定正确的重新映射，编译器执行数据流分析，以了解哪些子寄存器是活跃的，以及在哪些指令中它们被使用。
4. **优化约束**：重新映射子寄存器时，编译器必须遵循寄存器间的数据依赖关系和硬件约束，以确保程序的正确性。

"Rename Disconnected Subregister Components" 有助于减少数据传输、降低指令级并行性的开销，提高程序的执行速度。这种优化技术通常在编译器的寄存器分配和代码生成阶段执行，以确保生成的机器代码在目标体系结构上能够更高效地执行。然而，它的实现可能涉及复杂的数据流分析和寄存器映射调整。

#### 1.3.39.3 Virtual Register Map(-virtregmap)

"Virtual Register Map" 是编译器中的一个数据结构或机制，用于跟踪虚拟寄存器（Virtual Registers）与物理寄存器（Physical Registers）之间的映射关系。虚拟寄存器是在编译器内部使用的抽象寄存器，而物理寄存器是目标机器上的实际寄存器。

这个数据结构在编译器的寄存器分配（Register Allocation）阶段和代码生成阶段起着重要作用，具体功能如下：

1. **虚拟寄存器管理**：虚拟寄存器是编译器内部使用的符号名称，用于表示程序中的临时变量和中间计算结果。"Virtual Register Map" 负责管理这些虚拟寄存器，分配物理寄存器，并跟踪它们在代码中的使用。
2. **寄存器分配**：在寄存器分配阶段，编译器需要为虚拟寄存器选择合适的物理寄存器，并记录这些分配关系。"Virtual Register Map" 跟踪哪些虚拟寄存器被映射到了哪些物理寄存器，以便在代码生成阶段生成正确的机器代码。
3. **代码生成**：在代码生成阶段，编译器使用 "Virtual Register Map" 中的信息，将虚拟寄存器引用转化为目标机器上的实际物理寄存器引用。这确保生成的机器代码正确地使用了可用的寄存器资源。
4. **寄存器重用**："Virtual Register Map" 还可以跟踪虚拟寄存器的生命周期和重用情况。一些虚拟寄存器可能在不同的代码块之间被重复使用，因此需要适当地分配和释放物理寄存器。

总之，"Virtual Register Map" 是编译器中的一个关键数据结构，它有助于管理虚拟寄存器的映射关系，确保正确的寄存器分配和代码生成，以生成有效且正确的机器代码。这对于编译器的性能和正确性至关重要。

#### 1.3.39.4 Live Register Matrix(-liveregmatrix)

"Live Register Matrix"（活跃寄存器矩阵）是编译器中的一种数据结构，用于跟踪寄存器的活跃性和它们在程序中的使用情况。它在寄存器分配和代码优化阶段起着关键作用，帮助编译器确定哪些寄存器在哪些代码块中是活跃的，以便进行有效的寄存器分配和生成高效的机器代码。

关键特点和作用：

1. **活跃性跟踪**：Live Register Matrix 跟踪每个寄存器的活跃性，即在程序的哪些部分（基本块或指令）寄存器被使用和修改。
2. **数据流分析**：Live Register Matrix 使用数据流分析技术，通过遍历控制流图来确定寄存器的活跃性。这有助于编译器了解哪些寄存器的值在程序的不同部分需要保持，以及哪些可以被释放或复用。
3. **寄存器分配**：在寄存器分配阶段，编译器使用 Live Register Matrix 信息来决定哪些寄存器应该被分配给虚拟寄存器，以满足程序的寄存器需求。活跃寄存器的信息有助于避免寄存器冲突和优化分配策略。
4. **寄存器重命名**：在需要时，编译器可以使用活跃寄存器信息来执行寄存器重命名。这允许在代码中使用相同的寄存器名，而不会产生数据依赖问题。
5. **指令调度和代码生成**：Live Register Matrix 的信息还有助于指令调度和代码生成阶段。编译器可以根据活跃寄存器的位置和寄存器依赖关系来优化指令顺序。

总之，Live Register Matrix 是一种用于跟踪寄存器活跃性的关键数据结构，它有助于编译器进行寄存器分配、寄存器重命名和代码优化，以生成高效且正确的机器代码。这对于提高编译器性能和生成优化代码至关重要。

#### 1.3.39.5 Greedy Register Allocator(-greedy)

"Greedy Register Allocator"（贪婪寄存器分配器）是编译器中一种寄存器分配策略。其基本思想是在尽量减少寄存器冲突的前提下，按需将虚拟寄存器分配给物理寄存器。这种分配方式是一种启发式方法，通常在编译器中用于目标体系结构具有限制的情况下。

下面是 "Greedy Register Allocator" 的主要特点和工作原理：

1. **局部决策**：Greedy Register Allocator 采用局部决策策略，它在编译器的每个基本块或函数的局部范围内进行寄存器分配，而不考虑全局的寄存器冲突情况。
2. **贪婪策略**：在每个基本块内，它会尽可能地将虚拟寄存器分配给物理寄存器，以最小化活跃范围（即变量在程序执行期间使用的范围）。
3. **冲突解决**：当虚拟寄存器的数量超过了可用的物理寄存器数量时，Greedy Register Allocator 会选择一个虚拟寄存器进行分配，然后将其保存到内存或栈中，并释放一个物理寄存器。这个选择通常基于一些启发式规则，例如选择具有较短活跃范围的虚拟寄存器。
4. **循环优化**：Greedy Register Allocator 通常会优化循环中的寄存器分配，因为循环是程序的热点，对寄存器分配的质量要求较高。
5. **短视性策略**：Greedy Register Allocator 无法全局优化，它只能看到局部情况，因此在某些情况下可能会导致次优的寄存器分配。

"Greedy Register Allocator" 是一种简单且高效的寄存器分配策略，特别适用于资源受限的目标体系结构。它在编译时间上的开销相对较低，但可能无法达到全局寄存器分配策略的性能水平。因此，编译器通常会选择根据目标体系结构和程序特性使用不同的寄存器分配策略，以在性能和编译时间之间取得平衡。

#### 1.3.39.6 Virtual Register Rewriter(-virtregrewriter)

"Virtual Register Rewriter" 是编译器中的一个组件或阶段，用于执行虚拟寄存器（Virtual Registers）到物理寄存器（Physical Registers）的重写或映射。这个过程通常发生在寄存器分配（Register Allocation）和代码生成阶段，其主要目标是将程序中的虚拟寄存器引用替换为相应的物理寄存器引用，以生成最终的机器代码。

以下是 "Virtual Register Rewriter" 的主要特点和功能：

1. **虚拟寄存器重写**：编译器内部使用虚拟寄存器来表示程序中的临时变量和计算结果。在代码生成之前，这些虚拟寄存器需要被映射到物理寄存器，以便程序在目标体系结构上正确执行。"Virtual Register Rewriter" 负责执行这种映射或重写。
2. **寄存器分配后的操作**：虚拟寄存器映射到物理寄存器通常发生在寄存器分配阶段之后。这是因为编译器需要在了解哪些物理寄存器可用之后才能进行映射。
3. **数据流分析**：在虚拟寄存器重写期间，编译器执行数据流分析，以确定哪些虚拟寄存器的值在程序的不同部分需要保持，以及哪些可以被释放或复用。
4. **指令生成**： "Virtual Register Rewriter" 通过将虚拟寄存器引用替换为物理寄存器引用来生成最终的机器代码。这确保了生成的机器代码正确地使用了可用的寄存器资源。
5. **寄存器重用**："Virtual Register Rewriter" 也可以处理虚拟寄存器的生命周期和重用情况。一些虚拟寄存器可能在不同的代码块之间被重复使用，因此需要适当地分配和释放物理寄存器。

"Virtual Register Rewriter" 是确保编译器生成的机器代码在目标体系结构上能够正确执行的关键组成部分。它有助于映射虚拟寄存器到物理寄存器，以生成高效且正确的机器代码。这对于编译器的性能和正确性至关重要。

### 1.3.40 Tail Duplication(-tailduplication)

"Tail Duplication"（尾部复制）是编译器中的一种优化技术，用于提高程序的性能，特别是在执行循环时。它的核心思想是将循环的尾部部分（循环尾部）中的计算逻辑复制多次，以减少循环迭代时的分支跳转次数，从而提高循环的执行效率。

以下是 "Tail Duplication" 的主要特点和工作原理：

1. **循环尾部复制**：编译器识别循环的尾部代码块，即在每次迭代结束时执行的代码。这部分代码通常包括循环控制变量的更新、条件判断以及可能的计算或操作。
2. **复制尾部代码**： "Tail Duplication" 将循环尾部的代码复制多次，通常是在循环的主体部分之后。这样，循环迭代时不需要在每次迭代结束时执行分支跳转，而是顺序执行多次尾部代码。
3. **减少分支跳转**：通过减少分支跳转操作， "Tail Duplication" 有助于减少执行时的分支开销，提高了循环的指令级并行性。这特别有益于短循环，因为在这种情况下分支跳转所占比例较大。
4. **循环展开**：尾部复制通常与循环展开技术结合使用，以进一步提高性能。通过展开循环，编译器可以在每次迭代中执行多次尾部代码，进一步减少了分支跳转次数。

需要注意的是， "Tail Duplication" 并不适用于所有类型的循环，因为它可能会增加代码的大小。通常，编译器会在性能优化和代码大小之间寻找平衡。此外， "Tail Duplication" 通常在编译器的优化阶段中执行，以生成性能更好的机器代码。它是一种有效的编译器优化技术，用于改善循环性能。

### 1.3.41 Insert stack protectors(-stack-protector)

"Insert stack protectors" 是一项用于提高软件安全性的编程技术，通常用于防止栈溢出攻击。这项技术的主要目标是在程序中自动插入额外的代码，以检测和防止栈溢出漏洞的利用。

具体来说，"Insert stack protectors" 的工作原理如下：

1. **栈溢出攻击背景**：栈溢出攻击是一种常见的安全漏洞，攻击者试图在程序的栈上写入恶意数据以覆盖函数返回地址，从而控制程序的执行流程。这种攻击通常是通过向程序输入超过栈缓冲区边界的数据来实现的。
2. **插入栈保护代码**：编译器通过插入栈保护器代码来防止这种攻击。栈保护器是一个特殊的值或标记，通常被插入到局部变量和函数返回地址之间的位置。这个值在函数返回时会被检查，以确保没有栈溢出。
3. **检查栈完整性**：当函数返回时，栈保护器的值将被验证，以确保它没有被篡改。如果检测到栈保护器值已被修改，程序可以选择终止执行或采取其他安全措施，从而避免执行到恶意代码。
4. **编译器支持**：插入栈保护器通常需要编译器的支持。编译器会生成额外的检查代码，并确保栈保护器的值得到适当地设置和验证。

"Insert stack protectors" 是一项重要的安全措施，有助于防止栈溢出攻击。这种技术在编译器级别实施，通常需要编译器和操作系统的支持。尽管它增加了一些运行时开销，但对于提高程序的安全性非常重要，特别是对于那些处理用户提供的数据的应用程序。它是防范缓冲区溢出漏洞的一种重要措施。

### 1.3.42 Insert fentry calls(-fentry-insert)

"Insert fentry calls" 是一种与函数跟踪（Function Tracing）和性能分析相关的技术。它是一项用于在函数入口和出口插入额外的代码调用的操作，以便跟踪函数的执行，分析性能，或进行诊断。这通常在编译器级别或源代码级别执行。

具体来说，"Insert fentry calls" 的操作通常包括以下方面：

1. **函数入口调用**：在函数的入口点，编译器或开发人员插入额外的代码，通常是函数调用，以进行跟踪或性能分析。这个调用通常记录了函数的入口点和参数信息，以便分析函数的调用情况。
2. **函数出口调用**：在函数的出口点，同样也会插入额外的代码，通常是另一个函数调用，以记录函数的退出点和返回值。这有助于分析函数的返回路径和执行时间。
3. **性能分析**：插入 fentry 调用的目的之一是进行性能分析。通过记录函数的入口和出口时间戳，可以计算函数的执行时间，从而识别性能瓶颈或潜在的优化机会。
4. **跟踪和诊断**：函数跟踪也可用于诊断和调试。记录函数的调用和返回信息可以帮助识别问题，并跟踪控制流，以找出 bug 或性能瓶颈的原因。
5. **编译器支持**：插入 fentry 调用通常需要编译器的支持，因为编译器可以在编译过程中插入这些调用。此外，操作系统或性能分析工具可能会提供与 fentry 调用相关的库或工具。

总之，"Insert fentry calls" 是一种用于跟踪、分析和诊断函数执行的技术，它通常在编译器级别或源代码级别执行。这对于了解程序性能、优化和调试非常有帮助，特别是在开发大型软件项目或性能敏感的应用程序时。

### 1.3.43 Insert XRay ops(-xray-instrumentation)

"Insert XRay ops" 涉及向代码中插入 XRay 操作。XRay 是一种开源的跟踪和性能分析工具，它用于收集和分析应用程序的执行数据，以帮助开发人员理解应用程序的性能特征、发现性能瓶颈以及进行诊断。

XRay 提供了一些特殊的操作或函数调用，用于标记和记录应用程序的执行信息。这些操作被称为 "XRay ops"。通过插入这些操作，开发人员可以启用 XRay 数据采集和分析，以获取关于应用程序执行的详细信息。

一些常见的 XRay 操作包括：

1. **XRay Start**：这个操作用于标记函数的入口点，表示函数的执行已经开始。这允许 XRay 收集函数的执行时间信息。
2. **XRay End**：这个操作用于标记函数的出口点，表示函数的执行已经结束。这允许 XRay 记录函数的执行时间和返回路径。
3. **XRay Custom Event**：这个操作允许开发人员插入自定义事件，以记录特定的应用程序操作或状态信息。
4. **XRay TSC Call**：这个操作用于记录时间戳计数器（TSC）的值，以用于性能分析和时间测量。
5. **XRay Typed Event**：这个操作用于记录带有特定类型的事件，例如函数调用、锁操作、内存分配等。

通过在代码中插入 XRay 操作，开发人员可以配置 XRay 工具来收集和分析与这些操作相关的数据。这有助于诊断性能问题、理解应用程序的行为以及进行性能分析。

需要指出的是，插入 XRay 操作需要支持 XRay 的编程语言和工具链，以及相应的配置和分析工作。它是一种有力的工具，可用于优化和调试复杂的应用程序。

### 1.3.44 Analysis Related Passes

#### 1.3.44.1  Basic Alias Analysis(-basic-aa)

"Basic Alias Analysis"（基本别名分析）是编译器优化中用于确定程序中指针是否引用相同内存位置的一种分析技术。别名分析对于理解程序的内存访问模式、进行代码优化以及确保代码生成的正确性非常重要。

在"Basic Alias Analysis"中，通常采用一些简单的规则和启发式来估计指针之间的别名关系。这种分析通常是一种精简但相对快速的方式，适用于大多数常见的情况。

以下是一些可能用于"Basic Alias Analysis"的技术和规则：

1. **指针比较：** 如果两个指针进行了比较操作，且比较结果表明它们相等，那么这两个指针很可能别名。
2. **区间分析：** 对于数组和内存块，通过区间分析来确定指针的有效范围，如果两个指针的区间有交集，那么它们可能别名。
3. **函数调用：** 如果函数调用时，传递了指针参数，分析器可能会检查函数内部是否对这些指针进行了修改，以确定是否有别名关系。
4. **局部变量：** 分析局部变量的作用范围，如果两个指针都指向同一函数的局部变量，它们可能别名。
5. **简化的逃逸分析：** 如果指针没有逃逸到函数之外，即没有存储在全局数据结构中或返回给调用者，那么它们可能别名。

需要注意的是，"Basic Alias Analysis"通常是一种保守的分析，可能产生虚假的别名关系，即分析器可能会认为两个实际上不会别名的指针存在别名关系。这是为了确保程序的安全性和正确性，因为误报别名关系可能导致编译器生成不正确的代码。

高级别的别名分析会使用更复杂的数据流分析、逃逸分析等技术，以提高别名关系的精确性。

#### 1.3.44.2 Function Alias Analysis Results(-aa)

"Function Alias Analysis Results" 是指在编译器中进行的关于函数之间别名关系的分析结果。函数别名分析的目标是确定在程序中是否存在对不同函数的调用可能引用相同内存位置的情况。这对于进行一些优化、内联、以及确保代码生成的正确性非常重要。

以下是一些关于函数别名分析结果的可能信息：

1. **函数调用图：** 函数别名分析可能生成一个函数调用图，图中显示了函数之间的调用关系。这有助于识别哪些函数之间可能存在别名关系。
2. **函数间指针传递：** 分析结果可能包括哪些函数之间存在指针传递，即一个函数将指针作为参数传递给另一个函数。
3. **别名关系的精确性：** 分析结果可能提供有关别名关系的精确性的信息。这包括哪些函数之间的别名关系是确定的，哪些是可能的，以及哪些是不可能的。
4. **逃逸分析结果：** 如果分析器进行了逃逸分析，它可能会提供函数内部变量的逃逸信息，即这些变量是否被传递到函数之外。
5. **别名关系对优化的影响：** 分析结果可能提供有关别名关系对编译器优化的影响的信息。这有助于编译器在进行一些优化时选择适当的策略。
6. **函数内部别名关系：** 别名分析可能还提供函数内部变量之间的别名关系。这有助于理解函数内存访问模式，以及可能的优化机会。

这些信息可以帮助编译器进行更好的代码优化和代码生成，同时确保程序的正确性。在实际应用中，高级别的别名分析可能需要更复杂的技术，包括数据流分析、逃逸分析、指针分析等。这些信息对于识别程序中的别名关系以及进行相关的优化非常关键。

#### 1.3.44.3 Type-Based Alias Analysis(-tbaa)

Type-Based Alias Analysis（基于类型的别名分析）是一种在编译器中用于确定程序中指针是否引用相同内存位置的技术。它基于指针所指向的数据类型来估计别名关系，这是一种相对较简单但常用的别名分析方法。

基本原理：

1. **指针类型：** Type-Based Alias Analysis 根据指针的数据类型来估计别名关系。如果两个指针具有相同的类型，它们可能引用相同的内存位置，即存在别名关系。
2. **结构体和数组：** 对于结构体和数组，如果两个指针都指向相同类型的结构体或数组，并且它们访问的字段或元素没有重叠，那么它们可能不会别名。
3. **类型不匹配：** 如果两个指针的类型不同，那么它们可能不会别名。这是一种保守的估计，因为即使指针具有相同的底层内存布局，但它们的类型不同，编译器也不能保证它们不会别名。

实现方法：

1. **类型系统：** 分析器需要了解程序中的类型系统，包括结构体、类和其他用户定义的数据类型。这可以通过分析程序的符号表和类型信息来实现。
2. **指针解引用：** 分析器需要追踪指针解引用的位置，以确定指针实际引用的内存位置。
3. **类型匹配：** 当比较两个指针时，分析器检查它们的数据类型是否匹配。如果匹配，则认为存在别名关系。

优点和局限性：

**优点：**

- 相对简单，易于实现和理解。
- 适用于许多常见的情况，特别是在没有更复杂别名分析的情况下。

局限性：

- 由于是基于类型的，可能导致保守的别名分析，产生虚假的别名关系。
- 无法捕捉在类型匹配但实际上没有别名关系的情况。

Type-Based Alias Analysis 是一种折中的方法，适用于许多情况，但在一些复杂的场景下可能会失效。在实际应用中，高级别的别名分析可能会结合其他技术，如流敏感分析、逃逸分析等，以提高精确性。

#### 1.3.44.4 Scoped NoAlias Alias Analysis(-scoped-noalias-aa)

Scoped NoAlias Alias Analysis（作用域 NoAlias 别名分析）是一种编译器优化中的别名分析技术，用于确定程序中指针是否引用相同内存位置的情况。这种分析是建立在 `restrict` 关键字的概念之上，它指示一个指针是独立的，不会与其他指针别名，从而允许编译器进行更激进的优化。

基本原理：

1. **`restrict` 关键字：** 在 C 和 C++ 中，`restrict` 关键字用于告诉编译器，被声明为 `restrict` 的指针是程序中唯一访问某块内存的指针。这意味着没有其他指针能够别名（alias）这个指针所指向的内存。
2. **Scoped NoAlias：** Scoped NoAlias 别名分析基于 `restrict` 关键字的思想，将别名关系的分析限定在特定的作用域范围内。在这个作用域范围内，被声明为 `restrict` 的指针不会别名其他指针，因此在这个范围内可以进行更激进的优化。

实现方法：

1. **识别 `restrict` 关键字：** 分析器需要检查程序中的指针声明，识别是否存在 `restrict` 关键字。
2. **作用域限定：** 对于被声明为 `restrict` 的指针，分析器限定别名关系的分析范围在特定的作用域内。在这个范围内，认为这些指针不会别名其他指针。
3. **别名关系分析：** 在限定作用域内，分析器可以更激进地进行别名分析，因为 `restrict` 指针的独占性质可以用于优化。

优点和局限性：

**优点：**

- 充分利用 `restrict` 关键字的信息，可以进行更激进的优化。
- 提高了程序的性能，尤其是在一些特定的代码块内。

**局限性：**

- 依赖于程序员对 `restrict` 关键字的正确使用，如果使用不当可能导致错误的优化。
- 只能在标记为 `restrict` 的指针上进行激进的优化，对于没有标记的指针仍然进行常规的别名分析。

Scoped NoAlias Alias Analysis 提供了一种有针对性的优化手段，可以在特定的作用域内提高程序性能。然而，程序员需要谨慎使用 `restrict` 关键字，以确保其正确性和可维护性。

#### 1.3.44.5  Scalar Evolution Analysis(-scalar-evolution)

Scalar Evolution Analysis 是一种在编译器中用于分析和推导标量（scalar）变量在程序执行过程中的演化和变化的技术。这项分析通常用于支持循环优化和代码生成。

主要功能：

1. **循环计数器分析：** Scalar Evolution Analysis 可以用于推导循环中的计数器的变化规律。这对于循环变量的优化非常重要，例如循环展开和向量化。
2. **循环边界分析：** 分析可以推导出循环的上限和下限，从而帮助识别循环的终止条件，对循环展开和相关优化提供信息。
3. **变量表达式分析：** 分析器可以推导出标量变量的变化规律，尤其是在循环中。这对于理解程序中标量变量的行为以及进行相关的优化非常重要。
4. **递归分析：** 在一些情况下，Scalar Evolution Analysis 也可以用于分析递归函数中标量变量的变化。

工作原理：

Scalar Evolution Analysis 常常基于程序中的抽象表示，通常是称为 "Scalar Evolution Expressions" 的数学表达式。这些表达式表示标量变量的值随着程序执行的变化规律。

分析器使用这些表达式来推导出循环变量的变化情况，例如计算循环迭代中的计数器值。这进而提供了有关程序执行过程中标量变量如何变化的信息。

用途：

1. **循环展开：** 通过了解循环计数器的变化规律，编译器可以决定是否进行循环展开，即将循环体的多个迭代合并为一个。
2. **向量化：** Scalar Evolution Analysis 提供了有关标量变量在循环中的行为的信息，这对于向量化优化非常有帮助。
3. **循环不变量移动：** 通过分析循环中标量变量的变化规律，编译器可以确定哪些变量的值在循环内部不变，从而进行循环不变量移动的优化。
4. **循环边界检查消除：** 通过了解循环计数器的上限和下限，编译器可以进行循环边界检查的消除，从而提高程序性能。

总体而言，Scalar Evolution Analysis 是编译器优化中的一个关键工具，它提供了对程序中标量变量行为的深入了解，为多种优化提供基础。

#### 1.3.44.6 Live Variable Analysis(-livevars)

Live Variable Analysis（活跃变量分析）是编译器中一种用于分析程序变量在程序执行过程中是否“活跃”的技术。一个变量在某一点上是活跃的，意味着在程序执行到该点时，该变量的值将在将来的某个地方被使用。

主要功能：

1. **识别活跃变量：** Live Variable Analysis 识别程序中哪些变量在某一点上是活跃的。一个变量在某一点上是活跃的，如果它在该点之后的程序执行路径上会被使用。
2. **活跃范围：** 分析结果指示了每个变量的活跃范围，即从何处到何处变量是活跃的。这有助于理解变量的生命周期。
3. **死代码消除：** 通过了解变量的活跃性，编译器可以进行死代码消除，即删除那些在其生命周期内没有用到的变量。
4. **寄存器分配：** 在寄存器分配阶段，活跃变量信息对于决定哪些变量应该存储在寄存器中很有帮助。
5. **内存管理：** 对于一些内存管理策略，例如栈上分配和堆上分配，了解变量的活跃性可以帮助决定何时释放内存。

工作原理：

Live Variable Analysis 通常基于数据流分析的原理，使用数据流方程。这些方程用于传递变量活跃性的信息，从一个程序点传递到另一个程序点，直到达到稳定状态。基本的数据流方程可以表示为：

- **In（入口集合）：** 在某一点上活跃的变量。
- **Out（出口集合）：** 在该点之后程序路径上可能活跃的变量。

这两者之间的关系可以表示为：

 *O**u**t*(*n*)=⋃*s*∈*s**u**cc*(*n*)*I**n*(*s*) 

 *I**n*(*n*)=*U**se*(*n*)∪(*O**u**t*(*n*)−*De**f*(*n*)) 

其中：

-  *U**se*(*n*) 表示在该点 �*n* 上使用的变量 。
-  *De**f*(*n*) 表示在该点 �*n* 上定义的变量 。
-  *s**u**cc*(*n*) 表示该点 �*n* 的后继节点 。

通过迭代计算数据流方程，可以得到每个程序点上的活跃变量信息。

用途：

- **寄存器分配：** 活跃变量分析对于决定哪些变量应该分配到寄存器中是非常关键的。
- **死代码消除：** 活跃变量信息有助于识别那些在程序执行过程中没有被使用的变量，从而进行死代码消除。
- **内存管理：** 了解变量的活跃性有助于确定何时释放内存。

总体而言，Live Variable Analysis 是编译器中一项重要的静态分析，对于进行多种优化和决策都起着关键作用。

#### 1.3.44.7 Live Interval Analysis(-liveintervals)

Live Interval Analysis（活跃区间分析）是编译器中用于寄存器分配的一种技术。它通过分析变量在程序执行过程中的生命周期，提供了有关变量何时活跃的信息。这对于决定如何分配寄存器以及何时释放寄存器非常重要。

主要功能：

1. **识别活跃区间：** Live Interval Analysis 识别程序中每个变量的活跃区间，即变量在程序执行期间的生命周期。
2. **计算寄存器需求：** 通过了解每个变量的活跃区间，编译器可以计算出需要为变量分配寄存器的时间范围。
3. **寄存器分配决策：** 活跃区间信息对于决定如何分配寄存器非常关键。编译器需要确保在变量活跃时分配寄存器，并在其活跃结束时释放寄存器。
4. **寄存器间冲突：** 分析可以帮助识别寄存器分配中的冲突，确保在同一时间段内不会有多个变量要求相同的寄存器。

工作原理：

Live Interval Analysis 基于数据流分析原理，通常采用迭代计算的方法。它通过以下步骤实现：

1. **初始化：** 将所有变量的活跃区间初始化为空。
2. **迭代计算：** 通过迭代计算，从程序的起始点开始，逐渐更新每个变量的活跃区间，直到达到稳定状态。
3. **合并和拆分：** 在计算的过程中，可以合并和拆分活跃区间，以确保准确表示变量的生命周期。
4. **计算寄存器需求：** 通过了解每个变量的活跃区间，编译器可以计算出为每个变量分配寄存器的时间范围。

用途：

- **寄存器分配：** 活跃区间分析对于决定如何为变量分配寄存器以及何时释放寄存器是非常关键的。
- **冲突检测：** 分析可以帮助检测寄存器分配中的冲突，确保在同一时间段内不会有多个变量要求相同的寄存器。
- **寄存器释放时机：** 提供了释放寄存器的时机，以便更有效地利用寄存器。

Live Interval Analysis 是在编译器优化中执行的关键步骤，它直接影响到程序的性能和寄存器的利用效率。

#### 1.3.44.8 Debug Variable Analysis(-livedebugvars)

Debug Variable Analysis（调试变量分析）是一种在编译器中用于处理和分析调试信息中的变量信息的技术。调试变量信息通常包含了源代码级别的变量名称、作用域、类型等信息，以及与编译生成的目标代码之间的映射关系。这些信息对于调试器在源代码级别上进行调试和跟踪非常有用。

主要功能：

1. **变量名称和作用域识别：** 调试变量分析识别调试信息中的变量名称和作用域信息。这对于在调试器中正确显示变量的值以及在源代码中进行断点设置非常重要。
2. **类型信息提取：** 从调试信息中提取变量的类型信息，以便在调试器中正确解释和显示变量的值。
3. **变量位置映射：** 建立调试信息中的变量与编译生成的目标代码中的变量位置之间的映射关系，以便调试器能够在源代码级别上正确定位和显示变量。
4. **源代码级别调试：** 提供源代码级别的调试功能，允许开发人员在源代码层面上进行单步调试、设置断点等操作。

工作原理：

1. **调试信息提取：** 编译器在生成目标代码的同时，通常会生成调试信息（如DWARF格式），其中包含有关变量、类型和源代码的详细信息。
2. **调试器解析：** 调试器在调试过程中解析调试信息，包括调试变量信息，以获取有关源代码和目标代码之间映射关系的详细信息。
3. **变量识别：** 调试变量分析识别调试信息中的变量信息，包括名称、作用域和类型。
4. **源代码映射：** 通过变量的源代码位置信息，建立源代码与目标代码之间的映射关系，以便在调试器中能够准确显示源代码。

用途：

- **源代码级别调试：** 调试变量分析支持在源代码级别上进行调试，使开发人员能够更容易地理解和排查问题。
- **变量值显示：** 提供了在调试器中正确显示变量值的支持，包括变量名称、类型和作用域等信息。
- **断点设置：** 调试器可以根据调试信息中的变量信息设置断点，以便在源代码级别上暂停程序执行。
- **单步调试：** 允许开发人员在源代码级别上进行单步调试，逐行执行程序并观察变量的值变化。

调试变量分析对于提供高效的调试体验非常重要，特别是在处理复杂的代码和变量关系时。这种分析技术确保了在调试器中正确显示和操作源代码级别的变量信息。

#### 1.3.44.9 Live Stack Slot Analysis(-livestacks)

Live Stack Slot Analysis（活跃栈槽分析）是编译器中用于分析程序中栈上变量在程序执行过程中的生命周期的一种技术。在程序的栈帧中，栈上的变量随着函数的调用和返回而动态分配和释放。Live Stack Slot Analysis 旨在确定每个栈槽（stack slot）何时是活跃的，即何时包含一个有效的变量值。

主要功能：

1. **识别活跃栈槽：** Live Stack Slot Analysis 用于识别在程序执行过程中哪些栈槽是活跃的。一个栈槽在某一点上是活跃的，如果在该点之后的程序执行路径上可能被使用。
2. **计算栈槽需求：** 通过了解每个栈上变量的生命周期，编译器可以计算出在每个程序点上需要多少栈槽。这对于栈帧的分配和释放非常重要。
3. **栈槽分配决策：** 活跃栈槽信息有助于决定何时为变量分配栈槽以及何时释放栈槽。这对于优化栈上变量的存储非常关键。

工作原理：

1. **初始化：** 在函数的入口点，所有的栈槽被初始化为空。
2. **迭代计算：** 通过迭代计算的方式，从程序的起始点开始，逐渐更新每个栈槽的活跃信息，直到达到稳定状态。
3. **栈槽分配：** 通过了解每个栈上变量的活跃信息，编译器可以确定在每个程序点上需要多少栈槽，并进行相应的栈槽分配。

用途：

- **栈帧优化：** 通过了解栈上变量的活跃信息，可以更有效地分配和释放栈槽，从而优化函数的栈帧。
- **栈上变量存储：** 活跃栈槽分析有助于决定何时为变量分配栈槽以及何时释放栈槽，从而影响栈上变量的存储方式。
- **栈槽冲突检测：** 分析可以帮助检测栈槽分配中的冲突，确保在同一时间段内不会有多个变量要求相同的栈槽。

总体而言，Live Stack Slot Analysis 是编译器中用于有效管理栈上变量的一项关键技术。通过准确了解栈上变量的生命周期，可以更好地进行栈帧的分配和释放，从而提高程序的性能。

#### 1.3.44.10 Spill Code Placement Analysis(-spill-code-placement)

Spill Code Placement Analysis（溢出代码放置分析）是编译器中用于处理寄存器分配中的溢出情况的一种技术。当寄存器数量不足以满足程序的寄存器需求时，编译器需要将一些变量保存到内存中，以腾出寄存器供其他用途。这个过程涉及到在程序中插入称为溢出代码（spill code）的指令，以及选择合适的位置来插入这些指令。

主要功能：

1. **识别寄存器需求不足：** 溢出代码放置分析首先识别在程序执行的某个点上，由于寄存器不足而需要将变量保存到内存的情况。
2. **决策溢出点：** 分析需要决定在程序中的哪个点插入溢出代码。这个点通常被称为溢出点（spill point）。
3. **插入溢出代码：** 一旦溢出点确定，编译器就在这个点插入相应的溢出代码，将寄存器中的变量保存到内存。
4. **寻找合适的内存位置：** 对于被保存到内存的变量，需要选择合适的内存位置来存储这些变量。

工作原理：

1. **寄存器分配：** 在进行寄存器分配的过程中，编译器计算出每个变量何时存储在寄存器中，何时需要保存到内存中。
2. **寄存器需求检测：** 编译器检测到由于寄存器不足而需要溢出的情况。
3. **溢出点选择：** 分析算法决定在程序中的哪个点上插入溢出代码。通常，选择插入点的策略是权衡性能和代码大小。
4. **溢出代码插入：** 在溢出点上插入相应的指令，将变量保存到内存中。这可能包括将寄存器中的变量写入栈帧或其他内存位置。
5. **内存位置选择：** 对于保存到内存中的变量，编译器需要选择合适的内存位置。这可能涉及到选择栈帧中的偏移量或其他内存位置。

用途：

- **寄存器分配优化：** 溢出代码放置分析是寄存器分配优化的一部分，确保在寄存器不足时，高效地将变量保存到内存中。
- **性能与代码大小的平衡：** 在选择溢出点时，编译器通常需要平衡性能和代码大小。在频繁执行的代码路径上插入溢出代码可能会降低性能，但在整体代码大小上可能会带来好处。
- **内存位置管理：** 选择合适的内存位置有助于提高程序的性能，减少访问内存的成本。

总体而言，Spill Code Placement Analysis 是寄存器分配中的一项关键技术，它确保在寄存器不足的情况下，通过有效地将变量保存到内存中来平衡性能和代码大小。

#### 1.3.44.11 Shrink Wrapping analysis(-shrink-wrap)

Shrink Wrapping Analysis（缩小包装分析）是编译器中的一项技术，用于在寄存器分配和代码生成过程中优化程序的栈帧。缩小包装的目标是减小函数的栈帧大小，从而提高程序的性能。这通常涉及在函数的栈帧中动态分配的局部变量的寄存器分配和存储位置的优化。

主要功能：

1. **寄存器分配优化：** Shrink Wrapping Analysis 旨在通过在适当的时机将栈上变量保存到内存中，从而优化寄存器的使用。
2. **栈帧缩小：** 通过动态分析函数的执行路径，找到在某些路径上不需要的局部变量，并将它们保存到内存中，以减小函数的栈帧大小。
3. **路径分析：** Shrink Wrapping 分析涉及对函数的控制流图进行路径分析，以确定在哪些路径上可以避免保存某些局部变量到栈上。
4. **条件执行：** 分析算法确定在某些条件下是否可以避免保存变量到栈上，例如在某个条件分支上。

工作原理：

1. **控制流图分析：** 首先，对函数的控制流图进行分析，识别可能的执行路径和条件分支。
2. **路径敏感分析：** 对每个可能的执行路径进行路径敏感的分析，确定在哪些路径上可以避免保存某些局部变量到栈上。
3. **条件执行分析：** 分析算法确定在某些条件下是否可以避免保存变量到栈上，例如在某个条件分支上。
4. **寄存器分配和内存位置：** 基于路径分析的结果，对局部变量进行寄存器分配或选择合适的内存位置。

用途：

- **减小栈帧大小：** Shrink Wrapping Analysis 的主要目标是减小函数的栈帧大小，从而提高程序的性能。
- **寄存器优化：** 通过优化寄存器的使用，可以提高程序在执行过程中对寄存器的有效利用。
- **条件执行路径优化：** Shrink Wrapping 分析有助于在条件执行路径上优化栈帧，避免不必要的局部变量保存到栈上。

总体而言，Shrink Wrapping Analysis 是寄存器分配和代码生成中的一项重要技术，它通过在适当的时机将栈上变量保存到内存中，来优化函数的栈帧和程序的性能。

#### 1.3.44.12 StackMap Liveness Analysis(-stackmap-liveness)

"StackMap Liveness Analysis" 在编译器和虚拟机领域中并不是一个常见的术语。我推测你可能在描述一种与栈映射（StackMap）和活跃性分析（Liveness Analysis）相关的技术。

1. **栈映射（StackMap）：** 在 Java 虚拟机中，栈映射通常是指用于进行栈帧验证的数据结构。Java 字节码中的方法调用包含一个用于参数传递和局部变量存储的栈帧。栈映射提供了一种方法，让虚拟机验证方法的执行是否符合规范，确保栈帧的正确使用。栈映射信息包括验证类型、局部变量的活跃性等信息。
2. **活跃性分析（Liveness Analysis）：** 是编译器中的一项重要的静态分析技术，用于确定程序中哪些变量在某一点上是活跃的，即在程序执行的将来某个时刻可能被使用。这对于寄存器分配、死代码消除等优化非常关键。

#### 1.3.44.13 Live DEBUG_VALUE analysis(-livedebugvalues)

Live DEBUG_VALUE analysis 涉及对调试信息中的 `DEBUG_VALUE` 指令进行分析，以确定在程序的哪些位置某个变量是“活跃”的。`DEBUG_VALUE` 指令通常是由编译器插入的，用于将变量的调试信息关联到生成的机器码中，以便在调试器中正确地显示变量的值。

主要功能：

1. **变量活跃性分析：** 对 `DEBUG_VALUE` 指令进行分析，确定在程序的哪些位置某个变量是“活跃”的，即在这些位置上该变量的值是有效的。
2. **调试信息关联：** 确定 `DEBUG_VALUE` 指令关联的变量在代码的哪个范围内是有效的，这有助于调试器在源代码中正确地显示变量的值。
3. **变量值跟踪：** 在代码中的某个位置，分析确定哪些变量的值是可用的，以便在调试器中进行单步调试时正确显示这些变量。

工作原理：

1. **调试信息提取：** 编译器生成的机器码中包含 `DEBUG_VALUE` 指令，其中包含了变量的调试信息，如变量的位置、作用域等。
2. **控制流分析：** 对程序的控制流进行分析，识别每个基本块和代码路径。
3. **`DEBUG_VALUE` 分析：** 针对每个基本块，分析其中的 `DEBUG_VALUE` 指令，确定在这个基本块中哪些变量是“活跃”的。
4. **变量值跟踪：** 根据 `DEBUG_VALUE` 指令的信息，确定在某个位置上哪些变量的值是可用的。

用途：

- **调试信息利用：** Live DEBUG_VALUE analysis 有助于调试器更准确地显示源代码中变量的值，提高调试过程的效率。
- **源代码级别调试：** 确保调试器可以在源代码级别正确地显示变量的值，从而使开发人员更容易理解和调试代码。
- **变量跟踪：** 在单步调试过程中，确保调试器可以正确地跟踪变量的值，帮助开发人员深入理解代码的执行过程。

总的来说，Live DEBUG_VALUE analysis 是为了确保调试器能够准确地关联变量的调试信息，并在源代码级别上正确地显示变量的值，从而提升调试体验。

### 1.3.45 Slot Related Passes

#### 1.3.45.1 Slot index numbering(-slotindexes)

在 LLVM 中，"Slot index numbering" 通常指的是在进行优化时，为局部变量和其他临时值分配唯一的插槽索引。这有助于编译器在执行优化时更好地管理和跟踪这些值。有一些 LLVM 优化 Pass 和工具可能与插槽索引有关：

1. **SlotIndexes Pass：** LLVM 中有一个称为 `SlotIndexes` 的 Pass，它用于计算函数中每个指令的插槽索引。这个 Pass 是 LLVM 中的一个底层 Pass，用于支持其他高级 Pass 的功能。它为每个指令生成唯一的插槽索引，这有助于支持一些局部优化。
2. **LiveDebugVariables Pass：** `LiveDebugVariables` 是 LLVM 中的一个 Pass，它用于分析调试信息中的变量的活跃性。这与插槽索引有关，因为它需要了解在程序的不同点上哪些变量是活跃的。
3. **DwarfDebug（DWARF 调试信息）：** 在 LLVM 的优化过程中，DWARF 调试信息通常会包含局部变量和插槽索引的信息。有关 DWARF 调试信息的生成和处理可能会在优化 Pass 中发挥作用。

 在 LLVM IR 中，局部变量通常使用 `AllocaInst`（alloca 指令）分配，而该指令创建的栈槽将有一个索引，用于唯一标识该栈槽。这个索引被称为插槽索引。 

 在 LLVM 中，插槽索引的使用通常与寄存器分配和内存优化相关。通过使用插槽索引，编译器可以更好地优化代码，包括对局部变量的访问和分配的处理。 

#### 1.3.45.2 Merge disjoint stack slots(-stack-coloring)

"Merging disjoint stack slots" 是指合并不相交的栈槽。在编译器和程序执行的上下文中，栈槽是用于存储局部变量和临时值的内存区域。当栈槽是不相交的时候，可以考虑将它们合并，以优化内存的使用和访问。

合并栈槽可能涉及到以下一些方面：

1. **栈槽合并优化：** 编译器在进行优化时可能会尝试合并不相交的栈槽，以减少栈帧的大小，提高局部变量的访问效率。
2. **内存对齐：** 在合并栈槽时，需要考虑内存对齐的问题。合并后的栈槽的内存布局需要满足平台的内存对齐要求，以保证访问效率和正确性。
3. **寄存器分配优化：** 合并栈槽可能会影响寄存器分配策略，因为现在有更多的变量可以共享同一个栈槽，从而减少了对栈槽的需求。
4. **局部变量的访问速度：** 合并栈槽可能导致局部变量之间的访问速度变得更快，因为它们现在可能存储在相邻的内存位置上。

合并栈槽通常是编译器优化的一部分，旨在改善程序的性能和内存使用效率。这个优化的实施方式会依赖于编译器的具体实现和目标架构。

#### 1.3.45.3 Local Stack Slot Allocation(-localstackalloc)

Local Stack Slot Allocation 是指在编译器中对于局部变量（Local Variables）在栈上的分配过程。局部变量通常是函数内部声明的变量，其生命周期仅限于函数的执行期间。

在编译器中，局部变量可以通过分配栈上的空间来存储。Local Stack Slot Allocation 就是为这些局部变量分配栈槽（stack slots）的过程。

主要步骤和考虑因素包括：

1. **栈帧分配：** 在函数的栈帧中分配足够的空间以存储局部变量。这通常是在函数的入口处完成的。
2. **Slot Indexing：** 为每个局部变量分配一个唯一的插槽索引。这有助于编译器在生成机器代码时更好地跟踪和访问这些变量。
3. **寄存器分配：** 在局部变量的生命周期内，有时可能会将其存储在寄存器中以提高访问速度。Local Stack Slot Allocation 也涉及到决定何时将局部变量存储在栈上，何时存储在寄存器中。
4. **调整和优化：** 编译器可能会尝试优化栈上局部变量的分配方式，以减小栈帧的大小，提高访问速度，或者通过合并不相交的栈槽来降低内存使用。

在 LLVM 中，这些步骤通常在不同的 Pass 中执行。例如，`SlotIndexes` Pass 可能负责计算插槽索引，而其他 Pass 则负责栈帧分配和寄存器分配的决策。

总的来说，Local Stack Slot Allocation 是编译器中与局部变量在栈上的存储和访问相关的关键过程。

#### 1.3.45.4 Stack Slot Coloring(-stack-slot-coloring)

Stack Slot Coloring 是一种编译器优化技术，旨在减小函数栈帧的大小和提高寄存器的使用效率。这个技术的核心思想是通过合并和共享栈上的局部变量的存储空间，从而减少栈帧的总大小。

主要步骤和思路包括：

1. **Slot Indexing：** 对于每个局部变量，为其分配一个唯一的插槽索引。这个索引用于跟踪局部变量在栈上的存储位置。
2. **Interference Graph：** 创建一个干扰图，其中图的节点代表不同的局部变量，边表示这些变量之间可能存在干扰（在同一时间需要存储在栈上）。这个图的构建可以利用数据流分析等技术。
3. **图染色：** 利用图染色算法，尝试给图中的节点（局部变量）分配相同的颜色。颜色相同的节点表示它们可以共享相同的存储空间，即它们可以使用相同的栈槽。
4. **合并和优化：** 一旦完成染色，编译器可以根据染色结果合并栈槽，使得颜色相同的节点共享相同的栈槽。这有助于减小函数的栈帧大小。

Stack Slot Coloring 通常作为寄存器分配的一部分，因为染色的结果可能会影响寄存器的分配策略。

在 LLVM 中，这个过程可能涉及到 LLVM 的 Pass 架构中的一系列 Pass，包括 SlotIndexes Pass、InterferenceGraph Pass 等。不同的编译器可能会有不同的实现，但基本思想是相似的：通过染色和合并来减小栈帧的大小。

### 1.3.46 Early Tail Duplication(-early-tailduplication)

"Early Tail Duplication" 是一种编译器优化技术，通常用于函数尾部的复制。它的目标是在函数的尾部，将一部分代码块（尤其是尾递归调用）进行复制，以减少函数调用的开销。

尾递归是指函数的最后一个动作是调用自身的情况。在传统的递归实现中，每一次递归调用都需要在调用栈上创建一个新的栈帧，导致栈的深度增加。尾递归优化的目标是将递归转化为循环，从而避免不断增加的栈深度。

"Early Tail Duplication" 在这一优化中的作用是，如果尾递归调用只发生在函数的尾部，那么可以复制尾部的代码块，避免递归调用的开销。这样，递归调用就变成了一个简单的跳转，而不是创建新的栈帧。

在 LLVM 或其他编译器中，这个优化可能通过以下步骤实现：

1. **识别尾递归调用：** 分析函数的调用图，确定是否存在尾递归调用。
2. **复制尾部代码块：** 将尾部的代码块复制一次，形成两个相同的代码块，其中一个用于正常执行，另一个用于尾递归调用。
3. **转化为循环：** 修改尾部的代码块，将递归调用替换为循环。
4. **其他优化：** 可能还会进行其他相关的优化，如循环展开、寄存器分配等。

这种优化的目标是减少函数调用的开销，提高程序的性能。然而，它也可能增加代码的大小，因为需要复制一部分代码。因此，实施这种优化时需要综合考虑代码大小和性能的权衡。

### 1.3.47 Expand reduction intrinsics(-expand-reductions)

"Expand reduction intrinsics" 意味着对缩减（reduction）内置函数进行展开。在计算中，缩减是指对一组值进行聚合操作，产生单个值的过程。内置的缩减函数通常以一种抽象的方式表示，而展开这些函数意味着将其转换为更底层的指令序列，以便在硬件上高效执行。

在编译器优化中，展开缩减内置函数可以带来多方面的好处，包括：

1. **性能优化：** 将高级的缩减操作转换为底层指令序列，有助于利用硬件指令集中专门设计用于执行此类操作的指令，从而提高执行效率。
2. **代码向量化：** 缩减操作通常可以受益于向量化指令，展开内置函数可以使编译器更容易识别和应用向量化优化。
3. **适应不同硬件：** 展开允许根据目标硬件的特性进行调整，以最大程度地利用硬件并提高性能。
4. **更灵活的优化：** 展开缩减内置函数可以使编译器更容易应用其他优化，如循环展开、寄存器分配等。

具体展开的方式可能取决于缩减操作的性质和目标硬件的特性。在 LLVM 中，这种展开通常是通过编写相应的优化 Pass 来实现的，这些 Pass 可能与目标硬件密切相关。

需要注意的是，这里的缩减内置函数可能包括一些高级的数学或逻辑操作，例如归约操作（reduction operation）、累积操作（accumulation operation）等。展开这些操作通常需要根据具体情况进行精细的优化。

### 1.3.48 Scalarize Masked Memory Intrinsics(-scalarize-masked-mem-intrin)

"Scalarize Masked Memory Intrinsics" 意味着将矢量化的、带有掩码（mask）的内存操作转换为标量操作。这通常涉及到将使用矢量寄存器的内存操作，根据一个掩码，转换为一系列标量操作，每个操作都受到相应掩码的限制。

在SIMD（Single Instruction, Multiple Data）体系结构中，矢量化内存操作允许同时处理多个数据元素，提高并行性。然而，并非所有的内存操作都能完全矢量化，有时需要处理掩码，以便在不同数据元素上应用不同的操作。

"Scalarize Masked Memory Intrinsics" 的过程可能包括：

1. **识别带有掩码的内存操作：** 分析代码，确定使用掩码的内存操作，这些操作可能是通过使用 SIMD 指令或者特定的编程语言特性实现的。
2. **生成标量操作序列：** 对于每个数据元素，生成相应的标量内存操作。这可能涉及到掩码的适当处理，以确保只有掩码中对应位置的元素受到影响。
3. **适应目标硬件：** 根据目标硬件的特性，生成最优的标量操作序列，以提高性能。

这种优化的目的可能是解决某些硬件或编程模型中无法高效执行的矢量化内存操作。在 LLVM 中，这种优化通常由一系列的优化 Pass 完成，其中包括目标特定的 Pass 以及与 SIMD 指令集相关的 Pass。

需要注意的是，这种转换可能引入一些额外的标量操作，可能导致代码大小的增加，因此在进行此类优化时需要综合考虑性能和代码大小的权衡。

### 1.3.49 Expand vector predication intrinsics()

"Expand vector predication intrinsics" 意味着将矢量谓词（vector predication）内置函数展开为更底层的指令序列。这种展开的目的是利用硬件指令集中专门设计用于执行此类操作的指令，并提高程序的执行效率。

矢量谓词是指在 SIMD（Single Instruction, Multiple Data）上执行的矢量操作中，引入了条件谓词。这些谓词决定了在每个数据元素上是否执行相应的操作。展开这些矢量谓词内置函数可能包括以下步骤：

1. **识别矢量谓词内置函数：** 分析代码，确定使用矢量谓词的内存操作，这些操作可能是通过使用 SIMD 指令或者特定的编程语言特性实现的。
2. **生成底层指令序列：** 对于每个数据元素，生成相应的底层指令序列。这可能涉及到根据矢量谓词的值动态选择执行或者跳过相应的指令。
3. **适应目标硬件：** 根据目标硬件的特性，生成最优的底层指令序列，以提高性能。

这种展开的优化可能有助于充分利用硬件上的向量化指令，并在执行时根据条件选择性地执行或跳过操作。在 LLVM 中，这种优化通常由一系列的优化 Pass 完成，其中包括目标特定的 Pass 以及与 SIMD 指令集相关的 Pass。

需要注意的是，展开可能引入一些额外的指令，可能导致代码大小的增加，因此在进行此类优化时需要权衡性能和代码大小。

### 1.3.50 Replace intrinsics with calls to vector library(-replace-with-veclib)

"Replace intrinsics with calls to vector library" 意味着将代码中使用的矢量内置函数（intrinsics）替换为调用矢量库中提供的函数。这种替换的目的可能包括：

1. **抽象代码：** 将矢量操作的实现从底层硬件指令抽象出来，使得代码更易读、更易维护，并且更具可移植性。
2. **使用高级接口：** 矢量库通常提供了高级的接口和函数，可以执行复杂的矢量操作，而不需要程序员直接操作底层指令。这有助于提高代码的可读性和易用性。
3. **优化：** 矢量库可能会根据目标硬件的不同，提供针对性的优化实现。通过调用矢量库，可以利用这些优化，提高程序性能。
4. **可移植性：** 替换为矢量库调用可以提高代码的可移植性，因为矢量库通常会在不同的硬件架构上提供相似的接口，从而使得代码更容易在不同平台上移植和执行。

在进行这种替换时，需要确保矢量库中的函数提供了与原始矢量内置函数相同或相似的功能。通常，这种替换需要进行一些适应工作，以确保代码的正确性和性能。

在 LLVM 中，这样的替换可能由一系列的优化 Pass 完成，可能包括目标特定的 Pass 和与矢量操作相关的 Pass。

### 1.3.51 Lower constant intrinsics(-lower-constant-intrinsics)

"Lower constant intrinsics" 意味着将代码中使用的常数内置函数（constant intrinsics）进行降级，将其转换为更底层的表示形式，可能是基本的指令序列或者其他形式的常数表示。

常数内置函数通常是用于表示常量值或执行与常量相关的运算的高级抽象。降级这些内置函数可能有以下目的：

1. **代码简化：** 将常数内置函数转换为更底层的形式可以简化代码，使其更易读、更易维护。
2. **可移植性：** 通过使用更通用的表示形式，可以提高代码的可移植性，使其更容易在不同的硬件和编译器上执行。
3. **优化：** 对于一些常用的常数或者常量运算，编译器可能会有更有效的底层实现。通过将常数内置函数降级，可以更容易地应用这些底层优化。

在 LLVM 中，这样的常数内置函数的降级可能由一系列的优化 Pass 完成。这些 Pass 可能会根据目标硬件的特性以及代码的上下文，将常数内置函数替换为等效的更底层表示。

需要注意的是，这样的降级可能会引入一些代码大小的增加，因为常数内置函数通常是高级抽象，而更底层的表示形式可能更冗长。因此，在进行此类优化时，需要进行权衡以确保性能和代码大小的平衡。

### 1.3.52 Partially inline calls to library functions(-partially-inline-libcalls)

"Partially inline calls to library functions" 意味着对代码中对库函数的调用进行部分内联。这种优化的目的是减少函数调用的开销，特别是对于一些短小的、频繁调用的库函数。

部分内联是指将函数的一部分内容（而不是整个函数）嵌入到调用它的地方。这样，编译器可以选择性地内联函数的一部分，而保留其余部分作为独立的函数。对于库函数的调用，这可以减少函数调用的开销，同时保持一定的代码重用。

在 LLVM 或其他编译器中，部分内联可能由以下步骤完成：

1. **识别适合的函数调用：** 选择适合进行部分内联的函数调用。通常是那些频繁调用的、函数体较小的函数。
2. **内联部分函数内容：** 将选定的函数的一部分内容嵌入到调用它的地方。通常是函数体中的某个代码块。
3. **生成适当的调用指令：** 生成调用内联后的函数的指令，确保其余部分仍然可以被正常调用。
4. **优化内联的部分：** 对于内联到调用地方的部分，进行进一步的优化，以提高性能。

这种优化的好处包括减少函数调用的开销、提高程序执行速度，但也可能引入代码膨胀（增加代码大小）的问题。因此，在进行此类优化时需要综合考虑性能和代码大小的权衡。

### 1.3.53 Constant Hoisting(-consthoist)

"Constant hoisting" 是一种编译器优化技术，其目标是提取循环体内部的常量计算或常量操作，并将其移动到循环体外部，以减少在每次迭代中重新计算这些常量的开销。

在循环中，如果存在常量的计算或操作，而这些常量在循环的迭代中保持不变，将其移动到循环之外可以避免重复计算，提高程序的性能。这个过程称为常量提升或常量外提。

具体步骤可能包括：

1. **识别循环内的常量操作：** 分析循环体内的代码，确定哪些计算或操作在循环迭代中保持不变。
2. **提取常量计算：** 将常量计算或操作的结果提取到循环体外，将其存储在一个临时变量中。
3. **修改循环体内的引用：** 替换原来循环体内对常量的计算或操作的引用为外部存储的临时变量。
4. **生成优化的代码：** 生成经过优化的循环体和外部的常量计算。

这种优化技术有助于减少不必要的计算，特别是在循环迭代次数较多的情况下。在 LLVM 或其他编译器中，这类优化可能由循环优化 Pass 中的一部分来执行。

需要注意的是，常量提升可能会导致代码膨胀，因为引入了额外的变量和指令。因此，编译器在进行此类优化时通常需要综合考虑性能和代码大小。

### 1.3.54 Fixup Statepoint Caller Saved(-fixup-statepoint-caller-saved)

"Fixup Statepoint Caller Saved" 可能是与 LLVM 中的 Statepoint 相关的一种修复（fixup）机制。Statepoint 是 LLVM 中用于支持垃圾回收器（Garbage Collector）的一种机制，用于标记程序执行的安全点。

在 LLVM 中，Caller Saved 寄存器是指那些在函数调用前需要保存其值的寄存器。在 Statepoint 机制中，当程序执行到 Statepoint 时，需要保存调用 Statepoint 的函数的所有 Caller Saved 寄存器的值，以便在恢复时能够正确地还原这些寄存器的状态。

"Fixup Statepoint Caller Saved" 可能指的是在 Statepoint 机制中对 Caller Saved 寄存器状态进行修复的过程。这可能涉及到以下一些步骤：

1. **识别需要保存的寄存器：** 确定哪些 Caller Saved 寄存器的值在 Statepoint 时需要保存。
2. **保存寄存器的值：** 在 Statepoint 时，将需要保存的 Caller Saved 寄存器的值保存到相应的位置。
3. **修复寄存器的值：** 在程序流程从 Statepoint 恢复时，对之前保存的 Caller Saved 寄存器的值进行修复，以确保这些寄存器的状态正确。

这样的修复可能是为了确保在进行垃圾回收时，程序的状态能够正确地还原。具体实现可能取决于目标硬件的架构以及 Statepoint 的具体实现细节。

### 1.3.55 Merge contiguous icmps into a memcmp(-mergeicmps)

"Merge contiguous icmps into a memcmp" 表示将连续的整数比较指令（icmps）合并为一个内存比较指令（memcmp）。这是一种编译器优化技术，旨在减少代码中的冗余比较操作，并将它们替换为一个更高效的内存比较。

具体步骤可能包括：

1. **识别连续的 icmp 指令：** 分析代码，确定是否存在一系列连续的整数比较指令。
2. **确定内存区域：** 对于这些连续的 icmp 指令，确定它们是否在连续的内存区域中进行比较。这可能涉及到检查指令的操作数是否来自于相邻的内存位置。
3. **替换为 memcmp：** 如果连续的 icmp 指令确实比较相邻的内存区域，将这些 icmp 指令替换为一个更高效的内存比较指令，比如 memcmp。
4. **生成优化的代码：** 生成已经合并为 memcmp 的优化代码。

这种优化的目的是减少比较操作的次数，特别是在比较相邻的内存区域时。这可以提高代码的执行效率，并减小程序的运行时开销。

在 LLVM 或其他编译器中，这种优化可能由一系列的优化 Pass 完成，其中包括指令合并、内存区域分析等 Pass。需要注意的是，这样的优化可能会引入一些额外的代码复杂性，因此在进行此类优化时需要综合考虑性能和代码大小。

### 1.3.56 Expand Atomic instructions(-atomic-expand)

"Expand Atomic instructions" 意味着将原子操作指令（Atomic instructions）展开为更底层的指令序列。原子操作是并发编程中的一种机制，用于在多线程环境中保证数据的原子性，防止竞态条件。

展开原子操作可能包括以下步骤：

1. **识别原子操作：** 分析代码，确定哪些操作是原子的，通常涉及到使用原子操作的特定指令或语句。
2. **生成底层指令序列：** 将原子操作转换为更底层的指令序列，这可能涉及到对共享数据的锁定、解锁，以及在锁定期间执行的其他指令。
3. **适应目标硬件：** 根据目标硬件的特性生成最优的底层指令序列，以提高性能。

展开原子操作通常需要考虑多线程环境下的同步和竞态条件，确保展开后的指令序列能够正确地保持数据的一致性和原子性。

在 LLVM 或其他编译器中，这样的展开可能由与目标硬件和并发编程相关的优化 Pass 完成。需要注意，展开原子操作可能会引入一些额外的指令和开销，因此在进行此类优化时需要权衡性能和代码大小。

### 1.3.57 Lower Garbage Collection Instructions(-gc-lowering)

 "Lower Garbage Collection Instructions" 意味着将垃圾回收（Garbage Collection）指令降低到更底层的指令序列或表示形式。这通常是在编译器的中间表示（IR）中，将高级的垃圾回收指令转换为目标代码或更底层的形式。

具体步骤可能包括：

1. **识别垃圾回收指令：** 分析代码，确定哪些部分需要垃圾回收，包括标记垃圾、回收垃圾等操作。
2. **生成底层指令序列：** 将高级的垃圾回收指令转换为更底层的、与目标硬件相关的指令序列。这可能涉及到内存管理、标记-清除、复制、引用计数等垃圾回收算法的具体实现。
3. **适应目标硬件：** 根据目标硬件的特性，生成最优的底层指令序列，以提高性能。

在现代编译器中，垃圾回收通常是由运行时系统提供支持的，而编译器会生成与运行时系统配合的代码。将垃圾回收指令降低到更底层的形式可能涉及与运行时系统的协同工作。

这样的优化可能需要在编译器的后端阶段进行，确保生成的目标代码可以高效地执行垃圾回收操作。在 LLVM 或其他编译器中，与目标硬件和运行时系统相关的 Pass 可能涉及到这样的降低操作。

### 1.3.58 Shadow Stack GC Lowering(-shadow-stack-gc-lowering)

"Shadow Stack GC Lowering" 指的是对于具有影子栈（Shadow Stack）垃圾回收机制的代码，将相关的高级指令或数据结构降低到更底层的指令序列或数据结构。

影子栈是一种用于垃圾回收的技术，它通常涉及维护一个与调用栈相对应的栈，其中存储了有关对象引用的信息。在进行垃圾回收时，可以通过分析影子栈中的信息来识别和回收不再使用的对象。

"Shadow Stack GC Lowering" 的过程可能包括：

1. **识别高级指令：** 分析代码，确定与影子栈垃圾回收机制相关的高级指令或数据结构。
2. **生成底层指令序列：** 将高级的垃圾回收指令转换为更底层的、与目标硬件和运行时系统相关的指令序列。这可能涉及到影子栈的读取和写入、对象引用的标记和清理等底层操作。
3. **适应目标硬件：** 根据目标硬件的特性，生成最优的底层指令序列，以提高性能。

在 LLVM 或其他编译器中，这样的操作可能需要在编译器的后端阶段进行，与目标硬件和运行时系统协同工作。这确保了生成的目标代码可以高效地执行与影子栈垃圾回收相关的操作。

需要注意的是，垃圾回收相关的优化通常与特定的运行时系统和垃圾回收策略密切相关。因此，与这方面的优化可能需要考虑整个编译和运行时系统的协同工作。

### 1.3.59 Exception handling preparation(-dwarfehprepare)

"Exception handling preparation" 意味着在程序中进行异常处理的准备工作。异常处理是一种在程序执行过程中处理异常情况的机制，它通常包括抛出异常和捕获异常两个阶段。

在编译器的优化阶段，进行异常处理的准备工作可能包括以下步骤：

1. **识别可能的异常抛出点：** 分析代码，确定在程序中可能引发异常的地方，例如包含 `throw` 语句的地方。
2. **生成异常处理表：** 创建一个异常处理表，其中包含了与每个可能的异常抛出点相关的信息，例如抛出点的地址和异常类型。
3. **插入异常处理代码：** 在可能的异常抛出点插入必要的代码，以确保在发生异常时能够执行相应的处理操作，例如调用异常处理程序。
4. **优化异常处理代码：** 对插入的异常处理代码进行优化，以提高异常处理的性能和效率。

在这个上下文中，"preparation" 意味着在编译器优化的过程中为程序添加必要的结构和代码，以便在运行时能够正确而高效地处理异常。这个过程通常发生在编译器的中间表示（IR）层面，如 LLVM IR。

需要注意的是，异常处理的具体实现和优化可能因编程语言、编译器和目标平台而异。在不同的情况下，异常处理的准备工作可能有不同的实现方式和策略。

### 1.3.60 Safe Stack instrumentation pass(-safe-stack)

"Safe Stack instrumentation pass" 指的是对程序进行安全栈（Safe Stack）插装的编译器 Pass。安全栈是一种用于提高程序的安全性的技术，特别是用于缓解栈溢出攻击的影响。

具体而言，安全栈技术通过在程序的栈帧中引入额外的保护信息，以便在运行时检测栈溢出。这种技术通常包括：

1. **在栈帧中添加额外的保护信息：** 引入额外的元数据或“安全栈帧”来存储与栈帧相关的信息。
2. **栈溢出检测：** 在函数调用和返回时，检查栈帧的完整性，以便及时检测到潜在的栈溢出。
3. **异常处理：** 在检测到栈溢出时，采取相应的异常处理措施，通常包括中断程序执行或调用相应的异常处理例程。

安全栈插装的编译器 Pass 就是负责在编译过程中对程序进行修改，以插入上述的安全栈保护措施。这个过程可能发生在编译器的中间表示（IR）层面，例如在 LLVM 中，可能通过 LLVM IR Pass 进行安全栈的插装。

这样的插装过程可能会引入一些额外的指令和数据结构，以确保在运行时能够有效地执行栈溢出检测。需要注意的是，安全栈技术通常是与特定的安全性目标和威胁模型相关的，因此具体的实现可能会有所不同。

### 1.3.61 Expand memcmp() to load/stores(-expandmemcmp)

将 `memcmp()` 展开为加载和存储操作意味着将 `memcmp()` 函数中的比较操作转换为更底层的加载和存储指令序列。`memcmp()` 是用于比较两个内存区域的标准库函数，通常用于检查两个缓冲区是否相等。

展开 `memcmp()` 可能的步骤包括：

1. **识别 `memcmp()` 调用：** 在代码中找到对 `memcmp()` 函数的调用。
2. **获取比较的内存区域：** 确定 `memcmp()` 调用中涉及到的两个内存区域。
3. **将比较操作展开为加载和存储：** 将 `memcmp()` 中的比较操作替换为更底层的加载和存储指令，以获取比较的内存区域的字节并进行比较。
4. **生成优化的加载和存储序列：** 根据目标硬件的特性生成最优的加载和存储指令序列，以提高性能。

这样的展开可能会涉及到对内存访问的优化，例如使用 SIMD 指令进行宽字节加载和比较，以加速比较操作。

在 LLVM 或其他编译器中，这样的优化可能由与目标硬件和编译器优化相关的 Pass 来完成。需要注意的是，在进行此类展开时，需要确保生成的指令序列在语义上等价于原始的 `memcmp()` 调用。

### 1.3.62 Process Implicit Definitions(-processimpdefs)

"Process Implicit Definitions" 意味着在编译器中处理隐式定义（Implicit Definitions）。在编译器的中间表示（IR）中，隐式定义通常指的是一些在代码中未直接声明或定义，但在某些上下文中具有隐含含义的变量或值。

处理隐式定义可能包括以下步骤：

1. **识别隐式定义：** 分析代码，确定在某些上下文中具有隐式定义的变量或值。
2. **创建对应的表示：** 为每个隐式定义的变量或值创建相应的中间表示（IR）。
3. **在编译器中传播隐式定义：** 在编译器的不同阶段，将隐式定义传播到需要使用它们的地方。这可能涉及到数据流分析、控制流分析等技术。
4. **优化隐式定义的使用：** 在一些情况下，对隐式定义的使用进行优化，例如替换为更简单或更高效的表示形式。

在 LLVM 中，Pass 通常会处理隐式定义，确保编译器的各个阶段都能够正确地理解和处理这些隐式定义。这有助于提高编译器的分析和优化能力，产生更高效的目标代码。

需要注意的是，隐式定义的具体含义和处理方式可能因编程语言、目标硬件和编译器的实现而异。

### 1.3.63 CodeGen Prepare(-codegenprepare)

"CodeGen Prepare" 是 LLVM 中的一个优化 Pass，它属于 LLVM 后端（Code Generation）的一部分。这个 Pass 的主要目标是准备中间表示（IR）以便更好地进行代码生成和后续的优化。

具体而言，CodeGen Prepare Pass 可能执行以下一些任务：

1. **指令展开：** 展开高级抽象的指令，将其转换为更低级的、目标体系结构相关的指令。
2. **控制流优化：** 对控制流结构进行优化，以便更好地适应目标硬件的特性，可能包括简化条件分支和减少分支指令的数目。
3. **数据流优化：** 在中间表示中进行数据流分析和优化，以提高代码的局部性和并行性。
4. **内存操作优化：** 对内存访问模式进行优化，包括重新排列内存操作以提高缓存局部性。
5. **简化指令：** 对中间表示中的指令进行简化，以减少冗余和提高执行效率。
6. **其他与代码生成相关的准备工作：** 执行其他与特定目标硬件和后续优化相关的准备工作。

这个 Pass 旨在在生成目标代码之前对中间表示进行一些调整，以便更好地适应后续的代码生成和优化 Pass。CodeGen Prepare 是 LLVM 后端优化流水线中的一环，通常在其他一些更具体的优化 Pass 之前运行。

需要注意的是，具体的 CodeGen Prepare Pass 的实现可能会因 LLVM 版本而异，因此查阅相关文档或代码是获取详细信息的好方法。

### 1.3.64 Two-Address instruction pass(-twoaddressinstruction)

"Two-Address Instruction Pass" 指的是在编译器中执行的一种优化 Pass，该 Pass 的主要目标是将指令序列中的多地址（Two-Address）指令进行优化。

在计算机体系结构中，一地址、二地址和三地址指令是指令集架构中的分类。在这个背景下：

- **一地址指令：** 操作数在内存中，操作数和结果都存储在相同的位置。
- **二地址指令：** 操作数和结果共享一个地址，即操作数被覆盖，结果存储在同一个地址。
- **三地址指令：** 操作数和结果分别在不同的位置。

Two-Address 指令通常是指令集体系结构的一部分，但在编译器的优化过程中，可以对程序中的指令序列进行进一步的优化。这个 Pass 的作用就是将存在的二地址指令序列进行转换或重写，以提高代码的效率和可读性。

具体的优化可能包括：

1. **寄存器分配：** 重新分配寄存器以减少二地址指令之间的数据依赖。
2. **指令重排：** 重新排列指令序列以优化计算顺序和减少寄存器之间的数据移动。
3. **寄存器复用：** 优化寄存器的使用，减少二地址指令之间对相同寄存器的频繁写入和读取。

这种优化通常发生在编译器的低级别中间表示（如 LLVM IR）上，并在生成目标代码之前执行。在 LLVM 中，具体的 Two-Address Instruction Pass 可能包括在 `CodeGenPrepare` 或 `MachineScheduler` 之类的 Pass 中。

### 1.3.65 Implement the 'patchable-function' attribute(-patchable-function)

实现 `patchable-function` 属性涉及对 LLVM 编译器基础设施的多个组件进行更改。以下是实现该属性的一般指南：

1. **定义属性：**

   - 修改 `include/llvm/IR/Attributes.td` 以添加 `patchable-function` 属性。
   - 更新 `include/llvm/IR/Attributes.def` 以定义属性。

   示例：

   ```
   def PatchableFunction : Attr {
     let Spellings = [spellings<"patchable-function">];
     let Args = [StringArgument<"kind">];
     let Description = "Specifies a function that can be patched at runtime.";
   }
   ```

2. **在解析中处理属性：**

   - 更新 `lib/AsmParser/LLLexer.cpp` 以识别和解析 `patchable-function` 属性。

   示例：

   ```
   case 'p':
     if (Identifier.startswith("patchable-function")) {
       Lex();
       if (Lex().getKind() != lltok::equal)
         return Error(IDLoc, "expected '=' after 'patchable-function'");
       if (ParseStringAttribute(Attr, "kind"))
         return true;
       break;
     }
   ```

3. **在 IR 生成中处理属性：**

   - 更新 `lib/CodeGen/SelectionDAG/SelectionDAGBuilder.cpp` 以在 IR 生成期间处理属性。

   示例：

   ```
   if (F.getFnAttribute("patchable-function").getValueAsString() == "true") {
     // 处理可在运行时打补丁的函数属性。
   }
   ```

4. **在代码生成中处理属性：**

   - 更新 `lib/CodeGen/TargetLoweringBase.cpp` 以在代码生成期间处理属性。

   示例：

   ```
   if (TM.getSubtargetImpl()->isPatchableFunction(F)) {
     // 处理可在运行时打补丁的函数属性。
   }
   ```

5. **在目标子目标中处理属性：**

   - 如有必要，更新特定目标子目标以处理属性。

   示例：

   ```
   bool MyTargetSubtarget::isPatchableFunction(const Function &F) const {
     return F.getFnAttribute("patchable-function").getValueAsString() == "true";
   }
   ```

6. **在汇编中处理属性：**

   - 更新汇编器以识别和处理属性。

   示例：

   ```
   .patchable-function foo, type1
   ```

7. **在链接器中处理属性：**

   - 如果需要，更新链接器以识别和处理属性。

8. **在运行时系统中处理属性：**

   - 如有必要，实现对可在运行时打补丁的函数的运行时支持。

记得彻底测试你的更改，确保属性按预期工作。这包括在 LLVM 测试套件中创建测试用例，覆盖 `patchable-function` 属性的各种用例。

### 1.3.66 Contiguously Lay Out Funclets(-funclet-layout)

"Contiguously Lay Out Funclets" 意味着在程序的异常处理代码中，将不同的 funclets（函数小块）连续地布局在内存中。Funclets 是在异常处理中用于捕获或过滤异常的基本块集合。

这个优化的目标是提高程序的执行性能，减少因为 funclets 不连续而引起的缓存不命中和分支预测失败等问题。在这个上下文中，"Contiguously" 意味着这些 funclets 在内存中是相邻的，可能是紧凑排列的。

具体而言，这个优化可能包括以下步骤：

1. **识别 Funclets：** 在程序的异常处理代码中，识别和确定各个 funclets。
2. **布局 Funclets：** 对这些 funclets 进行重新排序，以便它们在内存中是连续的。
3. **调整异常处理表：** 如果存在异常处理表（如在 Windows SEH 中），需要相应地调整表中的条目，以匹配新的 funclet 排序。
4. **更新跳转指令：** 调整代码中的跳转指令，确保它们正确地引用新布局中的 funclets。
5. **优化其他相关操作：** 可能需要优化其他与异常处理相关的操作，以适应新的 funclet 布局。

这种优化通常发生在编译器的后端阶段，特别是在处理异常处理代码的优化 Pass 中。在 LLVM 中，这可能与与异常处理有关的 Passes（如 `WinEHPrepare`）相关。

需要注意的是，这个优化的实现可能因编译器和目标平台而异，具体的步骤和优化策略可能有所不同。

### 1.3.67 ObjC ARC contraction(-objc-arc-contract)

"ObjC ARC contraction" 指的是在 Objective-C 中自动引用计数（ARC）的情境下进行的一种优化。ARC 是一种内存管理技术，用于在 Objective-C 中自动管理对象的引用计数，以避免内存泄漏和过早释放的问题。

在编译器优化中，"contraction" 通常指的是将多个操作合并为一个更为紧凑或高效的形式。在 ObjC ARC 的上下文中，"contraction" 可能涉及到对引用计数操作的优化，以减少不必要的引用计数增减操作，从而提高程序的性能。

具体而言，ObjC ARC contraction 可能包括以下一些优化：

1. **引用计数操作的合并：** 将多个连续的引用计数操作（增加或减少）合并为一个更为紧凑的形式，以减少指令的数量。
2. **引用计数操作的消除：** 识别并删除不必要的引用计数操作，例如在某些情况下引用计数已经为零，不需要进一步的引用计数减少操作。
3. **循环中的优化：** 在循环中识别和优化引用计数操作，以减少循环中的重复引用计数操作。
4. **条件下的引用计数优化：** 优化条件分支下的引用计数操作，以减少条件分支的次数。

这些优化通常在编译器的中间表示（如 LLVM IR）层面进行，并在生成目标代码之前应用。在 LLVM 中，与 ObjC ARC 相关的优化可能包括在 `objc-arc` Pass 中进行。

需要注意的是，具体的优化实现可能因编译器版本和目标平台而异。

### 1.3.68 Free MachineFunction

"Free MachineFunction" 意味着释放（或清理）`MachineFunction` 对象所占用的资源。在 LLVM 中，`MachineFunction` 是与目标架构相关的中间表示（IR），用于表示一个机器级别的函数。

释放 `MachineFunction` 的操作通常包括：

1. **释放指令（Instruction）：** 释放 `MachineFunction` 中所有机器级别的指令，以便回收内存。
2. **清理数据结构：** 清理 `MachineFunction` 中使用的数据结构，包括符号表、基本块信息等。
3. **释放资源：** 如果 `MachineFunction` 中使用了额外的资源，例如运行时分配的内存或其他资源，需要进行释放。

这个操作通常发生在编译器的某个后端阶段，特别是在生成目标代码之后。释放 `MachineFunction` 对象的主要目的是释放内存和资源，以避免在编译器执行期间出现内存泄漏或资源泄漏。

在 LLVM 中，释放 `MachineFunction` 通常通过调用 `MachineFunction` 对象的 `clear()` 方法来实现。例如：

```
MachineFunction MF(/*...*/);
// 在使用 MachineFunction 对象后，调用 clear() 方法释放资源。
MF.clear();
```

需要注意的是，在 LLVM 中，`MachineFunction` 对象的生命周期通常与编译器的一次编译任务（例如处理一个函数）相关联，因此在处理下一个函数之前，需要释放前一个函数的相关资源。

### 1.3.69 Target Pass Configuration(-targetpassconfig)

"Target Pass Configuration" 指的是 LLVM 中的目标相关 Pass 配置。在 LLVM 中，Pass 是编译器中的一个阶段，用于进行各种优化和分析。不同的目标架构可能需要定制化的 Pass 配置，以适应其特定的硬件架构和代码生成需求。

目标 Pass 配置涉及到确定哪些 Pass 需要在编译过程中执行，以及这些 Pass 的顺序和参数设置等。

以下是实现目标 Pass 配置的一般步骤：

1. **创建 TargetPassConfig 派生类：** 为目标架构创建一个派生自 `TargetPassConfig` 的类。这个类负责配置目标相关的 Pass。

   ```
   class MyTargetPassConfig : public TargetPassConfig {
     // ...
   };
   ```

2. **覆盖 addIRPasses 方法：** 在派生类中覆盖 `addIRPasses` 方法，该方法用于添加目标相关的 IR Pass。

   ```
   void addIRPasses() override {
     addPass(createMyTargetIRPass());
     // 添加其他目标相关的 IR Pass...
   }
   ```

3. **覆盖 addPreEmitPass 方法：** 如果需要在代码生成之前添加一些额外的 Pass，可以覆盖 `addPreEmitPass` 方法。

   ```
   void addPreEmitPass() override {
     addPass(createMyTargetPreEmitPass());
     // 添加其他目标相关的 Pre-Emit Pass...
   }
   ```

4. **注册 TargetPassConfig：** 在目标的 TargetMachine 子类中注册新创建的 TargetPassConfig 类。

   ```
   class MyTargetMachine : public TargetMachine {
     MyTargetMachine(/*...*/) : TargetMachine(/*...*/) {
       setPassConfig(new MyTargetPassConfig(*this));
     }
   };
   ```

5. **配置编译器驱动（Clang 或 LLVM opt）：** 如果使用 Clang 或 LLVM 的 opt 工具进行编译，需要确保编译器驱动正确地配置为使用新的目标 Pass 配置。

这样，通过创建目标特定的 Pass 配置，可以确保编译器在目标架构上执行必要的 Pass，并按照正确的顺序进行配置。这对于代码生成的性能和正确性至关重要。

### 1.3.70 Assumption Cache Tracker(-assumption-cache-tracker)

"Assumption Cache Tracker" 是 LLVM 中的一个功能，用于跟踪关于代码中假设（Assumption）的信息。在 LLVM 中，假设是一种用于表示程序中的前提条件或约束的机制。这些前提条件可以是来自程序员的注解，也可以是编译器自动生成的。

`Assumption Cache Tracker` 通过缓存和跟踪这些假设，可以帮助编译器更有效地进行代码优化。具体而言，它有助于在进行一些高级优化时，考虑到与假设相关的信息，以避免可能会破坏这些假设的优化。

主要功能和步骤包括：

1. **假设缓存：** `Assumption Cache Tracker` 缓存了代码中的假设，这些假设通常由 `llvm.assume` 等指令表示。
2. **假设传播：** 缓存中的假设信息可以通过代码传播，以便在程序的其他部分使用。这有助于提供更全面的优化信息。
3. **优化支持：** 在进行高级优化时，编译器可以查询 `Assumption Cache Tracker`，以获取关于假设的信息。这有助于决定是否可以进行某些激进的优化，而不破坏程序的正确性。

这一机制的设计是为了在保持正确性的前提下提供更灵活的优化，特别是对于一些可能需要依赖于前提条件的优化。例如，当编译器知道某个条件在特定上下文中一直为真时，它可以更自信地进行相应的优化。

要了解更多关于 `Assumption Cache Tracker` 的详细信息，建议查阅 LLVM 源代码或相关文档，因为具体实现和用法可能会根据 LLVM 版本而有所不同。

### 1.3.71 Target Library Information(-targetlibinfo)

"Target Library Information" 是 LLVM 中的一个功能，用于提供目标架构相关的库信息。在编译器优化的过程中，了解目标系统上可用的库函数信息对于生成高效的目标代码至关重要。

`Target Library Information` 主要包括以下方面的信息：

1. **库函数的存在性：** 指示目标系统上是否存在某个特定的库函数，例如数学函数（如 sin、cos、sqrt 等）。
2. **库函数的属性：** 提供有关库函数的属性信息，例如函数是否是内联函数、是否有特定的属性、是否有特定的优化等级。
3. **函数签名：** 提供库函数的函数签名，以便编译器在生成调用这些函数的代码时能够正确地匹配参数类型。
4. **处理异常的方式：** 对于某些库函数，信息可能包括它们对异常的处理方式，尤其是在没有硬件支持的情况下。

`Target Library Information` 通常由目标平台的前端（如 Clang）提供，并在编译过程中传递给 LLVM 后端。这有助于 LLVM 后端在进行代码生成和优化时考虑到目标系统上的库函数情况。

在 LLVM 中，`Target Library Information` 的实现主要包括：

- **`TargetLibraryInfo` 类：** 这个类负责提供有关目标库的信息。前端通过创建并设置这个类的实例，然后将其传递给 LLVM 后端。
- **相应的 Pass：** 在编译过程中，`TargetLibraryInfo` 通常会作为 Pass 的一部分被使用，以确保后端可以在生成代码时使用正确的库函数信息。

要查看特定 LLVM 版本中 `Target Library Information` 的实现和使用方式，建议查阅 LLVM 的相关文档和源代码。

### 1.3.72 Target Transform Information(-tti)

"Target Transform Information" 是 LLVM 中的一个模块，用于提供关于目标体系结构（target architecture）的转换信息。这些信息对于执行各种优化非常重要，因为不同的目标体系结构可能有不同的性能特性和约束。

主要功能和信息包括：

1. **目标体系结构特性：** 提供目标体系结构的基本特性，例如支持的指令集、寄存器文件的大小、缓存结构等。
2. **目标体系结构的约束：** 提供关于目标体系结构的约束信息，例如指令调度的约束、寄存器分配的约束等。
3. **指令调度：** 提供指令调度所需的信息，以便在生成目标代码时考虑到目标体系结构的特性。
4. **寄存器分配：** 提供有关寄存器分配的信息，以确保生成的代码在目标体系结构上能够高效运行。
5. **硬件支持的优化：** 提供关于目标体系结构上硬件支持的优化信息，以便编译器可以利用硬件特性进行更高级别的优化。

`Target Transform Information` 主要用于 LLVM 的优化 Pass，以确保在生成目标代码时充分利用目标体系结构的性能特性。在 LLVM 中，相关的类包括：

- **`TargetTransformInfo` 类：** 这个类是 `Target Transform Information` 的主要接口，提供了与目标体系结构相关的转换信息。它是通过目标平台的前端（例如 Clang）生成并传递给 LLVM 后端。
- **相应的 Pass：** 在编译过程中，`TargetTransformInfo` 通常会作为 Pass 的一部分被使用，以确保后端可以在进行代码生成和优化时使用正确的目标体系结构信息。

具体的实现和使用方式可能会因 LLVM 版本和目标体系结构而异。要查看特定版本中 `Target Transform Information` 的实现和使用方式，建议查阅 LLVM 的相关文档和源代码。

### 1.3.73 Profile summary info(-profile-summary-info)

"Profile Summary Info" 是 LLVM 中用于存储和表示代码执行概要信息的结构。这些概要信息主要包括程序在执行过程中的一些统计数据，例如函数的执行频率、基本块的执行次数等。

Profile Summary Info 的主要作用是为编译器提供有关程序执行模式的信息，以便在进行代码优化时能够更好地指导优化策略。这对于提高代码的性能和执行效率非常有帮助。

在 LLVM 中，Profile Summary Info 通常是通过一些特定的编译器工具（例如 `llvm-profdata`）生成的，这些工具会利用程序的执行样本或其他收集到的运行时信息来生成概要信息。

Profile Summary Info 可能包括以下内容：

1. **函数执行频率：** 指示每个函数在程序执行中的相对执行频率。
2. **基本块执行次数：** 指示每个基本块在程序执行中的执行次数。
3. **调用图信息：** 提供关于函数调用图的信息，例如函数之间的调用关系、调用次数等。
4. **全局概要信息：** 提供整个程序的概要信息，例如总执行次数、平均执行次数等。

这些信息可以在 LLVM 的一些优化 Pass 中使用，以帮助编译器更好地了解程序的执行模式，从而进行更有针对性的代码优化。

要查看特定版本的 LLVM 中 Profile Summary Info 的实现和使用方式，建议查阅 LLVM 的相关文档和源代码。

### 1.3.74 Create Garbage Collector Module Metadata(-collector-metadata)

"Create Garbage Collector Module Metadata" 意味着在 LLVM IR 模块中创建与垃圾回收器（Garbage Collector）相关的元数据。垃圾回收器是一种内存管理技术，负责自动回收不再使用的内存，防止内存泄漏。

在 LLVM 中，为了协助垃圾回收器的工作，可以使用特定的元数据来提供与垃圾回收相关的信息。这些信息可以包括函数的栈帧布局、垃圾回收器所需的特定指令或标记等。

以下是创建垃圾回收器模块元数据的一般步骤：

1. **创建 GCStrategy 对象：** GCStrategy 是一个用于描述垃圾回收策略的对象。可以通过派生自 `GCStrategy` 类创建一个具体的垃圾回收策略。
2. **将 GCStrategy 对象注册到 LLVM：** 在 LLVM 的初始化过程中，将创建的 GCStrategy 对象注册到 LLVM 系统中。
3. **为每个函数添加 GC 元数据：** 对于需要进行垃圾回收的函数，需要为其添加相应的 GC 元数据。这通常包括函数的栈帧布局、内联汇编等。
4. **在 Module 中添加 GC 相关的元数据：** 将 GCStrategy 相关的信息添加到 LLVM IR 模块中，以便整个模块都能够使用相同的垃圾回收策略。

以下是一个简化的示例，展示了如何在 LLVM IR 模块中创建垃圾回收器相关的元数据：

```
; 创建 GCStrategy 对象
!myGC = !{!"my-gc-strategy"}

define i32 @main() {
  ; 为 main 函数添加 GC 元数据
  ; 这里假设 myGCStrategy 中包含了函数的垃圾回收信息
  !gc "my-gc-strategy"

  ; 函数体
  ret i32 0
}

; 在模块中添加 GC 相关的元数据
!llvm.module.flags = !{!0}

!0 = !{i32 1, !"GC", !1}
!1 = !{!2, !3}
!2 = !{!"my-gc-strategy", !4}
!3 = !{!"Objective-C garbage collection"}
!4 = !{i32 1, i32 0}
```

这是一个简单的例子，实际的实现会根据具体的垃圾回收策略和需求而有所不同。在实际应用中，可能需要深入了解特定垃圾回收器的文档以及 LLVM 的相关文档。

### 1.3.75  ArgPromotion（-argpromotion）

"ArgPromotion" 是 LLVM 中的一个 Pass，它执行参数提升（Argument Promotion）优化。参数提升是一种优化技术，通过将函数调用中的部分参数变成全局变量，从而减少函数调用时的参数传递和堆栈操作。

具体而言，ArgPromotion Pass 将一些函数参数替换为全局变量，这些参数在函数内部的所有调用中都具有相同的值。这样，编译器可以消除函数调用时的参数传递和在函数内部存储这些参数的栈帧。

在 LLVM 中，ArgPromotion Pass 是一个高级优化 Pass，通常在其他更基础的优化 Pass 之后执行。它有助于进一步提高程序的性能，减少函数调用的开销。

以下是一个简单的 C 语言代码的示例，演示了参数提升的概念：

```
#include <stdio.h>

// 原始函数
int add(int a, int b) {
    return a + b;
}

int main() {
    int result = add(3, 4);
    printf("%d\n", result);
    return 0;
}
```

在经过参数提升优化之后，可能会变成类似以下的形式：

```
#include <stdio.h>

// 参数提升后的函数
int a; // 提升的参数 a
int b; // 提升的参数 b

int add() {
    return a + b;
}

int main() {
    a = 3;
    b = 4;
    int result = add();
    printf("%d\n", result);
    return 0;
}
```

在这个例子中，参数 a 和 b 被提升为全局变量，从而避免了在函数调用时的参数传递。

要在 LLVM 中应用参数提升优化，通常是通过构建 LLVM Pass 管道，将 ArgPromotion Pass 添加到管道中，并在编译过程中执行该管道。具体的 Pass 管道配置方式可能会因 LLVM 版本而异，建议查阅相应版本的 LLVM 文档和源代码。

### 1.3.76  Control Height Reduction（-chr）

 This pass merges conditional blocks of code and reduces the number of  conditional branches in the hot paths based on profiles. 



### 1.3.77 Link-Time Optimization（LTO）

"LTO" 在编译器领域通常指的是 "Link-Time Optimization"，即链接时优化。LTO 是一种在链接阶段对整个程序进行优化的技术，它超越了传统的单个源文件或单个目标文件的编译优化。

在 LTO 中，编译器生成的中间代码（通常是 LLVM IR）被保存在目标文件中，而不是直接生成机器代码。这些中间代码在链接阶段被收集和合并，然后进行全局的优化和分析，以产生最终的可执行文件。

LTO 的优势包括：

1. **全局优化：** LTO 允许编译器对整个程序进行全局的优化，例如函数内联、循环优化、全局变量分析等。这可以提高程序的性能。
2. **跨文件优化：** 由于 LTO 能够看到整个程序的结构，它可以进行跨文件的优化，使得一些在单个文件中无法进行的优化成为可能。
3. **减少重复工作：** LTO 可以减少在编译单个源文件时进行的一些工作，例如避免在每个文件中重新构建相同的数据结构。

在 LLVM 中，LTO 是通过使用工具（如 `llvm-ar`、`llvm-ranlib` 和 `llvm-link`）来创建包含中间代码的归档文件，并通过 `clang` 或 `llvm-link` 在链接时应用 LTO。要启用 LTO，通常需要使用 `-flto` 编译器选项。

Link-Time Optimization (LTO) 在 LLVM 中主要分为两类：ThinLTO 和 Full LTO。这两者在实现方式和应用场景上有一些区别。

1. **ThinLTO (Thin Link-Time Optimization):**
   - **优点：**
     - **快速编译时间：** ThinLTO 被设计为相对较快的 LTO 实现。由于它以模块为单位进行优化，可以在编译期间并行处理模块，减少了整体优化时间。
     - **较小的内存占用：** ThinLTO 在链接时只需要保存模块级别的中间代码，相比于 Full LTO，减少了内存占用。
     - **适用于大型项目：** ThinLTO 特别适用于大型项目，因为它可以在分布式构建系统中更容易地并行化编译和优化过程。
   - **缺点：**
     - **局部性可能降低：** 由于它以模块为单位进行优化，ThinLTO 可能无法进行某些全局的优化。
2. **Full LTO (Full Link-Time Optimization):**
   - **优点：**
     - **更全面的优化：** Full LTO 能够看到整个程序的结构，因此可以进行更全面的全局优化。
     - **可能更高的性能提升：** 对于某些需要全局信息的优化，Full LTO 可能会比 ThinLTO 提供更大的性能提升。
   - **缺点：**
     - **编译时间较长：** Full LTO 的编译时间通常较长，因为它需要在链接时处理整个程序的中间代码。
     - **较大的内存占用：** Full LTO 在链接时需要保存整个程序的中间代码，可能占用较多的内存。

选择 ThinLTO 还是 Full LTO 取决于项目的需求和约束。对于大型项目，ThinLTO 提供了一个平衡，可以在较短的时间内获得较好的性能提升。对于对性能要求更高、可以承受更长编译时间的项目，Full LTO 可能是更合适的选择。在实际应用中，有些项目也可能采用 ThinLTO 作为开发时的快速迭代编译，而在发布时使用 Full LTO 进行最终的性能优化。

总体而言，LTO 是一种强大的优化技术，可以提高整个程序的性能，尤其是对于大型项目来说。