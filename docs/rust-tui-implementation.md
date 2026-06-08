# Rust TUI 原型实现方案

## 1. 原型目标

先不要实现完整《Reaction Flush》，而是挑选最容易闭环、最适合终端交互的部分做 Rust TUI 原型。目标是在命令行里完成一个可玩的“单人分数赛”小循环：抽牌、选择反应物、系统判定反应、配平或自动结算、获得分数、显示解析。

首个 TUI 原型只实现三类反应：

1. 酸碱中和。
2. 沉淀反应。
3. 气体生成。

暂不实现：对战反制、复杂氧化还原、络合、有机、电解、真实 pH 计算、复杂 AI。

这样能尽快验证核心乐趣：玩家能否通过手牌组合产生“我看出了这个反应”的成就感。

## 2. 推荐技术栈

### 2.1 Rust crate

推荐使用：

- `ratatui`：绘制终端 UI。
- `crossterm`：处理终端事件、键盘输入、备用屏幕。
- `serde` / `serde_json`：读取卡牌和反应数据。
- `rand`：洗牌、抽牌。
- `anyhow`：简化原型期错误处理。
- `thiserror`：后续整理领域错误时使用。

### 2.2 为什么适合 TUI

TUI 版本不需要动画和复杂拖拽，但可以清楚展示：

- 手牌列表。
- 实验台区域。
- 当前选择的反应物。
- 反应日志和教学解析。
- 分数、回合、危险值。

这非常适合先验证规则，而不是先花时间做图形界面。

## 3. MVP 范围

### 3.1 单人分数赛规则

- 起始手牌：5 张。
- 每回合抽牌：2 张。
- 手牌上限：8 张。
- 总回合数：8 回合。
- 每回合最多提交 1 次反应。
- 成功反应得分，失败扣 1 分或扣 1 稳定度。
- 8 回合后显示总分和反应记录。

### 3.2 首版卡牌池

建议只放 18 到 24 张唯一牌，并允许重复。

#### 酸

- HCl
- H2SO4(稀)
- CH3COOH

#### 碱

- NaOH
- Ca(OH)2
- NH3·H2O

#### 盐与碳酸盐

- NaCl
- BaCl2
- Na2SO4
- AgNO3
- CuSO4
- Na2CO3
- NaHCO3
- NH4Cl

#### 金属/辅助

- Zn
- Fe
- CaCO3
- CO2

首版不需要把所有牌都做成强交互，只要能覆盖中和、沉淀、气体生成即可。

### 3.3 首版反应模板

实现以下模板就能跑起来：

| 模板 | 输入 | 输出 | 判定重点 |
| --- | --- | --- | --- |
| 强酸 + 强碱 | H+ 与 OH- | 盐 + H2O | 酸碱标签 |
| 酸 + 碳酸盐 | acid + carbonate | 盐 + H2O + CO2 | 气体驱动力 |
| 碱 + 铵盐 | base + ammonium | 盐 + NH3 + H2O | 气体驱动力 |
| Ba2+ + SO4^2- | barium + sulfate | BaSO4↓ | 沉淀表 |
| Ag+ + Cl- | silver + chloride | AgCl↓ | 沉淀表 |
| Cu2+ + OH- | copper_ii + hydroxide | Cu(OH)2↓ | 沉淀表 |

## 4. 代码结构建议

建议从一个小而清晰的 crate 开始，不要过早做复杂 ECS 或插件系统。

```text
src/
  main.rs
  app.rs
  ui.rs
  input.rs
  game/
    mod.rs
    card.rs
    deck.rs
    state.rs
    reaction.rs
    scoring.rs
    explanation.rs
  data/
    cards.json
    reactions.json
```

### 4.1 `main.rs`

职责：

- 初始化终端。
- 创建 `App`。
- 进入主循环。
- 退出时恢复终端。

### 4.2 `app.rs`

职责：

- 保存当前界面模式。
- 调用游戏状态更新。
- 接收输入事件后分发给 `input.rs`。

界面模式可以先做成：

