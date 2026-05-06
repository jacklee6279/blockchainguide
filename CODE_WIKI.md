# 区块链技术栈知识库 Code Wiki

## 项目概述

| 属性 | 说明 |
|------|------|
| **项目名称** | 区块链技术栈 (Blockchain Technology Stack) |
| **项目类型** | 区块链技术知识库与学习资料汇总 |
| **主要语言** | 中文 (Simplified Chinese) |
| **创建时间** | 2018年 |
| **主要内容** | 公链研究、联盟链、Layer2解决方案、智能合约、密码学、跨链技术等 |
| **目标用户** | 区块链开发者、研究人员、学习者 |

## 项目整体架构

```
workspace/
├── README.md                    # 项目主索引文档
├── TODO.md                      # 待完成技术清单
├── basic/                       # 基础知识
│   └── 纠删码.md                 # 纠删码技术基础
├── 公链研究/                    # 公链技术研究
│   ├── Cosmos/                  # Cosmos生态 (SDK, Tendermint/CometBFT, IBC)
│   ├── Ethereum/                # 以太坊 (源码分析, 理论基础, P2P网络)
│   ├── FileCoin/                # FileCoin分布式存储
│   ├── IPFS/                    # IPFS星际文件系统
│   ├── hyperleger_fabric/       # Hyperledger Fabric联盟链
│   ├── tendermint/              # Tendermint共识引擎
│   ├── ton/                     # TON区块链
│   ├── b2network/               # B2Network项目
│   └── btclayer2/               # 比特币Layer2研究
├── 公链设计/                    # 公链设计原理
│   ├── p2p.md                   # P2P网络设计
│   ├── rawdb.md                 # 原始数据库设计
│   └── 布隆过滤器.md             # 布隆过滤器应用
├── 学习路线/                    # 学习路径规划
│   ├── 死磕区块链_初阶学习路线图.xmind
│   ├── 死磕区块链_中阶学习路线图.xmind
│   └── 死磕区块链_高阶学习路线图.xmind
├── 技术探索/                    # 前沿技术探索
│   ├── ZK/                      # 零知识证明
│   ├── layer2/                  # Layer2解决方案
│   ├── 安全多方计算/            # MPC多方安全计算
│   ├── 密码学/                  # 密码学理论与实践
│   ├── 数据可用性DA探索/        # DA研究
│   ├── 死磕共识算法/            # 共识算法深度分析
│   └── 跨链方案/                # 跨链技术方案
├── 智能合约/                    # 智能合约开发
│   ├── eip/                     # EIP/ERC标准解析
│   ├── 合约基础/                # Solidity基础
│   ├── 合约高级技巧/            # 高级合约技巧
│   ├── 安全审计/                # 安全审计与漏洞
│   └── 应用场景/                # DeFi、NFT等应用
├── 组件/                        # 核心组件分析
│   ├── libp2p源码分析/           # libp2p协议栈
│   └── p2p/                     # P2P网络实现
└── 联盟链/                      # 联盟链技术
    └── 长安链/                  # 长安链架构
```

---

## 主要模块职责

### 1. 公链研究模块 (`公链研究/`)

#### 1.1 Cosmos生态 (`公链研究/Cosmos/`)

| 子模块 | 职责说明 |
|--------|----------|
| **Cosmos SDK** | Cosmos应用区块链开发框架，文档涵盖架构设计、BaseApp、GRPC、模块系统等 |
| **CometBFT** | 拜占庭容错共识引擎（前身Tendermint），包含ABCI++接口、源码分析、架构设计 |
| **IBC** | 区块链间通信协议，实现跨链消息传递、relayer、middleware等 |
| **tendermint** | 旧版共识引擎文档（已迁移到CometBFT） |

**核心文档：**
- `Cosmos sdk/cosmos sdk概览.md` - SDK整体介绍
- `Cosmos sdk/anatomy_baseapp.md` - BaseApp解剖
- `Cosmos sdk/core_baseapp.md` - BaseApp核心实现
- `CometBFT/cometBFT架构设计.md` - CometBFT架构
- `ibc/ibc原理.md` - IBC跨链原理

