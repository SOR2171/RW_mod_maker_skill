# 铁锈战争 1.15 常值与内置资源表

来源：`铁锈代码表1.15-常值表.csv`（已将原多栏并排表格拆解为独立的标准 Markdown 表格）。
建议先查下方目录索引，按行号范围读取目标枚举或清单。

## 目录索引

| 章节 | 行号范围 |
| --- | --- |
| 内置爆炸效果 (`explodeTypeOnDeath` / `explodeEffect`) | `L33-L52` |
| 运动类型 / 移动方式 (`movementType`) | `L53-L65` |
| 行动框类型 (`[action_*]` `displayType`) | `L66-L79` |
| 内存类型 (`@memory` / `defineUnitMemory`) | `L80-L96` |
| 自动触发事件 (`autoTriggerOnEvent`) | `L97-L120` |
| 路径点类型 (`addWaypoint_type` / `hasActiveWaypoint`) | `L121-L142` |
| 单位可控制属性 (`setUnitStats` 字段) | `L143-L166` |
| 逻辑参数 (`LogicBoolean` 常用命名参数) | `L167-L200` |
| 队伍类型 (`onlyTeam` / `relation`) | `L201-L212` |
| 动画触发条件 (`[animation_*]` `onActions`) | `L213-L227` |
| 贴花绘制图层 (`[decal_*]` `layer`) | `L228-L238` |
| 队伍染色模式 (`teamColoringMode`) | `L239-L247` |
| 效果优先级 (`[effect_*]` `priority`) | `L248-L257` |
| AI 行动使用方式 (`aiUse`) | `L258-L269` |
| AI 不同难度资金比例 (`addResourcesScaledByAIHandicaps`) | `L270-L280` |
| 地图位置产生指定单位 (`autoSpawn` / 地图刷单位位置) | `L281-L290` |
| 内置音效列表 | `L291-L323` |
| 代码可用内置图像 (`SHARED:` / 法线图像) | `L324-L380` |
| 抛射体与效果内置图像帧 (`drawType` / `frame` / `stripIndex` / `frameIndex`) | `L381-L536` |
| 原版单位表（按分类与造价） | `L537-L696` |
| 原版单位 ID 全清单（dex 内部与 1.15 外部） | `L697-L878` |
| drawable 文件夹素材清单（代码不可直接引用） | `L879-L1124` |

## 内置爆炸效果 (`explodeTypeOnDeath` / `explodeEffect`)

| 代码值 | 中文说明 |
| --- | --- |
| `none` | 无 |
| `smoke` | 烟 |
| `shockwave` | 冲击波 |
| `large` | 开火小 |
| `small` | 开火大 |
| `medium` | 中等 |
| `smallExplosion` | 小爆炸 |
| `largeExplosion` | 大爆炸 |
| `noneExplosion` | 无爆炸 |
| `verysmall` | 很小 |
| `normal` | 普通 |
| `largeUnit` | 大单位 |
| `building` | 建筑 |
| `buildingNoShockwaveOrSmoke` | 建筑无冲击烟雾 |
| `verylargeBuilding` | 特大型建筑 |

## 运动类型 / 移动方式 (`movementType`)

| 枚举值 | 中文说明 |
| --- | --- |
| `NONE` | 无 |
| `LAND` | 陆地 |
| `BUILDING` | 建筑 |
| `AIR` | 空军 |
| `WATER` | 水军 |
| `HOVER` | 两栖 |
| `OVER_CLIFF` | 跨悬崖 |
| `OVER_CLIFF_WATER` | 跨悬崖和水 |

## 行动框类型 (`[action_*]` `displayType`)

| 枚举值 | 中文说明 |
| --- | --- |
| `none` | 无(绿色) |
| `rally` | 集结(白色) |
| `upgrade` | 升级(蓝色) |
| `queueUnit` | 单位队列(绿色) |
| `building` | 建筑(绿色) |
| `action` | 行为(蓝色) |
| `infoOnly` | 仅信息(灰色) |
| `infoOnlyNoBox` | 无框信息 |
| `infoOnlyStockpile` | 仅信息库存 |

## 内存类型 (`@memory` / `defineUnitMemory`)

| 类型名 | 中文说明 | 分类 |
| --- | --- | --- |
| `text` | 文本 | 标量 |
| `string` | 字符串 | 标量 |
| `bool` | 布尔 | 标量 |
| `boolean` | 布尔值 | 标量 |
| `unit` | 单位 | 标量 |
| `number` | 数字 | 标量 |
| `float` | 浮点值 | 标量 |
| `bool[]` | 布尔[] | 数组 |
| `boolean[]` | 布尔值[] | 数组 |
| `unit[]` | 单位[] | 数组 |
| `number[]` | 数字[] | 数组 |
| `float[]` | 浮点值[] | 数组 |

## 自动触发事件 (`autoTriggerOnEvent`)

| 事件代码 | 中文说明 |
| --- | --- |
| `created` | 创建 |
| `completeAndActive` | 完成且激活 |
| `destroyed` | 销毁 |
| `killedAnyUnit` | 杀死任何单位 |
| `queuedUnitFinished` | 队列中单位完成 |
| `queueItemAdded(1.15p9中添加了withActionTag和queueItemCancelled两个参数,用于触发动作时检测标签.)` | 队列添加项目 |
| `queueItemCancelled` | 队列项目取消 |
| `teleported` | 传送 |
| `touchTargetSuccess` | 接触目标成功 |
| `newWaypointGivenByPlayer` | 玩家指定路径 |
| `teamChanged` | 队伍变更 |
| `transportingNewUnit` | 运输新单位 |
| `transportUnloadedOrRemovedUnit` | 卸载或移除单位 |
| `tookDamage[支持可选的(withTag=x)]` | 受到伤害[支持可选的(withTag=x)] |
| `enteredTransport` | 进入载具 |
| `leftTransport` | 离开载具 |
| `newMessage(withTag=x)` | 新消息(withTag=x) |
| `attachmentRemoved` | 移除附属 |
| `NONE` | 无 |

## 路径点类型 (`addWaypoint_type` / `hasActiveWaypoint`)

| 路径点类型 | 中文说明 |
| --- | --- |
| `move` | 移动 |
| `attackMove` | 移动攻击 |
| `guard` | 防守 |
| `loadInto` | 进入载具 |
| `loadUp` | 主动装载 |
| `attack` | 攻击 |
| `reclaim` | 回收 |
| `repair` | 维修 |
| `touchTarget` | 靠近目标 |
| `build` | 建造 |
| `follow` | 跟随 |
| `setPassiveTarget` | 被动 |
| `unloadAt` | 卸载至 |
| `patrol` | 巡逻 |
| `guardAt` | 防守至 |
| `triggerAction` | 触发行动 |
| `triggerActionWhenInRange` | 在范围内时触发行动 |

## 单位可控制属性 (`setUnitStats` 字段)

| 属性名 | 中文说明 |
| --- | --- |
| `maxHp` | 血量上限 |
| `hp` | 血量 |
| `selfRegenRate` | 自身回血速度 |
| `maxShield` | 护盾上限 |
| `shield` | 护盾 |
| `shieldRegen` | 护盾恢复速度 |
| `maxEnergy` | 能量上限 |
| `energy` | 能量 |
| `armour` | 装甲 |
| `mass` | 质量 |
| `shootDelayMultiplier` | 开火间隔倍数 |
| `shootDamageMultiplier` | 开火伤害倍数 |
| `movespeed` | 最大移动速度 |
| `maxTurnSpeed` | 最大转弯速度 |
| `maxAttackRange` | 最大攻击距离 |
| `nanoRange` | 修复范围 |
| `fogOfWarSightRange` | 迷雾视野 |
| `nanoFactorySpeed` | 工厂制造速度倍数 |
| `targetHeight` | 单位最终高度 |

## 逻辑参数 (`LogicBoolean` 常用命名参数)

| 参数名 | 中文说明 |
| --- | --- |
| `withTag` | 需要标签 |
| `includes` | 包含标签 |
| `type` | 类型 |
| `greaterThan` | 超过 |
| `lessThan` | 少于 |
| `equalTo` | 等于 |
| `full` | 满 |
| `empty` | 空 |
| `withinRange` | 范围内 |
| `withTag` | 需标签 |
| `incompleteBuildings` | 包含未完成的 |
| `factoryQueue` | 包含队列中的 |
| `withinSeconds` | 指定时间内 |
| `laterThanSeconds` | 指定时间后 |
| `relation` | 关系 |
| `source` | 来源 |
| `compareTarget` | 比较目标 |
| `byMoreThan` | 更多 |
| `multiplyTargetBy` | 目标乘数 |
| `allteams` | 全体队伍 |
| `neutralteam` | 中立队伍 |
| `aggressiveteam` | 侵略性队伍 |
| `ally` | 盟友 |
| `underwater` | 在水下 |
| `id` | ID |
| `includes` | 包括 |
| `x` | X坐标 |
| `y` | Y坐标 |
| `name` | 名称 |

## 队伍类型 (`onlyTeam` / `relation`)

| 代码值 | 中文说明 |
| --- | --- |
| `own` | 己方 |
| `notOwn` | 除自己外任何 |
| `neutral` | 中立 |
| `allyNotOwn` | 除自己外盟友 |
| `ally` | 盟友 |
| `enemy` | 敌人 |
| `any` | 任何 |

## 动画触发条件 (`[animation_*]` `onActions`)