```rust
pub enum Screen {
    Main,
    SelectReactants,
    ReactionResult,
    GameOver,
}
```

### 4.3 `game/card.rs`

定义卡牌数据结构。

```rust
#[derive(Debug, Clone, Deserialize)]
pub struct CardDef {
    pub id: String,
    pub name: String,
    pub formula: String,
    pub kind: CardKind,
    pub tags: Vec<Tag>,
    pub mol: u8,
    pub base_score: i32,
}

#[derive(Debug, Clone, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum CardKind {
    Acid,
    Base,
    Salt,
    Metal,
    Gas,
    Skill,
    Condition,
}

#[derive(Debug, Clone, PartialEq, Eq, Hash, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum Tag {
    Acid,
    StrongAcid,
    WeakAcid,
    Base,
    StrongBase,
    Hydroxide,
    Chloride,
    Sulfate,
    Carbonate,
    Barium,
    Silver,
    CopperIi,
    Ammonium,
}
```

原型期用枚举比字符串安全，后续如果牌池变大，可以改成字符串标签或 `bitflags`。

### 4.4 `game/deck.rs`

职责：

- 从 `cards.json` 加载牌定义。
- 根据配置生成牌堆。
- 洗牌。
- 抽牌。

核心结构：

```rust
pub struct Deck {
    draw_pile: Vec<CardInstance>,
    discard_pile: Vec<CardInstance>,
}

#[derive(Debug, Clone)]
pub struct CardInstance {
    pub instance_id: u64,
    pub def_id: String,
    pub current_mol: u8,
}
```

`CardDef` 是静态定义，`CardInstance` 是对局中的具体牌。这样以后可以支持同一种牌多张、mol 被消耗、状态变化。

### 4.5 `game/state.rs`

保存游戏状态。

```rust
pub struct GameState {
    pub turn: u8,
    pub max_turns: u8,
    pub score: i32,
    pub stability: i32,
    pub danger: i32,
    pub hand: Vec<CardInstance>,
    pub selected: Vec<usize>,
    pub log: Vec<LogEntry>,
    pub phase: Phase,
}

pub enum Phase {
    Draw,
    Select,
    Resolve,
    Cleanup,
    GameOver,
}
```

原型期不一定要实现完整相位机，但用 `Phase` 可以避免输入逻辑混乱。

### 4.6 `game/reaction.rs`

这是最核心的模块。先不做通用化学推理，采用“标签模板匹配”。

```rust
pub struct ReactionEngine {
    templates: Vec<ReactionTemplate>,
}

pub struct ReactionTemplate {
    pub id: String,
    pub name: String,
    pub required_tags: Vec<TagRequirement>,
    pub products: Vec<Product>,
    pub reaction_type: ReactionType,
    pub base_score: i32,
    pub explanation: String,
}

pub enum TagRequirement {
    AnyOf(Vec<Tag>),
    AllOf(Vec<Tag>),
}
```

提交反应时：

1. 根据玩家选中的手牌取出 `CardDef`。
2. 遍历 `ReactionTemplate`。
3. 判断这些牌的标签是否满足模板。
4. 若满足，返回 `ReactionResult::Success`。
5. 若无模板匹配，返回 `ReactionResult::Failure`，附带失败原因。

```rust
pub enum ReactionResult {
    Success(ResolvedReaction),
    Failure(FailureReason),
}

pub struct ResolvedReaction {
    pub template_id: String,
    pub reaction_name: String,
    pub equation: String,
    pub score_delta: i32,
    pub danger_delta: i32,
    pub consumed_indices: Vec<usize>,
    pub products: Vec<Product>,
    pub explanation: String,
}
```

### 4.7 `game/scoring.rs`

首版计分保持简单：

```text
得分 = 模板基础分 + 驱动力分 + 完全反应奖励 - 危险扣分
```

示例：

- 中和：4 分。
- 沉淀：5 + 2 分。
- 气体：5 + 2 分。
- 若玩家选择了正确的两张牌：+1 操作奖励。
- 若反应失败：-1 分。

不要在首版就实现完整限制试剂计算。可以先保留 `mol` 字段，但只做“消耗 1 点 mol”，待第二阶段再按系数计算。

