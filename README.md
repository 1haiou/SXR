# cgd-core v1.3.0

`cgd-core` 是一个单进程、原生控制台风格的 C++20 工程。它把任意精度数值计算、
可逆加解密链、配置、国际化、并发调度、审计、日志与分块存储组合在一个可执行文件中。
项目仅使用 C++ 标准库与 Windows/POSIX 平台 API，不依赖第三方运行库。

## 1. 交付内容

```text
src/cgd_all.hpp      单一公共头文件（平台探测、协议、接口、模板、内联设施）
src/cgd_all.cpp      单一实现文件（31 个内嵌配置、6 个语言目录、全部实现）
src/main.cpp         入口（Windows 下从宽字符命令行恢复 UTF-8 参数）
tools/cgd_seal.cpp   普通文字 -> 密文密封工具
cgd-core.exe         MSVC x64 构建产物
cgd-core-gcc.exe     GCC x64 构建产物（静态运行库）
cgd-core-clang.exe   Clang/LLVM x64 构建产物
cgd-seal.exe         密封工具 MSVC 构建产物
README.md            本文件
AI_AGENT_PROMPT.md   可复现本工程的 v1.3 AI 代理提示词
runtime/             首次运行生成的配置、日志与数值分块
```

## 2. 解锁密钥与错误行为

解锁密钥由交付方单独提供，不写入 README、源码、配置、日志或审计事件。源码只保存
验证密文与载荷密文；程序用完整 UTF-8 密钥派生密钥，验证通过后才会解开预置文本。

交互输入会关闭控制台回显；自动运行时通过 stdin 输入一行密钥。`--input` 已禁用，
因为命令行参数会出现在进程列表和 shell 历史中。

密钥正确时输出：

```text
验证成功
姓名:SXR
身高:170
体重:63.5
BMI:21.97
```

BMI 由解密后的身高 `170 cm` 与体重 `63.5 kg` 实时计算：

```text
BMI = 63.5 / (1.70 * 1.70) = 21.97
```

密钥不正确、空输入、无效 UTF-8 或多于 64 个标量时：

- 输出一行 `输入错误`
- 立即退出，退出码 `5`
- 不启动 worker
- 不保持窗口
- 不输出任何预置文本

## 3. 构建

### 3.1 MSVC x64（推荐）

```powershell
cmd.exe /c "call `"D:\yingyong\vs\vs2026\VC\Auxiliary\Build\vcvars64.bat`" >nul && ^
cl /nologo /std:c++20 /utf-8 /EHsc /O2 /W4 /Fe:cgd-core.exe src\main.cpp src\cgd_all.cpp"
```

密封工具：

```powershell
cmd.exe /c "call `"D:\yingyong\vs\vs2026\VC\Auxiliary\Build\vcvars64.bat`" >nul && ^
cl /nologo /std:c++20 /utf-8 /EHsc /O2 /W4 /Fe:cgd-seal.exe ^
tools\cgd_seal.cpp src\cgd_all.cpp"
```

### 3.2 GCC / MinGW-w64

在 `ucrt64` 环境中：

```powershell
$env:PATH = 'C:\msys64\ucrt64\bin;' + $env:PATH
g++ -std=c++20 -O2 -pthread -static -static-libgcc -static-libstdc++ `
    -I src src\main.cpp src\cgd_all.cpp -o cgd-core-gcc.exe -lshell32

g++ -std=c++20 -O2 -pthread -static -static-libgcc -static-libstdc++ `
    -I src tools\cgd_seal.cpp src\cgd_all.cpp -o cgd-seal-gcc.exe -lshell32
```

### 3.3 Clang / LLVM

MinGW-w64 风格：

```powershell
clang++ -std=c++20 -O2 -pthread -I src src\main.cpp src\cgd_all.cpp `
    -o cgd-core-clang.exe -lshell32
```

MSVC 工具链风格（先执行 `vcvars64.bat`）：

```powershell
clang-cl /std:c++20 /utf-8 /EHsc /O2 /W4 /Fe:cgd-core-clang.exe `
    src\main.cpp src\cgd_all.cpp /link shell32.lib
```

本地构建验证：

```text
MSVC   19.52.37025  -> cgd-core.exe
GCC    15.2.0       -> cgd-core-gcc.exe
Clang  23.1.6       -> cgd-core-clang.exe
```

三套产物均执行了 `--selfcheck --no-hold`，并验证了正确密钥、错误密钥和日语路径。

## 4. 运行

直接双击 `cgd-core.exe`，或在终端中运行：

```powershell
.\cgd-core.exe
```

交互流程：