| 触发值 | 中文说明 |
| --- | --- |
| `move` | 移动 |
| `attack` | 攻击 |
| `idle` | 闲置 |
| `underConstruction` | 在建造中 |
| `underConstructionWithLinkedBuiltTime` | 建造中并将动画拉伸至建造时长 |
| `queuedUnits` | 生产中 |
| `Unknown` | 未知 |
| `repair` | 修复 |
| `reclaim` | 回收 |
| `created` | 创建时 |

## 贴花绘制图层 (`[decal_*]` `layer`)

| 图层值 | 中文说明 |
| --- | --- |
| `shadow` | 阴影 |
| `beforeBody` | 在主体之上 |
| `afterBody` | 在主体之下 |
| `onTop` | 在最顶端 |
| `beforeUI` | 在显示界面之上 |
| `inactive` | 在行动里 |

## 队伍染色模式 (`teamColoringMode`)

| 模式值 | 中文说明 |
| --- | --- |
| `disabled` | 禁用 |
| `hueShift` | 色相偏移 |
| `hueAdd` | 色相添加 |
| `pureGreen` | 纯绿 |

## 效果优先级 (`[effect_*]` `priority`)

| 优先级值 | 中文说明 |
| --- | --- |
| `verylow` | 很低 |
| `low` | 低 |
| `high` | 高 |
| `veryhigh` | 很高 |
| `critical` | 至关重要 |

## AI 行动使用方式 (`aiUse`)

| 代码值 | 中文说明 |
| --- | --- |
| `auto` | 自动 |
| `launch` | 发射 |
| `launchAmmo` | 增加弹药 |
| `disabled` | 残缺 |
| `upGrade` | 升级 |
| `movementChange` | 运动改变 |
| `sameAsBuilding` | 与建筑物相同 |

## AI 不同难度资金比例 (`addResourcesScaledByAIHandicaps`)

| AI 难度 | 资金/资源比例 |
| --- | --- |
| 最简单(非常简单) | 40% |
| 简单（简单） | 70% |
| 中等（正常） | 100% |
| 困难（困难） | 140% |
| 很困难（非常困难） | 180% |
| 不可能的（炼狱模式） | 370% |

## 地图位置产生指定单位 (`autoSpawn` / 地图刷单位位置)

| 位置枚举 | 中文说明 |
| --- | --- |
| `emptyResourcePools_asNeutral` | 产生于空资源池，且为中立所属 |
| `emptyOrOccupiedResourcePools_asNeutral` | 空的或已经占用资源池，且为中立所属 |
| `mapCenter_asNeutral` | 地图中心，且为中立所属 |
| `mapCenter_eachActiveTeam` | 地图中心，且给与每个玩家 |
| `spawnPoint_eachActiveTeam` | 玩家初始位置，给与每个玩家 |

## 内置音效列表

| 音效名 | 中文说明 |
| --- | --- |
| `bug_attack` | 虫子攻击音效 |
| `bug_die` | 虫子死亡音效 |
| `building_explode` | 建筑爆炸音效 |
| `cannon_firing` | 大炮射击音效 |
| `click` | 按下按钮音效 |
| `click_add` | 按下(增加)音效 |
| `click_remove` | 按下(移除)音效 |
| `firing3` | 射击3音效 |
| `firing4` | 射击4音效 |
| `gun_fire` | 枪炮射击音效 |
| `interface_error` | 接口错误音效 |
| `large_gun_fire1` | 大型枪炮发射1音效 |
| `large_gun_fire2` | 大型枪炮发射2音效 |
| `laser_deflect` | 激光偏转音效 |
| `laser_deflect2` | 激光偏转2音效 |
| `lighting_burst` | 突发照明音效 |
| `message` | 信息音效 |
| `missile_fire` | 导弹发射音效 |
| `missile_hit` | 导弹击中音效 |
| `move` | 移动音效 |
| `nuke_explode` | 核弹爆炸音效 |
| `nuke_launch` | 核弹发射音效 |
| `plasma_fire` | 等离子射击音效 |
| `plasma_fire2` | 等离子射击2音效 |
| `tank_firing` | 坦克射击音效 |
| `unit_explode` | 单位爆炸音效 |
| `unit_explode_old` | 单位爆炸(旧)音效 |
| `warning` | 警报音效 |

## 代码可用内置图像 (`SHARED:` / 法线图像)

| 图像文件名 | 中文说明 | 分类 |
| --- | --- | --- |
| `area_guide.png` | 范围预览图 | shared 常规图像 |
| `beam1.png` | 光束1贴图 | shared 常规图像 |
| `beam2.png` | 光束2贴图 | shared 常规图像 |
| `beam3.png` | 光束3贴图 | shared 常规图像 |
| `beam1_end.png` | 光束1击中图 | shared 常规图像 |
| `beam1_start.png` | 光束1起始图 | shared 常规图像 |
| `blank.png` | 空白贴图 | shared 常规图像 |
| `debug_marker.png` | 调试缩放标记图 | shared 常规图像 |
| `experimental_tank_turret.png` | 实验坦克炮塔图 | shared 常规图像 |
| `experimental_tank_turret2.png` | 实验坦克炮塔图2 | shared 常规图像 |
| `experimental_tank_turret3.png` | 实验坦克炮塔图3 | shared 常规图像 |
| `foot.png` | 脚图 | shared 常规图像 |
| `leg.png` | 腿图 | shared 常规图像 |
| `glow_green.png` | 绿光 | shared 常规图像 |
| `glow_sharp.png` | 发光锐利的图 | shared 常规图像 |
| `icon_attack_point.png` | 攻击点图标 | shared 常规图像 |
| `icon_build.png` | 建造图标 | shared 常规图像 |
| `icon_downgrade.png` | 降级图标 | shared 常规图像 |
| `icon_upgrade.png` | 升级图标 | shared 常规图像 |
| `icon_nuke_stockpile.png` | 核弹储备图标 | shared 常规图像 |
| `icon_off.png` | 关闭图标 | shared 常规图像 |
| `icon_on.png` | 启动图标 | shared 常规图像 |
| `icon_sell_top.png` | 出售图标 | shared 常规图像 |
| `icon_upgrade_top.png` | 升级到顶图标 | shared 常规图像 |
| `large_turret.png` | 大炮塔图 | shared 常规图像 |
| `light_25.png` | 闪光25图(长宽25格像素) | shared 常规图像 |
| `light_50.png` | 闪光50图(长宽50格像素) | shared 常规图像 |
| `lighting_charge.png` | 蓄能亮光图 | shared 常规图像 |
| `lighting_charge2.png` | 蓄能亮光图2 | shared 常规图像 |
| `mammoth_tank_turret.png` | 猛犸坦克炮塔图 | shared 常规图像 |
| `mega_tank_turret.png` | 巨型坦克炮塔图 | shared 常规图像 |
| `mega_tank_turret2.png` | 巨型坦克炮塔图2 | shared 常规图像 |
| `nano_turret.png` | 纳米修复炮塔图 | shared 常规图像 |
| `no_icon.png` | 禁止图标 | shared 常规图像 |
| `ripple.png` | 水波 | shared 常规图像 |
| `small_laser_turret.png` | 小激光坦克炮塔图 | shared 常规图像 |
| `small_laser_turretT2.png` | 小激光坦克T2炮塔图 | shared 常规图像 |
| `spark.png` | 电火花图 | shared 常规图像 |
| `turret_artillery_large.png` | 大型火炮炮塔图 | shared 常规图像 |
| `turret_large_laser.png` | 大型激光炮塔图 | shared 常规图像 |
| `turret_main.png` | 主要炮塔图 | shared 常规图像 |
| `turret_missile.png` | 导弹炮塔图 | shared 常规图像 |
| `turret_small.png` | 小炮塔图 | shared 常规图像 |
| `white_pixel.png` | 一个白色像素图 | shared 常规图像 |
| `lightning_shock.png` | 击中闪电动画图(共14帧) | 多帧动画 |
| `cone_inverted_normal_128.png` | 圆锥反转法线图 | 法线图像(光线扭曲) |
| `ripple_normal_128.png` | 水波波纹法线图 | 法线图像(光线扭曲) |
| `shockwave_normal_128.png` | 冲击波法线图 | 法线图像(光线扭曲) |
| `ripple_normal_128.png` | 水波法线图(长宽128像素) | 代码内可用法线图像(光线扭曲) |
| `shockwave_normal_64.png` | 冲击波法线图(长宽64像素) | 代码内可用法线图像(光线扭曲) |
| `shockwave_normal_128.png` | 冲击波法线图(长宽128像素) | 代码内可用法线图像(光线扭曲) |
| `shockwave_normal_256.png` | 冲击波法线图(长宽256像素) | 代码内可用法线图像(光线扭曲) |

## 抛射体与效果内置图像帧 (`drawType` / `frame` / `stripIndex` / `frameIndex`)

### `[projectile_*]` `drawType` (绘制类型)

> 左侧数字是绘制类型的可填写数字。

| `drawType` 值 | 对应图集 |
| --- | --- |
| `0` | `projectiles.png` |
| `1` | `projectiles_large.png` |
| `2` | `projectiles2.png` |

### `[projectile_*]` `frame` (帧)

> 左侧数字是帧的可填写数字。当然，需要注意最上面的条件