#### 1.2 Ethereum (`公链研究/Ethereum/`)

| 子模块 | 职责说明 |
|--------|----------|
| **以太坊源码分析** | Go-Ethereum (geth) 核心模块源码分析：EVM、交易池、区块链、同步、共识等 |
| **以太坊基础理论** | Merkle Tree、Verkle Tree、无状态以太坊、多项式承诺等技术理论 |
| **P2P网络** | 以太坊P2P协议栈：节点发现、Kademlia、RLPX、区块广播等 |
| **浅谈以太坊** | 账户模型等基础概念 |

**核心文档：**
- `以太坊源码分析/死磕以太坊源码分析之EVM介绍-18.md` - EVM核心
- `以太坊源码分析/死磕以太坊源码分析之txpool-12.md` - 交易池
- `以太坊源码分析/死磕以太坊源码分析之MPT树-上-13.md` - MPT树结构
- `以太坊基础理论部分/深入理解verkle tree.md` - Verkle树

#### 1.3 其他公链 (`公链研究/`)

| 公链 | 主要文档 |
|------|----------|
| **FileCoin** | `FileCoin技术文档.md`、`死磕FileCoin_经济模型.md` |
| **IPFS** | `IPFS学习点.md` |
| **Hyperledger Fabric** | Orderer、Endorser、Committer、Peer节点源码分析 |
| **TON** | `ton开发.md`、`NFT.md` |
| **BTC Layer2** | BitVM、BitLayer、闪电网络相关研究 |

---

### 2. Layer2技术 (`技术探索/layer2/`)

#### 2.1 Optimism (`optimism/`)

| 子模块 | 说明 |
|--------|------|
| **Optimism Spec分析** | L2链推导、执行引擎、批量提交、提款等协议规范 |
| **Optimism源码分析** | op-node、batch-submitter、sequencer等核心组件 |
| **原理分析** | 存款、取款、batch提交、root提案等深度分析 |

**核心文档：**
- `optimism spec分析/optimism概览.md` - Optimism整体介绍
- `optimism源码分析/op-node.md` - op-node节点
- `optimism源码分析/sequencer源码.md` - 排序器源码

#### 2.2 其他Layer2 (`layer2/`)

| 解决方案 | 文档位置 | 说明 |
|----------|----------|------|
| **Polygon zkEVM** | `Polygon zkevm/` | zkEVM架构、QA、合约分析 |
| **Arbitrum** | `arbitrum/` | 生命周期、sequencer、跨链消息 |
| **zkSync** | `zkroullup/zksync2.0.md` | zkSync 2.0 |
| **Celestia** | `celestia/celestia简介.md` | DA层区块链 |
| **Rollkit** | `rollkit/rollkit.md` | 模块化Rollup框架 |

---

### 3. 智能合约 (`智能合约/`)

#### 3.1 模块结构