### 4.8 `game/explanation.rs`

反应解析是这个游戏区别于普通卡牌的关键。每次成功或失败都要显示解释。

成功解析示例：

```text
BaCl2 与 Na2SO4 在水溶液中交换离子，Ba2+ 与 SO4^2- 生成难溶 BaSO4 沉淀，因此反应可以进行。
```

失败解析示例：

```text
NaCl 与 Na2SO4 都是可溶盐，混合后没有沉淀、气体、水或氧化还原变化，因此没有明显反应。
```

原型期可以把解析直接写在 `ReactionTemplate` 中，失败解析由规则生成。

## 5. TUI 界面设计

### 5.1 主界面布局

建议使用四栏或三区布局：

```text
┌──────────────── Reaction Flush ────────────────┐
│ Turn 3/8   Score: 18   Stability: 30 Danger: 2 │
├────────────────── Hand ────────────────────────┤
│ > [0] HCl          acid, chloride        mol:2  │
│   [1] Na2CO3       carbonate             mol:1  │
│ * [2] Ca(OH)2      base, hydroxide       mol:1  │
│   [3] BaCl2        barium, chloride      mol:1  │
├──────────── Selected ────────┬───── Hints ─────┤
│ HCl                          │ Enter: react    │
│ Na2CO3                       │ Space: select   │
│                              │ n: next turn    │
├────────────────── Log / Explanation ───────────┤
│ 成功：酸与碳酸盐反应生成 CO2 气体。             │
└────────────────────────────────────────────────┘
```

### 5.2 输入设计

| 按键 | 功能 |
| --- | --- |
| `↑` / `k` | 光标上移 |
| `↓` / `j` | 光标下移 |
| `Space` | 选择/取消选择手牌 |
| `Enter` | 提交反应 |
| `n` | 结束回合并抽牌 |
| `d` | 弃掉当前光标牌 |
| `r` | 重开 |
| `?` | 打开帮助 |
| `q` | 退出 |

### 5.3 颜色建议

- 酸：红色。
- 碱：蓝色。
- 盐：白色。
- 沉淀产物：黄色。
- 气体产物：青色。
- 成功日志：绿色。
- 失败日志：红色。
- 危险值高：红色闪烁或粗体。

## 6. 数据文件草案

### 6.1 `cards.json`

```json
[
  {
    "id": "hcl",
    "name": "盐酸",
    "formula": "HCl",
    "kind": "acid",
    "tags": ["acid", "strong_acid", "chloride"],
    "mol": 2,
    "base_score": 2
  },
  {
    "id": "naoh",
    "name": "氢氧化钠",
    "formula": "NaOH",
    "kind": "base",
    "tags": ["base", "strong_base", "hydroxide"],
    "mol": 2,
    "base_score": 2
  },
  {
    "id": "na2co3",
    "name": "碳酸钠",
    "formula": "Na2CO3",
    "kind": "salt",
    "tags": ["carbonate"],
    "mol": 1,
    "base_score": 3
  }
]
```

### 6.2 `reactions.json`

```json
[
  {
    "id": "acid_base_neutralization",
    "name": "酸碱中和",
    "required_tags": [
      { "any_of": ["acid"] },
      { "any_of": ["base"] }
    ],
    "reaction_type": "neutralization",
    "equation_pattern": "酸 + 碱 -> 盐 + H2O",
    "base_score": 4,
    "danger_delta": 0,
    "explanation": "酸提供 H+，碱提供 OH-，二者结合生成水，因此反应可以进行。"
  },
  {
    "id": "acid_carbonate_gas",
    "name": "酸与碳酸盐",
    "required_tags": [
      { "any_of": ["acid"] },
      { "any_of": ["carbonate"] }
    ],
    "reaction_type": "gas_evolution",
    "equation_pattern": "酸 + 碳酸盐 -> 盐 + H2O + CO2↑",
    "base_score": 7,
    "danger_delta": 1,
    "explanation": "酸与碳酸盐反应生成 CO2 气体和水，气体逸出推动反应进行。"
  }
]
```