| `drawType` 条件 | `frame` 帧号 | 说明 |
| --- | --- | --- |
| 绘制类型(drawType)填0时 | `0` | 黑色抛射体帧 |
| 绘制类型(drawType)填0时 | `1` | 棕色抛射体帧 |
| 绘制类型(drawType)填0时 | `2` | 中等火焰帧 |
| 绘制类型(drawType)填0时 | `3` | 大火焰帧 |
| 绘制类型(drawType)填0时 | `4` | 小导弹帧 |
| 绘制类型(drawType)填0时 | `5` | 黄色抛射体帧 |
| 绘制类型(drawType)填0时 | `6` | 绿色抛射体帧 |
| 绘制类型(drawType)填0时 | `7` | 红色抛射体帧 |
| 绘制类型(drawType)填0时 | `8` | 大离子抛射体帧 |
| 绘制类型(drawType)填0时 | `9` | 大型火抛射体帧 |
| 绘制类型(drawType)填0时 | `10` | 大导弹帧 |
| 绘制类型(drawType)填0时 | `11` | 小离子抛射体帧 |
| 绘制类型(drawType)填1时 | `1` | 核弹帧 |
| 绘制类型(drawType)填1时 | `2` | 核弹阴影帧 |
| 绘制类型(drawType)填1时 | `3` | T2核弹帧 |
| 绘制类型(drawType)填1时 | `4` | [空] |
| 绘制类型(drawType)填2时 | `0` | 白色粗大离子茅弹 |
| 绘制类型(drawType)填2时 | `1` | 黄色粗大离子茅弹 |
| 绘制类型(drawType)填2时 | `2` | 白色中等离子茅弹 |
| 绘制类型(drawType)填2时 | `3` | 黄色中等离子茅弹 |
| 绘制类型(drawType)填2时 | `4` | 白色较细离子茅弹 |
| 绘制类型(drawType)填2时 | `5` | 白色较细离子茅弹 |
| 绘制类型(drawType)填2时 | `6` | [空] |
| 绘制类型(drawType)填2时 | `7` | [空] |
| 绘制类型(drawType)填2时 | `8` | [空] |
| 绘制类型(drawType)填2时 | `9` | [空] |
| 绘制类型(drawType)填2时 | `10` | [空] |
| 绘制类型(drawType)填2时 | `11` | [空] |

### `[effect_*]` `stripIndex` (图像集)

> 效果节([effect_<string>])集索引(stripIndex)里的可填值(此处省略.png，不要填写)。左侧数字是帧索引的可填写数字。当然，需要注意最上面的条件

| `stripIndex` 值 | 说明 |
| --- | --- |
| `effects` | 效果集(21帧可用，共30帧)(通用效果图集) |
| `effects2` | 效果集二(共18帧)(地图标记效果图集) |
| `effects3` | 效果集三(3帧可用，共5帧)(路径点效果图集) |
| `projectiles` | 抛射体集(共12帧)(通用抛射体图集) |
| `projectiles2` | 抛射体集2(前6帧可用，大约12帧)(粒子抛射体图集) |
| `explode_big` | 爆炸效果动画(共14帧) |
| `explode_big2` | 爆炸效果动画2(共14帧) |
| `light_50` | 闪光50贴图(长宽50像素) |
| `flame` | 开火图火焰动画(共5帧) |
| `dust` | 灰尘贴图(共4帧) |
| `smoke_black` | 黑烟(共2帧) |
| `shockwave` | 冲击波 |
| `fire` | 火焰图 |
| `lava_bubble` | 岩浆冒泡(共16帧) |
| `plasma_shot` | 等离子开火动画(共5帧)(蓝色的开火图火焰动画) |
| `shockwave_large` | 大冲击波 |
| `explode_bits` | 爆炸碎片(共10帧) |
| `explode_bits_bug` | 虫爆炸碎片(共7帧) |

### `[effect_*]` `frameIndex` (帧索引)

> 左侧数字是帧索引的可填写数字。当然，需要注意最上面的条件

| `stripIndex` 条件 | `frameIndex` 帧号 | 说明 |
| --- | --- | --- |
| 集索引(stripIndex)填effect时 | `0` | 白色烟雾帧 |
| 集索引(stripIndex)填effect时 | `1` | 绿色粘液痕迹帧 |
| 集索引(stripIndex)填effect时 | `2` | 绿色粘液模糊痕迹帧 |
| 集索引(stripIndex)填effect时 | `3` | [空] |
| 集索引(stripIndex)填effect时 | `4` | 回收时红色光球帧 |
| 集索引(stripIndex)填effect时 | `5` | 回收时红色粒子帧 |
| 集索引(stripIndex)填effect时 | `6` | 建造或修复时绿色粒子帧 |
| 集索引(stripIndex)填effect时 | `7` | 白色迷您云帧 |
| 集索引(stripIndex)填effect时 | `8` | 普通路径点选择图标帧 |
| 集索引(stripIndex)填effect时 | `9` | 攻击路径点选择图标帧 |
| 集索引(stripIndex)填effect时 | `10` | 建造或修复路径点选择图标帧 |
| 集索引(stripIndex)填effect时 | `11` | 进入载具路径点选择图标帧 |
| 集索引(stripIndex)填effect时 | `12` | 回收路径点选择图标帧 |
| 集索引(stripIndex)填effect时 | `13` | 水花帧 |
| 集索引(stripIndex)填effect时 | `14` | 小土坑帧/血迹帧 |
| 集索引(stripIndex)填effect时 | `15` | 旧版白色烟雾帧 |
| 集索引(stripIndex)填effect时 | `16` | [空] |
| 集索引(stripIndex)填effect时 | `17` | 白色光球帧 |
| 集索引(stripIndex)填effect时 | `18` | 旧版迷您云帧1 |
| 集索引(stripIndex)填effect时 | `19` | 旧版迷您云帧2 |
| 集索引(stripIndex)填effect时 | `20` | 旧版血迹帧 |
| 集索引(stripIndex)填effect时 | `21` | 黄色血迹帧 |
| 集索引(stripIndex)填effect时 | `22` | [空] |
| 集索引(stripIndex)填effect时 | `23` | 旧版普通路径点选择图标帧 |
| 集索引(stripIndex)填effect时 | `24` | [空] |
| 集索引(stripIndex)填effect时 | `25` | 旧版建造或修复路径点选择图标帧 |
| 集索引(stripIndex)填effect时 | `26` | 旧版进入载具路径点选择图标帧 |
| 集索引(stripIndex)填effect时 | `27` | [空] |
| 集索引(stripIndex)填effect时 | `28` | [空] |
| 集索引(stripIndex)填effect时 | `29` | [空] |
| 集索引(stripIndex)填effect2时 | `0` | 黑屏帧 |
| 集索引(stripIndex)填effect2时 | `1` | 水渍帧 |
| 集索引(stripIndex)填effect2时 | `2` | 湮灭的灰色箭头帧 |
| 集索引(stripIndex)填effect2时 | `3` | 灰尘帧 |
| 集索引(stripIndex)填effect2时 | `4` | 树叶帧1 |
| 集索引(stripIndex)填effect2时 | `5` | 树叶帧2 |
| 集索引(stripIndex)填effect2时 | `6` | "Ping Map"(地图映射标记)指向图标帧(灰色) |
| 集索引(stripIndex)填effect2时 | `7` | "Ping Map"(地图映射标记)-提醒此处-图标帧 |
| 集索引(stripIndex)填effect2时 | `8` | "Ping Map"(地图映射标记)-攻击这里-图标帧 |
| 集索引(stripIndex)填effect2时 | `9` | "Ping Map"(地图映射标记)-守住这里-图标帧 |
| 集索引(stripIndex)填effect2时 | `10` | "Ping Map"(地图映射标记)-核平目标-图标帧 |
| 集索引(stripIndex)填effect2时 | `11` | "Ping Map"(地图映射标记)-在此建造-图标帧 |
| 集索引(stripIndex)填effect2时 | `12` | "Ping Map"(地图映射标记)-请升级-图标帧 |
| 集索引(stripIndex)填effect2时 | `13` | "Ping Map"(地图映射标记)-OK-图标帧 |
| 集索引(stripIndex)填effect2时 | `14` | "Ping Map"(地图映射标记)-No!-图标帧 |
| 集索引(stripIndex)填effect2时 | `15` | "Ping Map"(地图映射标记)-表示快乐-图标帧 |
| 集索引(stripIndex)填effect2时 | `16` | "Ping Map"(地图映射标记)-表示难过-图标帧 |
| 集索引(stripIndex)填effect2时 | `17` | "Ping Map"(地图映射标记)-开始撤退-图标帧 |
| 集索引(stripIndex)填effect3时 | `0` | 攻击路径点选择环绕图标帧 |
| 集索引(stripIndex)填effect3时 | `1` | Ping Map - 守住这里 图标帧 |
| 集索引(stripIndex)填effect3时 | `2` | 进军路径点选择图标帧 |
| 集索引(stripIndex)填effect3时 | `3` | [空] |
| 集索引(stripIndex)填effect3时 | `4` | [空] |
| 集索引(stripIndex)填pojectiles时 | `0` | 黑色抛射体帧 |
| 集索引(stripIndex)填pojectiles时 | `1` | 棕色抛射体帧 |
| 集索引(stripIndex)填pojectiles时 | `2` | 中等火焰帧 |
| 集索引(stripIndex)填pojectiles时 | `3` | 大火焰帧 |
| 集索引(stripIndex)填pojectiles时 | `4` | 小导弹帧 |
| 集索引(stripIndex)填pojectiles时 | `5` | 黄色抛射体帧 |
| 集索引(stripIndex)填pojectiles时 | `6` | 绿色抛射体帧 |
| 集索引(stripIndex)填pojectiles时 | `7` | 红色抛射体帧 |
| 集索引(stripIndex)填pojectiles时 | `8` | 大离子抛射体帧 |
| 集索引(stripIndex)填pojectiles时 | `9` | 大型火抛射体帧 |
| 集索引(stripIndex)填pojectiles时 | `10` | 大导弹帧 |
| 集索引(stripIndex)填pojectiles时 | `11` | 小离子抛射体帧 |
| 集索引(stripIndex)填projectiles2时 | `0` | 白色粗大离子茅弹 |
| 集索引(stripIndex)填projectiles2时 | `1` | 黄色粗大离子茅弹 |
| 集索引(stripIndex)填projectiles2时 | `2` | 白色中等离子茅弹 |
| 集索引(stripIndex)填projectiles2时 | `3` | 黄色中等离子茅弹 |
| 集索引(stripIndex)填projectiles2时 | `4` | 白色较细离子茅弹 |
| 集索引(stripIndex)填projectiles2时 | `5` | 白色较细离子茅弹 |
| 集索引(stripIndex)填projectiles2时 | `6` | [空] |
| 集索引(stripIndex)填projectiles2时 | `7` | [空] |
| 集索引(stripIndex)填projectiles2时 | `8` | [空] |
| 集索引(stripIndex)填projectiles2时 | `9` | [空] |
| 集索引(stripIndex)填projectiles2时 | `10` | [空] |
| 集索引(stripIndex)填projectiles2时 | `11` | [空] |

