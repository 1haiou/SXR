# AI Agent Prompt：cgd-core v1.3 全量交付

## 角色

你是一名同时精通 C++20、Windows 原生控制台、密码学工程、国际化、并发编程与
跨编译器构建的资深工程师。请从空目录开始，交付一个可立即编译、运行、验收的完整
C++20 控制台工程，而不是设计稿、伪代码或代码片段。

## 0. 最终交付物

```text
src/cgd_all.hpp
src/cgd_all.cpp
src/main.cpp
tools/cgd_seal.cpp
README.md
AI_AGENT_PROMPT.md
```

构建成功后还应存在：

```text
cgd-core.exe          至少一个真实编译产物
cgd-seal.exe          密文密封工具
runtime/config/       首次运行生成的 31 个 *.conf
runtime/logs/         异步日志
runtime/math/         至少 pi、e、pi^e 三组分块
```

不得把项目拆成大量小文件。核心工程仍是 `cgd_all.hpp`、`cgd_all.cpp`、`main.cpp`；
`tools/cgd_seal.cpp` 是允许的独立维护工具。`cgd_all.hpp` 负责声明、接口、模板和内联工具，
`cgd_all.cpp` 负责全部实现、31 个内嵌配置和 6 个语言目录，`main.cpp` 只负责入口与
平台参数转换。不得依赖任何第三方库，只能使用 C++ 标准库和平台原生 API。

## 1. 不可违背的硬约束

1. 使用 C++20，源码 UTF-8 无 BOM、LF 换行、4 空格缩进，行长不超过 100 字符。
2. 只依赖标准库与 Win32/POSIX 原生控制台 API；不得引入 Qt、Boost、openssl、ICU、
   fmt、spdlog、TBB 等第三方库。
3. 不复制现成开源项目源码；所有算法、并发结构、容器与协议由本工程实现。
4. 不得用 ANSI `argv` 直接承载中文。Windows 入口必须通过 `GetCommandLineW` +
   `CommandLineToArgvW`（或等价宽字符路径）取得参数，再转换为 UTF-8。
5. 程序必须能在 MSVC、GCC、Clang 三套工具链下编译；不得为某套编译器改变核心逻辑。
6. 运行后主逻辑结束，窗口保持打开，直到用户点击右上角关闭按钮；关闭时有序停止
   worker、刷新日志、停止审计总线。重定向输入/输出或 `--no-hold` 时可自动退出。
7. 目标中文字符与预置输出文本不得以明文出现在 `src/`。源码只允许出现密文常量、
   验证标签和 KDF 参数。
8. 输入错误密钥时解密认证必须失败，不得输出任何预置文本，并返回稳定的非零退出码。
9. 消息目录缺失不得阻断解密和载荷输出；必须逐级回退。
10. 不得留下临时调试输出、占位密文、空函数、永远不触发的伪实现或注释掉的代码。

## 2. 文件头协议

三个源文件都要有规范文件头。`cgd_all.hpp` 的头部至少包含：

- SPDX-License-Identifier: MIT 与 SPDX-FileCopyrightText
- MIT 许可证全文
- Apache-2.0 参考链接
- NOTICE、DCO、CLA、专利授予、商标、出口控制、治理、安全披露
- 版本历史、致谢、构建矩阵、编码约定、反馈模板
- 分区索引 `[Part-1]` 到 `[Part-21]`

实现文件与入口文件至少包含 SPDX、MIT 全文、对应分区索引和编码约定。

## 3. 命名空间、版本与错误码

统一命名空间：

```cpp
namespace cgd::core::v1 { /* ... */ }
```

版本：`1.3.0`（`CGD_VERSION_MAJOR/MINOR/PATCH`、`CGD_VERSION_STRING`）。

退出码必须稳定：

```text
0 成功
1 通用错误
2 用法错误
3 配置错误
4 输入错误
5 密钥/解密链拒绝
6 I/O 或存储错误
7 自检失败
8 内部错误
```

异常层次至少包含：`ExceptionBase`、`RuntimeFault`、`LogicFault`、`ConfigFault`、
`CryptoFault`、`EncodingFault`、`ConcurrencyFault`、`LockOrderViolation`、
`MathFault`、`I18nFault`、`IoFault`。

## 4. 平台与特性探测

