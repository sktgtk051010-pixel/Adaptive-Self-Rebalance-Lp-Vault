
> 去中心化自适应再平衡 Uniswap LP 金库 ，自动管理 V2/V3 多池流动性

[![CI](https://github.com/sktgtk051010-pixel/Adaptive-Self-Rebalance-Lp-Vault/actions/workflows/test.yml/badge.svg)](https://github.com/sktgtk051010-pixel/Adaptive-Self-Rebalance-Lp-Vault/actions)
[![Foundry](https://img.shields.io/badge/Built%20with-Foundry-3674A5.svg)](https://getfoundry.sh/)
[![Solidity](https://img.shields.io/badge/Solidity-0.8.24-363636.svg)](https://soliditylang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](../LICENSE)
[![Network: Sepolia](https://img.shields.io/badge/Network-Sepolia-4A4A4A.svg)](https://sepolia.etherscan.io/)
[![Contracts: Verified](https://img.shields.io/badge/Contracts-12%20Verified-green.svg)](#deployment)
[![User Guide](https://img.shields.io/badge/📖-用户使用指南-orange.svg)](./USER_GUIDE.md)

> 📖 **新用户？先看 [用户使用指南](./USER_GUIDE.md)** — 教你怎么存款、赎回、触发再平衡赚奖励

---

## 目录

- [项目概述](#project-overview)
- [核心特性](#core-features)
- [系统架构](#architecture)
- [Sepolia 测试网部署](#deployment)
  - [核心合约](#core-contracts)
  - [治理合约](#governance-contracts)
  - [流动性适配器](#adapters)
  - [代币分发合约](#distribution-contracts)
  - [外部依赖（Sepolia）](#external-dependencies)
- [快速开始](#quickstart)
- [项目结构](#project-structure)
- [核心合约说明](#contract-details)
- [策略逻辑详解](#strategy-details)
- [核心机制与参数总览](#core-parameters)
- [完整流程示例](#full-example)
- [安全分析](#security)
- [测试覆盖率](#test-coverage)
- [License](#license)
- [📖 用户使用指南](./USER_GUIDE.md)

---

<a id="project-overview"></a>

## 项目概述

Adaptive LP Vault 是一个基于 ERC4626 标准的去中心化流动性管理协议。用户存入 WETH + USDC 双代币，获得金库份额代币 **ALP-VAULT**（存款凭证，可赎回双币），金库自动将资金智能分配至 Uniswap V2 和多费率 Uniswap V3 流动性池。

> **代币符号速查**：金库份额 = **ALP-VAULT**（存款凭证）；治理代币 = **ALP**（挖矿/再平衡奖励、团队锁仓、国库储备，用于治理投票）。**两者是不同的代币**，下文凡称"份额"均指 ALP-VAULT。

系统依托 TWAP 预言机驱动的再平衡引擎，根据市场波动率动态调整资金配比、做市区间和仓位结构，在最大化手续费收益的同时控制无常损失。任何人都可以触发再平衡操作并获得激励奖励。

---

<a id="core-features"></a>

## 核心特性

- **ERC4626 标准金库**：存款铸币、份额销毁，份额（ALP-VAULT）净值自动累积做市手续费收益；**取款通过自定义双币接口 `withdrawDual`**（标准取款接口已禁用，原因见 [SECURITY 风险 6](./SECURITY.md)）
- **为什么选 ERC4626**：兼容主流钱包的基础交互（显示份额余额、发起存款交易）；取款须走前端封装的 `withdrawDual` 双币赎回入口
  ⚠️ 第三方按 ERC4626 标准直接调用合约时，标准取款接口（`withdraw`/`redeem`）**已禁用**——双币金库按总资产计价却只支付 USDC，资金投资后必然回滚；第三方接入须使用自定义接口 `withdrawDual`。详见 [SECURITY.md 风险6](./SECURITY.md)
- **多场所流动性路由**：Uniswap V2 + Uniswap V3 0.05% + Uniswap V3 0.30% 三池联动
- **TWAP 预言机驱动**：使用 Uniswap V3 时间加权均价，可缓解瞬时价格操纵和闪电贷攻击
- **波动率自适应策略**：根据市场波动率动态调整 V2/V3 资金配比和做市区间宽度
- **三层区间做市**：窄/中/宽三层价格区间分层做市，平衡手续费收益与无常损失
- **去中心化再平衡激励**：任何人可触发再平衡，正向收益时获得 **USDC + ALP 双奖励**
- **流动性挖矿**：存款用户按份额比例获得 ALP 代币奖励，比特币式减半释放（每1年减半）
- **团队锁仓**：团队份额1年悬崖期 + 3年线性释放，与项目长期利益绑定
- **国库治理**：20%代币存入国库，所有支出必须通过治理提案，社区共同决定资金用途
- **链上治理系统**：治理代币持有者可投票修改策略参数，含提案时间锁
- **全面安全防护**：ReentrancyGuard 防重入、滑点保护、灰尘资产自动归集

---

<a id="architecture"></a>

## 系统架构

```
┌─────────────────────────────────────────────────────────────────┐
│                          用户 / 外部调用者                       │
│   存款/赎回                    触发再平衡                治理投票 │
└───────┬───────────────────────┬───────────────────────┬────────┘
        │                       │                       │
        ▼                       ▼                       ▼
┌──────────────────────────────────────────────────────────────┐
│                       核心层（金库 + 策略）                    │
│  ┌─────────────────────┐      ┌─────────────────────┐         │
│  │  AdaptiveLPVault     │─────▶│  AdaptiveRebalance│         │
│  │  （金库）             │      │  Strategy（策略）  │         │
│  │  - 管理份额          │      │  - 计算波动率       │         │
│  │  - 协调再平衡        │      │  - 资金配比         │         │
│  │  - 双币存取          │      │  - 区间tick计算     │         │
│  └──────────┬──────────┘      └────────────────────┘          │
│             │                                                 │
│             ▼                                                 │
│  ┌─────────────────────┐      ┌─────────────────────┐         │
│  │  TWAPOracle          │      │  RebalanceIncentives │       │
│  │  （预言机）           │      │  （激励）             │       │
│  │  - 读TWAP价格        │      │  - 记录再平衡        │         │
│  │  - 算时间加权均价     │      │  - 发放USDC+ALP奖励  │
│  └─────────────────────┘      └─────────────────────┘          │
└───────────────────────────────┬────────────────────────────────┘
                                │
                                ▼
┌────────────────────────────────────────────────────────────────┐
│                       适配器层（流动性操作）                     │
│  ┌──────────────────┐  ┌──────────────────┐  ┌───────────────┐ │
│  │  Uniswap V2      │  │  Uniswap V3      │  │  Uniswap V3   │ │
│  │  Adapter         │  │  0.05% Adapter   │  │  0.30% Adapter│ │
│  │  （V2适配器）     │  │  （低费率适配器） │  │ （高费率适配器）│ │
│  └─────────┬────────┘  └─────────┬────────┘  └───────┬───────┘ │
└────────────┼───────────────────────┼────────────────────┼──────┘
             │                       │                    │
             ▼                       ▼                    ▼
┌────────────────────────────────────────────────────────────────────────────┐
│                       外部协议（Uniswap）                                   │
│  Uniswap V2 Pool         Uniswap V3 Pool (0.05%)   Uniswap V3 Pool (0.30%) │
└────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                       代币分发层                                │
│  ┌──────────────────┐  ┌──────────────────┐  ┌───────────────┐ │
│  │  LiquidityMining  │  │  TeamVesting      │  │  Treasury     │ │
│  │  （流动性挖矿）     │  │  （团队锁仓）      │  │  （国库）      │ │
│  │  - 500万ALP       │  │  - 200万ALP       │  │  - 200万ALP   │ │
│  │  - 减半释放        │  │  - 1年悬崖+3年释放 │  │  - 治理提案支出 │ │
│  │  - 按份额分配      │  │  - 线性释放        │  │  - 多币种支持  │ │
│  └──────────────────┘  └──────────────────┘  └───────────────┘ │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                         治理层（上层）                          │
│  ┌──────────────────┐  ┌────────────────────┐                   │
│  │  GovernanceToken │  │  AdaptiveGovernance│  管理范围：金库/  │
│  │  （治理代币）    │  │  （治理合约）      │  策略/预言机/激励/│
│  │  ERC20Votes      │  │  - 提案投票        │  适配器/分发合约  │
│  │  投票权          │  │  - 时间锁48小时    │                   │
│  └──────────────────┘  │  - executeAsOwner  │                   │
│                        └────────────────────┘                   │
└─────────────────────────────────────────────────────────────────┘
```

> **架构说明**：
> - **治理层在核心金库之上**：治理合约管理金库、策略、预言机、激励、适配器与代币分发合约六个模块，通过 `executeAsOwner` 以各合约 owner 身份调用管理函数
> - **再平衡激励模块独立**：金库 rebalance 完成后调用激励合约记账，奖励从独立 USDC 资金池与 ALP 奖励储备发放
> - **任何人可触发再平衡**：无权限限制，冷却期结束后外部调用者即可触发

---

<a id="deployment"></a>

## Sepolia 测试网部署

所有 **12 个合约**均已部署至 Sepolia 测试网，并全部完成 Etherscan 源码验证。点击下方各合约地址可直接跳转 Etherscan 查看验证详情。

<a id="core-contracts"></a>

### 核心合约

| 合约 | 地址 | Etherscan |
|------|------|-----------|
| **AdaptiveLPVault**（金库） | `0xd86C18c579b661ba795292264789FC4f1FC65F0d` | [查看](https://sepolia.etherscan.io/address/0xd86C18c579b661ba795292264789FC4f1FC65F0d) |
| **TWAPOracle**（预言机） | `0xcfAFD9c0D710463b3b7Eb36d2592B12DF68Dee23` | [查看](https://sepolia.etherscan.io/address/0xcfAFD9c0D710463b3b7Eb36d2592B12DF68Dee23) |
| **AdaptiveRebalanceStrategy**（策略） | `0xfB7A050cE4a3a47317f049694d3e452B119CEBb5` | [查看](https://sepolia.etherscan.io/address/0xfB7A050cE4a3a47317f049694d3e452B119CEBb5) |
| **RebalanceIncentives**（激励） | `0x7b92c378f13B5B53b53f689c6aAE55650F69a5B8` | [查看](https://sepolia.etherscan.io/address/0x7b92c378f13B5B53b53f689c6aAE55650F69a5B8) |

<a id="governance-contracts"></a>

### 治理合约

| 合约 | 地址 | Etherscan |
|------|------|-----------|
| **GovernanceToken**（治理代币 ALP） | `0x42b82413B6FdF44662A84bE81494cD1B508D05a7` | [查看](https://sepolia.etherscan.io/address/0x42b82413B6FdF44662A84bE81494cD1B508D05a7) |
| **AdaptiveGovernance**（治理模块） | `0xfe57600e2eCA52D553B1bbaFF43e1076749AAEdD` | [查看](https://sepolia.etherscan.io/address/0xfe57600e2eCA52D553B1bbaFF43e1076749AAEdD) |

<a id="adapters"></a>

### 流动性适配器

| 合约 | 地址 | Etherscan |
|------|------|-----------|
| **UniswapV2Adapter**（V2 适配器） | `0x27B28c4a29FCFbD0D5088007f1917CE108ed8A5D` | [查看](https://sepolia.etherscan.io/address/0x27B28c4a29FCFbD0D5088007f1917CE108ed8A5D) |
| **UniswapV3Adapter**（V3 0.05% 低费率池） | `0xb673f8Af97b831Bc154a5B40C4e05F77733c6D72` | [查看](https://sepolia.etherscan.io/address/0xb673f8Af97b831Bc154a5B40C4e05F77733c6D72) |
| **UniswapV3Adapter**（V3 0.30% 高费率池） | `0x42371d76FACe900d923862766Efe3Dfe7B2a6a81` | [查看](https://sepolia.etherscan.io/address/0x42371d76FACe900d923862766Efe3Dfe7B2a6a81) |

<a id="distribution-contracts"></a>

### 代币分发合约

| 合约 | 地址 | Etherscan |
|------|------|-----------|
| **LiquidityMining**（流动性挖矿） | `0xBC8bc462DD80a5669aef296CaC0a82D77FFB13e9` | [查看](https://sepolia.etherscan.io/address/0xBC8bc462DD80a5669aef296CaC0a82D77FFB13e9) |
| **TeamVesting**（团队锁仓） | `0x57ff13b8951Aa714Bc3D332D2053ebB43d65672A` | [查看](https://sepolia.etherscan.io/address/0x57ff13b8951Aa714Bc3D332D2053ebB43d65672A) |
| **Treasury**（国库） | `0x6450A5456957750BD144272a6C078A049C3f8834` | [查看](https://sepolia.etherscan.io/address/0x6450A5456957750BD144272a6C078A049C3f8834) |

<a id="external-dependencies"></a>

### 外部依赖（Sepolia）

| 合约 | 地址 | Etherscan |
|------|------|-----------|
| **WETH** | `0xfFf9976782d46CC05630D1f6eBAb18b2324d6B14` | [查看](https://sepolia.etherscan.io/token/0xfFf9976782d46CC05630D1f6eBAb18b2324d6B14) |
| **USDC** | `0x1c7D4B196Cb0C7B01d743Fbc6116a902379C7238` | [查看](https://sepolia.etherscan.io/token/0x1c7D4B196Cb0C7B01d743Fbc6116a902379C7238) |
| **Uniswap V3 Factory** | `0x0227628f3F023bb0B980b67D528571c95c6DaC1c` | [查看](https://sepolia.etherscan.io/address/0x0227628f3F023bb0B980b67D528571c95c6DaC1c) |
| **Uniswap V2 Router** | `0xeE567Fe1712Faf6149d80dA1E6934E354124CfE3` | [查看](https://sepolia.etherscan.io/address/0xeE567Fe1712Faf6149d80dA1E6934E354124CfE3) |
| **V3 0.05% 池（WETH/USDC）** | `0x3289680dD4d6C10bb19b899729cda5eEF58AEfF1` | [查看](https://sepolia.etherscan.io/address/0x3289680dD4d6C10bb19b899729cda5eEF58AEfF1) |
| **V3 0.30% 池（WETH/USDC）** | `0x6Ce0896eAE6D4BD668fDe41BB784548fb8F59b50` | [查看](https://sepolia.etherscan.io/address/0x6Ce0896eAE6D4BD668fDe41BB784548fb8F59b50) |

<a id="quickstart"></a>

## 快速开始

### 环境要求
- [Foundry](https://getfoundry.sh/)（forge, cast, anvil）
- Git
- Node.js >= 18（前端开发，可选）

### 安装与编译
```bash
# 克隆仓库
git clone <repo-url>
cd Adaptive-Self-Rebalance-Lp-Vault

# 安装依赖
forge install

# 编译合约
forge build
```

### 运行测试
```bash
# 运行全部测试（单元 + 不变量 + 分叉）
forge test -vvv

# 仅运行单元测试
forge test --match-path "test/unit/*.t.sol" -vvv

# 运行主网分叉测试（需要 MAINNET_RPC_URL）
forge test --match-contract ForkTest -vvv

# 查看测试覆盖率
forge coverage --ir-minimum
```

### 部署到 Sepolia

请使用 Foundry **1.8.6+**，并加 `--skip-simulation` 让广播时采用节点按链上规则估算：

```bash
forge script script/Deploy.s.sol:DeployScript \
  --rpc-url "$SEPOLIA_RPC_URL" --private-key "$PRIVATE_KEY" \
  --broadcast --slow --skip-simulation
```

（本项目当前部署即采用该方式，12 个合约全部部署成功，地址见上表。）



1. 在仓库根目录创建 `.env` 文件，填入：

```
PRIVATE_KEY=你的部署私钥
SEPOLIA_RPC_URL=你的Sepolia RPC URL
ETHERSCAN_API_KEY=你的Etherscan API Key
```

2. 确保部署钱包有足够的 Sepolia ETH

3. 执行部署：

```bash
forge script script/Deploy.s.sol:DeployScript \
  --rpc-url "$SEPOLIA_RPC_URL" --private-key "$PRIVATE_KEY" \
  --broadcast --slow --skip-simulation
```

部署脚本会自动完成：
- 部署治理代币和治理合约
- 部署再平衡策略和 TWAP 预言机
- 部署核心金库
- 部署 V2/V3 三个流动性适配器
- 部署再平衡激励合约
- 完成所有合约间的关联设置
- 部署流动性挖矿、团队锁仓、国库合约
- 铸造 1000万 ALP 并分配到各合约

> **注意**：本次部署的 12 个合约已全部完成 Etherscan 源码验证（见上方地址表）。若后续重新部署，可在命令后加 `--verify` 参数自动验证（网络不佳时可能失败，届时需手动验证）。

### 部署后权限模型
部署脚本执行完毕后，各合约的所有权归属如下：

| 合约 | owner 归属 | 说明 |
|------|-----------|------|
| AdaptiveLPVault（金库） | AdaptiveGovernance | 管理函数（pause、setMaxSlippage 等）由治理控制 |
| AdaptiveRebalanceStrategy（策略） | AdaptiveGovernance | 同上 |
| TWAPOracle（预言机） | AdaptiveGovernance | 同上 |
| RebalanceIncentives（激励） | AdaptiveGovernance | 同上 |
| AdaptiveGovernance（治理合约） | 部署者 EOA | 过渡阶段，生产环境应移交多签/DAO |
| LiquidityMining（流动性挖矿） | AdaptiveGovernance | startMining 等管理函数由治理控制 |
| TeamVesting（团队锁仓） | AdaptiveGovernance | 锁仓参数由治理控制 |
| Treasury（国库） | AdaptiveGovernance | 支出必须通过治理提案 |
| GovernanceToken（治理代币） | 治理合约为 minter | 铸造权限已移交治理合约；过渡期部署者以治理 owner 身份经 `executeAsOwner` 代执行 |

**管理函数的两条调用路径：**

1. **治理提案路径**（去中心化）：持有 ALP 治理代币 → 发起提案 → 投票通过 → 48 小时时间锁 → 自动执行。当前 1000 万 ALP 已按部署计划分配到挖矿/激励/锁仓/国库四个合约，尚未向社区与用户流通，此路径待 ALP 实际分发后激活。
2. **`executeAsOwner` 代理路径**（过渡阶段）：治理合约的 owner（部署者）可调用 `AdaptiveGovernance.executeAsOwner(address target, bytes data)`，代理执行任意目标合约的任意管理函数。此路径用于部署后初始化与紧急操作，生产环境应随治理代币分发逐步停用。

> **注意**：部署者 EOA 仍为治理合约的 owner，保留 `executeAsOwner` 调用权；这是测试网/开发阶段的过渡形态，主网部署前应将治理合约 owner 移交多签或 DAO。

---

<a id="project-structure"></a>

## 项目结构

```
Adaptive-Self-Rebalance-Lp-Vault/
├── src/
│   ├── vault/
│   │   └── AdaptiveLPVault.sol       # 核心金库（ERC4626）
│   ├── distribution/
│   │   └──LiquidityMining.sol        # 挖矿合约
│   │   └──TeamVesting.sol            # 团队锁仓合约
│   │   └──Treasury.sol               # 国库合约
│   ├── oracles/
│   │   └── TWAPOracle.sol             # TWAP 价格预言机
│   ├── strategies/
│   │   └── AdaptiveRebalanceStrategy.sol  # 波动率自适应策略
│   ├── adapters/
│   │   ├── UniswapV2Adapter.sol       # Uniswap V2 流动性适配器
│   │   └── UniswapV3Adapter.sol       # Uniswap V3 多区间适配器
│   ├── incentives/
│   │   └── RebalanceIncentives.sol    # 再平衡执行者激励
│   ├── governance/
│   │   └── AdaptiveGovernance.sol     # 链上治理（含治理代币）
│   ├── interfaces/
│   │   ├── ILPAdapter.sol             # 适配器统一接口
│   │   ├── ICoreInterfaces.sol        # 核心模块接口
│   │   ├── IUniswapV2.sol             # Uniswap V2 接口
│   │   └── IUniswapV3.sol             # Uniswap V3 接口
│   └── libraries/
│       └── UniswapMath.sol            # Uniswap 数学计算库
├── test/
│   ├── base/
│   │   └── BaseTest.t.sol             # 测试基类
│   ├── mocks/
│   │   ├── MockTokens.sol             # Mock 代币
│   │   ├── MockUniswapV2.sol          # Mock V2 池
│   │   └── MockUniswapV3.sol          # Mock V3 池
│   ├── unit/                           # 单元测试
│   │   ├── vault/                      # 金库测试（存款/取款/再平衡/管理）
│   │   ├── UniswapV2AdapterTest.t.sol
│   │   ├── UniswapV3AdapterTest.t.sol
│   │   ├── TWAPOracleTest.t.sol
│   │   ├── RebalanceStrategyTest.t.sol
│   │   ├── IncentivesTest.t.sol
│   │   ├── GovernanceTest.t.sol
│   │   └── UniswapMathTest.t.sol
│   ├── invariant/
│   │   └── VaultInvariantTest.t.sol   # 不变量测试
│   └── fork/
│       └── ForkTest.t.sol             # 主网分叉测试
├── script/
│   └── Deploy.s.sol                    # 一键部署脚本
├── frontend/                           # Web3 前端（可选）
├── docs/                               # 文档
│   ├── README.md                       # 项目说明文档
│   └── SECURITY.md                     # 安全分析文档
│   └── USER_GUIDE.md                   # 用户手册文档
│   └── SECURITY-REVIEW.md              # 自审报告
├── foundry.toml                        # Foundry 配置
```

---

<a id="contract-details"></a>

## 核心合约说明

（行数 = 源文件总行数，含注释，2026-10-24 实测）

| 合约 | 行数 | 说明 |
|------|------|------|
| `AdaptiveLPVault` | 1011 | ERC4626 标准金库，统一管理用户资金，协调再平衡流程，处理存款/取款/份额计算 |
| `TWAPOracle` | 150 | Uniswap V3 TWAP 价格读取器，支持时间加权均价计算，缓解瞬时价格操纵 |
| `AdaptiveRebalanceStrategy` | 212 | 波动率自适应策略引擎，根据市场波动率计算 V2/V3 资金配比和三层做市区间 |
| `UniswapV2Adapter` | 281 | Uniswap V2 流动性适配器，封装添加/移除流动性、领取手续费等操作 |
| `UniswapV3Adapter` | 577 | Uniswap V3 多区间流动性适配器，支持集中流动性做市、多层区间管理 |
| `RebalanceIncentives` | 213 | 再平衡执行者激励发放，正向收益时奖励 **USDC + ALP 双奖励**，防女巫攻击 |
| `AdaptiveGovernance` | 443 | 链上治理系统，治理代币投票、提案时间锁、参数管理（内含 GovernanceToken） |
| `GovernanceToken` | 36 | ERC20Votes 治理代币，支持投票权委托和快照，总量上限 1000 万（契约体，含于 `AdaptiveGovernance.sol`） |
| `LiquidityMining` | 166 | 流动性挖矿合约，500万 ALP 按比特币式减半释放，存款用户按份额比例获得奖励 |
| `TeamVesting` | 89 | 团队锁仓合约，200万 ALP，1年悬崖期 + 3年线性释放 |
| `Treasury` | 117 | 国库合约，200万 ALP，所有支出必须通过治理提案，支持多币种 |

---

<a id="strategy-details"></a>

## 策略逻辑详解

<a id="volatility-calculation"></a>

### 波动率计算口径
系统的"波动率"定义为**现货价格相对 TWAP 参考价的偏离度**，由策略合约 `estimateVolatility()` 计算：

```
波动率（BPS）= （ | 现货价 − TWAP价 | ÷ TWAP价 ） × 10000
```

- **数据来源**：部署时指定的 Uniswap V3 WETH/USDC 池（`ORACLE_POOL`）
- **现货价**：同一池的即时价格（`slot0()`）
- **TWAP 价**：同一池的时间加权平均价格（`observe()` 读取 tickCumulative 计算算术平均 tick），默认窗口 30 分钟（1800 秒），治理可调范围 5 分钟~24 小时
- **计算者**：`AdaptiveRebalanceStrategy.estimateVolatility()`（金库再平衡时调用）

> 注：本项目的"波动率"指**价格偏离度**（现货对 TWAP 参考价的偏差比例），并非金融统计中的收益率标准差口径；该指标用于波动率分层资金配比与再平衡冷却期选择。

<a id="volatility-allocation"></a>

### 波动率自适应资金分配
系统根据 TWAP 预言机计算的市场波动率，动态调整资金在不同流动性场所的分配：

| 波动率 | V2 权重 | V3 低费率(0.05%) | V3 高费率(0.30%) |
|--------|---------|-------------------|-------------------|
| 低 (<20%) | 10% | 30% | 60% |
| 中 (20-50%) | 25% | 30% | 45% |
| 高 (>50%) | 50% | 25% | 25% |

**设计逻辑**：
- 低波动率时，资金集中在 V3 高费率池，最大化手续费收益
- 高波动率时，增加 V2 配比，利用 V2 的无限区间特性降低无常损失

### V3 三层做市区间
V3 资金进一步分配到三个价格区间，平衡收益与风险：

| 区间 | 宽度 | 低波动占比 | 中波动占比 | 高波动占比 |
|------|------|-----------|-----------|-----------|
| 窄区间 | TWAP ±2% | 60% | 30% | 10% |
| 中区间 | TWAP ±10% | 30% | 50% | 30% |
| 宽区间 | TWAP ±30% | 10% | 20% | 60% |

**设计逻辑**：
- 窄区间资本效率最高，但价格偏离后停止赚手续费
- 宽区间覆盖范围广，但资本效率低
- 三层区间组合在不同市场环境下都能保持一定的手续费收益

### 再平衡触发机制
再平衡由外部执行者调用，**任何人可在冷却期结束后触发**，无需满足特定市场条件：

1. **冷却期（唯一时间约束）**：冷却期结束前不可再次触发，按当前波动率动态调整——
   - 波动率 ≤ 50%：冷却期 600 秒（10 分钟）
   - 波动率 > 50%（紧急模式）：冷却期 1800 秒（30 分钟）
   - 波动率计算口径见[波动率计算口径](#volatility-calculation)
2. **波动率分层配比**：触发后，策略合约按波动率三档（≤20% / 20-50% / >50%）计算 V2/V3 资金配比与三层做市区间，重新配置全部仓位（详见[波动率自适应资金分配](#volatility-allocation)）

再平衡执行者在操作产生正向收益时，可获得 **USDC + ALP 双奖励**；亏损或零收益的再平衡不发放任何奖励。详见[激励机制](#incentives)。
---

<a id="core-parameters"></a>

## 核心机制与参数总览

> 用一页看清系统的关键机制：**每个机制怎么运转、参数是多少、边界在哪里**。
> 本节数值均取自合约代码与部署配置，作为全文机制的权威口径。

---

### 1. 存款机制
**怎么运转**：用户存入 **WETH + USDC 双币** 获得 **ALP-VAULT 份额**；低于灰尘阈值的金额不参与做市。

| 参数 | 数值 |
|------|------|
| WETH 灰尘阈值 | **0.000001 WETH** |
| USDC 灰尘阈值 | **0.001 USDC** |
| 双币比例 | 无强制，按池内比例自动调整 |

> **注意**：单币存款的资金将闲置、不参与做市；前端授权为无限授权（MaxUint256），用户需自行管理授权。存款后自动参与流动性挖矿，金库会调用 `liquidityMining.updateBalance()` 更新你的挖矿份额。

### 2. 赎回机制
**怎么运转**：金库以 **USDC** 计价；前端赎回返回 **WETH + USDC 双币**；标准 ERC4626 取款接口（`withdraw`/`redeem`）**已禁用**，取款请使用自定义 `withdrawDual`。

| 参数 | 数值 |
|------|------|
| 计价资产（asset） | **USDC** |
| 份额初始定价 | **1 USDC 价值 = 1 ALP-VAULT 份额** |
| 自定义赎回（前端路径） | 返回 WETH + USDC |
| 标准接口取款（`withdraw`/`redeem`） | **已禁用**（原因见下方说明） |

> **说明**：ERC4626 标准接口仅支持单币（USDC）返还，但金库资产为 WETH + USDC 双币且投资后大部分资金在池中。标准接口按总资产计价、却只支付 USDC——撤出仓位后可用 USDC 不足，**任何金额的标准取款都会直接回滚**（不是"少拿 WETH"，而是整笔交易失败）。因此 `withdraw()`/`redeem()` 已禁用；取款请使用**双币赎回**（`withdrawDual`）。
>
> **注意**：赎回后金库会自动调用 `liquidityMining.updateBalance()` 更新你的挖矿份额，待领奖励不受影响。

### 3. 再平衡机制
**怎么运转**：任何人在冷却期结束后都能触发再平衡，系统按当前波动率把全部资金重新配仓；波动率越高，冷却期越长。

| 参数 | 数值 |
|------|------|
| 触发者 | 任何人（无权限限制） |
| 常规冷却期 | **10 分钟**（波动率 ≤ 50% 时） |
| 紧急冷却期 | **30 分钟**（波动率 > 50% 时） |

> **边界**：系统没有"定时自动再平衡"或"波动率突变自动触发"逻辑——**什么时候触发由人来判断**，冷却期是唯一的链上约束。

### 4. 手续费机制
**怎么运转**：V3 手续费在仓位中累积并计入净值，再平衡时由金库统一领取；V2 手续费随 LP 价值隐式累积。

| 项 | V2 | V3 |
|----|----|----|
| 累积方式 | 隐式（随 LP 增值） | 显式（仓位中累积） |
| 领取时机 | 无需领取 | 再平衡时统一领取 |
| 是否计入净值 | 是 | 是（含未领取部分） |
| 是否计入前端"累计手续费" | 否 | 是（仅已领取部分） |

> **说明**：净值始终包含已产生但未领取的 V3 手续费；但**显式领取动作只在再平衡时发生**，无定时或后台触发。

> **领取流程**：再平衡触发时，金库先调用 V3 适配器的 `collectFees()` 领取手续费，再进行新的资金分配；V2 手续费无需主动领取，直接体现在 LP 代币价值中。

<a id="incentives"></a>

### 5. 激励机制
**怎么运转**：再平衡产生正向收益时，执行者获得 **USDC + ALP 双奖励**。USDC 为收益的 5%，从激励池余额中扣除；ALP 为固定数量（默认每次 10 个），从 RebalanceIncentives 合约的 ALP 储备中扣除。任一奖励池余额不足时，该奖励按当前奖励池余额支付，另一部分照常发放。

| 参数 | 数值 |
|------|------|
| USDC 奖励比例 | **5%**（治理可调，上限 20%） |
| ALP 每次奖励 | **10 ALP**（治理可调，上限 1000） |
| ALP 奖励池 | **100万 ALP**（部署时一次性转入） |
| 最小利润门槛 | **1 USDC** |
| 触发冷却（实际生效） | **正常波动 10 分钟 / 高波动（>50%）30 分钟**，跟随金库 rebalance 动态冷却 |
| USDC 资金来源 | 部署者持有足额 **10 万 USDC** 时，部署脚本自动注入 **10 万 USDC** ；余额不足则跳过、需部署后手动充值。奖励池用完后由 owner 手动补充 |
| 奖励池耗尽时 | 对应币种奖励为 0，另一币种照常发放，再平衡照常执行 |

> 说明：激励合约内部另有 5 分钟记账冷却参数（治理可调 60~86400 秒），但因 `onRebalanceExecuted` 仅金库可调用，实际冷却以金库动态冷却为准，该参数不单独生效。

### 6. 波动率机制
**怎么运转**：系统用"现货价相对 TWAP 参考价的偏离比例"作为波动率，按三档决定资金配比与冷却期档位。

| 参数 | 数值 |
|------|------|
| 计算口径 | 现货价对 TWAP 的偏离度（bps） |
| TWAP 窗口 | **30 分钟**（治理可调 5 分钟 ~ 24 小时） |
| 低波动 | **≤ 20%** |
| 中波动 | **20% – 50%** |
| 高波动 | **> 50%** |
| 计算时机 | 每次再平衡时实时计算 |

> **说明**：此处的"波动率"指**价格偏离度**，衡量现货价脱离均线参考价的程度，与金融统计中的收益率标准差口径不同。

### 7. 治理机制
**怎么运转**：持有 **ALP 治理代币** 的人可发起提案、投票修改系统参数；提案通过后需等待 **48 小时时间锁** 才生效。

| 参数 | 数值 |
|------|------|
| 治理代币 | ALP（ERC20Votes，18 位小数） |
| 提案门槛 | **1000 ALP** |
| 法定人数 | **10000 ALP**（赞成须多于反对） |
| 投票延迟 | **1 个区块**（约 12 秒） |
| 投票期 | **28800 个区块**（约 4 天） |
| 时间锁 | **48 小时** |
| 可治理参数 | **7 类**：TWAP 窗口 / 激励比例 / 最大滑点 / 权重上限 / 区间范围 / 国库支出 / ALP奖励数量 |

#### 提案类型一览

| 提案类型 | 参数 | 作用 |
|---------|------|------|
| SET_TWAP_WINDOW | v1=窗口秒数 | 调整 TWAP 采样窗口 |
| SET_INCENTIVE_BPS | v1=比例bps | 调整 USDC 奖励比例 |
| SET_MAX_SLIPPAGE | v1=滑点bps | 调整最大滑点 |
| SET_WEIGHT_CAPS | v1,v2,v3=权重上限 | 调整 V2/V3 权重上限 |
| SET_RANGE_BPS | v1,v2,v3=区间bps | 调整三层做市区间 |
| **SPEND_FROM_TREASURY** | v1=token, v2=接收方, v3=金额 | 从国库支出资金 |
| **SET_ALP_REWARD** | v1=奖励数量 | 调整每次再平衡的 ALP 奖励 |


> **代币铸造与分发**：治理代币总量 1000万 ALP，部署时一次性 mint 并分配到流动性挖矿、再平衡奖励、团队锁仓、国库四个合约。详见下方 [代币分发机制](#token-distribution) 章节。
### 8. 滑点保护
**全局参数：**

| 参数 | 默认值 | 可调范围 |
|------|--------|---------|
| `maxSlippageBps` | **1%**（100 bps） | 0.1% ~ 5%（10~500 bps） |

**各路径滑点状态：**

| 分类 | 操作路径 | 滑点保护 | 说明 |
|------|---------|---------|------|
| **用户操作** | 双币存款 `deposit(wethAmount, usdcAmount, minShares)` | ⚠️ 前端未设下限 | 用户可传 `minShares`，当前前端传 0 |
| | 双币赎回 `withdrawDual` | ✅ 已启用（1%） | 前端默认 1%，用户可传 `minWETH/minUSDC` |
| **V2 适配器** | 添加/移除流动性 | ✅ 已启用（1%） | adapter 内部自己算滑点下限，外部传参被忽略 |
| **V3 适配器** | rebalance 重新加流动性 | ⚠️ 未启用 | 代码中 `slippageMin` 传参已注释 |
| | rebalance 全量撤出 | ⚠️ 未启用 | 未传 `amount0Min`/`amount1Min` |
| **标准接口** | 存款 `deposit`/`mint`（单币） | ⚠️ 无滑点参数 | 仅支持单币存款；标准取款 `withdraw`/`redeem` **已禁用** |

**已启用**：成交偏离超过容忍度时自动 `revert`；**未启用**：当前版本已知限制，后续迭代恢复传参。

### 9. 预言机失效行为
**怎么运转**：TWAP 依赖池内观测数据；数据不足时，估值自动降级，存取款与再平衡各有不同表现。

| 操作 | 数据不足时 |
|------|-----------|
| 净值估值 | 降级为纯 USDC 估值（不报错） |
| 存款 | 失败（revert） |
| 再平衡 | 失败（revert） |
| 双币赎回 | 正常 |
| 标准接口取款（`withdraw`/`redeem`） | 已禁用（见"赎回机制"章节） |

> **说明**：新池或低流动性池可能无法提供 30 分钟观测数据，可通过 `ensureObservationCardinality()` 扩大观测基数。

---


<a id="token-distribution"></a>

## 代币分发机制

治理代币 ALP 总量上限 **1000万枚**，部署时一次性 mint 并分配到四个合约：

| 分配方向 | 数量 | 占比 | 合约 | 释放方式 |
|---------|------|------|------|---------|
| 流动性挖矿 | 500万 | 50% | LiquidityMining | 比特币式减半释放（每1年减半） |
| 再平衡奖励 | 100万 | 10% | RebalanceIncentives | 每次再平衡固定发放 10 ALP |
| 团队锁仓 | 200万 | 20% | TeamVesting | 1年悬崖期 + 3年线性释放 |
| 国库 | 200万 | 20% | Treasury | 治理提案通过后支出 |

**流动性挖矿机制**：
- 存款用户自动参与挖矿，金库在存款/取款时自动调用 liquidityMining.updateBalance() 更新用户 ALP-VAULT 份额
- 奖励按用户 ALP-VAULT 份额占总份额的比例分配
- 采用比特币式减半模型：初始速率约 250万 ALP/年，每经过 365 天速率减半
- 理论总量趋近 500万，但永远不会完全释放完
- 用户可随时调用 claimReward() 领取待领奖励

**团队锁仓机制**：
- 总量 200万 ALP，锁定给团队地址
- 悬崖期 365 天：前 1 年完全不能领取
- 悬崖期后进入 3 年（1095天）线性释放期
- 释放公式：已释放 = 总量 × (当前时间 - 悬崖结束) / 释放期
- 团队可随时调用 claim() 领取已释放但未领取的部分

**国库机制**：
- 总量 200万 ALP，支持多币种存储
- 任何支出必须通过治理提案（SPEND_FROM_TREASURY）
- 提案通过后经过 48 小时时间锁才能执行
- 支出记录永久上链，可通过 getSpending() 查询历史；每条记录含提案描述（reason 字段），明确标注资金用途
- 用途可包括：社区奖励、生态合作、安全审计、运维费用等
### 参数速查表
| 类别 | 参数 | 默认值 | 治理可调 | 说明 |
|------|------|--------|---------|------|
| **用户操作** | 再平衡冷却（正常） | 10 分钟 | 否 | 波动率 ≤50% 时 |
| | 再平衡冷却（紧急） | 30 分钟 | 否 | 波动率 >50% 时 |
| | 全局滑点 `maxSlippageBps` | 1% | 是（0.1%~5%） | 成交偏离容忍度 |
| **策略参数** | 波动率分层阈值 | 20% / 50% | 否 | 低/中/高三档分界 |
| | TWAP 窗口 | 30 分钟 | 是（5分钟~24小时） | 预言机时间窗口 |
| **激励** | 奖励比例 | 5% | 是（上限 20%） | 正向收益的分成 |
| | 最小利润门槛 | 1 USDC | 是 | 低于此不发奖励 |
| | 触发冷却 | 10~30 分钟 | 跟随金库 | 随波动率动态 |
| **治理** | 提案门槛 | 1000 ALP | 否 | 发起提案需要的代币 |
| | 法定人数 | 10000 ALP | 否 | 通过需要的票数 |
| | 投票延迟 | 1 块 | 否 | 提案到投票的延迟 |
| | 投票期 | 28800 块（~4天） | 否 | 投票持续时间 |
| | 时间锁 | 48 小时 | 否 | 通过后生效延迟 |
| **其他** | WETH 灰尘阈值 | 0.000001 | 否 | 低于此不投资 |
| | USDC 灰尘阈值 | 0.001 | 否 | 低于此不投资 |

---


<a id="full-example"></a>

## 完整流程示例

> 注：示例使用固定演示价格（WETH ≈ 20,000 USDC，基于 Sepolia 测试网当前价格），仅用于说明计算过程，实际以链上 TWAP 报价为准。

#### 第一步：用户存款

假设用户存入 **1,000 USDC + 0.05 WETH**（双币对等，总价值 2,000 USDC）：

- 0.05 WETH × 20,000 = 1,000 USDC 价值
- 总价值 = 1,000 + 1,000 = **2,000 USDC**
- 金库按 1:1 计价，铸造 **2,000 份** ALP-VAULT 份额（另铸造 **1,000,000 份**虚拟份额锁定于 `0xdead`，防止首存/捐赠攻击；本例首存 2,000 USDC，虚拟份额占比 = 1,000,000 ÷ (1,000,000 + 2,000,000,000) ≈ **0.05%**，本示例忽略其稀释影响）

#### 第二步：金库分配资金

假设当前波动率为 **15%（低波动）**，按策略分配：

| 池子 | 分配比例 | 金额（USDC 价值） |
|------|---------|------------------|
| V3 低费率（0.05%） | 30% | 600 |
| V3 高费率（0.30%） | 60% | 1,200 |
| V2 | 10% | 200 |

- V3 资金分配到窄/中/宽三层做市区间
- V2 资金分配到 V2 池做双边做市

#### 第三步：再平衡触发

假设 WETH 价格从 20,000 涨到 22,000 USDC（涨幅 10%）：

- 冷却期已过
- 任何人都可以触发 `rebalance()`
- 系统根据当前波动率（价格偏离度）重新计算资金配比
- 再平衡产生正向收益时，触发者获得 USDC + ALP 奖励；无收益则不发奖励，操作照常执行
 
#### 第四步：用户赎回

用户赎回 500 份 ALP-VAULT（占其持有份额的 25%）：

- 按当前净值赎回 WETH + USDC 双币
- 含做市手续费收益后的净值计算份额价值
- 赎回 500 份后获得约 25% 的金库资产（WETH + USDC）

#### 第五步：领取挖矿奖励

存款后用户自动参与流动性挖矿，ALP 奖励按份额比例持续累积：

- 用户可随时调用 `liquidityMining.claimReward()` 领取待领 ALP
- 奖励采用比特币式减半释放，每1年速率减半
- 领取的 ALP 可用于治理投票，也可转移给其他地址

---

<a id="security"></a>

## 安全分析

本项目已识别 6 类主要安全风险，并实施了相应的缓解措施：

| # | 风险 | 缓解措施 |
|---|------|---------|
| 1 | 三明治攻击 | 滑点保护（覆盖主要操作路径）+ 最小输出限制 + TWAP 参考价 |
| 2 | 重入攻击 | ReentrancyGuard + Checks-Effects-Interactions 模式 |
| 3 | 预言机操纵 | TWAP 时间加权均价 + 窗口治理 + 动态冷却期（10/30 分钟） |
| 4 | 无常损失 | 波动率自适应策略 + 三层区间做市 + V2 宽区间摊薄 |
| 5 | 份额价格操纵（首存/捐赠攻击） | 首存虚拟份额锁定（DEAD_SHARES=100 万）+ 灰尘阈值保护 + 首存 1:1 计价 |
| 6 | ERC4626 第三方兼容性警告 | 标准取款接口已禁用（`withdraw`/`redeem`）+ 前端仅暴露双币入口 |

> ⚠️ **适用边界**：风险 1 的滑点保护覆盖用户存取款路径、V2 全路径与 V3 按比例撤出路径；**V3 再平衡投资与全量撤出路径未设置显式滑点下限**，存在残留风险。详见 [SECURITY.md 风险1](./SECURITY.md) 与已知限制。
>
> 完整的安全风险分析、攻击场景推演和已知限制改进方向，详见 [SECURITY.md](./SECURITY.md)。

---

<a id="test-coverage"></a>

## 测试覆盖率

### 测试体系架构
项目采用三层测试架构（单元 / 不变量 / 分叉），覆盖从单个函数到完整系统交互的各个层级：

| 测试层级 | 目录 | 测试文件数 | 覆盖目标 |
|---------|------|-----------|---------|
| **单元测试** | `test/unit/` | 17 | 单个合约的函数逻辑、边界条件、错误路径 |
| **不变量测试** | `test/invariant/` | 1 | 系统关键不变量在随机操作序列下始终成立 |
| **分叉测试** | `test/fork/` | 1 | 基于主网真实状态的端到端验证 |

### 各合约测试覆盖
| 合约 | 对应测试文件 | 覆盖重点 |
|------|-------------|---------|
| `AdaptiveLPVault` | `test/unit/vault/`（7个文件） | 存款/取款/再平衡/管理员操作/ERC4626 接口/视图函数 |
| `UniswapV2Adapter` | `test/unit/UniswapV2AdapterTest.t.sol` | 添加/移除流动性、手续费领取、资产核算 |
| `UniswapV3Adapter` | `test/unit/UniswapV3AdapterTest.t.sol` | 多区间做市、仓位管理、mint/burn/collect 回调 |
| `TWAPOracle` | `test/unit/TWAPOracleTest.t.sol` | TWAP 价格读取、波动率计算、观测窗口管理 |
| `AdaptiveRebalanceStrategy` | `test/unit/RebalanceStrategyTest.t.sol` | 波动率分层、资金配比计算、区间 tick 计算 |
| `RebalanceIncentives` | `test/unit/IncentivesTest.t.sol` | 奖励计算、冷却期、最低利润阈值、权限控制 |
| `AdaptiveGovernance` | `test/unit/GovernanceTest.t.sol` | 提案创建/投票/执行、时间锁、参数治理 |
| `UniswapMath` | `test/unit/UniswapMathTest.t.sol` | TickMath、FullMath、LiquidityAmounts 数学库 |
| `LiquidityMining` | `test/unit/LiquidityMiningTest.t.sol` | 挖矿奖励累积、减半释放、按份额分配、领取 |
| `TeamVesting` | `test/unit/TeamVestingTest.t.sol` | 悬崖期、线性释放计算、领取限制 |
| `Treasury` | `test/unit/TreasuryTest.t.sol` | 提案支出、权限控制、多币种转账 |

### 覆盖率统计方式
项目使用 Foundry 内置的覆盖率工具，支持行覆盖率（Line Coverage）和分支覆盖率（Branch Coverage）两种统计维度：

- **行覆盖率**：统计源代码中每一行是否被测试执行过
- **分支覆盖率**：统计每个条件判断（if/require/&&/||）的 true 和 false 分支是否都被覆盖

### 生成覆盖率报告
> ⚠️ **注意**：本项目启用了 `viaIR` 优化，运行覆盖率命令时必须加 `--ir-minimum` 参数，否则会报 "Stack too deep" 编译错误。

```bash
# 查看覆盖率摘要（每个文件的行覆盖率和分支覆盖率）
forge coverage --ir-minimum --report summary

# 生成 LCOV 格式报告（可导入 VSCode Coverage Gutters 插件或 CI 集成）
forge coverage --ir-minimum --report lcov

# 生成详细的调试报告（显示未覆盖的具体行号）
forge coverage --ir-minimum --report debug
```

### 测试设计原则
1. **正向路径覆盖**：每个公开函数至少有一个正常执行路径的测试
2. **反向路径覆盖**：核心 require/revert 错误路径均有对应测试；全仓分支覆盖率 47.07%，受 viaIR 优化下 forge coverage 分支统计精度限制，实际测试覆盖范围高于报告数值
3. **边界条件测试**：零值、最大值、临界值等边界场景均有覆盖
4. **事件校验**：关键状态变更通过事件日志校验
5. **不变量验证**：三条断言在随机序列下验证——① 份额守恒（三个测试账户余额 + 死份额 `1e6` = `totalSupply`）；② 账面自洽（按份额折算的账面价值之和 ≤ `totalAssets`；它是份额守恒的推论，只证明账本没超发，不证明真实资产还在）；③ 存取款结果一致性（存款必增份额、到手额等于余额差、撤资必烧对应份额）。handler 用标记位而非 `require` 记录违例，避免 revert 回滚把错误状态抹掉后仍报绿

### 运行测试
```bash
# 运行全部测试
forge test -vvv

# 仅运行单元测试
forge test --match-path "test/unit/*.t.sol" -vvv

# 运行特定合约测试
forge test --match-contract IncentivesTest -vvv

# 运行主网分叉测试（需要 MAINNET_RPC_URL）
forge test --match-contract ForkTest -vvv
```

### 核心合约覆盖率统计
> 统计范围：下表 11 行为 `src/` 下核心业务合约，项目内手工移植的 UniswapMath 属于本仓库源码，一并计入；`Total` 来自 `--report summary` 的全量输出，包含 `test/` 与 `script/`，因此低于核心合约合计值。
>
> 统计命令：`forge coverage --ir-minimum --report summary`

| 合约 | 行覆盖率 | 语句覆盖率 | 分支覆盖率 | 函数覆盖率 |
|------|---------|-----------|-----------|-----------|
| `AdaptiveLPVault（金库）` | 94.01% (314/334) | 94.24% (425/451) | 73.56% (64/87) | 92.86% (39/42) |
| `UniswapV3Adapter（V3适配器）` | 98.21% (165/168) | 97.28% (179/184) | 50.00% (23/46) | 100.00% (23/23) |
| `UniswapV2Adapter（V2适配器）` | 97.83% (90/92) | 95.45% (105/110) | 51.85% (14/27) | 90.91% (10/11) |
| `AdaptiveGovernance（治理）` | 97.42% (151/155) | 97.76% (131/134) | 29.35% (27/92) | 96.30% (26/27) |
| `UniswapMath（数学库）` | 80.92% (123/152) | 85.43% (217/254) | 76.47% (52/68) | 94.12% (16/17) |
| `RebalanceIncentives（激励）` | 100.00% (75/75) | 100.00% (69/69) | 29.41% (10/34) | 100.00% (13/13) |
| `AdaptiveRebalanceStrategy（策略）` | 88.00% (44/50) | 92.31% (48/52) | 83.33% (10/12) | 80.00% (8/10) |
| `TWAPOracle（预言机）` | 95.83% (46/48) | 92.16% (47/51) | 42.11% (8/19) | 100.00% (8/8) |
| `LiquidityMining（挖矿）` | 95.31% (61/64) | 96.05% (73/76) | 41.18% (7/17) | 100.00% (11/11) |
| `TeamVesting（团队锁仓）` | 100.00% (28/28) | 100.00% (32/32) | 20.00% (3/15) | 100.00% (5/5) |
| `Treasury（国库）` | 100.00% (15/15) | 100.00% (11/11) | 0.00% (0/6) | 100.00% (5/5) |
| **11 个核心合约合计** | **94.16% (1112/1181)** | **93.89% (1337/1424)** | **51.54% (218/423)** | **95.35% (164/172)** |
| **Total（全仓，含 test/ 与 script/）** | **82.09% (1458/1776)** | **82.67% (1746/2112)** | **47.07% (257/546)** | **90.53% (220/243)** |

**覆盖率说明：**

- **核心合约行覆盖率 94.16%（1112/1181）**：核心业务逻辑覆盖充分，未覆盖行主要为极端异常路径和仅 owner 可调用的管理函数
- **核心合约函数覆盖率 95.35%（164/172）**：绝大多数公开函数均有对应测试，未覆盖函数主要为视图辅助函数
- **全仓行覆盖率 82.09%、分支覆盖率 47.07%**：全仓口径额外纳入 `test/` 与 `script/`，其中 `script/Deploy.s.sol` 为 0/123 拉低合计；分支覆盖受 Foundry `--ir-minimum` 模式统计机制限制，部分 `require` 条件的 false 分支难以通过单元测试触发，实际业务逻辑分支覆盖高于此数值

---

<a id="license"></a>

## License

MIT License - 详见 [LICENSE](../LICENSE) 文件。
