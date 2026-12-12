# harness-cardbattle

[English](README.md) | [简体中文](README.zh-CN.md) | 繁體中文 | [日本語](README.ja.md)

書《Harness 工程：Codex 智慧遊戲開發入門》（xr-know-022）配套倉——Godot 卡牌對戰遊戲（結算審計即對戰）。

| 欄位 | 值 |
|---|---|
| 繫結章節 | ch11 卡牌對戰 / ch15 策略 AI 對手（v2） |
| 技術棧 | GDScript（Godot 4.7，釘 `version-lock.json`）+ JSON 卡牌契約 |
| 狀態 | 已實現（2026-11-19；11 套件 610 checks 全綠；web-only 五件套照 jumper 形狀落 5311） |

## 玩法

選一副牌組（aggro / control / midrange）與一種 AI 對手策略（激進型 / 貪婪型）開局。雙方英雄各 30 生命，每回合手牌補滿、費用隨回合增長；打出 `data/cards/core_set.json` 契約卡（傷害 / 治療 / 護盾 / 增攻 / 抽牌五類效果）累積優勢，英雄攻擊時按當前攻擊力互毆，先歸零者負。全域性隨機流種子化，同種子同操作必同局。

## 特色：結算審計即對戰

每一手牌的每一步結算（抽牌 / 結算效果 / 掉血 / 死亡 / 回合推進）都記入對局賬本；終局時審計器從零獨立重放整局對賬——賬本對不上（無論哪個環節被篡改）則該局成績無效、審計 `ok=false`。**結果只有在對賬透過時才算數**，成績冊（user:// 瀏覽器側儲存）只收審計透過的勝局。

## 本地測試

```bash
"D:/qiand-life/3-resources/8-ego/software/godot/Godot_v4.7-stable_win64_console.exe" --headless --path . --script res://tests/test_runner.gd
```

## 部署

web-only 變體（tag push → Godot headless 匯出靜態產物 → nginx:alpine 容器），五件套照 harness-jumper 形狀，埠 5311 / `https://hcardbattle.xiangru.uk`，細節見 `deploy/harness-cardbattle.sh` 與 `.github/workflows/ci.yml`。

工程紀律見 [CLAUDE.md](CLAUDE.md)。

## 配套書籍及章節對映

> 同一案例倉後續接入其他書籍時，在此節下新增書籍小節。

### 書一《Harness 工程：Codex 智慧遊戲開發入門》

- 書稿定位：xr-know-022，第 11、15、17 章正文程式碼塊掛本倉 `source=` 錨點
- 配套版本：`v0.1.5-20261120`（registry 凍結 tag，程式碼以此為準）

| 章 | 章題 | 對應原始檔 |
| :--- | :--- | :--- |
| 11 | 卡牌對戰 | `scripts/menu_view.gd` + `scripts/battle_view.gd` + `scripts/core/battle.gd` + `scripts/core/cards.gd` + `scripts/core/effects.gd` + `scripts/core/ledger.gd` + `scripts/core/turn_machine.gd` + `scripts/core/rng.gd` + `scripts/result_view.gd` + `scripts/scorebook.gd` + `scripts/file_storage.gd` |
| 15 | 策略 AI 對手 | `scripts/menu_view.gd` + `scripts/core/opponent.gd` + `scripts/core/auditor.gd` + `scripts/result_view.gd` |
| 17 | 綜合專案 | `scripts/core/opponent.gd` + `scripts/core/auditor.gd` |