使用预定义宏检测 Windows/POSIX、MSVC/GCC/Clang，并用 `__has_include` 探测：

- `std::format`
- `std::ranges`
- 并行算法与 TBB

并行算法不是硬依赖。没有 TBB 或未启用并行时，使用标准库串行路径或自有线程池。
不得因为探测失败而阻断编译。对字节宽度、`uint32_t`/`uint64_t` 宽度加 `static_assert`。

## 5. 审计与桥接

实现：

- `AuditSeverity`：Trace/Info/Warning/Error/Critical
- `AuditEvent`：序号、时间、严重度、类别、消息、`std::type_index`、线程 id
- `AuditVisitor`、`IAuditable`
- 单例 `AuditBus`：有界队列、后台消费者、订阅/退订、丢弃计数、统计
- `CGD_AUDIT` 宏与 `dispatch_visit`
- `AuditSnapshotSink`：实现 `ILogSink`、`IFlushable`、`IAuditableSink`
- `bridge_audit_to_logger`：把审计事件桥接到异步日志
- 审计读者通过 `weak_ptr` 获取不可变快照

停止顺序必须是：停止 worker → flush logger → 销毁 sink → 停止 audit。禁止在销毁
sink 时持有 logger 互斥量调用可能的审计回调，否则会造成停机死锁。

## 6. 编码、字节、哈希与随机数

实现严格的 UTF-8 校验、解码、编码、UTF-16/宽字符转换、trim、split、join、hex、
Unicode 标量计数。拒绝 overlong、代理项和超出 `U+10FFFF` 的序列。

实现：

- `Bytes`、`bytecode::from_string/to_string/concat/append/slice`
- FNV-1a64
- 自写 SHA-256（压缩函数、填充、十六进制输出）
- XorShift64 与无偏/有界整数
- `ConsoleCodecScope`：保存并恢复控制台代码页和 stdout 模式

控制台输出在交互句柄上用 `WriteConsoleW`，在重定向时写 UTF-8 字节；输入同理。
不得让 CRT 的 `_O_U8TEXT` 与 `std::cout` 混用造成乱码。

## 7. 任意精度数值

### 7.1 BigUInt

- 内部 32 位 limb，基为 `2^32`；十进制 I/O 使用 `10^9` 分块
- 构造、赋值、比较、哈希、克隆
- 加减乘；乘法可含 Karatsuba 阈值
- 二进制长除法 `divmod`、GCD、幂、乘小整数、除小整数、十进制幂、移位
- 任意精度小数 I/O，不得依赖浮点

### 7.2 BigInt

- 符号 + `BigUInt` 幅值
- 截断除法，余数符号与被除数一致
- 比较、绝对值、字符串、double 转换

### 7.3 BigFloat

- 十进制定点：幅值 / `10^scale`
- 加减乘除、缩放、截断、比较、字符串、double 转换
- 高精度 `sqrt` 可用于 Chudnovsky
- 舍入策略明确；除法必须能指定结果小数位

### 7.4 BigRational

- 约分、四则运算、比较、浮点转换
- 分母恒正，除零抛 `MathFault`

### 7.5 BigMath 与计算器

- Machin：`pi = 16*atan(1/5) - 4*atan(1/239)`
- Taylor：`e = sum(1/n!)`
- `ln`、`exp`、`pow`
- `pi^e = exp(e*ln(pi))`
- `ChudnovskyPiComputer` 必须真正使用 Chudnovsky 级数，不得简单转调 Machin

接口与继承：

```text
IConstantComputer
  name()
  compute(int digits)
  type()

ConstantComputerBase<T>  （CRTP 模板方法）
MachinPiComputer
ChudnovskyPiComputer
TaylorEComputer
PiPowEComputer : ConstantComputerBase<PiPowEComputer>, ISerializable
PiPowESerializableComputer : PiPowEComputer
ComputerFactory : unique_ptr<IConstantComputer>
```

`ISerializable` 至少提供 `serialize()`；`PiPowEComputer` 本身必须同时满足计算器接口与
可序列化接口。工厂必须返回 `std::unique_ptr` 而非裸指针。

## 8. 加解密链

严格按以下顺序实现：

```text
Base64 -> Permute -> Affine -> Feistel -> Rotate -> keyed SHA-256
```

