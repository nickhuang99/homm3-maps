# 2026-12-19 随机地图「监狱英雄」强化版（3 张副本）

- 原件（未改，md5 101ab133dd10028432cab31835bb2170）：`/home/nick/workspace/h3m-i18n/agentA-workspace/2026-12-18-cjk/rmg/rmg-8p-01.h3m`
  （seed 1797538660, Template 8SM0f, 72x72, 8 人类, 8 个监狱）
- 副本目录（本目录）与交付目录 `/home/nick/diabloforum/maps/2026-12-19/`：
  | 文件 | 变体 | 字节 | md5 | 主要强化 |
  |---|---|---|---|---|
  | prison-hero-A-super-troops.h3m | A 超级兵 | 28358 | 485f841616d5b7fd588ffe0e7a21a4e6 | 7 队顶级兵种各 1000（Archangel/BlackDragon/GoldDragon/Titan/ArchDevil/Phoenix/GhostDragon） |
  | prison-hero-B-super-level.h3m | B 超级等级 | 28337 | 6db08434a047b2a9c28e4d229974b8e9 | 经验 1,500,000（Level 36） |
  | prison-hero-C-super-artifacts.h3m | C 超级宝物 | 28417 | e17c071747e7902c4b5dc92f96910528 | 装备 14 件 + 背包 12 件（含 Angelic Alliance、Armor of the Damned、Cloak of the Undead King、Sword of Judgement、Helm of Heavenly Enlightenment、Cornucopia、Ring of the Magi、Wizards Well、Admirals Hat、Boots of Polarity 等） |

## 改动内容（只改了一个监狱对象的 properties，坐标未动）

目标对象：surface 层离地图中心最近的监狱，坐标 **(46, 31 → 46,30, z=0)**（objects[1257]，ObjectClass 62 PRISON，template_idx 407，absod_id 467）。
三个副本共同强化（三选一组合，逐条对应操作员要求 2）：
- `name`（英雄名）：原无 → `The Archangel Warlord` / `The Ancient Warlord` / `The Relic Warlord`
- `experience`：原 `5000`（Level 5）→ A `200000`（Level 24）/ B `1500000`（Level 36）/ C `500000`（Level 30）
- `primary_skills`：原无 → `attack/defense/spell_power/knowledge = 30/30/30/30`
- `secondary_skills`：原无 → 8 项专家（Wisdom 7, EarthMagic 17, AirMagic 15, WaterMagic 16, FireMagic 14, Offense 22, Armorer 23, Logistics 2，level 3）
- `creatures`：原无 → A：7 队各 1000（见上表）；B/C：7 队各 300
- `biography`：原无 → 一句话说明
- `artifacts`：仅 C 有（装备/背包见上表）；A/B 无
- `basic_info.name`：`Random Map` → 各自标题（便于 SINGLE SCENARIO 列表辨认）
- `basic_info.description`：原随机图描述后追加 ` | ENHANCED: ...`（ASCII）
- **未改**：coordinates、template_idx、其余 1772 个 objects、tiles、players 等。

## 验证（build_variants.py → build-report.json）
- h3mtxt md5 = 4a77b5dc58bd9d33d338c6deff85716e（正确二进制）
- 每个副本均通过：h3mtxt 回读 rc=0；回读 JSON 中 8 个字段与预期逐一相等；坐标/template_idx 未变；`only_target_object_changed=true`（与原件逐对象比对，仅 objects[1257] 变化）；再次导出→重编码 payload 逐字节相等。
- 原件 md5 修改前后一致 101ab133dd10028432cab31835bb2170（未动）。

## 隔离 prefix 游戏加载实测（gate_prison.py → gate-result.json, gate-shots/）
- 环境：Xvfb :97 + WINEPREFIX=/home/nick/.wine32-h3m-gate97（**未碰操作员 :0 / .wine32**）
- 正控 `NEW_heroesportal_xied.h3m` → CRASH，日志 `Map file = NEW_heroesportal_xied.h3m`（ctrl_ok=true）
- 3 张变体放入隔离 Maps → 进 SINGLE SCENARIO → **NO_CRASH**（HD_CRASH_LOG.txt 不存在），进程存活，截图 `gate-shots/list-variants.png` 显示场景详情页 Scenario Name = `PRISON HERO C - Super Artifacts (8P RMG)`（列表按名称排序取到 C），描述可见 "ONLY the surface prison at (46,30,0) was ..."。
- 测完已清空 gate97 Maps 与 HD_CRASH_LOG.txt，wineserver -k（仅该 prefix）。

## 测试专区软链（操作员集中试玩）
- 软链已加入 `/home/nick/workspace/h3m-i18n/agentA-workspace/rmg-test-links/` 与当前游戏 Maps（只加软链、不改真实 Maps 文件、重名无覆盖）：
  - `rmg-prison-hero-A-super-troops.h3m`
  - `rmg-prison-hero-B-super-level.h3m`
  - `rmg-prison-hero-C-super-artifacts.h3m`
- 当前游戏 Maps 共 12 个软链（原 9 + 新 3），h3m 计数 12。

## 未做 / 局限
- 未改监狱位置（按要求 3）。
- 未在游戏内实际释放英雄查看兵力/宝物效果（需要真人/完整进图流程）；只验证到 SINGLE SCENARIO 列表/详情页加载不崩。
- 英雄 `type` 保持原值（每个监狱原本随机指定的英雄类型），只改属性。
