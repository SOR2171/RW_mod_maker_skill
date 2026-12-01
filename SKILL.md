---
name: rw-mod-maker
description: >-
  Create, edit, debug, or look up Rusted Warfare (铁锈战争) 1.15+ INI mods: mod layout,
  `.rwmod` packaging, `mod-info.txt`, unit `.ini` files, `.template` / `all-units.template`
  inheritance, LogicBoolean, `@memory`, `action`/`hiddenAction`, custom resources, decals,
  buff/armor systems, or multi-unit squads.
---

# RW Mod Maker (铁锈战争 1.15+)

## 1. 基础常识与引擎加载规则

- **部署与打包**：
  - 模组可以**不打包**，直接以文件夹形式放入游戏的特定模组目录（如 `<游戏目录>/mods/units/<模组名>/`）即可加载调试。
  - 若需打包分发，将模组内容以 **`.zip`** 格式压缩并把扩展名改为 **`.rwmod`**，放于同一模组目录内（压缩包顶层应直接包含 `mod-info.txt`）。
- **单位与语法检测机制**：
  - **一个 `.ini` 文件就是一个独立单位**。
  - **只有 `.ini` 文件会被游戏加载为单位并执行语法检测**；**`.template` 文件不会被加载为单位，也不会被单独语法检测**（只有被某个 `.ini` 继承引用时，其内容才会随该 `.ini` 一同解析报错）。
- **强制目录继承 (`all-units.template`)**：
  - 放置于任意目录的 `all-units.template` 会被**强制自动应用**到该目录及其所有子目录内的全部 `.ini` 文件，适合按全局或兵种分类统一挂载基础模板与标签。
- **多行换行语法 (`"""..."""`)**：
  - 三个双引号 `"""..."""` 可用于键值换行书写（适用于多行 `copyFrom`、长 `LogicBoolean` 条件、批量 `setUnitMemory`/`setResourcesWithLogic`、长文本描述等）；解析时会自动移除原始换行进行拼接，UI 文本需显示换行时使用 `\n`。

## 2. 模组元数据文件 (`mod-info.txt`)

`mod-info.txt` 必须位于模组根目录，供游戏模组管理器和创意工坊识别模组信息（注意：`mod-info.txt` 内**不支持** `%{...}` 动态逻辑插值）：

```ini
[mod]
title: 模组显示名称
minVersion: 1.15
thumbnail: mod.png
tags: units, starting-units
description: """
- 模组简介第一行
- 模组简介第二行
"""

[music]
sourceFolder: music
whenUsingUnitsFromThisMod_playExclusively: false
```

| 节 | 键名 | 必填 | 类型 | 说明 |
| --- | --- | --- | --- | --- |
| `[mod]` | `title` | 是 | string | 游戏内与工坊显示的模组名称 |
| `[mod]` | `description` | 推荐 | string | 模组说明，支持 `"""..."""` 多行书写 |
| `[mod]` | `minVersion` | 推荐 | string | 最低兼容版本（如 `1.15`、`1.15p9`；使用数组、贴花等新特性时务必声明） |
| `[mod]` | `thumbnail` | 可选 | path | 相对根目录的缩略图路径（如 `mod.png`） |
| `[mod]` | `tags` | 可选 | string(s) | 逗号分隔的分类标签（如 `units`、`starting-units`、`maps`、`total-conversion`） |
| `[music]` | `sourceFolder` | 可选 | path | 相对根目录的自定义音乐目录（存放 `.ogg` / `.wav`） |
| `[music]` | `whenUsingUnitsFromThisMod_playExclusively` | 可选 | bool | 使用本模组单位时是否独占播放自定义音乐（`true` / `false`） |

## 3. 推荐项目结构

新建或重构中大型模组时，按以下结构组织目录，兼顾 `ROOT:` 资源复用、按类继承与职责隔离：