- `KeyMaterial::derive(secret, salt, rounds)`：多轮 SHA-256 KDF
- `derive_glyph_key(glyph)`：盐 `cgd-core::glyph::v1`、8192 轮
- `PermuteStage`：密钥驱动的 Fisher-Yates；解密必须精确逆放
- `AffineStage`：字节模 256 仿射，乘数必须为奇数，解密求模逆
- `FeistelStage`：8 字节块、6 轮、PKCS#7；解密逆轮次并严格校验填充
- `RotateStage`：每字节循环移位，解密反向移位
- 认证标签：`SHA-256(subkey("pipeline.digest") || payload)`，常量时间比较
- `CryptoPipeline::seal/open`；`open` 任一阶段失败返回 `std::nullopt`
- `crypto::seal_hex/open_hex/seal_authenticated/open_authenticated`

禁止输出“部分成功”的明文。先验签，再逐级逆变换。

## 9. 密钥字符与预置文本

- 源码中不得出现目标中文字符明文
- 源码中不得出现预置文本明文
- 只保存 `kVerifierCipher`、`kPayloadCipher` 两个十六进制常量
- 验证明文为 `CGD-CORE-VERIFY-V1`
- `secrets::unlock(glyph)` 流程：
  1. 校验 UTF-8 且为 1..64 个 Unicode 标量
  2. `derive_glyph_key(glyph)`
  3. 解开验证密文并与固定验证标签比较
  4. 解开载荷密文，按换行拆分
  5. 失败返回错误类别，不输出载荷
- README 必须明确说明默认目标字符、密文常量位置和轮换方法

轮换时用同一套公开 API 生成两个新密文，替换常量并重新编译。不得把新字符写进
密钥派生以外的任何源码文本。

## 10. 配置系统

- `ConfigValue = variant<string, int64_t, bool, double>`
- `ConfigParser`：`key=value`、注释、trim、布尔/整数/字符串识别
- `ConfigSnapshot`：不可变视图、代次、查询
- `ConfigRegistry` 单例：初始化、写默认、重载、快照
- `EffectiveConfig`：把配置映射到运行路径、日志级别、worker、精度、窗口行为
- 恰好 31 个内嵌默认配置，首次启动写入 `runtime/config`
- 配置目录删除后必须能自动重建
- 31 个文件至少覆盖：应用、日志、控制台、加密、数学、worker、i18n、存储、
  审计、安全、线程、管道、阶段、任务图、运行时、BigFloat、BigInt、哈希、随机、
  编码、消息、复数、格式化、分块、自检、锁、sink、缓存、诊断、兼容、构建信息

## 11. 国际化

实现：

- `LocaleTag`：规范化为 `-` 分隔
- 六目录：`zh-CN`、`zh-TW`、`en-US`、`ja-JP`、`de-DE`、`fr-FR`
- `IMessageCatalog`、`MessageCatalog`、`MessageTemplate`
- `MessageCatalogParser`：`id=message`，支持 `\n`、`\t`、`\\`
- `MessageFormatter`：`{name}`、`{{`/`}}`、`{n:plural}`
- `IPluralRule` 与单数/复数、法语、斯拉夫规则
- 伪本地化：保留占位符、数字、标点结构
- `LocaleNegotiator`：CLI > `APP_LANG` > 配置 > 系统区域 > `en-US`
- `I18nManager` 门面：目录、快照、翻译、安全翻译、伪本地化
- 缺失消息逐级回退：精确标签 → 主语言 → 英文 → `[[missing:id]]`
- 任何 i18n 缺失都不得阻断解锁或载荷输出

## 12. 并发设施

必须使用并覆盖：

- `std::thread`、`std::future`、`std::packaged_task`
- `std::latch`：worker 启动同步
- `std::barrier`：`StageBarrier` 分阶段同步
- `std::counting_semaphore`：限制高精度计算并发
- `std::condition_variable`：线程池/日志
- `std::shared_mutex`：单写多读
- `std::atomic`、`std::atomic<std::shared_ptr<const T>>`
- `std::unique_ptr` 独占 sink，`weak_ptr` 给审计读者

实现：

- `HierarchicalMutex`：只允许按 `LockLevel` 严格递增获取；违规抛异常
- `LogicalGate`：开/关/停止、超时等待、进入统计
- `AtomicStore<T>`：不可变快照 CAS
- `ThreadPool`：有界队列、future、优雅停机、统计
- `TaskGraph`：DAG、依赖、环检测、就绪调度、异常传播
- `StageBarrier`：PImpl 包装 `std::barrier`，完成回调必须 `noexcept`