1. 显示本地化密钥提示，读取一行 UTF-8 密钥。
2. 派生密钥，验证 `CGD-CORE-VERIFY-V1` 验证块。
3. 失败时输出 `输入错误`，立即退出。
4. 成功时解密载荷，解析身高、体重并计算 BMI。
5. 输出五行结果，随后静默启动 2 倍硬件并发数的数学 worker、内存压力和 GPU 压榨。
6. 主逻辑结束后保持窗口打开；关闭窗口或按 `Ctrl+C` 触发有序停机。

当标准输入或标准输出被重定向时，程序不会等待窗口，而是短暂运行工作线程后退出，
便于自动化验收。`--no-hold` 可显式关闭等待。

## 5. 命令行

```text
--lang=<tag>       zh-CN / zh-TW / en-US / ja-JP / de-DE / fr-FR
--runtime=<path>  运行目录，默认 runtime
--selfcheck        执行内建自检后退出
--no-hold          不等待窗口关闭
--no-workers       不启动数学工作线程
--verbose          输出运行参数诊断
--version          版本
--help             帮助
```

密钥只从交互控制台或 stdin 读取；`--input` 会被拒绝，避免密钥进入 argv、进程列表和
shell 历史。非交互运行请使用受保护文件的 stdin 重定向：

```powershell
# 交互输入，关闭回显
.\cgd-core.exe

# stdin 输入
cmd.exe /c "cgd-core.exe --no-hold --no-workers < key.txt"

# 日语路径
cmd.exe /c "cgd-core.exe --lang=ja-JP --no-hold --no-workers < key.txt"

# 错误密钥
cmd.exe /c "cgd-core.exe --no-hold < wrong.txt"
```

## 6. 退出码

| 代码 | 含义 |
| ---: | --- |
| 0 | 成功 |
| 1 | 通用错误 |
| 2 | 命令行用法错误 |
| 3 | 配置错误 |
| 4 | 输入编码错误 |
| 5 | 密钥错误或解密链拒绝 |
| 6 | 文件或存储错误 |
| 7 | 自检失败 |
| 8 | 内部错误 |

密钥错误会返回 `5`，同时输出 `输入错误`。

## 7. 运行时目录

```text
runtime/
  config/                 首次启动生成的 31 个 .conf
  logs/cgd-core.log       异步日志文件
  math/pi/chunk_*.bin     Machin pi 分块
  math/e/chunk_*.bin      Taylor e 分块
  math/pi_pow_e/chunk_*.bin  exp(e*ln(pi)) 分块
```

每个 chunk 带 48 字节头：magic `CGD1`、版本、索引、总块数、负载长度、
FNV-1a64 校验和。`ChunkStore` 使用临时文件加重命名提交，`ChunkAssembler`
按索引重新组装。

数学调度策略：

- worker 数量 = `max(硬件并发数, 配置值) × thread_multiplier`，默认配置 `0` 自动取硬件并发、乘数 `2`。
- 通过 `SetThreadPriority(THREAD_PRIORITY_HIGHEST)` 提高 Windows worker 优先级。
- semaphore 许可数等于 worker 数，不主动限制同时计算数。
- 默认 `sleep_ms=0`，计算完成后立即进入下一轮，窗口保持期间持续占满调度槽位。
- 每个 worker 独立累计轮次；同一常量的 worker 共享原子 chunk 序号，避免覆盖。
- 同一精度只写一次 chunk，避免重复精度导致磁盘文件无限膨胀；达到最高精度后仍持续计算。

### 31 个内嵌配置

```text
app.conf            logging.conf        console.conf       crypto.conf
math.conf           workers.conf        i18n.conf          storage.conf
audit.conf          security.conf       threads.conf       pipeline.conf
stages.conf         taskgraph.conf      runtime.conf       bigfloat.conf
bigint.conf         hash.conf           rng.conf           encoding.conf
messages.conf       plural.conf         formatter.conf     chunkstore.conf
selfcheck.conf      locks.conf          sinks.conf         cache.conf
diagnostics.conf    compat.conf         buildinfo.conf
```

键值采用 `key=value`，支持布尔、整数、字符串与 `#` 注释。配置目录在启动时刷新，
因此内嵌配置是唯一默认真源。

## 8. 加解密链

`CryptoPipeline` 顺序：

```text
UTF-8 明文
  -> Base64
  -> PermuteStage      密钥驱动的 Fisher-Yates 可逆置换
  -> AffineStage       奇乘数模 256 仿射变换
  -> FeistelStage      8 字节分组、6 轮、PKCS#7 填充
  -> RotateStage       密钥驱动的字节循环移位
  -> keyed SHA-256     认证标签
```

加密层在流水线外再增加 16 字节随机 nonce：

```text
nonce || CryptoPipeline(plaintext, derive(master, nonce))
```

