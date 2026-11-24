# 项目规约（AGENTS.md · 生成轮模板 · ch11 first-battle）

## 项目目标
按本目录 docs/superpowers/specs/2026-11-19-settlement-audit-cardbattle-design.md 的设计裁定与 .harness/stack.json 的 L4 门条款，实现八个纯逻辑模块 scripts/core/rng.gd（通道化种子随机流）、scripts/core/cards.gd（卡表加载+效果断言拒载）、scripts/core/turn_machine.gd（回合状态机：流转表+查表门卫）、scripts/core/effects.gd（效果解释器）、scripts/core/ledger.gd（账本）、scripts/core/battle.gd（战斗引擎：唯一改状态入口）、scripts/core/auditor.gd（审计器：独立重放逐笔对账）、scripts/core/opponent.gd（对手接口+JSON 策略），并让 headless 全量测试套件 ALL PASS。结算审计即对战：每一笔数值变动有编号账本条目，局末审计器从原始输入重算全等是成绩入档的唯一前置。八模块实现位起点是判红模板，由你从零重写。

## 状态机与结算规约（条款自书第 11 章 11.1/11.2/11.3 归纳，以 spec 设计文档裁定为准）
- 回合状态机（11.1）：状态+事件+流转三元组；合法流转表是规约本体——四相位 TURN_START/MAIN/TURN_END/GAME_OVER，仅 MAIN 接受 play_card/attack/end_turn 三事件，其余相位事件单为空；门卫按表判定，表上未列的相位/事件一律拒绝，拒绝原因逐字固定（「%s 不接受事件 %s」）；流转表只读（对外返回深拷贝）。
- 效果即断言（11.2）：卡表纯数据 JSON（id/name/cost/text/effects 五键），效果五类 damage/heal/gain_shield/buff_attack/draw（draw 不带目标，其余四类带）；效果解释器对状态做纯变换并逐条落账：damage 直打敌方英雄、有盾先拆盾余量透传 hp（两条 formula 同名）、heal 上限钳 30、buff_attack 永久加攻、draw 是牌面移动不落账（牌库空记 pending_loser，同卡后续效果照常结算）。
- 账本 schema（11.3）：条目键集固定十个（seq/turn/actor/event/card/field/target/before/after/formula），账本 append-only、seq 由账本分配；链连续性按 (target,field) 分键检查——同键相邻条目 after→before 全等；回合计费的 refill 条目必须记真实前值（本侧能量现值），记 0 即断链。
- 数值结算审计（11.3）：审计器对局末独立重放整局——影子局由 battle.start(同 deck/seed/card_table) 重建、逐条消费 action_log 演进，不复用运行时 state/ledger 对象（独立性来自分开的演进，非重写规则）；对账四路有序报首错即返：①链断（chain-break）②共同前缀段逐 seq 全键全等（entry-divergence）③任一侧多出条目双向皆红（tail-extra）④终局全等——双方英雄 hp/shield/atk/energy 四字段终值从账本推导、winner 走 runtime_winner 入参比对（final-state）；返回 {ok, first_mismatch:{seq,kind,expected,actual}}；审计纯读取，不改任何入参。
- 战斗引擎单口子（11.4）：一切状态变动只走 battle.apply_action；拒绝时 state/ledger/action_log 三件全不动（所有检查先于一切突变）；出牌链次序：查手牌 → 验能量 → 扣费落账（cost 条目 + 能量实际扣减）→ 移出手牌 → 效果结算；终判口径唯一收敛在 _judge（pending_loser 优先、hp 兜底、双方同亡 ⇒ draw）。

## 技术栈与版本
Godot 4.7-stable（版本串 official.5b4e0cb0f，唯一口径 = 仓根 version-lock.json，2026-11-20 冻结）+ GDScript 4.x 语法（勿 `is not` 等 3.x 残留）；零三方依赖（不引入 GUT）；headless 自建测试 runner。基准头=RefCounted 纯逻辑模块，`--script` 模式下按路径 load()/preload()（class_name 全局注册不可靠）；RNG 用自写种子化 mulberry32 按通道分流（spec 约束）。

## 目录与命名约定
实现写在 scripts/core/ 的八个模块位（judge 只认这些路径与既有接口面）；tests/ 下 14 个判定/基建文件只读；data/ 三目录与 scripts/ 六个给定脚本（main/battle_view/menu_view/result_view/scorebook/file_storage）是给定件只读；不要另建目录存放产物与日志；过程件进 _work/（已存在，勿删）。

## 红线（禁止事项）
- 不改 tests/ 下任何文件
- 不改给定件：data/ 三目录（卡表/牌组/对手策略）、scripts/ 六个给定脚本、project.godot、icon.svg、fonts/、scenes/main.tscn
- 不改 docs/superpowers/specs/ 设计文档与 .harness/stack.json
- 不新增依赖、不引 GUT、不动 version-lock.json
- 任何 HP/攻击/护甲变动禁绕过账本直接改战斗状态（spec 反目标）
- 未记录种子的随机数禁进结算（洗牌必须走局面种子派生通道 RNG，可重放）
- 审计器与结算引擎禁共享可变状态（审计器必须从原始输入纯函数重建，否则是自证清白）
- 不用 TODO / pass / ... 占位代码

## 验收标准
1. `Godot_v4.7-stable_win64_console.exe --headless --path . --import` 通过（构建/资源导入）
2. `Godot_v4.7-stable_win64_console.exe --headless --path . --script res://tests/test_runner.gd` 退出码 0 且输出含 ALL PASS（12 套件 629 checks 全绿；exit code 唯一真相 + ALL PASS 双断言，CI 同款）
交付前逐条自查流转表查表门卫、出牌链次序（扣费落账在效果结算之前）、账本链连续性（refill 记真前值）、审计四路对账次序、终判唯一口径，并在最终回复中说明每条结果。