```text
<模组根目录>/
├── mod-info.txt                # 模组元数据标记文件（[mod] / 可选 [music]）
├── mod.png                     # 模组缩略图（供 mod-info.txt 引用）
├── 模板/                       # 通用 .template 文件（供 copyFrom:ROOT:模板/... 引用）
├── 贴图和音效/                 # 公用贴图、图标、音效集中放于一个大目录，统一用 ROOT: 引用
├── 特殊单位/                   # 非玩家控制单位/机制辅助单位：按单位的功能特点分组
│   ├── 虚空与标点/             # 定位锚点、手动标点、打击点等
│   ├── 计时与调度/             # 全局计时器、延迟爆炸、AI 难度探测等
│   ├── 范围效果与交互/         # 光环/范围效果、占点、资源传递、兑换等
│   └── 调试操纵器/             # 沙盒调试开关/控制单位
└── <阵营目录>/                 # 玩家控制单位：按能否建造与 movementType（移动类型）分类
    ├── 建筑/                   # movementType:BUILDING（不可移动建筑）
    │   └── all-units.template  # 强制注入建筑通用模板与标签
    ├── 建造者/                 # 具备建造/维修能力的单位（isBuilder:true）
    │   └── all-units.template
    ├── 军队_步兵/              # 步兵类（如 OVER_CLIFF / LAND 步兵及班组）
    │   ├── all-units.template  # 强制注入步兵通用模板与标签
    │   └── <单位名>/           # 单个单位/班组的 .ini 与私有贴图、音效
    ├── 军队_陆军/              # LAND / OVER_CLIFF 陆地载具
    ├── 军队_海军/              # WATER / HOVER 舰船与两栖单位（按需）
    └── 军队_空军/              # AIR 飞行单位（按需）
```

结构设计原则：
1. **根目录元数据**：必须保留 `mod-info.txt` 标记模组元信息。
2. **公用资源集中化**：跨单位复用的贴图、音效和通用模板归拢在根目录统一大目录，单位内统一通过 `ROOT:` 引用；单位私有资源随 `.ini` 放在对应单位子目录。
3. **非玩家控制单位按功能特点分组**：辅助判定、机制载体、中立物件、特效触发单位按功能机制归类，不按移动类型划分。
4. **玩家控制单位按“能否建造 + 移动类型”分类**：先区分建筑、建造者与作战单位，作战单位再按 `movementType`/兵种拆分目录，借各目录 `all-units.template` 实现零重复的分类继承与自动打标签。

## 4. 变量系统：定义、作用域与跨单位读写

铁锈战争 1.15 有四套不同层级的“变量”机制（代码表中多处缺失或分散），务必区分使用场景：

### 4.1 编译期静态宏（加载时文本替换，不占运行期内存）

| 语法 | 作用域 | 说明与用法 |
| --- | --- | --- |
| `@global 变量名:值` | 全文件及继承子文件 | 常在 `[core]` 声明，用于缩写高频逻辑（如 `@global srs:self.resource.`、`@global rum:.readUnitMemory`、`@global nuet:numberOfUnitsInEnemyTeam`）或配置单位常量（如 `@global squadMembers:6`） |
| `@define 变量名:值` | 仅当前 `[section]` | **优先级高于 `@global`**。公共模板在节内预留 `@define m:1` 或 `@define armourLevel:轻甲`，子单位只需覆写同名节里的 `@define` 即可注入差异逻辑。**禁止在 `@define` 值内嵌套 `${...}` 宏插值**（引擎会报 `has dynamic value ... this is not yet supported`） |
| `${变量名}` | 任意键值 | 引用 `@global` / `@define` 宏 |
| `${section.key}` | 任意键值 | 引用当前单位（含已继承模板）的静态 INI 键值，支持四则运算与取整，如 `${int(core.radius*80+core.maxHp*1.5)}`、`${section.mutator200_directDamageMultiplier}` |

