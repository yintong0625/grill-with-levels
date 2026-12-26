# grill-with-levels

**分档位的设计树拷问 Skill** — 在写下第一行代码前，按 `light` / `standard` / `brutal` 三档深度对方案进行压力测试。

[English](README.md) · [简体中文](README.zh-CN.md) · ![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)

---

## 为什么需要“分档位”？

大多数“可调强度”的 Prompt 之所以不好用，是因为它们只写了“少问一点”或“更严格一点”——没有可检查的停止条件，模型要么忽略，要么每次跑出来飘忽不定。

`grill-with-levels` 把档位直接绑定到 **设计树（design tree）的剪枝深度与严苛度**，而不是死板的题数上限：

- **`light`**：剪枝到**顶层主干**（快速排雷）。
- **`standard`**：遍历**完整设计树**直到 frontier 清空（默认对齐）。
- **`brutal`**：完整设计树 **+** **前提质疑与失败模式压测**（对抗红队）。

每轮提问顶部都会显式回显当前档位（`🔥 Grilling [<level>]`），你随时清楚自己在哪一档，也可以随时口头升降档。

---

## 三档如何切分同一棵设计树？

以一个表面一句话、实则暗流涌动的经典工程题为例：**给本地优先（Local-First）应用加多端离线同步**。下图直观标出三档分别走到哪一层：

```mermaid
flowchart TD
    Root["目标：给本地优先应用<br/>加多端离线同步"]

    subgraph Brutal["brutal — 前提质疑与失败模式"]
        P1["前提质疑：用户真的需要离线编辑吗，<br/>还是弱网只读缓存就够了？"]
        P2["失败模式：离线外键冲突<br/>——重连时如何避免静默丢数？"]
    end

    subgraph Light["light — 顶层主干（到此为止）"]
        T1["同步引擎：<br/>ElectricSQL / Zero 还是自研"]
        T2["冲突策略：<br/>LWW 还是字段级合并 / CRDT"]
    end

    subgraph Standard["standard — 全树叶子（默认）"]
        L1["离线变更队列<br/>与持久化"]
        L2["旧版本离线客户端的<br/>Schema 迁移"]
        L3["鉴权与端到端加密<br/>边界"]
        L4["大附件二进制<br/>与延迟同步"]
    end

    P1 --> Root
    Root --> T1
    Root --> T2
    T1 --> L1
    T1 --> L2
    T2 --> P2
    T2 --> L3
    T1 --> L4
```

- **`light`**：定下 `T1` 和 `T2` 就收工。
- **`standard`**：定下 `T1` 和 `T2` 后继续把 frontier 推向 `L1`–`L4`，直到没有隐含假设。
- **`brutal`**：先质疑前提 `P1`（真的要做吗？），走完全树，并且拒绝在 `P2` 这类失败模式上含糊带过。

---

## 场景速查表

| 档位 | 心智动作 | 设计树范围 | 停止条件 | 适合场景 |
| :--- | :--- | :--- | :--- | :--- |
| **`light`** | **排雷** | 仅顶层主干；剪掉叶子细节 | 主干阻塞项已定（通常 1 轮） | 小改动、原型验证、快速体检 |
| **`standard`** *(默认)* | **对齐** | 完整设计树 | frontier 清空——每条分支都有决策、没有隐含假设 | 日常功能设计、架构评审、多文件改造 |
| **`brutal`** | **攻防 / 红队** | 完整设计树 **+** 前提质疑 | frontier 清空**且**每个承重假设都经受住质疑 | 高风险架构、不可逆迁移、公开 API、安全边界 |

---

## 同题三档实况对比

以下三个例子使用**完全相同的用户需求**：

> *“我想给我们的本地优先（Local-First）应用加上多端离线同步。”*

<details open>
<summary><strong>1. <code>light</code> — 排雷档（1 轮收工）</strong></summary>

```markdown
🔥 Grilling [light]

❓ **Q1** - **同步引擎（选用还是自研）**：我们是否直接采用现成同步引擎（如 ElectricSQL、Zero，或 Yjs/Automerge 等 CRDT 库），而不是自研 WebSocket + 增量日志协议？

➡️ 优先采用现成同步引擎，避免自己踩遍分布式系统的边界坑。

---

❓ **Q2** - **冲突解决策略**：两台设备离线修改了同一条记录时，v1 是否接受 Last-Write-Wins（LWW），还是必须支持字段级合并 / CRDT？

➡️ v1 先用基于 HLC 时钟的 LWW，只在协作文本字段按需引入字段级合并。
```

*回答完 Q1、Q2 后 `light` **直接停止**，离线队列、迁移、大附件等细节按合理默认推进。*

</details>

<details open>
<summary><strong>2. <code>standard</code> — 对齐档（默认，多轮走完全树）</strong></summary>

**Round 1** 与上面一样先敲定主干（`Q1`、`Q2`）。当你答复后（例如：*选用 Zero，结构化记录用 LWW*），frontier 向外展开进入 **Round 2**：