## 原版单位表（按分类与造价）

| 分类 | 单位名称 | 造价 | 单位代码 ID | 备注 |
| --- | --- | --- | --- | --- |
| 【制造者】陆军工厂 | 陆军工厂 | $700 | `landFactory` | 建筑本体 |
| 【制造者】陆军工厂 | 侦察者 | $700 | `scout` | |
| 【制造者】陆军工厂 | 建造者 | $500 | `builder` | |
| 【制造者】陆军工厂 | 小坦克 | $350 | `tank(老)`<br>`c_tank` | |
| 【制造者】陆军工厂 | 悬浮坦克 | $450 | `hoverTank` | |
| 【制造者】陆军工厂 | 自行火炮 | $900 | `c_artillery` | |
| 【制造者】二级陆军工厂 | 二级陆军工厂 | $2,700 |  | 建筑本体 |
| 【制造者】二级陆军工厂 | 重型坦克 | $800 | `heavyTank` | |
| 【制造者】二级陆军工厂 | 重型气垫坦克 | $1,000 | `heavyhoverTank` | |
| 【制造者】二级陆军工厂 | 等离子坦克 | $1,000 | `plasmaTank` | |
| 【制造者】二级陆军工厂 | 重型火炮 | $3,100 | `heavyArtillery` | |
| 【制造者】二级陆军工厂 | 猛犸坦克 | $3,900 | `mammothTank` | |
| 【制造者】二级陆军工厂 | 激光坦克 | $1,600 | `laserTank` | |
| 【制造者】二级陆军工厂 | 防空坦克 | $2,500 | `missileTank` | |
| 【制造者】二级陆军工厂 | 战斗工程师 | $4,500 | `combatEngineer` | |
| 【制造者】机械工厂 | 机械工厂 | $1,000 | `mechFactory` | 建筑本体 |
| 【制造者】机械工厂 | 小机甲 | $600 | `mechGun` | |
| 【制造者】机械工厂 | 防空机甲 | $900 | `mechMissile` | |
| 【制造者】机械工厂 | 火炮机甲 | $1,600 | `mechArtillery` | |
| 【制造者】机械工厂 | 移动炮台 | $4,500 | `mechBunker` | |
| 【制造者】机械工厂 | 移动炮台部署状态 |  | `mechBunkerDeployed` | |
| 【制造者】二级机械工厂 | 二级机械工厂 | $5,000 | `mechFactoryT2` | 建筑本体 |
| 【制造者】二级机械工厂 | 机枪机甲 | $5,000 | `mechMinigun` | |
| 【制造者】二级机械工厂 | 机械师 | $5,000 | `mechEngineer` | |
| 【制造者】二级机械工厂 | 等离子机甲 | $7,000 | `mechLaser` | |
| 【制造者】二级机械工厂 | 特斯拉机甲 | $5,500 | `mechLightning` | |
| 【制造者】二级机械工厂 | 重型防空机甲 | $10,000 | `mechHeavyMissile` | |
| 【制造者】二级机械工厂 | 喷火机甲 | $12,000 | `mechFlame` | |
| 【制造者】空军基地 | 空军基地 | $1,000 | `airFactory` | 建筑本体 |
| 【制造者】空军基地 | 轻型武装直升机 | $250 | `lightGunship` | |
| 【制造者】空军基地 | 拦截机 | $600 | `c_interceptor` | |
| 【制造者】空军基地 | 直升机 | $700 | `helicopter` | |
| 【制造者】二级空军基地 | 二级空军基地 | $2,500 |  | 建筑本体 |
| 【制造者】二级空军基地 | 武装直升机 | $800 | `gunShip` | |
| 【制造者】二级空军基地 | 重型拦截机 | $1,200 | `heavyInterceptor` | |
| 【制造者】二级空军基地 | 运输机 | $800 | `dropship` | |
| 【制造者】二级空军基地 | 两栖战机 | $2,000 | `amphibiousjet` | |
| 【制造者】二级空军基地 | 轰炸机 | $4,000 | `bomber` | |
| 【制造者】二级空军基地 | 导弹飞艇 | $4,200 | `missileAirship` | |
| 【制造者】二级空军基地 | 激光战机 | $6,000 | `aaBeamGunship` | |
| 【制造者】二级空军基地 | 间谍无人机 | $1,500 | `spyDrone` | |
| 【制造者】海军工厂 | 海军工厂 | $1,000 | `seaFactory` | 建筑本体 |
| 【制造者】海军工厂 | 机枪艇 | $300 | `gunBoat` | |
| 【制造者】海军工厂 | 海上建造者 | $500 | `builderShip` | |
| 【制造者】海军工厂 | 运输艇 | $600 | `hovercraft` | |
| 【制造者】海军工厂 | 导弹舰 | $900 | `missileship` | |
| 【制造者】海军工厂 | 潜水艇 | $800 | `attackSubmarine` | |
| 【制造者】海军工厂 | 战列舰 | $1,500 | `battleShip` | |
| 【制造者】二级海军工厂 | 二级海军工厂 | $3,000 |  | 建筑本体 |
| 【制造者】二级海军工厂 | 重型战列舰 | $6,000 | `heavyBattleship` | |
| 【制造者】二级海军工厂 | 重型潜艇 | $5,500 | `heavySub` | |
| 【制造者】二级海军工厂 | 重型导弹舰 | $18,000 | `heavyMissileShip` | |
| 【制造者】二级海军工厂 | 鹦鹉螺号 | $18,000 | `nautilusSubmarineSurface` | |
| 【制造者】二级海军工厂 | 鹦鹉螺潜水状态 |  | `nautilusSubmarine` | |
| 【制造者】二级海军工厂 | 航空母舰 | $30,000 | `experiementalCarrier` | |
| 【制造者】二级海军工厂 | AA重型防空舰 | $3,500 | `heavyAAShip` | |
| 【制造者】实验工厂 | 实验工厂 | $11,000 | `experimentalLandFactory` | 建筑本体 |
| 【制造者】实验工厂 | 火蜂战机 | $12,000 | `fireBee` | |
| 【制造者】实验工厂 | 概念坦克 | $14,000 | `experimentalTank` | |
| 【制造者】实验工厂 | 概念悬浮坦克 | $21,000 | `experimentalHoverTank` | |
| 【制造者】实验工厂 | 飞行堡垒 | $30,000 | `experimentalDropship` | |
| 【制造者】实验工厂 | 实验型战斗蜘蛛 | $70,000 | `experimentalSpider` | |
| 【类型】建筑 | 指挥中心 | $3,000 | `commandCenter` | |
| 【类型】建筑 | 资源提取器 | $700 | `extractor` | |
| 【类型】建筑 | 二级资源提取器 | $2,100 | `extractorT2` | |
| 【类型】建筑 | 三级资源提取器 | $6,100 | `extractorT3` | |
| 【类型】建筑 | 资源提取器守护模式 | $10,100 | `extractorT3_reinforced` | |
| 【类型】建筑 | 资源提取器超频模式 | $14,100 | `extractorT3_overclocked` | |
| 【类型】建筑 | 资源建造仪 | $2,200 | `fabricator` | |
| 【类型】建筑 | 二级资源建造仪 | $4,500 | `fabricatorT2` | |
| 【类型】建筑 | 三级资源建造仪 | $9,500 | `fabricatorT3` | |
| 【类型】建筑 | 二级机枪塔 | $1,500 | `turretT2` | |
| 【类型】建筑 | 三级机枪塔 | $1,250 | `turretT3` | |
| 【类型】建筑 | 喷火塔 | $1,200 | `turret_flamethrower` | |
| 【类型】建筑 | 火炮塔 | $2,100 | `turret_artillery` | |
| 【类型】建筑 | 二级火炮塔 | $11,100 | `c_turret_t2_artillery` | |
| 【类型】建筑 | 电塔 | $2,700 | `c_turret_t1_lightning` | |
| 【类型】建筑 | 二级电塔 | $10,700 | `c_turret_t2_lightnin` | |
| 【类型】建筑 | 防空塔 | $600 | `antiAirTurret` | |
| 【类型】建筑 | 二级防空塔 | $1,800 | `c_antiAirTurretT2` | |
| 【类型】建筑 | 三级防空塔 | $12,800 | `c_antiAirTurretT3` | |
| 【类型】建筑 | 高射炮 | $4,600 | `antiAirTurretFlak` | |
| 【类型】建筑 | 修复湾 | $1,500 | `repairbay` | |
| 【类型】建筑 | 激光防御塔 | $1,200 | `laserDefence` | |
| 【类型】建筑 | 视野塔 | $2,500 | `outpostT1` | |
| 【类型】建筑 | 二级视野塔 | $5,500 | `outpostT2` | |
| 【类型】建筑 | 会核爆的实验室 | $4,000 | `laboratory` | |
| 【类型】建筑 | 核弹发射井 | $45,000 | `nukeLauncherC` | |
| 【类型】建筑 | 反核 | $15,000 | `antiNukeLauncherC` | |
| 【类型】建筑 | 水晶 | $5,000 | `crystalResource` | |
| 【类型】建筑 | 中型水晶 | $5,000 | `crystal_mid` | |
| 【类型】建筑 | 钱箱 |  | `creditsCrates` | |
| 【制造者】虫族虫巢 | 虫族虫巢 | $600 | `bugNest` | 建筑本体 |
| 【制造者】虫族虫巢 | 建造虫 | $100 | `bugSpore` | |
| 【制造者】虫族虫巢 | 飞行建造虫 | $400 | `bugFly` | |
| 【制造者】虫族虫巢 | 噬咬虫 | $300 | `bugMelee` | |
| 【制造者】虫族虫巢 | 飞行虫 | $800 | `bugWasp` | |
| 【制造者】虫族虫巢 | 运输虫(两格) | $600 | `bugPickup` | |
| 【制造者】虫族虫巢 | 爆炸虫 | $700 | `bugBee` | |
| 【制造者】虫族虫巢 | 远程虫 | $650 | `bugRanged` | |
| 【制造者】虫族虫巢 | 二级远程虫 | $7,000 | `bugRangedT2` | |
| 【制造者】虫族建筑 | 虫族炮台 | $1,000 | `bugTurret` | |
| 【制造者】虫族建筑 | 虫族一级矿 | $1,200 | `bugExtractor` | |
| 【制造者】虫族建筑 | 虫族二级矿 | $2,200 | `bugExtractorT2` | |
| 【制造者】虫族建筑 | 虫族资源建造茧 | $1,000 | `bugGenerator` | |
| 【制造者】虫族建筑 | 虫族资源建造茧 | $2,400 | `bugGeneratorT2` | |
| 【类】虫族隐藏单位 | 瓢虫 | $400 | `ladybug` |  |
| 【类】虫族隐藏单位 | 幼小啃噬虫 | $200 | `bugMeleeSmall` |  |
| 【类】虫族隐藏单位 | 巨型啃噬虫 | $1,200 | `bugMeleeLarge` |  |
| 【类】虫族隐藏单位 | 近战虫王 | $21,000 | `bugMeleeT31` |  |
| 【类】虫族隐藏单位 | 资源建造虫幼体 | $4,000 | `bugGeneratorN` |  |
| 【类】虫族隐藏单位 | 资源建造虫成体 | $16,000 | `bugGeneratorNT2` |  |
| 【类】铁锈隐藏单位 | 机械螃蟹 |  | `robotCrab` |  |
| 【类】铁锈隐藏单位 | 水中的机械螃蟹 |  | `robotCrabWater` |  |
| 【类】铁锈隐藏单位 | 超级坦克 |  | `megaTank` |  |
| 【类】铁锈隐藏单位 | 坦克杀手 |  | `tankDestroyer` |  |
| 【类】铁锈隐藏单位 | 悬浮基地 | $140,000 | `experimentalGunship` |  |
| 【类】铁锈隐藏单位 | 悬浮基地固定状态 |  | `experimentalGunshipLanded` |  |
| 【类】铁锈隐藏单位 | 飞行机甲 | $8,000 | `mechFlyingTakeoff` |  |
| 【类】铁锈隐藏单位 | 飞机甲着陆状态 |  | `mechFlyingLanded` |  |
| 【类】铁锈隐藏单位 | 城墙 | $800 | `wall_v` |  |
| 【类】铁锈隐藏单位 | 补给站 | $800 | `supplyDepot` |  |
| 【类】铁锈隐藏单位 | 模块化蜘蛛 | $90,000 | `modularSpider` |  |
| 【类】铁锈隐藏单位 | 永恒之火 | $800 | `spreadingFire` |  |
| 【类】铁锈隐藏单位 | 信号烟 |  | `flare_10s` | 第一关空降移动炮塔的玩意儿 |
| 【类】铁锈隐藏单位 | 揭开迷雾 |  | `fogRevealer` | 注：在老版核弹落地时扩视野用，但现在仍有其它用途。 |
| 【类】铁锈隐藏单位 | 数据丢失 |  | `missing` | 当单位数据丢失时就会出现 |
| 【类】铁锈隐藏单位 | 区域标记 |  | `zoneMarker` | 注：一个白色的圈圈，这将是红圈的下一个缩圈阶段 |
| 【类】铁锈隐藏单位 | 伤害边界 |  | `damagingBorder` | 注：可以对所有在毒区外的单位造成伤害 |
| 【类】铁锈隐藏单位 | 沙盒建造者 |  | `editorOrBuilder` | 注：铁锈最强单位，没有之一！ |
| 【类】铁锈隐藏单位 | 树 |  | `tree` | 注：用于Items层 |
| 【类】铁锈隐藏单位 | 自定义坦克 |  | `custom_tank` |  |
| 【类】铁锈隐藏单位 | 阵营选择器 |  | `example_faction_picker` | 注：选择虫族或者人类，但是阵营选择器是被禁止加载的。 |
| 【类】铁锈隐藏单位 | 核弹发射器（老） |  | `nukeLaucher` | 注：仅可被远古核弹拦截器拦截 |
| 【类】铁锈隐藏单位 | 反核防御（老） |  | `antiNukeLaucher` | 注：用来拦截远古核弹发射器发射的核弹 |
| 【类】铁锈隐藏单位 | 水晶资源 |  | `crystalResource` | 注：占地与回收速度较之前不同，可以设定这个水晶的队伍，并且可以被直接攻击到。 |
| 【类】铁锈隐藏单位 | 队伍的伪装非单位 |  | `dummyNonUnitWithTeam` | 游戏作者专用的调试单位，回收有惊喜 |
| 【类】铁锈隐藏单位 | 迷雾清除 |  | `showFog` | Units层Items放置均有效 |
| 【类】模块 | 空模块 |  | `modularSpider_emptySlot` |  |
| 【类】模块 | 反核模块 |  | `modularSpider_antinuke` |  |
| 【类】模块 | 防空炮塔模块 |  | `modularSpider_antiair` |  |
| 【类】模块 | 防空炮塔模块T2 |  | `modularSpider_antiairT2` |  |
| 【类】模块 | 高射炮模块 |  | `modularSpider_antiairFlak` |  |
| 【类】模块 | 火炮模块 |  | `modularSpider_artillery` |  |
| 【类】模块 | 资源制造模块 |  | `modularSpider_fabricator` |  |
| 【类】模块 | 资源制造模块T2 |  | `modularSpider_fabricatorT2` |  |
| 【类】模块 | 机枪模块 |  | `modularSpider_gunturret` |  |
| 【类】模块 | 机枪模块T2 |  | `modularSpider_gunturretT2` |  |
| 【类】模块 | 激光防御模块 |  | `modularSpider_laserdefense` |  |
| 【类】模块 | 护盾增幅模块 |  | `modularSpider_shieldGen` |  |
| 【类】模块 | 等离子炮模块 |  | `modularSpider_smallgunturret` |  |
| 【类】模块 | 等离子炮模块T2 |  | `modularSpider_smallgunturretT2` |  |
| 【类】模块 | 闪电炮塔模块 |  | `modularSpider_lightning` |  |
| 【类】模块 | 速度增幅模块 |  | `modularSpider_speed` |  |
| 【类】模块 | 传送模块 |  | `modularSpider_blink` |  |