> **宏编写硬约束**：
> - **默认值兜底**：凡在公共模板中被 `${core.maxShield}`、`${movement.moveSpeed}`、`${attack.shootDamageMultiplier}` 等引用的键，必须在基础常量模板中设定默认值，避免子单位漏写导致加载报错。
> - **`@define` 不可嵌套宏**：`@define` 只能写静态字面量/逻辑表达式，不可在值里再引用 `${其他宏}`（否则解析报错 `has dynamic value: ..., this is not yet supported`），需要复用常量索引时请直接展开字面量。

### 4.2 本单位运行期内存（`@memory` / `defineUnitMemory`）

每个单位实例独立保存的强类型运行期变量，支持标量与动态数组：

- **声明（放在 `[core]` 节内，二选一）**：
  - **推荐语法（1.15 逐行声明，`变量名:类型`）**：
    ```ini
    @memory 等级:number
    @memory 目标单位:unit
    @memory 成员列表:unit[]
    @memory 武器槽:number[]
    ```
  - **兼容语法（单行逗号分隔，注意顺序相反：`类型 变量名`）**：
    ```ini
    defineUnitMemory: number 等级, unit 目标单位
    ```
  - **合法类型**：标量 `number` / `float`、`bool` / `boolean`、`unit`、`string` / `text`；数组 `number[]` / `float[]`、`bool[]` / `boolean[]`、`unit[]`。
- **读取自身内存**：
  - 标量：`memory.等级`、`memory.目标单位`
  - 数组元素：`memory.成员列表[0]`、`memory.成员列表[index]`、`memory.成员列表[(memory.成员列表.size-1)]`
  - 数组长度：`memory.成员列表.size`
  - 包含检测：`memory.成员列表.contains(nullUnit)`（代码表未收录，常用于检测空位后触发 `shrinkArrays`）
  - **禁忌**：`memory.XXX` **只能读自身**，不可写成 `otherUnit.memory.XXX`！
- **写入与维护自身内存**：
  - 动作写入：`setUnitMemory: 等级=memory.等级+1, 计时=self.timeAlive+3`（支持 `"""..."""` 多行逗号分隔；数组支持按索引写入 `成员列表[memory.成员列表.size]=eventSource` 或置空 `成员列表[index]=nullUnit`）。同节内 `setUnitMemory` **总是先于** `setResourcesWithLogic` 执行（见 §5.2）。
  - 定时更新（比轮询 `hiddenAction` 更省性能）：在 `[core]` 设 `updateUnitMemoryRate:1s`（`0` 为每帧）与 `updateUnitMemory: 最大人数=${squadMembers}+select(self.tags(includes='扩编'),1,0)`。
  - 数组紧缩：`shrinkArrays:成员列表` 清除数组中的 `nullUnit` / `0` 空位并自动前移。

### 4.3 读取其他单位的变量、属性与跨单位通信

- **读取其他单位的内存（`readUnitMemory`）**：
  ```ini
  # 语法：<单位引用>.readUnitMemory('变量名', type='<类型>'[, default=<默认值>])
  customTarget1.readUnitMemory('等级', type='number')
  customTarget1.readUnitMemory('小队成员定位', type='unit[]')[index]
  parent.readUnitMemory('boostTarget', type='unit')
  ```
  - `type` 必须与目标单位声明的类型严格一致（`'number'` / `'float'` / `'boolean'` / `'unit'` / `'string'` / `'unit[]'` / `'number[]'` 等）。
  - 模板中常配 `@global rum:.readUnitMemory` 简写为 `customTarget1${rum}('等级',type='number')`。
- **读取其他单位的内置属性与自定义资源**：直接链式点取，无需 `readUnitMemory`：
  - 内置状态：`customTarget1.hp`、`customTarget1.maxHp`、`customTarget1.x`、`customTarget1.y`、`customTarget1.dir`、`customTarget1.timeAlive`、`customTarget1.attacking`、`customTarget1.activeWaypointTarget`、`customTarget1.tags(includes='...')`、`eventSource.priceCredits`。
  - 自定义资源：`customTarget1.resource.压制值`、`eventSource.resource.单位权限点`。
