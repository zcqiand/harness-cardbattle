# ch11 闭环工程（first-battle）

书 xr-know-022 第 11 章《卡牌对战》的实测工程：读者亲手跑通 回合规约→效果断言→结算审计 全闭环。被测对象 = 八个纯逻辑模块 `scripts/core/{rng,cards,turn_machine,effects,ledger,battle,auditor,opponent}.gd`（tag 面 @impl 标记件全在其中；给定基建件 = 六个视图/基建脚本 + `data/` 三目录（卡表/牌组/对手策略）+ tests/ 全套判定件，冻结只读；引擎与版本 = Godot 4.7-stable（official.5b4e0cb0f），唯一口径 = 仓根 `version-lock.json`，仓侧冻结 tag `v0.1.5-20261120`）。

## 目录

```
first-battle/
├── README.md                    本文件
├── run_closedloop.py            闭环生成轮 runner（沿第 10/9/8/7/6 章同一条链，语义零新增；
│                                build/judge 用 Godot 工具链，差异五处见文件头 docstring）
├── spec/AGENTS.round.md         生成轮 AGENTS.md 模板（五节骨架与第 5-10 章一致；
│                                条款自正文 11.1/11.2/11.3 归纳，无发明规则）
│                                ※ 本章无 rule-contract.md：规则契约角色由 tag 面
│                                docs/superpowers/specs/2026-11-19-settlement-audit-
│                                cardbattle-design.md + .harness/stack.json（L4 门条款）扮演
├── judge/                       判定件全套 = tests/ 14 文件 冻结 tag 逐字拷贝
│                                （headless test_runner.gd 全量发现，12 套件 629 checks）
├── fixture/                     八模块手写达标实现（= 冻结 tag 逐字拷贝，判绿自测专用）
├── template-min/                判红自测模板（可构建；改坏点两处带「判红改坏点·勿学」注释，
│                                注释只述位置不述正确写法——battle.gd 出牌链扣费落账挪位、
│                                auditor.gd 逐条对账比较面削窄；其余六件 tag 逐字）
├── impl/                        被测模块运行槽位（生成轮产出落这里）
├── evidence/                    生成轮回执（run-rN.json）
└── _work/selftest/              判红绿两向自测回执 + 仓根清障句验证证据
```

## judge 冻结契约

`judge/` 全套是冻结 tag `v0.1.5-20261120` 的 `tests/` **逐字拷贝**（字节级 sha1 验真），实验冻结件，被测方不得修改。生成轮工作目录把它们拷到 `tests/` 同位，headless `test_runner.gd` 自动发现全量执行（= `.harness/stack.json` L4 门 cmd 逐字：exit code 唯一真相 + ALL PASS 输出面双断言）。

## 三级判定映射（judge 换 Godot 输出面，口径与 ch6-ch10 同源）

1. ①构建/渲染：`--headless --import` 通过 且 无「测试脚本加载失败」行
2. ②接口/结构：12 套件全收集且每套件 checks>0 且总账=629（总账哨兵，防部分 checks 假绿）
3. ③行为断言：judge exit 0 且输出含 ALL PASS 且无 FAIL 行；轮次通过 = ③全绿

classify 口径与第 6/7/8/9/10 章同源：③全绿=通过；套件收集失败=②接口/结构不匹配；import 失败=①；其余=③未全绿。

## 清单11-10 回归跑法（仓内唯一入口的发现范围）

本章工程开在仓的 lab/ch11/ 下：回归以仓内测试入口 `res://tests/test_runner.gd` 的发现范围为准（只扫 `res://tests/`，lab 过程件不进回归计数）。仓根裸跑形态已在 `_work/rootcheck/` 留证（lab 在场时全量回归结果与 lab 缺席时一致）。

## 先红后绿两向自测（dry-run，零 codex，回执在 _work/selftest/）

```
# 判红向：template-min（扣费落账挪位+对账比较面削窄的判红模板）入槽 → build 过、按条款逐条转红
python run_closedloop.py -n 1 --dry-run
# 判绿向：fixture（冻结达标实现）入槽 → build 过、629 checks 全绿
# （绿向由 _work/selftest/ 内自测脚本组装独立轮目录实测，不走 runner 起点模板位）
```