## 原版单位 ID 全清单（dex 内部与 1.15 外部）

| 单位 ID | 中文名 | 来源 |
| --- | --- | --- |
| `airFactory` | 空军工厂 | dex内部 |
| `airShip` | 航空母舰 | dex内部 |
| `amphibiousJet` | 水陆两用喷气式飞机 | dex内部 |
| `antiAirTurret` | 防空炮塔 | dex内部 |
| `antiAirTurretT2` | 防空炮塔T2 | dex内部 |
| `AntiNukeLaucher` | 反核发射塔 | dex内部 |
| `artillery` | 火炮 | dex内部 |
| `attackSubmarine` | 攻击潜艇 | dex内部 |
| `battleShip` | 战舰 | dex内部 |
| `editorOrBuilder` | 沙盒建造者 | dex内部 |
| `builder` | 建造者 | dex内部 |
| `builderShip` | 海上建造者 | dex内部 |
| `commandCenter` | 指挥中心 | dex内部 |
| `crystal_mid` | 中等水晶 | dex内部 |
| `crystalResource` | 水晶资源 | dex内部 |
| `damagingBorder` | 伤害边界 | dex内部 |
| `dropship` | 运输船 | dex内部 |
| `experimentalGunship` | 实验炮舰 | dex内部 |
| `experimentalGunshipLanded` | 实验炮舰陆地 | dex内部 |
| `experimentalHoverTank` | 实验悬浮坦克 | dex内部 |
| `experimentalLandFactory` | 实验性陆地工厂 | dex内部 |
| `experimentalTank` | 实验坦克 | dex内部 |
| `extractor` | 资源提取器 | dex内部 |
| `fabricator` | 工厂 | dex内部 |
| `fogRevealer` | 揭开迷雾 | dex内部 |
| `gunBoat` | 炮艇 | dex内部 |
| `gunShip` | 炮舰 | dex内部 |
| `heavyHoverTank` | 重型悬浮坦克 | dex内部 |
| `heavyTank` | 重型坦克 | dex内部 |
| `helicopter` | 直升机 | dex内部 |
| `hovercraft` | 气垫船 | dex内部 |
| `hoverTank` | 悬浮坦克 | dex内部 |
| `ladybug` | 瓢虫 | dex内部 |
| `landFactory` | 陆地工厂 | dex内部 |
| `laserDefence` | 激光防御 | dex内部 |
| `laserTank` | 激光坦克 | dex内部 |
| `mammothTank` | 猛犸坦克 | dex内部 |
| `mech_gun` | 基础机甲 | dex内部 |
| `mechFlyingLanded` | 飞行机甲着陆 | dex内部 |
| `megaTank` | 巨型坦克 | dex内部 |
| `missileShip` | 导弹船 | dex内部 |
| `missing` | 数据丢失 | dex内部 |
| `NukeLaucher` | 核弹发射井 | dex内部 |
| `repairbay` | 修复湾 | dex内部 |
| `seaFactory` | 海军工厂 | dex内部 |
| `spiderBot` | 蜘蛛机器人 | dex内部 |
| `spreadingFire` | 火势蔓延 | dex内部 |
| `supplyDepot` | 补给站 | dex内部 |
| `tank` | 坦克 | dex内部 |
| `tankDestroyer` | 坦克杀手 | dex内部 |
| `test_tank` | 试验坦克 | dex内部 |
| `tree` | 树 | dex内部 |
| `turret` | 炮塔 | dex内部 |
| `turret_artillery` | 炮塔火炮 | dex内部 |
| `turret_flamethrower` | 炮塔火焰喷射器 | dex内部 |
| `turretT2` | 转塔T2 | dex内部 |
| `turretT3` | 转塔T3 | dex内部 |
| `wall_v` | 墙壁v | dex内部 |
| `zoneMarker` | 区域标记 | dex内部 |
| `scout` | 侦察 | 1.15外部 |
| `robotCrabWater` | 机器人螃蟹水 | 1.15外部 |
| `robotCrab` | 机器人螃蟹 | 1.15外部 |
| `plasmaTank` | 等离子体罐 | 1.15外部 |
| `outpostT2` | 前哨站t2 | 1.15外部 |
| `outpostT1` | 前哨站t1 | 1.15外部 |
| `nukeLauncherC` | 核武器发射器c | 1.15外部 |
| `nautilusSubmarineSurface` | 鹦鹉螺号【水面】 | 1.15外部 |
| `nautilusSubmarineLand` | 鹦鹉螺号【陆地】 | 1.15外部 |
| `nautilusSubmarine` | 鹦鹉螺号 | 1.15外部 |
| `modularSpider_smallgunturretT2` | 模块化蜘蛛小炮塔t2 | 1.15外部 |
| `modularSpider_smallgunturret` | 模块化蜘蛛小型炮塔 | 1.15外部 |
| `modularSpider_shieldGen` | 模块化护盾发生器 | 1.15外部 |
| `modularSpider_nonEmpty` | 模块化蜘蛛非空 | 1.15外部 |
| `modularSpider_lightning` | 模块化蜘蛛闪电 | 1.15外部 |
| `modularSpider_laserdefense` | 模块化蜘蛛激光防御 | 1.15外部 |
| `modularSpider_gunturretT2` | 模块化蜘蛛火炮t2 | 1.15外部 |
| `modularSpider_gunturret` | 模块化火炮 | 1.15外部 |
| `modularSpider_fabricatorT2` | 模块化蜘蛛工厂t2 | 1.15外部 |
| `modularSpider_fabricator` | 模块化蜘蛛工厂 | 1.15外部 |
| `modularSpider_emptySlot` | 模块化蜘蛛空插槽 | 1.15外部 |
| `modularSpider_artillery` | 模块化蜘蛛式火炮 | 1.15外部 |
| `modularSpider_antinuke` | 模块化蜘蛛核弹 | 1.15外部 |
| `modularSpider_antiairT2` | 模块化蜘蛛防空t2 | 1.15外部 |
| `modularSpider_antiairFlak` | 模块化蜘蛛防空高射炮 | 1.15外部 |
| `modularSpider_antiair` | 模块化蜘蛛防空 | 1.15外部 |
| `modularSpider` | 模块化蜘蛛 | 1.15外部 |
| `missing` | 数据丢失 | 1.15外部 |
| `missileTank` | 导弹坦克 | 1.15外部 |
| `missileAirship` | 导弹飞艇 | 1.15外部 |
| `mechMissile` | 机械导弹 | 1.15外部 |
| `mechMinigun` | 机关枪 | 1.15外部 |
| `mechLightning` | 机械闪电 | 1.15外部 |
| `mechLaser` | 机械激光器 | 1.15外部 |
| `mechHeavyMissile` | 机械重型导弹 | 1.15外部 |
| `mechGun` | 机关枪 | 1.15外部 |
| `mechFlyingTakeoff` | 机械起飞 | 1.15外部 |
| `mechFlyingLanded` | 机械飞行着陆 | 1.15外部 |
| `mechFlame` | 机械火焰 | 1.15外部 |
| `mechFactoryT2` | 机械工厂t2 | 1.15外部 |
| `mechFactory` | 机械制造厂 | 1.15外部 |
| `mechEngineer` | 机械工程师 | 1.15外部 |
| `mechBunkerDeployed` | 机械掩体已部署 | 1.15外部 |
| `mechBunker` | 机械煤仓 | 1.15外部 |
| `mechArtillery` | 机关炮 | 1.15外部 |
| `lightSub` | 轻型潜艇 | 1.15外部 |
| `lightGunship` | 轻型武装直升机 | 1.15外部 |
| `laboratory` | 实验室 | 1.15外部 |
| `heavySub` | 重型潜艇 | 1.15外部 |
| `heavyMissileShip` | 重型导弹船 | 1.15外部 |
| `heavyInterceptor` | 重型拦截器 | 1.15外部 |
| `heavyBattleship` | 重型战列舰 | 1.15外部 |
| `heavyArtillery` | 重型火炮 | 1.15外部 |
| `flare_10s` | 火炬10s | 1.15外部 |
| `fireBee` | 火蜂 | 1.15外部 |
| `fabricatorT3` | 工厂t3 | 1.15外部 |
| `fabricatorT2` | 工厂t2 | 1.15外部 |
| `fabricatorT1` | 工厂t1 | 1.15外部 |
| `extractorT3_reinforced` | 提取器t3加固 | 1.15外部 |
| `extractorT3_overclocked` | 提取器t3超频 | 1.15外部 |
| `extractorT3` | 提取器t3 | 1.15外部 |
| `extractorT2` | 提取器t2 | 1.15外部 |
| `extractorT1` | 提取器t1 | 1.15外部 |
| `experimentalSpider` | 实验蜘蛛 | 1.15外部 |
| `experimentalGunshipLanded` | 实验武装直升机降落 | 1.15外部 |
| `experimentalGunship` | 实验武装直升机 | 1.15外部 |
| `experimentalDropship` | 实验空投船 | 1.15外部 |
| `experiementalCarrier` | 经验携带者 | 1.15外部 |
| `example_faction_picker` | 派系选择器示例 | 1.15外部 |
| `custom_tank` | 定制储罐 | 1.15外部 |
| `crystal_mid` | 中等水晶 | 1.15外部 |
| `creditsCrates` | 资金箱子 | 1.15外部 |
| `combatEngineer` | 战斗工程师 | 1.15外部 |
| `c_turret_t3_gun` | c炮塔t3炮 | 1.15外部 |
| `c_turret_t2_lightning` | c炮塔t2雷电 | 1.15外部 |
| `c_turret_t2_gun` | c炮塔t2炮 | 1.15外部 |
| `c_turret_t2_flame` | c炮塔t2火焰 | 1.15外部 |
| `c_turret_t2_artillery` | c炮塔t2火炮 | 1.15外部 |
| `c_turret_t1_lightning` | c炮塔t1闪电 | 1.15外部 |
| `c_turret_t1_artillery` | c炮塔t1火炮 | 1.15外部 |
| `c_turret_t1` | c炮塔t1 | 1.15外部 |
| `c_tank` | c坦克 | 1.15外部 |
| `c_mammothTank` | c巨型坦克 | 1.15外部 |
| `c_laserTank` | c激光槽 | 1.15外部 |
| `c_interceptor` | c拦截器 | 1.15外部 |
| `c_helicopter` | c直升机 | 1.15外部 |
| `c_experimentalTank` | c实验槽 | 1.15外部 |
| `c_artillery` | c火炮 | 1.15外部 |
| `c_antiAirTurretT3` | c防空炮塔t3 | 1.15外部 |
| `c_antiAirTurretT2` | c防空炮塔t2 | 1.15外部 |
| `c_antiAirTurret` | c防空炮塔 | 1.15外部 |
| `c_amphibiousJet_underwater` | c水下两栖喷气式飞机 | 1.15外部 |
| `c_amphibiousJet_transition` | c水陆两栖喷气式飞机过渡 | 1.15外部 |
| `c_amphibiousJet` | c水陆两用喷气式飞机 | 1.15外部 |
| `bugWasp` | 昆虫黄蜂 | 1.15外部 |
| `bugTurret` | 窃听器炮塔 | 1.15外部 |
| `bugSpore` | 昆虫孢子 | 1.15外部 |
| `bugRangedT2` | 远程虫子t2 | 1.15外部 |
| `bugRanged` | 远程虫子 | 1.15外部 |
| `bugPickup` | 运输虫 | 1.15外部 |
| `bugNest` | 虫巢 | 1.15外部 |
| `bugMeleeT31` | 虫子近战t31 | 1.15外部 |
| `bugMeleeSmall` | 小虫子近战 | 1.15外部 |
| `bugMeleeLarge` | 虫子近战大型 | 1.15外部 |
| `bugMelee` | 虫族混战 | 1.15外部 |
| `bugGeneratorT2` | 虫子生成器t2 | 1.15外部 |
| `bugGeneratorNT2` | 虫子生成器nt2 | 1.15外部 |
| `bugGeneratorN` | 虫子生成器n | 1.15外部 |
| `bugGenerator` | 虫子生成器 | 1.15外部 |
| `bugFly` | 飞行建造虫 | 1.15外部 |
| `bugExtractorT2` | 虫族资源提取器t2 | 1.15外部 |
| `bugExtractor` | 虫族资源提取器 | 1.15外部 |
| `bugBee` | 自爆虫 | 1.15外部 |
| `bomber` | 轰炸机 | 1.15外部 |
| `antiNukeLauncherC` | 反核发射器c | 1.15外部 |
| `antiAirTurretFlak` | 防空炮塔高射炮 | 1.15外部 |
| `aaBeamGunship_afterburn` | AA炮舰喷射 | 1.15外部 |
| `aaBeamGunship` | 防空AA炮舰 | 1.15外部 |