`TaskGraph` 不得因某个任务抛异常而让主线程永久等待；必须记录首个异常并在全部任务
结束后重抛。

## 13. 日志

实现：

- `LogLevel`、`LogRecord`（移动语义）
- `ILogSink`、`IFlushable`、`IAuditableSink`
- `ConsoleSink`、`FileSink`、`RingBufferSink`、`AuditSnapshotSink`、`FilteredSink`
- `LogFormat`：本地时间、毫秒、线程 id、级别
- `RWLog`：单写多读快照
- `AsyncLogger`：有界环形队列、单消费者、丢弃计数、flush、shutdown、统计
- `Logger` 单例门面与 `CGD_LOG_*` 宏

flush 必须在队列消费后得到通知，不能只等生产者通知。sink 的 flush 必须通过
`dynamic_cast<IFlushable*>` 判断，不能假设所有 sink 都可 flush。`configure`
替换 logger 时必须在锁外销毁旧 logger，避免审计回调与 sink 注销互锁。

## 14. 控制台与阶段机

- `ConsoleGuard` 保存/恢复代码页、stdout 模式和颜色
- `ConsoleProxy`：串行化写、读行、交互检测、颜色、UTF-8 与宽字符互转
- 读取失败/EOF 返回空串；输入不合法按重试策略处理
- `Stage` 枚举至少包含 16 个阶段：Idle、Boot、Console、Audit、Config、I18n、
  Logging、Selfcheck、Crypto、Input、Decrypt、Output、Workers、Holding、
  Shutdown、Done
- `StageMachine`：原子状态、CAS 推进、观察者、历史、终态判断
- `StageObserver` 用 `weak_ptr` 注册，过期自动清理

应用主流程按 12 个核心阶段编排：初始化 → 控制台 → 审计 → 配置 → i18n →
日志 → 加密 → 输入 → 解密 → 输出 → workers → 停机；自检作为可选阶段。

## 15. 分块存储

- 48 字节头：magic `CGD1`、版本、flags、index、total、payload_size、FNV-1a64、
  保留字段
- 小端编码、显式解码
- `ChunkStore`：写临时文件、原子重命名、目录创建、路径规则
- `ChunkAssembler`：按索引读取并拼接，校验 magic/version/长度/校验和
- 每个 chunk 文件路径：`runtime/math/<constant>/chunk_XXXXXXXX.bin`

## 16. 数学 worker

- 三个 worker：`pi`（Machin）、`e`（Taylor）、`pi^e`
- `WorkerConfig`：线程数、起始精度、步长、上限、休眠
- `WorkerStats`：轮次、字节、失败、当前精度、运行状态
- `MathWorker`：`start`/`stop`/`join`，每轮计算、写 chunk、写日志、提高精度
- `ConstantWorkerPool`：启动屏障、共享 semaphore、统一停止
- 日志与磁盘都要有本轮结果；日志中包含常量名、轮次、精度、值
- 每轮精度递增且不超过上限；停止必须能打断休眠并 join

## 17. 自检

`selfcheck::run_all()` 至少覆盖：

- 加密往返、错误密钥拒绝、Base64 往返、四阶段、篡改拒绝
- BigUInt 乘法/除法、2^100、20!、pi/e/pi^e、Chudnovsky、BigRational
- 六语言加载、翻译、回退、格式化、伪本地化、协商
- ranges/variant/optional/sort
- ThreadPool future、TaskGraph 拓扑、LogicalGate、AtomicStore、
  HierarchicalMutex 顺序、StageBarrier
- 自检报告逐项 `[ok]/[fail]`，失败返回退出码 7

`--selfcheck --no-hold` 必须在合理时间内退出 0；不得因 logger/audit 停机顺序死锁。

## 18. 应用与 CLI

`AppOptions` 至少支持：

```text
--lang=<tag>
--runtime=<path>
--selfcheck
--no-hold
--no-workers
--retries=<n>
--verbose
--help
--version
```

`Application` 使用 PImpl，`run()` 返回 `AppResult`。流程必须：