- **常用 `<单位引用>` 速查**：
  - `self`（自身）、`nullUnit`（空单位常量，用于 `==nullUnit` / `!=nullUnit` 判空）。
  - `customTarget1`（`spawnUnits` 生成的子单位**自动将其指向母体**，也可用 `setCustomTarget1:<单位引用>` 改绑）、`customTarget2`（默认空，可用 `setCustomTarget2` 设置）。
  - `parent`（所乘载具或附属母体）、`attachment(slot='槽位名')` / `attachment(withTag='标签')`（附属单位）。
  - `attacking`（当前攻击目标）、`lastDamagedBy`（最后伤害来源）、`activeWaypointTarget`（当前路径点目标）、`eventSource`（事件触发源，如被击杀者或发信单位）。
  - `nearestUnit(withTag='...', withinRange=..., relation=...)`（范围内最近单位）、`globalSearchForFirstUnit(withTag='...', relation=...)`（全图首个匹配单位，常用于开局缓存全局计时器到 `memory`）。
- **临时位置标记（可作为 `unit` 引用传递或存入内存）**：
  - `<单位引用>.getAsMarker`、`self.getOffsetRelative(x=..., y=..., dirOffset=...)`、`self.getOffsetAbsolute(x=..., y=...)`、`createMarker(...)`。
- **跨单位推送数据（消息机制）**：
  ```ini
  # 发送方
  sendMessageTo:customTarget1
  sendMessageWithTags:经验传递
  sendMessageWithData:普通经验=${srs}普通经验,特殊经验=${srs}特殊经验

  # 接收方
  [hiddenAction_接收经验]
  autoTriggerOnEvent:newMessage(withTag='经验传递')
  addResourcesWithLogic:普通经验=eventData(name='普通经验',type='number'),特殊经验=eventData(name='特殊经验',type='number')
  ```
  - 接收方用 `eventSource` 取发信单位，用 `eventData(name='键名', type='<类型>')` 取消息负载（`type` 须与发送值类型匹配）。

### 4.4 自定义资源变量（`[resource_*]` 与 `[global_resource_*]`）

- **全局资源 `[global_resource_名]`**（放于公共模板或根 `all-units.template`）：同队所有单位共享，类似内置 `credits`；支持 `displayName`、`displayNameShort`、`displayColor`、`iconImage`、`displayPos`、`hidden`、`displayWhenZero`，可用 `@copyFromSection` 统一外观。
- **局部资源 `[resource_名]`**：单单位私有；设 `hidden:true` 时极适合充当**可参与 `price` / `resourceUsage` 消耗或脏检查的状态数值**（如属性倍率镜像、弹匣弹药、压制值）。读取用 `self.resource.名`，修改用 `addResources`（静态）或 `addResourcesWithLogic` / `setResourcesWithLogic`（动态逻辑；同节内 `setResourcesWithLogic` 一定在 `setUnitMemory` 之后运行，见 §5.2）。

## 5. Action 链条编写范式（类汇编控制流与帧时序）

铁锈战争的 `[action_*]` / `[hiddenAction_*]` 没有高级语言式的块内顺序语句和 `if`/`for` 代码块，**每个 action 节本质上是一个汇编基本块（标签子程序）**——复杂逻辑必须拆成多个 `[hiddenAction_*]`，通过跳转/调用、条件守卫、寄存器内存与队列拍子串联成 **Action 链**。

### 5.1 执行速率与帧时序（关键）