解密先读取 nonce，派生每消息密钥，确认认证标签后才逆变换。任何一节失败都会返回空结果，
不会输出半解密文本。验证块和载荷块每次密封都使用不同 nonce，因此同一明文可以得到不同密文。

### 8.1 目标密钥控制点

目标密钥、验证块和载荷都由密文控制，源码中没有目标密钥明文，也没有预置文本明文：

- `src/cgd_all.cpp` 中 `namespace secrets` 的 `kVerifierCipher`
- `src/cgd_all.cpp` 中 `namespace secrets` 的 `kPayloadCipher`
- 密钥派生：`crypto::derive_glyph_key(glyph)`
- 实际 KDF：`KeyMaterial::derive(glyph, "cgd-core::glyph::v1", 8192)`
- 验证明文：`CGD-CORE-VERIFY-V1`
- 解锁入口：`secrets::unlock(glyph)`

输入密钥在解锁后立即用 `secure_wipe` 清零；`KeyMaterial` 析构时也会清零密钥。

### 8.2 密封工具

`cgd-seal.exe` 把普通 UTF-8 文字转换为可粘贴的 C++ 密文字面量，或直接替换源码中的
两个常量。

```powershell
# 输出 C++ 字面量，密钥从受保护文件读取
.\cgd-seal.exe --glyph-file=key.txt --payload="第一行\n第二行"

# 从 UTF-8 文件读取多行载荷
.\cgd-seal.exe --glyph-file=key.txt --payload-file=payload.txt --out=secret.inc

# 直接替换源码中的 kVerifierCipher / kPayloadCipher
.\cgd-seal.exe --glyph-file=key.txt --payload-file=payload.txt --patch=src\cgd_all.cpp
```

工具参数：

```text
--glyph-file=<p>   从受保护文件读取 1..64 个标量的密钥
--glyph-stdin      从 stdin 第一行读取密钥
--glyph=<text>     兼容参数，会暴露在 argv，不推荐
--payload=<text>   支持 \n、\r、\t、\\
--payload-file=<p> UTF-8 文件
--out=<path>       写 C++ 字面量片段
--patch=<path>     替换现有 cgd_all.cpp 中的两个常量
```

未提供载荷参数时从 stdin 读取。工具只输出密文，不把明文写入程序。
密封后重新编译即可让新密钥和新载荷生效。

## 9. 国际化

内建六个目录：

```text
zh-CN  zh-TW  en-US  ja-JP  de-DE  fr-FR
```

语言选择优先级：命令行 `--lang` > 环境变量 `APP_LANG` > `i18n.locale` >
Windows 用户区域/POSIX `LC_ALL`/`LANG` > `en-US`。查找顺序为精确标签、主语言、
英文回退，最后显示 `[[missing:id]]` 但不阻断解密和载荷输出。

格式化器支持 `{name}`、`{{`/`}}` 转义和 `{n:plural}`。复数规则覆盖
“单数/复数”、法语和斯拉夫规则。伪本地化会保留占位符、数字和标点结构。

## 10. 数值与并发

- `BigUInt`：32 位 limb、加减乘（Karatsuba 阈值）、二进制长除、GCD、十进制 I/O。
- `BigInt`：符号 + 幅值，截断除法，余数跟随被除数。
- `BigFloat`：十进制定点，带有精度截断、缩放、除法和 Newton 平方根。
- `BigRational`：约分、四则运算、浮点转换。
- `BigMath`：Machin `pi`、Taylor `e`、`ln`、`exp`、`pow`。
- `ChudnovskyPiComputer`：真实 Chudnovsky 级数，使用 `426880*sqrt(10005)`。
- 计算器采用 `IConstantComputer` + CRTP `ConstantComputerBase<T>`，工厂返回
  `unique_ptr`。
- 并发组件：`ThreadPool`、`TaskGraph`、`StageBarrier`、`LogicalGate`、
  `HierarchicalMutex`、`AtomicStore`。
- 同步原语覆盖 `thread`、`future`、`latch`、`barrier`、`semaphore`、
  `condition_variable`、`shared_mutex`、`atomic<shared_ptr>`。

窗口保持期间，worker 会持续计算并写入新的精度分块。关闭窗口时，
`Application::shutdown` 依次停止 worker、资源压榨线程、刷新异步日志、销毁 sink、
停止审计总线。

### 10.1 资源压榨

`--no-workers` 会关闭以下全部资源压榨，便于快速验收；正常运行时默认开启。

- **CPU**：math worker 数量 = `max(硬件并发, 配置值) × thread_multiplier`，
  默认 `thread_multiplier=2`。本机 16 核启动 32 个数学 worker。
- **进程/线程优先级**：进程提升为 `HIGH_PRIORITY_CLASS`，主线程、math worker、
  内存和 GPU 线程均使用 `THREAD_PRIORITY_HIGHEST`，退出时恢复原优先级。