1. 创建控制台保护与代理
2. 启审计、写配置、加载 6 语言、协商语言
3. 配置异步 logger 与审计桥
4. 运行自检或读取字符
5. 验证并解密；失败不输出载荷
6. 成功输出多行文本、写 RWLog
7. 启动三个 worker
8. 交互窗口保持到关闭；重定向/`--no-hold` 短暂运行后退出
9. 逆序停机并返回稳定退出码

### 18.1 窗口保持

Windows 使用 `SetConsoleCtrlHandler` 捕获 `CTRL_CLOSE_EVENT`、`CTRL_C_EVENT` 等，
设置原子停止标志。主线程在 `Holding` 阶段轮询该标志。POSIX 使用 `SIGINT`/`SIGTERM`。
不得使用无限 `sleep` 而不响应关闭事件。

### 18.2 输入

- 交互控制台用宽字符读取，转换为 UTF-8，再去派生密钥
- 重定向输入按 UTF-8 字节读取一行
- 密钥只能从关闭回显的交互控制台或 stdin 读取；禁止通过 argv/`--input` 传递。
- 只接受 1..64 个 Unicode 标量；空白、无效 UTF-8 均拒绝

## 19. 构建与验收

必须实际执行并记录：

```powershell
# MSVC
cmd.exe /c "call `"<vcvars64.bat>`" >nul && cl /nologo /std:c++20 /utf-8 /EHsc /O2 /W4 /Fe:cgd-core.exe src\main.cpp src\cgd_all.cpp"

# GCC
g++ -std=c++20 -O2 -pthread -static -static-libgcc -static-libstdc++ -I src src\main.cpp src\cgd_all.cpp -o cgd-core-gcc.exe -lshell32