| 驱动/串联方式 | 执行节奏与帧语义 | 关键配置与注意点 |
| --- | --- | --- |
| **队列链** (`alsoQueueAction`) | 压入单位动作队列；**即使 `buildSpeed:0`，队列默认也按帧推进（一帧运行一个动作）**，有 `buildSpeed` 则按读条推进 | 天然将“收尾”推到下一拍，保证前序修改落盘后再执行；会受已有队列排队影响（需插队时加 `highPriorityQueue:true`） |
| **同步调用链** (`alsoTriggerAction`) | **同帧立即同步执行**目标动作的结果，跳过队列、`buildSpeed`、`price`、`isLocked`、`isVisible` | 用于零延迟原子计算、条件分流与 `alsoTriggerActionRepeat` 循环 |
| **状态机链** (`autoTrigger`) | 靠前一个动作改标签/内存/资源驱动下一个 `autoTrigger`；**未在 `[core]` 开启高速运行时，受默认冷却（`1s`，未解除保护时有最小下限）与检查率节流，无法每帧连发** | 仅在少数核心机制单位确需每帧推进（最高速度，1 帧/次）时，在 `[core]` 显式开启：<br>`autoTriggerCheckRate: everyFrame`<br>`autoTriggerCooldownTime: 0.01s`<br>`autoTriggerCooldownTime_allowDangerousHighCPU: true`<br>常规批量单位保持 `every4Frames` / `every8Frames` 防卡顿与联机不同步 |
| **事件驱动链** (`autoTriggerOnEvent`) | 事件发生时立即触发，不受 `autoTriggerCheckRate` 节流 | 用 `requireConditional` 过滤；同事件链递归深度受 `autoTriggerOnEventRecursionLimit`（默认 `1`）限制 |

> **一句话原则**：需要**同帧一次性算完**用 `alsoTriggerAction`；需要**按帧顺序错开 / 等前序写入落盘 / 带前摇读条**用 `alsoQueueAction`（一帧跑一个）；需要**每帧高频轮询推进**必须在 `[core]` 配置最高速度参数，否则会被默认冷却/检查率限速。

### 5.2 类汇编控制流写法对照

- **顺序流水线（`CALL` / `JMP`）**：不要假设同一个 action 节内各键按书写行序依次生效（引擎按固定内部阶段结算同一节内的效果）：
  - **已知固定先后（`setUnitMemory` → `setResourcesWithLogic`）**：同一 action 节内，**设定 memory（`setUnitMemory`）总是先于按逻辑设定资源（`setResourcesWithLogic`）运行**，与两行在 INI 中的上下书写顺序无关——`setResourcesWithLogic` 求值时读取到的 `memory.XXX` 永远是本节 `setUnitMemory` **写入后的新值**：
    - **正面利用（单节“先算后用”）**：需要先把复杂查询或中间结果写入 `memory`，再立即用于更新资源时，可直接写在同一节内（省去一次 `alsoTriggerAction` 拆节，也避免在多个资源赋值里重复写长表达式）。
    - **反面避坑（“先读旧 `memory`、再覆写 `memory`”）**：若想用修改前的旧 `memory` 来设定资源，把 `setResourcesWithLogic` 写在 `setUnitMemory` 上方**无效**；必须拆成两个 action 节，父节先执行 `setResourcesWithLogic` 读取旧值，再通过 `alsoTriggerAction` 调用子节覆写 `memory`。
    ```ini
    # ✅ 正面利用：同节先算 memory，紧接着给 setResourcesWithLogic 读取新值（无需拆节）
    [hiddenAction_同步倍率]
    setUnitMemory: 层数=memory.层数+1, 缓存系数=select(self.tags(includes='强化'), 1.5, 1.0)
    setResourcesWithLogic: 护盾镜像=memory.层数*10*memory.缓存系数

    # ❌ 踩坑：即便写在上面，setResourcesWithLogic 依然读到下面清零后的新值（旧值=0）
    [hiddenAction_备份并清零_错误]
    setResourcesWithLogic: 旧值=memory.当前值
    setUnitMemory: 当前值=0

    # ✅ 正确：先在父节用旧 memory 设资源，再调用子节覆写 memory
    [hiddenAction_备份并清零_入口]
    setResourcesWithLogic: 旧值=memory.当前值
    alsoTriggerAction: 备份并清零_覆写

    [hiddenAction_备份并清零_覆写]
    setUnitMemory: 当前值=0
    ```
  - **其余跨键/同键顺序不可依赖**：同一 `setUnitMemory` 内逗号分隔的多项赋值之间，以及其他同节动作键（如 `temporarilyAddTags`、`shrinkArrays`、`setUnitStats` 等）之间，仍不可假设按行序生效；凡“步骤 B 依赖步骤 A 刚写入的新内存/新标签/紧缩后数组”，必须拆节，由 A 调用 B。
