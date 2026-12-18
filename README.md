# minibwa-rust

[minibwa](https://github.com/lh3/minibwa) 的纯 Rust 移植。minibwa 是 bwa-mem 的继任者：用 BWT 索引基因组，查找变长种子（SMEM），再用链化和动态规划完成短读比对。

本仓库的目标是：

- 索引文件与 C 版 minibwa 字节级兼容（`.l2b`、`.mbw`，以及 `--meth` 时的 `.meth.mbw`）
- 算法行为逐模块对照固定版本的 C 实现
- 不依赖 C 代码；后缀数组构建使用纯 Rust 的 `libsais-rs`
- 覆盖标准 DNA 单端和配对端比对

## 状态

标准 DNA 比对功能已经完成，包括 `map` / `mem`、配对端、插入片段长度统计、mate rescue、SAM/PAF 输出和常用 CLI 选项。chrM 测试数据上已与 C 版输出对照。

以下功能不计划实现：

| 功能 | 原因 |
|---|---|
| SIMD ksw2 | 与 `unsafe_code = "forbid"` 冲突；标量实现已与 C 版对照 |
| 读/比对/写流水线 | 属于性能优化；当前 batch 内 rayon 并行已够用 |
| `map --meth` BS-seq 映射 | `index --meth` 已兼容，但映射路径未实现 |

## C 版对照

C 参考版本写在 `C_MINIBWA_COMMIT`。本地对照需要把 C 仓库放在 `../minibwa`：

```bash
git clone https://github.com/lh3/minibwa.git ../minibwa
git -C ../minibwa checkout "$(grep -v '^#' C_MINIBWA_COMMIT | tr -d '[:space:]')"
make -C ../minibwa
```

`tests/c_parity.rs` 依赖 `../minibwa/minibwa` 和 `../minibwa/test/chrM-*.gz`。本地缺少这些文件时测试会打印 `[PARITY SKIP]` 并跳过；跳过不代表已经验证。CI 会设置 `MINIBWA_REQUIRE_PARITY=1`，缺少 C 对照环境时直接失败。

## 构建与使用

需要 Rust 1.85+：

```bash
cargo build --release

# 建索引，生成 prefix.l2b 和 prefix.mbw
./target/release/minibwa-rust index ref.fa prefix

# 额外生成 prefix.meth.mbw；甲基化映射尚未接入
./target/release/minibwa-rust index --meth ref.fa prefix

# 从 .l2b 还原参考序列，主要用于调试
./target/release/minibwa-rust getref prefix.l2b

# 单端或配对端比对
./target/release/minibwa-rust map prefix read1.fq read2.fq > aln.sam
```

## 代码结构

```text
FASTA -> l2bit(.l2b) -> libsais SA -> BWT + sampled SA(.mbw)
reads -> two-round SMEM seeds -> chaining -> ksw2 alignment -> SAM/PAF
```

主要模块与 C 版对应关系：

| Rust 模块 | C 版文件 | 职责 |
|---|---|---|
| `src/l2bit.rs` | `l2bit.c` | 2-bit 参考序列格式 |
| `src/bwt.rs` | `bwt.c` | BWT、Rank、SMEM、采样 SA |
| `src/index.rs` | `index.c` | 索引构建 |
| `src/opt.rs` | `options.c` | 参数默认值和预设 |
| `src/cs.rs` | `cs.c` | `cs:Z` / `ds:Z` 标签 |
| `src/dna.rs` | `kommon.c` 部分 | DNA 编码和工具函数 |

## 测试

```bash
cargo test
cargo clippy --all-targets -- -D warnings
./scripts/compare.sh ref.fa reads.fq
```

一致性测试覆盖索引字节兼容、单端/配对端 SAM 与 PAF、`mem` 标签、常用 CLI 选项，以及 Rust 直接加载 C 版索引。

## 许可证

[MIT](LICENSE)。

## 相关项目

- [bwa-rust](https://github.com/holtwood-genomics/bwa-rust)：本项目之前的 BWA-MEM 风格从零实现，已暂停功能开发
- [fastq-tools](https://github.com/holtwood-genomics/fastq-tools)：C++23 FASTQ 质控工具