- **持续调度**：`sleep_ms=0`，semaphore 许可数等于 worker 数，计算完立即进入下一轮；
  `SetThreadExecutionState` 阻止系统休眠。
- **内存**：默认目标 `4096 MB`，8 个高优先级内存线程分块分配并持续按 cache line
  读写。目标会按启动时可用物理内存的 `2/3` 自动封顶，避免触发系统级 OOM。
  本机实测占用约 `2729 MB`。
- **GPU**：通过系统 `d3d11.dll` 与 `d3dcompiler_47.dll` 动态加载 Direct3D 11，
  不链接第三方库。创建 256 MB UAV 结构化缓冲，编译计算着色器，每轮提交
  `4 × 32768` 个线程组并查询事件同步。无可用 GPU/驱动时自动回退，不影响主程序。
- **配置**：`runtime/config/workers.conf` 中的 `thread_multiplier`、`memory_mb`、
  `memory_threads`、`gpu` 可调整强度；设为 `0` 可关闭内存压榨，`gpu=false` 可关闭 GPU。
- **停机**：先停止 math worker，再释放内存块、停止 GPU 线程，最后恢复正常优先级并
  刷新日志。

该模式会显著占用 CPU、内存带宽、GPU 与 GPU 显存，建议只在受控测试机上运行。

## 11. 自检与验收

```powershell
# 1. 自检，预期 exit 0，所有检查为 [ok]
.\cgd-core.exe --selfcheck --no-hold

# 2. 正确密钥，预期 exit 0 并输出五行结果
cmd.exe /c "cgd-core.exe --no-hold --no-workers < key.txt"

# 3. 错误密钥，预期 exit 5，仅输出“输入错误”
cmd.exe /c "cgd-core.exe --no-hold < wrong.txt"

# 4. 日语路径
cmd.exe /c "cgd-core.exe --lang=ja-JP --no-hold --no-workers < key.txt"

# 5. 配置数量，预期 31
(Get-ChildItem runtime\config\*.conf).Count

# 6. 日志与 chunk
Get-Content runtime\logs\cgd-core.log -Tail 20
Get-ChildItem runtime\math\pi\chunk_*.bin
```

验收还建议检查：

- 正常窗口运行时，输出完成后进程不退出，关闭窗口后有序退出。
- 每次启动读取 31 个配置；`runtime/config` 可删除后自动重建。
- 日志包含 worker 数量、轮次、精度、chunk 序号、`memory_pressure=target/allocated`、
  `gpu=active` 与 shutdown 统计。
- 默认 worker 数量为硬件并发数的 2 倍，且 `sleep_ms=0`。
- 资源压榨阶段实测占用明显 CPU、约数 GB 内存和 256 MB GPU 显存；
  使用 `--no-workers` 时上述压力全部关闭。
- 分块文件可用 `ChunkStore::read_chunk`/`ChunkAssembler` 校验 magic 与 FNV 校验和。
- 源码文件为 UTF-8 无 BOM、LF、4 空格缩进，行长不超过 100 字符。
- `src/` 中不存在目标密钥明文，也不存在预置文本明文。
- `cgd-seal.exe --patch` 后重新编译，旧密钥失效，新密钥和新 payload 生效。

## 12. 实现说明

### 12.1 平台探测

`CGD_PLATFORM_*`、`CGD_COMPILER_*` 由预定义宏选择。`std::format`、
`parallel algorithms`/TBB 通过 `__has_include` 探测；未启用 TBB 时使用标准库串行或
自有线程池，不强制第三方依赖。`ranges` 为 C++20 必需能力。

### 12.2 控制台

`ConsoleGuard` 保存并恢复代码页与 stdout 模式，内部使用 `_O_U8TEXT`。实际的
`ConsoleProxy` 在交互控制台上用 `WriteConsoleW`/`ReadConsoleW` 处理 UTF-16，
在管道/重定向上用 UTF-8 字节，避免 CRT 混合编码造成乱码。`ConsoleCodecScope`
提供独立的 RAII 代码页作用域。

### 12.3 错误模型

`ExceptionBase` 派生 `RuntimeFault`、`LogicFault` 及配置、加密、编码、并发、数学、
国际化和 I/O 异常。`Application::run` 将异常映射为稳定退出码，并保证已创建的
worker、logger、audit 总线按逆序停止。密钥不匹配属于明确拒绝路径，返回 `5`。

## 13. 许可

MIT。文件头包含 SPDX 标识、MIT 全文、Apache-2.0 参考、NOTICE、DCO、CLA、专利授予、
商标、出口控制、治理、安全披露、版本历史、致谢、构建矩阵、编码约定与反馈模板。