- **条件分支（`JZ` / `JNZ`）**：
  - *多分支分派*：主节 `alsoTriggerAction: 分支A, 分支B`，各子节顶部写互斥的 `requireConditional: if ...`（不满足则跳过该子节全部结果）。
  - *调用端守卫*：在主节写 `alsoTriggerOrQueueActionConditional: if ...` 决定是否触发下游。
  - *纯值二选一*：在公式内直接用 `select(条件, 值A, 值B)`。
- **循环结构（`LOOP`）**：主节配 `alsoTriggerAction: 循环体` + `alsoTriggerActionRepeat: <次数>`，循环体内用隐式循环寄存器 **`index`（等价 `thisActionIndex`，范围 `0 .. N-1`）** 访问数组，用 `requireConditional` 实现过滤（`continue`）。
- **临时寄存器与目标传参**：子节无法直接引用父节的临时表达式，在 `[core]` 声明通用 `@memory` 缓存变量（如 `数字缓存:number`、`单位缓存:unit`）充当寄存器，上一节写入、下一节读取；需要改写下游动作目标单位时，用 `alsoTriggerOrQueueActionWithTarget: <单位引用>`（下游通过 `thisActionTarget()` 读取）。

```ini
# 典范：事件入口 -> 写寄存器 -> 同步循环置空 -> 下一拍队列紧缩并广播
[hiddenAction_成员死亡_入口]
autoTriggerOnEvent: newMessage(withTag='成员死亡')
temporarilyAddTags: 锁定武器判定                          # 状态锁，防重入
setUnitMemory: 成员缓存=eventSource                       # 写临时寄存器
alsoTriggerAction: 成员死亡_循环置空
alsoTriggerActionRepeat: ${squadMembers}                  # 同帧循环 0..N-1
alsoQueueAction: 成员死亡_收尾                            # 压入队列下一帧收尾

[hiddenAction_成员死亡_循环置空]
requireConditional: if memory.小队成员[index]==memory.成员缓存  # 条件守卫
setUnitMemory: 小队成员[index]=nullUnit

[hiddenAction_成员死亡_收尾]
buildSpeed: 0
shrinkArrays: 小队成员                                    # 紧缩数组后再广播
alsoTriggerAction: 成员编号修正
alsoTriggerActionRepeat: memory.小队成员.size
temporarilyRemoveTags: 锁定武器判定                       # 释放状态锁
```

### 5.3 Action 链编写纪律

1. **中间节一律用 `[hiddenAction_*]`**，按阶段命名（如 `*_入口` / `*_循环` / `*_收尾`），避免污染玩家 UI；仅交互入口用 `[action_*]`。
2. **禁止在遍历同一数组的循环体内调用 `shrinkArrays`**：先在 `alsoTriggerActionRepeat` 循环中把待删项置为 `nullUnit` / `0`，待循环全部结束后，在下游节（通常经 `alsoQueueAction` + `buildSpeed:0` 错开一帧）统一 `shrinkArrays` 并重算索引。
3. **跨帧链条加状态锁防插队**：当链条通过 `alsoQueueAction` 跨多帧执行或共用 `@memory` 临时寄存器时，入口挂临时标签（`temporarilyAddTags`）屏蔽并发触发器，链尾统一移除（`temporarilyRemoveTags`）。
4. **严防死循环与空转**：链尾禁止无条件回指链头；`autoTrigger` 节点必须带脏检查或明确退出条件，触发一次后条件立即归假。