```markdown
🔥 Grilling [standard]

❓ **Q3** - **离线变更队列与重放**：离线期间的写操作是否存入 IndexedDB/SQLite 的有序幂等 Outbox？重连后若服务端因权限或校验拒绝某条变更，应该怎么处理？

➡️ 本地维护有序幂等 Outbox，被拒绝的变更进入非阻塞的“同步冲突”队列供用户查看，而不是静默丢弃。

---

❓ **Q4** - **旧版本客户端的 Schema 迁移**：一台设备离线 3 周，期间后端发了两次破坏性 Schema 迁移，它重连时怎么处理？

➡️ 至少保留一个发布周期的纯增量兼容迁移；超过兼容窗口的旧客户端必须先强制升级再重放本地队列。

---

❓ **Q5** - **鉴权与加密边界**：服务端是否需要读取记录明文（用于搜索、Webhook、服务端过滤），还是要求端到端加密（E2EE）？

➡️ v1 采用传输与落盘加密（服务端可读），保证搜索和权限过滤简单可控；仅在合规强制零知识存储时引入 E2EE。

---

❓ **Q6** - **大附件同步**：图片、PDF 等大文件是否排除出核心同步引擎，改为通过带签名的对象存储 URL 懒上传？

➡️ 是的，同步引擎只传元数据，二进制文件走可重试的签名 URL 异步上传。
```

*持续推进，直到整棵设计树的 frontier 清空。*

</details>

<details open>
<summary><strong>3. <code>brutal</code> — 对抗档（掀桌 + 追问失败模式）</strong></summary>

```markdown
🔥 Grilling [brutal]

❓ **Q1** - **前提质疑——你真的需要离线编辑吗？**：离线*写入*会带来冲突解决、Outbox 重放、旧 Schema 迁移等一整套复杂度，成本大约是在线写入的 10 倍。能不能先做**离线只读缓存**加清晰的“恢复联网后编辑”提示，用数据验证用户真的有强离线编辑需求，再启动多端写同步？

➡️ 除非离线创作是不可妥协的核心场景（如野外作业、机上办公），否则先上离线只读缓存并采集触发埋点。

---

❓ **Q2** - **外键级联冲突的失败模式**：设备 A 离线删除了父对象 `Project X`；设备 B 离线编辑了它的子任务 `Task Y`。重连后，LWW 要么让已删数据复活成僵尸记录，要么静默吞掉设备 B 的修改。哪条不变量优先——墓碑优先、重新挂载孤儿节点，还是进入冲突回收站？如何保证两边都不会静默丢数？

➡️ 删除墓碑优先，同时把冲突子任务软归档进“已恢复项”视图，确保任何一端的改动都可找回。

---

❓ **Q3** - **离线期间权限被吊销**：某外包人员设备离线且本地持有完整副本，周二账号被吊销，周三又离线改了 40 条。你无法远程擦除一台离线设备的硬盘。请明确你的威胁模型、最大离线租约 TTL，以及周四这 40 条变更抵达服务端时的处理方式。

➡️ 设置 7 天离线租约令牌，吊销后的变更一律拒绝并写入审计日志，并在文档中明确声明“已缓存到本地的字节超出服务端控制范围”。
```

*如果你回答“这个边界到时候再看”，`brutal` 会当场打回并停在该节点，直到你给出具体承诺。*

</details>

---

## 中途升降档

开场直接指定档位，或省略以默认使用 `standard`：

- `“用 grill-with-levels 的 light 档帮我快速排个雷”`
- `“用 grill-with-levels brutal 把我的数据库迁移方案往死里拷问”`
- `“grill-with-levels”` *（默认 `standard`）*

会话中随时切换——下一轮立刻按新档位重算 frontier：

- `“切到 brutal”` —— 对剩余分支开启前提质疑与失败模式压测
- `“降到 light”` —— 剪掉剩余叶子细节，只收尾主干决策

---

## 安装

### 通过 `skills` CLI

```bash
npx skills add yintong0625/grill-with-levels
```

### 手动安装

将 [`skills/grill-with-levels/`](skills/grill-with-levels/) 复制到你的 Agent Skills 目录（例如 `~/.agents/skills/grill-with-levels/` 或 `.claude/skills/grill-with-levels/`）。

它与上游原版 `grilling` / `grill-me` 完全共存，**不会覆盖**原有 skill。

---

## 相关技能

| 技能 | 控制维度 | 适用场景 |
| :--- | :--- | :--- |
| **`grill-with-levels`**（本仓库） | **追问深度** — `light` / `standard` / `brutal` 三档 | 按风险高低控制设计树深度（从快速扫雷到对抗式红队压测） |
| [**`grill-with-bro`**](https://github.com/yintong0625/grill-with-bro) | **表达抽象层** — 人话 + 承重锚点 | 日常方案对齐：关注业务行为与关键字段，过滤掉代码琐碎细节 |

---

## 致谢

核心的 **design tree（设计树）+ frontier（前沿）** 访谈协议源自 Matt Pocock 的 [`mattpocock/skills`](https://github.com/mattpocock/skills)（`grilling` / `grill-me`）。

## License

[MIT](LICENSE) © 2026 yintong0625