## 7. 第一阶段开发顺序

### 第 1 步：纯命令行逻辑，不做 TUI

先写一个普通 CLI：

1. 打印手牌。
2. 输入两个编号。
3. 判定是否反应。
4. 打印结果。

这一步能快速验证 `CardDef`、`Deck`、`ReactionEngine`。

### 第 2 步：加入回合与分数

实现：

- 8 回合。
- 每回合抽牌。
- 成功得分。
- 失败扣分。
- 手牌上限和弃牌。

### 第 3 步：接入 ratatui

把 CLI 的打印替换成 TUI 渲染，但不要改游戏核心逻辑。原则是：

```text
UI 只读 GameState，输入只发 Action，规则只在 game 模块里结算。
```

### 第 4 步：增加教学解析

把每次反应结果写入日志区域，显示：

- 方程式。
- 反应类型。
- 为什么能反应。
- 得分变化。

### 第 5 步：扩展 mol 点

在玩法稳定后，再把简单消耗改为按系数消耗。此时需要：

- 反应模板记录系数。
- 玩家或系统计算限制试剂。
- 得分按实际产率缩放。

## 8. 推荐 Action 架构

TUI 输入不要直接改状态，而是转成动作。

```rust
pub enum Action {
    MoveCursorUp,
    MoveCursorDown,
    ToggleSelect,
    SubmitReaction,
    EndTurn,
    DiscardSelected,
    Restart,
    Quit,
}
```

`App::update(action)` 根据动作调用 `GameState` 方法：

```rust
impl App {
    pub fn update(&mut self, action: Action) {
        match action {
            Action::MoveCursorUp => self.cursor_up(),
            Action::MoveCursorDown => self.cursor_down(),
            Action::ToggleSelect => self.game.toggle_select(self.cursor),
            Action::SubmitReaction => self.game.submit_reaction(),
            Action::EndTurn => self.game.end_turn(),
            Action::DiscardSelected => self.game.discard(self.cursor),
            Action::Restart => self.restart(),
            Action::Quit => self.should_quit = true,
        }
    }
}
```

这个结构能保证以后从 TUI 切换到 GUI、Web 或自动测试时，核心逻辑不需要重写。

## 9. 测试策略

### 9.1 单元测试

优先测试反应判定：

```rust
#[test]
fn acid_and_base_neutralize() {
    let result = engine.resolve([hcl(), naoh()]);
    assert!(result.is_success());
}

#[test]
fn soluble_salts_without_driving_force_fail() {
    let result = engine.resolve([nacl(), na2so4()]);
    assert!(result.is_failure());
}
```

### 9.2 快照测试

TUI 可以后续用快照测试检查某些界面文本，但首版不强求。

### 9.3 数据校验测试

读取 `cards.json` 和 `reactions.json`，确保：

- 每张牌 id 唯一。
- 每个反应模板 id 唯一。
- 反应模板引用的 tag 都存在。
- 分数非负。

## 10. 第二阶段可扩展点

第一阶段跑通后，可以逐步加入：

1. 金属活动性顺序：实现 Fe + CuSO4。
2. 简单手动配平：给出方程式空系数。
3. mol 点限制试剂：按系数消耗。
4. 危险值：H2、强酸、加热等。
5. 条件牌：酸性环境、加热、通风橱。
6. 氧化还原：先只做 KMnO4 + Fe2+ 这一条硬编码模板。
7. 单人挑战关卡：固定牌组和目标分数。

## 11. 一个可玩的最小循环

最小可玩版本可以是：

1. 进入 TUI。
2. 系统洗牌并发 5 张牌。
3. 玩家用方向键选择手牌，用空格选中 2 张。
4. 按 Enter 提交反应。
5. 成功则显示反应类型、方程式、解析、得分；失败则显示原因。
6. 按 `n` 进入下一回合并抽 2 张。
7. 8 回合后显示总结：总分、成功反应数、失败次数、最高连击。

这个版本虽然简单，但已经能体现游戏核心：从手牌中识别可成立的高中化学反应。