## 6. 核心 1.15 语法规则、避坑与工程模式

### 继承、路径与引擎硬约束
- `copyFrom:` 引入外部模板；`@copyFromSection:<节名>` 复用已有节或 `[template_*]`；`@copyFrom_skipThisSection:true` 继承时跳过某节。
- 路径前缀：`ROOT:` 指向模组根目录（如 `ROOT:模板/共有模板.template`），`SHARED:` 指向游戏内置共享贴图。
- 在公共模板开启 `strictLevel:1` 提前暴露同节重复键；纯自定义经济模组可开启 `logIfCreditResourceUsed:true` 排查误用默认资金。
- 硬上限：单单位最多 **31** 个 `[turret_*]`、**20** 个 `[leg_*]`、**20** 个 `[arm_*]`；逻辑帧率固定 **60 帧/秒**（与渲染 FPS 无关），每帧速率（`selfRegenRate`、`shieldRegen`、`energyRegen`）按 60 帧换算。
- 布尔值统一用 `true` / `false`（不要写 `1`/`0`）；LogicBoolean 中标签与类型参数加引号；参考手册标为 `static integer` 的键（如 `directDamage`、`areaDamage`）**严禁填小数**，配平小数 DPS 应改调 `delay` / `shootDelay`（`float`）或伤害倍率。
- 动态 UI 插值 `%{...}` 在 `text` / `description` / `debugMessage` 中每帧求值；`select(条件, 值A, 值B)` 用于数值分支、贴花透明度与多帧动画状态机。

### `setUnitStats` 与常用工程模式速查
- **动态改属性 (`setUnitStats`)**：支持 `=` / `+=` / `-=` 与逻辑表达式，逗号分隔（可多行 `"""..."""`）。
  - **关键限制**：`setUnitStats:maxAttackRange=...` **无法覆写**显式设置了自身 `maxRange` 的炮塔。
  - **字段核对**：修改护盾/工速/移速等前务必对照 [`references/rw-1.15-constants.md`](references/rw-1.15-constants.md)（如补盾用 `shield+=...` 而非 `maxShield+=...`，工厂造速用 `nanoFactorySpeed` 而非 `selfRegenRate`）。
- **分层共有模板 + 双因子 (`n * m`) 脏检查属性管线**：将基础模板拆为“常量默认值 / 宏与内存资源定义 / Buff 属性同步 / 机制聚合”四层；每个属性由单一 `hiddenAction` 经脏检查 `if ${srs}属性!=${n}*${m}` 同步到 `setUnitStats`，子单位仅覆写 `@define m:...` 扩展；`maxHp` 提高时按倍率差同步 `hp+=增量*${core.maxHp}`。
- **护甲克制 `mutator` 矩阵**：单位 `created` 时打护甲标签（`@define armourLevel:...`）；抛射体按编号分段组合 `mutator` 模板（如 `100-199` 护甲克制、`200+` 全局增减伤、`1-99` 单位专属效果）避免冲突。
- **弹匣换弹与多态贴花动画机**：用局部 `[resource_弹药]` 配合炮塔 `resourceUsage:弹药=1`，空弹时切入哨兵态 `弹药=-1` 并记 `换弹计时=self.timeAlive+${time}`，到期补满；步兵类多姿态贴图可用单个 `[decal_*]` 嵌套 `select(...)` + `int(self.timeAlive*fps)%帧数` 实现，配合 `lock_body_rotation_with_main_turret:true` 与哑元主炮塔挂载多武器。
- **隐形工具抛射体**：基础模板预置不可见 `[turret_0]`（`canShoot:false`）与 0 伤 `[projectile_0]`，派生 `instant:true` + `spawnUnit`（地面标点技能）或 `convertHitToSourceTeam:true`（远程转阵营），由 `fireTurretXAtGround` 发射。
- **双实体多单位协同**：不可直接被攻击的判定/主控单位负责选框、指令、资源与技能，通过 `[attachment_*]` 生成虚空编队锚点、用 `unit[]` 花名册 + `shrinkArrays` 管理成员、借 `customTarget1` 与 `sendMessage*` 实现成员跟随、经验/压制上报与集体上车。
- **沙盒调试与 AI 难度探测**：用哨兵单位标签驱动 `@global` 调试开关，挂载 `displayType:infoOnly` 实时遥测面板和 `displayType:none` 一键测试按钮；AI 侧用 `addResourcesScaledByAIHandicaps` 探测本局 AI 难度倍率。