## drawable 文件夹素材清单（代码不可直接引用）

> 不可用但是drawable文件夹里存在的图像素材

| 文件名 | 中文说明 | 文件类型 |
| --- | --- | --- |
| `air_factory.png` | 空军工厂图 | PNG |
| `air_factory_t2_dead.png` | 空军工厂T2死亡图 | PNG |
| `amphibious_jet_p2.png` | 两栖喷气机左臂图 | PNG |
| `amphibious_jet_p1.png` | 两栖喷气机右臂图 | PNG |
| `amphibious_jet_dead.png` | 两栖喷气机死亡图 | PNG |
| `amphibious_jet_shadow.png` | 两栖喷气机阴影图 | PNG |
| `amphibious_jet.png` | 两栖喷气机图 | PNG |
| `anti_air_top.png` | 防空炮塔跑塔图 | PNG |
| `antinuke_launcher.png` | 反核发射器图 | PNG |
| `antinuke_launcher_dead.png` | 反核发射器死亡图 | PNG |
| `artillery1_dead.png` | 自行火炮1死亡图 | PNG |
| `attack_submarine_dead.png` | 潜水艇死亡图 | PNG |
| `base_dead.png` | 指挥中心死亡图 | PNG |
| `battle_ship_t2.png` | 战列舰T2图 | PNG |
| `battle_ship_turret.png` | 战列舰炮塔图 | PNG |
| `battle_ship2_turret.png` | 战列舰2炮塔图 | PNG |
| `btn_black.9.png` | 黑色按钮9图 | PNG |
| `btn_dropdown_pressed.9.png` | 被按下的下拉列表按钮9图 | PNG |
| `btn_red.9.png` | 红色按钮9图 | PNG |
| `builder_dead.png` | 建造者死亡图 | PNG |
| `builder_ship_dead.png` | 战列舰死亡图 | PNG |
| `air_factory_dead.png` | 空军工厂死亡图 | PNG |
| `anti_air_top_flakgun.png` | 火炮T2炮塔图 | PNG |
| `artillery2.png` | 自行火炮2图 | PNG |
| `back.png` | 返回图 | PNG |
| `base.png` | 指挥中心图(共4帧) | PNG |
| `base_no_front.png` | 无正面指挥中心图(共4帧) | PNG |
| `battle_ship_t2_dead.png` | 战列舰T2死亡图 | PNG |
| `battle_ship2.png` | 战列舰2图 | PNG |
| `blood_mark.png` | 血印图(共4帧) | PNG |
| `btn_dropdown_selected.9.png` | 降级选择按钮9图 | PNG |
| `builder.png` | 建造者图 | PNG |
| `builder_decharge.png` | 建造者回收效果图 | PNG |
| `builder_ship_turret.png` | 建造者船炮塔图 | PNG |
| `air_factory_t2.png` | 空军工厂T2图 | PNG |
| `anti_air_top_l2.png` | 防空导弹T2炮塔图 | PNG |
| `artillery1.png` | 自行火炮1图 | PNG |
| `attack_submarine.png` | 潜水艇图 | PNG |
| `back_circle.png` | 返回圈图 | PNG |
| `base_back.png` | 指挥中心背景图 | PNG |
| `battle_ship_experimental.png` | 实验级战列舰图 | PNG |
| `battle_ship_t2_turret.png` | 战列舰T2炮塔图 | PNG |
| `battle_ship2_dead.png` | 战列舰2死亡图 | PNG |
| `btn_dropdown_normal.9.png` | 下拉列表按钮9普通图 | PNG |
| `btn_orange.9.png` | 橙色按钮9图 | PNG |
| `builder_charge.png` | 建造者维修(建造)效果图 | PNG |
| `builder_ship.png` | 建造船图 | PNG |
| `button_add.png` | 添加按钮图 | PNG |
| `button_more.png` | 更多按钮图 | PNG |
| `button_no.png` | 否定按钮图 | PNG |
| `button_subtract.png` | 减少按钮图 | PNG |
| `button_yes.png` | 是的按钮图 | PNG |
| `crystal.png` | 水晶图 | PNG |
| `dropship.png` | 运输机图 | PNG |
| `dropship_dead.png` | 运输机死亡图 | PNG |
| `dropship_shadow.png` | 运输机阴影图 | PNG |
| `error.png` | 错误图 | PNG |
| `error_general.png` | 错误图 | PNG |
| `error_missingmap.png` | 地图图标错误图 | PNG |
| `error_outmem.png` | 输出内存错误图 | PNG |
| `error_toolargethumb.png` | 地图图标过大图 | PNG |
| `experimental_hovertank.png` | 实验型悬浮坦克图 | PNG |
| `experimental_hovertank_dead.png` | 实验型悬浮坦克死亡图 | PNG |
| `experimental_hovertank_shield.png` | 实验型悬浮坦克护盾图 | PNG |
| `experimental_hovertank_turret.png` | 实验型悬浮坦克炮塔图 | PNG |
| `experimental_tank.png` | 实验型坦克图 | PNG |
| `experimental_tank_dead.png` | 实验型坦克死亡图 | PNG |
| `experimental_tank_turret.png` | 实验型坦克炮塔图 | PNG |
| `experimental_unit_factory_base.png` | 实验工厂图 | PNG |
| `experimental_unit_factory_dead.png` | 实验工厂死亡图 | PNG |
| `experimental_unit_factory_front.png` | 实验工厂工厂框架图 | PNG |
| `extractor.png` | 资源提取仪图(共4帧) | PNG |
| `extractor_back.png` | 资源提取仪背景图 | PNG |
| `extractor_dead.png` | 资源提取仪死亡图 | PNG |
| `extractor_t2.png` | 资源提取仪T2图(共4帧) | PNG |
| `extractor_t3.png` | 资源提取仪T3图(共4帧) | PNG |
| `fast.png` | 快进图 | PNG |
| `flame_large.png` | 大开火动画图(共4帧) | PNG |
| `fog_dithering.png` | 迷雾发散图(共4帧) | PNG |
| `fog_smooth.png` | 迷雾平滑图(16帧可用,共18帧) | PNG |
| `gun_boat.png` | 机枪艇图 | PNG |
| `gun_boat_dead.png` | 机枪艇死亡图 | PNG |
| `gunship.png` | 武装直升机图 | PNG |
| `gunship_dead.png` | 武装直升机死亡图 | PNG |
| `gunship_shadow.png` | 武装直升机阴影图 | PNG |
| `heavy_hover_tank.png` | 重型气垫坦克图 | PNG |
| `heavy_hover_tank_dead.png` | 重型气垫坦克死亡图 | PNG |
| `heavy_hover_tank_shadow.png` | 重型气垫坦克阴影图 | PNG |
| `heavy_tank.png` | 重型坦克图 | PNG |
| `heavy_tank_dead.png` | 重型坦克死亡图 | PNG |
| `heavy_tank_turret.png` | 重型坦克炮塔图 | PNG |
| `helicopter.png` | 直升机图 | PNG |
| `helicopter_blades.png` | 直升机螺旋桨图 | PNG |
| `helicopter_dead.png` | 直升机死亡图 | PNG |
| `helicopter_shadow.png` | 直升机炮塔图 | PNG |
| `helicopter_shadow_blades.png` | 直升机螺旋桨阴影图 | PNG |
| `help1.png` | 帮助1图 | PNG |
| `help2.png` | 帮助2图 | PNG |
| `help3.png` | 帮助3图 | PNG |
| `help4.png` | 帮助4图 | PNG |
| `hover_tank.png` | 悬浮坦克图 | PNG |
| `hover_tank_dead.png` | 悬浮坦克死亡图 | PNG |
| `hover,_tank_shadow.png` | 悬浮坦克阴影图 | PNG |
| `hovercraft.png` | 登陆艇图 | PNG |
| `hovercraft_dead.png` | 登陆艇死亡图 | PNG |
| `hovercraft_shadow.png` | 登陆艇阴影图 | PNG |
| `icon.png` | 图标图 | PNG |
| `icon_back_round.png` | 圆角图标背景图 | PNG |
| `icon_rally.png` | 集结图标图 | PNG |
| `icon_save.png` | 保存图标图 | PNG |
| `icon_search.png` | 搜索图标图 | PNG |
| `icon_upgrade.png` | 升级图标图 | PNG |
| `icon_window.png` | 电脑图标图 | PNG |
| `icon_window16.png` | 电脑图标16图(长宽16像素) | PNG |
| `icon_window24.png` | 电脑图标24图(长宽24像素) | PNG |
| `icon_window128.png` | 电脑图标128图(长宽128像素) | PNG |
| `icon2.png` | 图标2图 | PNG |
| `ladybug.png` | 瓢虫图 | PNG |
| `land_factory.png` | 陆军工厂图 | PNG |
| `land_factory_back.png` | 陆军工厂背景图 | PNG |
| `land_factory_dead.png` | 陆军工厂死亡图 | PNG |
| `land_factory_front.png` | 陆军工厂工厂框架图 | PNG |
| `land_factory_front_t2.png` | 陆军工厂T2工厂框架图 | PNG |
| `large_gunship.png` | 大型武装直升机图 | PNG |
| `large_gunship_shadow.png` | 大型武装直升机阴影图 | PNG |
| `laser_defence.png` | 激光拦截仪图(共2帧) | PNG |
| `laser_defence_dead.png` | 激光拦截仪死亡图 | PNG |
| `laser_defence_t2.png` | 激光拦截仪T2图(共2帧) | PNG |
| `laser_tank_base.png` | 激光坦克主体图 | PNG |
| `laser_tank_charge.png` | 激光坦克充能闪光图 | PNG |
| `laser_tank_dead.png` | 激光坦克死亡图 | PNG |
| `laser_tank_turrent.png` | 激光坦克炮塔图 | PNG |
| `lighting_charge.png` | 充能闪光图 | PNG |
| `lock_icon_menu.png` | 彩蛋锁定图标图 | PNG |
| `logo.png` | 标志图 | PNG |
| `mammoth_tank.png` | 猛犸坦克图 | PNG |
| `mammoth_tank_dead.png` | 猛犸坦克死亡图 | PNG |
| `mammoth_tank_turret.png` | 猛犸坦克炮塔图 | PNG |
| `mega_tank.png` | 巨型坦克图 | PNG |
| `mega_tank_dead.png` | 巨型坦克死亡图 | PNG |
| `mega_tank_turret.png` | 巨型坦克炮塔图 | PNG |
| `menu.png` | 菜单按钮图 | PNG |
| `metal.png` | 金属背景图 | PNG |
| `metal_dark.png` | 暗金属背景图 | PNG |
| `noise.png` | 云彩阴影图 | PNG |
| `noise3.png` | 云彩阴影3图 | PNG |
| `nuke_launcher.png` | 核弹发射器图 | PNG |
| `nuke_launcher_dead.png` | 核弹发射器死亡图 | PNG |
| `nuke_launcher2.png` | 核弹发射器2图 | PNG |
| `palm_leaves.png` | 棕榈叶图(共3帧) | PNG |
| `palm_tree.png` | 棕榈树图(共5帧) | PNG |
| `pause.png` | 设置图 | PNG |
| `pointer.png` | 鼠标图 | PNG |
| `power.png` | 资源制造仪图(共3帧) | PNG |
| `power_dead.png` | 资源制造仪死亡图 | PNG |
| `power_t2.png` | 资源制造仪T2图(共3帧) | PNG |
| `power_t3.png` | 资源制造仪T3图(共3帧) | PNG |
| `projectiles_large.png` | 大抛射体图集(3帧可用,共4帧) | PNG |
| `queenbug.png` | 虫后图 | PNG |
| `repair_bay.png` | 修复湾图 | PNG |
| `repair_bay_dead.png` | 修复湾死亡图 | PNG |
| `replay_leaderboard.png` | 重播排行榜图 | PNG |
| `replay_pause.png` | 重播暂停图 | PNG |
| `rounded_dark_box.png` | 暗色圆角盒子图 | PNG |
| `rounded_dark_box_titled.png` | 暗色圆角盒子图标图 | PNG |
| `rounded_glow_button.png` | 圆角发光按钮图 | PNG |
| `rounded_glow_highlight_button.png` | 圆角发光高亮按钮图 | PNG |
| `rounded_green.png` | 绿色圆角图 | PNG |
| `rounded_shadow.png` | 圆角阴影图 | PNG |
| `rounded_white_button.png` | 圆角白色按钮图 | PNG |
| `scorch_mark.png` | 爆炸焦痕图(共4帧) | PNG |
| `scorch_mark_nuke.png` | 核弹爆炸焦痕图 | PNG |
| `scout_ship.png` | 导弹舰图 | PNG |
| `scout_ship_dead.png` | 导弹舰死亡图 | PNG |
| `sea_factory.png` | 海军工厂图 | PNG |
| `sea_factory_dead.png` | 海军工厂死亡图 | PNG |
| `sea_factory_t2.png` | T2海军工厂图 | PNG |
| `shield_mid.png` | 通用护盾图 | PNG |
| `ship.png` | 拦截机图 | PNG |
| `ship_dead.png` | 拦截机死亡图 | PNG |
| `ship_scout_turret.png` | 机枪炮塔T1炮塔图 | PNG |
| `ship_shadow.png` | 船阴影图 | PNG |
| `shockwave2.png` | 冲击波2图 | PNG |
| `small_trees.png` | 小树图(共5帧) | PNG |
| `smoke_black_small.png` | 小型黑烟图(共2帧) | PNG |
| `smoke_white.png` | 白烟图(共2帧) | PNG |
| `stats_button_armyvalue.png` | 统计单位数量按钮图 | PNG |
| `stats_button_buildingvalue.png` | 统计建筑数量按钮图 | PNG |
| `stats_button_income.png` | 统计资金收入按钮图 | PNG |
| `stats_button_info.png` | 统计信息按钮图 | PNG |
| `stats_button_totalvalue.png` | 统计总值按钮图 | PNG |
| `stats_toggle_relative.png` | 统计信息相对切换图 | PNG |
| `stats_toggle_teams.png` | 统计切换队伍图 | PNG |
| `supply_depot.png` | 补给站图 | PNG |
| `supply_depot_dead.png` | 补给站死亡图 | PNG |
| `supply_depot_t2.png` | t2补给站图 | PNG |
| `tank1.png` | 坦克1图 | PNG |
| `tank1_dead.png` | 坦克1死亡图 | PNG |
| `tank1_turret.png` | 坦克1炮塔图 | PNG |
| `tank2.png` | 坦克2图 | PNG |
| `tank2_dead.png` | 坦克2死亡图 | PNG |
| `tank2_shadow.png` | 坦克2阴影图 | PNG |
| `tank2_turret.png` | 坦克2炮塔图 | PNG |
| `temp_workaround_bug_image.png` | 旧版小坦炮塔图 | PNG |
| `title.png` | 游戏图标图 | PNG |
| `touch_indicator.png` | 触摸指示图 | PNG |
| `trees.png` | 树图(15帧可用,大约20帧) | PNG |
| `trees_snow.png` | 雪地树图(15帧可用,大约20帧) | PNG |
| `turret_base.png` | 炮塔主体图 | PNG |
| `turret_base_dead.png` | 炮塔主体死亡图 | PNG |
| `turret_top.png` | 顶层炮塔图 | PNG |
| `turret_top_artillery.png` | 火炮炮塔图 | PNG |
| `turret_top_flame.png` | 炮塔开火闪光图 | PNG |
| `turret_top_l2.png` | 机枪炮塔炮塔L2图 | PNG |
| `turret_top_l3.png` | 机枪炮塔炮塔L3图 | PNG |
| `unit_icon_air.png` | 空军单位地图缩放图标图 | PNG |
| `unit_icon_builder.png` | 建造者地图缩放图标图 | PNG |
| `unit_icon_building.png` | 建筑地图缩放图标图 | PNG |
| `unit_icon_building_air_turrent.png` | 空中建筑建造中地图缩放图标图 | PNG |
| `unit_icon_building_turrent.png` | 建筑建造中地图缩放图标图 | PNG |
| `unit_icon_hover.png` | 两栖单位地图缩放图标图 | PNG |
| `unit_icon_land.png` | 陆军单位地图缩放图标图 | PNG |
| `unit_icon_land_exp.png` | 实验单位地图缩放图标图 | PNG |
| `unit_icon_underwater.png` | 水下单位地图缩放图标图 | PNG |
| `unit_icon_water.png` | 海军单位地图缩放图标图 | PNG |
| `wall_b.png` | 墙B图 | PNG |
| `wall_h.png` | 墙H图 | PNG |
| `wall_v.png` | 墙V图 | PNG |
| `water_layer1.png` | 水层1图 | PNG |
| `water_layer2.png` | 水层2图 | PNG |
| `zoom_button.png` | 地图缩放范围按钮图 | PNG |
| `water_cloud.jpg` | 水云图 | JPG图像文件 |
| `backrepeat.xml` | 后中继器 | XML文件 |
| `btn_dropdown.xml` | 按钮下拉 | XML文件 |
| `border_shadow.xml` | 边框阴影 | XML文件 |
| `cell_shape.xml` | 单元格形状 | XML文件 |
| `custombutton.xml` | 自定义按钮 | XML文件 |
| `icon_round.xml` | 周边图标 | XML文件 |
| `rounded_border.xml` | 角边框 | XML文件 |