| 模块 | 职责 |
|------|------|
| **eip/** | EIP/ERC标准详解（1559、2718、712、1167、1967、2535等） |
| **合约基础/** | Solidity基础：call系列、fallback/receive、selector、CREATE2等 |
| **合约高级技巧/** | 设计模式、可升级合约、Gas优化、内存布局、可迭代映射 |
| **安全审计/** | 合约漏洞：重入攻击、权限控制、拒绝服务、算法溢出等 |
| **应用场景/** | DeFi（Uniswap、Aave）、NFT、数字版权 |

**核心文档：**
- `合约基础/solidity_call.md` - call调用
- `合约基础/solidity_delegatecall.md` - delegatecall
- `合约基础/元交易.md` - 元交易概念
- `合约高级技巧/合约升级实战.md` - 可升级合约
- `合约高级技巧/死磕solidity之内存布局.md` - 内存布局
- `合约高级技巧/死磕solidity之如何有效的节省gas.md` - Gas优化

---

### 4. 密码学 (`技术探索/密码学/`)

#### 4.1 模块结构

| 模块 | 说明 |
|------|------|
| **基础/** | 哈希函数、对称加密、非对称加密、数字签名、同态加密 |
| **代数基础/** | 域、多项式、群、集合关系映射 |
| **数论基础/** | 同余、模运算、欧拉定理、费马小定理、素数分布 |
| **椭圆曲线/** | 椭圆曲线定义、点加运算、离散对数、BLS签名 |
| **签名/** | BLS签名、ECDSA、SHA256、门限签名 |
| **安全多方计算/** | VSS、不经意传输、同态加密、混淆电路 |
| **隐私计算/** | VDF、VRF |

**核心文档：**
- `椭圆曲线/椭圆曲线_定义及点加运算.md`
- `签名/bls签名.md`
- `安全多方计算/安全多方计算.md`
- `隐私计算/VRF/VRF详解.md`

---

### 5. 共识算法 (`技术探索/死磕共识算法/`)

#### 5.1 支持的共识算法

| 算法 | 文档 | 说明 |
|------|------|------|
| **PoW** | `死磕共识算法_pow算法-1.md` | 工作量证明 |
| **PoS** | `死磕共识算法_POS算法-2.md` | 权益证明 |
| **DPoS** | `死磕共识算法_DPOS算法-4.md` | 委托权益证明 |
| **PBFT** | `死磕共识算法_PBFT算法-8.md` | 实用拜占庭容错 |
| **Raft** | `死磕共识算法_Raft算法-6.md` | Raft一致性算法 |
| **Paxos** | `死磕共识算法_Paxos算法-5.md` | Paxos算法 |
| **Casper** | `死磕共识算法_Casper算法-3.md` | 以太坊Casper FFG |
| **Istanbul BFT** | `死磕共识算法_Istanbul BFT算法-9.md` | 伊斯坦布尔BFT |
| **Clique** | `死磕共识算法_clique.md` | 以太坊PoA共识 |

---

### 6. 跨链技术 (`技术探索/跨链方案/`)

#### 6.1 跨链方案

| 类型 | 文档 |
|------|------|
| **HTLC** | `跨链_HTLC.md` - 哈希时间锁 |
| **主流技术** | `跨链主流技术概览.md` |
| **跨链桥** | `桥概念.md` |

#### 6.2 跨链桥实现

| 桥 | 文档 |
|----|------|
| Arbitrum Bridge | `跨链桥/arbitrum.md` |
| Celer cBridge | `跨链桥/cbridge.md` |
| Hop Protocol | `跨链桥/hop协议.md` |
| Multichain | `跨链桥/multichain.md` |
| Polygon Bridge | `跨链桥/polygon bridge.md` |
| Optimism Gateway | `跨链桥/optimism gateway .md` |

---

### 7. P2P网络 (`组件/p2p/` 和 `组件/libp2p源码分析/`)

#### 7.1 libp2p协议栈

| 文档 | 说明 |
|------|------|
| `死磕libp2p之DHT路由.md` | Kademlia DHT路由 |
| `死磕libp2p之Peer.md` | Peer管理 |
| `死磕libp2p之传输.md` | 传输层协议 |
| `死磕libp2p之协议.md` | 协议协商 |
| `死磕libp2p之发布订阅.md` | PubSub |
| `死磕libp2p之安全通信.md` | 安全性 |
| `死磕libp2p之流复用.md` | Stream Multiplexing |
| `死磕libp2p之circuit relay.md` | 中继协议 |

---

## 依赖关系

### 知识依赖链

```
基础理论
    ├── 密码学基础
    │   ├── 数论与代数
    │   ├── 哈希函数
    │   └── 签名算法
    ├── 分布式系统
    │   ├── 一致性算法
    │   ├── P2P网络
    │   └── 容错机制
    └── 数据结构
        ├── Merkle Tree
        └── 布隆过滤器

公链研究
    ├── 以太坊
    │   ├── EVM
    │   ├── P2P网络
    │   └── 共识算法
    ├── Cosmos
    │   ├── Cosmos SDK
    │   ├── CometBFT
    │   └── IBC
    └── 其他公链

Layer2技术
    ├── Optimistic Rollup (Optimism)
    ├── ZK Rollup (Polygon zkEVM, zkSync)
    └── 跨链桥

智能合约
    ├── Solidity语言
    ├── EIP/ERC标准
    ├── DeFi协议
    └── 安全审计
```

### 学习路线依赖

```
初阶
    ├── 区块链基础概念
    ├── Solidity基础
    ├── 以太坊基础理论
    └── Hyperledger Fabric入门

中阶
    ├── 深入以太坊源码
    ├── 共识算法原理
    ├── Cosmos SDK开发
    ├── Layer2技术
    └── P2P网络原理

高阶
    ├── 零知识证明
    ├── 密码学深入
    ├── 跨链技术
    ├── 安全多方计算
    └── 隐私计算
```

---

## 关键文档索引

### 入门必读

| 文档 | 路径 | 说明 |
|------|------|------|
| README | `/workspace/README.md` | 项目总索引 |
| 学习资料 | `学习路线/相关学习资料（路线图和资料持续更新，建议关注）.md` | 推荐学习资源 |
| 初阶路线 | `学习路线/死磕区块链_初阶学习路线图.xmind` | 入门路径 |
| 中阶路线 | `学习路线/死磕区块链_中阶学习路线图.xmind` | 进阶路径 |
| 高阶路线 | `学习路线/死磕区块链_高阶学习路线图.xmind` | 专家路径 |

### 核心模块文档

| 模块 | 关键文档 |
|------|----------|
| **以太坊** | 以太坊启动参数详解、以太坊介绍、账户模型、EVM指令集、交易池 |
| **Cosmos** | Cosmos SDK概览、CometBFT架构设计、IBC原理 |
| **Layer2** | Optimism概览、Polygon zkEVM概述、Arbitrum生命周期 |
| **智能合约** | Solidity call系列、设计模式、合约升级、Gas优化 |
| **密码学** | 椭圆曲线、BLS签名、零知识证明、安全多方计算 |
| **共识算法** | PoW/PoS/DPoS/PBFT/Raft/Casper等算法详解 |

---

## 项目运行方式

### 本地查看

1. **直接阅读**：使用任意Markdown阅读器打开`.md`文件
2. **XMind文件**：使用XMind软件打开`.xmind`文件查看思维导图
3. **VS Code**：推荐使用VS Code配合Markdown插件查看

### 文档格式说明

| 格式 | 用途 |
|------|------|
| `.md` | Markdown文档，可直接阅读 |
| `.xmind` | XMind思维导图，需XMind软件打开 |
| `.docx` | Word文档（旧版资料） |
| `.pdf` | PDF文档（部分参考资料） |

---

## 待完成技术 (TODO)

根据 `TODO.md`，以下技术待补充：

| 类别 | 待完成项 |
|------|----------|
| **密码学** | BLS12-381曲线、Schnorr签名、VDF |
| **以太坊** | EIP-1559、账户抽象EIP-4337、自定义EVM指令 |
| **网络** | libp2p深入研究 |
| **钱包** | 智能合约钱包、多签安全、社交恢复、元交易 |

---

## 贡献指南

### 如何贡献

1. **资料整理**：补充现有模块的技术文档
2. **代码分析**：新增项目源码分析
3. **翻译协作**：翻译英文技术文档
4. **错误修正**：修正现有文档中的错误

### 联系作者

- 公众号：区块链技术栈
- 技术讨论群：mindcarver

---

## 更新日志

| 日期 | 说明 |
|------|------|
| 2018 | 项目创建 |
| 持续更新 | 跟随区块链技术发展持续补充新技术 |

---

*本文档由Code Wiki自动生成，最后更新：2026-05-06*