# Clang
clang++ -std=c++20 -O2 -pthread -I src src\main.cpp src\cgd_all.cpp -o cgd-core-clang.exe -lshell32
```

验收矩阵：

- MSVC/GCC/Clang 三套编译，0 error；目标为 0 warning
- `--selfcheck --no-hold` ≥ 3 次，exit 0，全部 `[ok]`
- 正确字符 exit 0，输出多行预置文本
- 错误字符 exit 5，无预置文本
- `--lang=ja-JP` 提示/页眉/页脚为日语，载荷正常
- `runtime/config/*.conf` 恰好 31
- `runtime/math/{pi,e,pi_pow_e}/chunk_*.bin` 存在且可读
- 日志包含启动、配置数、worker、shutdown 统计
- 交互窗口在输出后保持，关闭后退出
- 源码 UTF-8 no BOM、LF、4 spaces、width ≤ 100
- 源码中无目标字符明文、无预置文本明文
- 删除 `runtime/` 后可以自动重建

如果某套本地编译器不可用，必须在交付说明中如实标注环境阻塞原因，但仍要提供
可直接执行的构建命令；不得伪称该编译器已验证。

## 20. README 要求

README 至少包含：

- 工程简介与交付文件
- 默认解锁字符
- 三套编译器命令
- 交互运行与窗口关闭行为
- CLI 参数、退出码
- 31 个配置清单
- runtime 目录结构
- 加解密链与目标字符控制点
- 轮换密钥/预置文本的具体方案
- i18n、并发、数值、分块、自检/验收步骤
- 编码与许可证说明

## 21. 禁止事项

- 禁止伪代码、空实现、占位符、未接线功能
- 禁止第三方依赖
- 禁止在源码中出现目标字符或预置文本明文
- 禁止用 ANSI `argv` 接收中文
- 禁止输出半解密数据
- 禁止无限等待且不响应窗口关闭
- 禁止在停机时持有 logger 锁销毁 sink 导致审计回调死锁
- 禁止让消息缺失阻断载荷输出
- 禁止用 sleep 掩盖并发死锁
- 禁止把“编译失败”描述为“已经完成”
- 禁止在交付说明中声称未实际执行的测试已通过

## 22. 完成标准

只有在以下条件全部满足时才回复“完成”：

1. 三个核心源文件、`tools/cgd_seal.cpp`、README、AI_AGENT_PROMPT 均存在。
2. 至少两套实际可用的 Windows 编译器完成构建；若第三套受环境限制，如实说明。
3. 自检、正确字符、错误字符、日语路径、31 配置、chunk、日志全部实际跑通。
4. 没有临时诊断文件、占位密文、未清理的调试输出。
5. 交付说明指出目标字符的控制位置与密文轮换步骤。

## 23. v1.2 增补要求（历史项；与 v1.3 冲突时以 v1.3 为准）

本节是 v1.2 的增量约束；与上文“错误字符必须非零退出”“固定 3 个 worker”
“sleep 180ms”等冲突时，以本节为准。

### 23.1 不匹配字符静默处理（已废止，见 24.2）

- 输入字符不匹配时，不显示“验证失败”“密钥错误”等提示。
- 不写失败警告日志，不以非零退出码结束。
- 交互模式下继续显示同一个输入提示，静默重试，最多 `--retries` 次。
- 重试耗尽后仍无载荷时，照常进入 worker 阶段并保持窗口/正常退出。
- 非交互模式一次不匹配后直接进入 worker 阶段。
- 正确时输出载荷；错误时不输出任何预置文本，也不输出半解密文本。
- 失败路径不得产生可通过控制台区分的错误码或醒目标记。

### 23.2 最大调度与 PI 计算

- worker 数量 = `max(硬件并发数, 配置 threads)`，配置默认 `0` 表示自动取硬件最大值。
- Windows worker 使用 `THREAD_PRIORITY_HIGHEST`。
- semaphore 许可数等于 worker 数量，不人为限制同时计算数。
- `sleep_ms` 默认 `0`，上一轮结束后立即进入下一轮。
- 至少 50% 的 worker 分配给小数值 pi 计算，其余覆盖 e 与 pi^e。
- 同一常量多个 worker 共享原子 chunk 序号，文件名不得互相覆盖。
- 同一精度只写一次 chunk；达到最高精度后仍持续计算，但不再重复落盘。
- 每个 worker 独立统计轮次、字节、失败和当前精度。
- `ThreadPool` 默认同样使用硬件并发数。

### 23.3 密码与输出文字加密

- `seal_authenticated` 在外层增加 16 字节随机 nonce：
  `nonce || CryptoPipeline(plaintext, derive(master, nonce))`。
- 验证块与载荷块每次密封使用不同 nonce，同一明文可得到不同密文。
- 打开时必须先读 nonce、派生每消息密钥、验证认证标签，再逆变换。
- `KeyMaterial` 析构时清零 `master`。
- 输入 glyph 在解锁/失败后立即 `secure_wipe`；交互控制台关闭输入回显。
- 源码仍只能出现密文常量，不得出现目标字符或载荷明文。

### 23.4 密封工具

新增 `tools/cgd_seal.cpp`，构建为 `cgd-seal.exe`，要求：

- `--glyph`：1..64 个 Unicode 标量。
- `--payload`：支持 `\n`、`\r`、`\t`、`\\`。
- `--payload-file`：读取 UTF-8 普通文字。
- `--out`：输出可直接粘贴的 `kVerifierCipher` / `kPayloadCipher` C++ 字面量。
- `--patch`：直接替换现有 `cgd_all.cpp` 中的两个常量。
- 无载荷参数时从 stdin 读取。
- 工具只输出密文，不把明文硬编码进程序。
- Windows 下同样使用宽字符命令行转换，避免中文参数损坏。

### 23.5 v1.2 验收矩阵

```text
cgd-core.exe --selfcheck --no-hold                  exit 0，全部 [ok]
cmd.exe /c "cgd-core.exe --no-hold --no-workers < key.txt"   exit 0，输出载荷
cmd.exe /c "cgd-core.exe --no-hold < wrong.txt"             exit 5，输入错误
cmd.exe /c "cgd-core.exe --lang=ja-JP ... < key.txt"        exit 0，日语页眉
cgd-seal.exe --glyph=... --payload-file=... --patch=src/cgd_all.cpp
重新编译后旧字符失效，新字符和新载荷生效
```

README 必须记录最大硬件并发调度、nonce 方案和工具用法；失败行为以 v1.3 为准。

## 24. v1.3 增补要求（优先于上文冲突项）

本节优先于 v1.2 的“静默失败”和单标量密钥要求。

### 24.1 多字符密钥

- 解锁密钥是一个 UTF-8 字符串，长度为 `1..64` 个 Unicode 标量。
- 密钥由项目方单独提供，不得以明文写入 `src/`、README、配置、日志或审计事件。
- `secrets::unlock` 必须接受多标量密钥。
- `cgd-seal --glyph` 兼容但会暴露在 argv；必须提供 `--glyph-file` 和
  `--glyph-stdin`，文档和示例优先使用安全入口。
- `--input` 必须禁用或拒绝，密钥只能从关闭回显的交互控制台或 stdin 读取。
- 输入密钥后立即 `secure_wipe`。
- 任何异常、审计事件、日志与命令行错误输出都不得包含密钥明文。

### 24.2 明确失败

- 密钥不匹配、空输入、无效 UTF-8、超过 64 标量时：
  - 控制台只输出一行 `输入错误`
  - 立即退出，退出码 `5`
  - 不启动 worker
  - 不保持窗口
  - 不输出任何载荷
- 不再静默重试，不再“装作无事发生”。

### 24.3 成功输出

正确密钥时输出五行：

```text
验证成功
姓名:SXR
身高:170
体重:63.5
BMI:<计算值>
```

- `BMI = 体重kg / (身高m)^2`。
- 身高、体重从解密后的载荷中解析，不在源码中明文重复。
- BMI 使用两位小数，例如 `63.5 / (1.70 * 1.70) = 21.97`。
- `BMI:{BMI}` 占位符在输出前替换。
- 输出不附加标题、页眉、页脚、worker 状态或 hold 提示。
- 载荷模板仍以密文硬编码。

### 24.4 验收

```text
cmd.exe /c "cgd-core.exe --no-hold --no-workers < key.txt"
  exit 0，输出五行，BMI 正确

cmd.exe /c "cgd-core.exe --no-hold < wrong.txt"
  exit 5，仅输出“输入错误”，不启动 worker

cgd-seal.exe --glyph=<多字符密钥> --payload-file=payload.txt --patch=src/cgd_all.cpp
  重新编译后新密钥生效
```

## 25. v1.3 资源压榨增补

在不引入任何第三方库的前提下，继续提高 CPU、GPU、内存占用与调度强度。

### 25.1 CPU

- math worker 数 = `max(硬件并发数, 配置 threads) × thread_multiplier`。
- 默认 `thread_multiplier=2`，32 核机器应启动 64 个计算线程。
- Windows 进程提升为 `HIGH_PRIORITY_CLASS`。
- 主线程、math worker、内存线程、GPU 线程使用 `THREAD_PRIORITY_HIGHEST`。
- `sleep_ms=0`，semaphore 许可数等于 worker 数，计算完立即下一轮。
- 使用 `SetThreadExecutionState` 阻止息屏/休眠。
- 退出时必须恢复原进程优先级和主线程优先级。

### 25.2 内存

- 新增 `MemoryPressure`，默认目标 `4096 MB`，默认 8 个内存线程。
- 目标不得超过启动时可用物理内存的 `2/3`，避免操作系统 OOM。
- 每个线程分配 64 MB 块并填充，随后持续按 cache line 读写，保持常驻。
- `workers.conf` 增加 `memory_mb`、`memory_threads`；`memory_mb=0` 关闭。
- 停机时释放全部内存块，日志记录 target 与实际 allocated。

### 25.3 GPU

- 不链接 CUDA/OpenCL/Vulkan 等外部库。
- Windows 下动态加载 `d3d11.dll` 与 `d3dcompiler_47.dll`，使用 Direct3D 11。
- `D3D11CreateDevice`、`D3DCompile` 通过 `GetProcAddress` 获取，禁止静态
  `d3d11.lib`/`d3dcompiler.lib` 依赖。
- 创建 256 MB UAV 结构化缓冲，运行时编译 compute shader。
- 每轮提交 `4 × 32768` 个线程组并使用 event query 同步，保持 GPU 队列和显存占用。
- GPU 不可用（无硬件、远程桌面、驱动缺失、着色器失败）时必须回退，不得影响主流程。
- `workers.conf` 增加 `gpu=true/false`。

### 25.4 开关与安全

- `--no-workers` 必须同时关闭 math、memory、GPU 压榨，保证可持续验收。
- 资源压榨不得改变正确/错误密钥输出、BMI 结果、配置数量或分块格式。
- 日志记录 worker 数、`memory_pressure=target/allocated`、`gpu=active` 或
  `gpu=unavailable`，不得记录密钥。
- README 必须提示该模式会显著占用资源，仅用于受控机器。