## 7. 开发工作流与交付前自检

### 工作流
1. **勘查上下文** — 读取目标模组 `mod-info.txt`、相关 `all-units.template` 及共享模板与资源目录，明确继承链、已有宏/内存/标签/资源与 `ROOT:` 布局。
2. **设计契约** — 确定单位拓扑与目录归属，先列清所有 `@memory`、自定义资源、标签、消息名、`mutator` 区间、Action 链阶段与 `@define` 钩子再编写 INI。
3. **查表核对** — 不确定的节/键、LogicBoolean 或枚举先查参考手册（先看顶部 `## 目录索引`，再按 `L起-L止` 定向读取）。
4. **编写与交付自检** — 编写 INI/模板后，对每个新增或修改的文件逐条通过以下 6 项核查：
   - **键名与严格模式**：所有节名、键名与 `rw-1.15-ini-reference.md` 一致；`strictLevel:1` 下无重复键；`.template` 改动已确认被实际 `.ini` 引用覆盖（`.template` 不单独语法检测）。
   - **宏与键值解析**：所有 `${...}` 宏和 `${section.key}` 在全部继承单位中均有默认值且可解析。
   - **变量声明与跨单位类型**：所有 `memory.<x>` 均已用 `@memory` / `defineUnitMemory` 声明；所有 `readUnitMemory` / `eventData` 的 `type` 与源定义完全一致；所有自定义资源均有定义节。
   - **状态转换与链条安全**：每个非永久 `temporarilyAddTags` 都有拼写一致且条件互逆的 `temporarilyRemoveTags`；Action 链无未拆节的同节先后依赖（牢记同节内 `setUnitMemory` 总先于 `setResourcesWithLogic` 执行，需读取旧 `memory` 时须拆节）、无循环内 `shrinkArrays`、无无条件死循环。
   - **常值与字段准确**：所有 `autoTriggerOnEvent`、`movementType`、`displayType`、路径点、`setUnitStats` 字段、`layer` 及内置音效/贴图/单位 ID 与 `rw-1.15-constants.md` 一致。
   - **路径与目标有效**：所有 `ROOT:` / 相对路径贴图、音效、模板及 `spawnUnits` / `convertTo` 目标单位均存在或已明确列出待补资产。

## 8. 参考手册

- [`references/rw-1.15-ini-reference.md`](references/rw-1.15-ini-reference.md) — 铁锈战争 1.15 完整 INI 节代码表、`spawnUnits`/`spawnProjectiles` 参数与 `LogicBoolean` 函数字典（带行号目录索引）。核对具体键名、值类型或逻辑函数时查阅。
- [`references/rw-1.15-constants.md`](references/rw-1.15-constants.md) — 铁锈战争 1.15 完整常值枚举表（`movementType`、`displayType`、`autoTriggerOnEvent`、路径点、`setUnitStats`、`layer`、`aiUse` 等）、内置音效、`SHARED:` 图像、贴图帧索引与原版单位 ID 清单。选择枚举值或内置资源时查阅。
