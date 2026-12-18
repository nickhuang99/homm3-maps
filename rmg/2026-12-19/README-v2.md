# 2026-12-19 v2 随机地图「监狱英雄」差异化组合版（3 张副本）

## 设计理念（操作员 2026-12-19 升级）

操作员原话：「很好，你可以再拷贝做一个新的。」核心不是把每个监狱都堆满高等级+满兵+满宝，而是**差异化组合 + 权衡取舍**：

- **L 路线（重等级）**：一个英雄级别非常高，但没有装备没有宝物、兵种只有一种且很少 → 相当于「武功很高/级别很高」。
- **R 路线（重宝物）**：另一个英雄级别正常，但有宝物，兵也不多 → 靠宝物。
- **T 路线（重兵力）**：再一个英雄英雄和宝物都没有，但带很多兵 → 靠兵力。
- 核心体验：让玩家衡量「得到很多兵 / 很强的英雄 / 很多宝物」哪个更好 → 不同监狱英雄各有专长、形成取舍（操作员比喻《隋唐演义》十三太保各有奇妙之处）。

## 共性

- 原件 `orig-rmg-8p-01.h3m`（= rmg-8p-01.h3m，seed 1797538660，8 人类，8 个监狱，md5 `101ab133dd10028432cab31835bb2170`）**未改**。
- 只改 8 个监狱对象的 `properties`；**监狱位置/坐标/template_idx/其余 1772 个 objects 全部不动**。
- 8 个监狱（按 objects 索引）：1222 (41,59,z0) Axsis/Heretic · 1233 (63,66,z0) Styg/Witch · 1257 (46,30,z0) Ciele/Elementalist · 1548 (44,57,z1) Xarfax/Heretic · 1608 (43,25,z1) Tyris/Knight · 1695 (17,8,z1) Coronius/Druid · 1699 (28,6,z1) Aine/Wizard · 1751 (30,34,z1) Lorelei/Overlord
- 每张副本把 L/R/T 三条路线轮转分配到 8 个监狱（大致 3/3/2 配比），三张副本轮换位置 → 玩家在不同副本里抢不同监狱。

## 三条路线的数值定义

| 路线 | 等级(exp) | 四维 | 技能 | 兵 | 宝物 |
|---|---|---|---|---|---|
| L 重等级 | **3000000 = Lv39** | 30/30/30/30 | 4 项专家（Wisdom 7 / EarthMagic 17 / Offense 22 / Logistics 2） | 仅 1 队 30 只 Archangel(13) | 无 |
| R 重宝物 | **15000 = Lv10** | 10/10/10/10 | 3 项（Wisdom 7 / AirMagic 15 / Mysticism 8） | 1 队 20 只 Archangel | 8 件装备（head36/shoulders130/neck33/right_hand35/left_hand17/torso132/right_ring94/left_ring95）+ 6 件背包（129,139,140,138,98,59），spellbook 0 |
| T 重兵力 | **5000 = Lv5** | 5/5/5/5 | 2 项（Offense 22 / Armorer 23） | **7 队各 800**（13 Archangel / 83 BlackDragon / 27 GoldDragon / 41 Titan / 55 ArchDevil / 131 Phoenix / 69 GhostDragon） | 无 |

（等级由 exp 按 HoMM3 原版等级表换算；英雄 type 保持原随机图每个监狱指定的类型不变。）

## 三张副本与各监狱路线分配

| 文件 | md5 | 字节 | 标题 | L/R/T 分配（按上面 8 监狱顺序） |
|---|---|---|---|---|
| prison-hero-v2-A-diff.h3m | 0a8854f745b479aed07f928974532855 | 28636 | PRISON HERO v2 A - Diverse Paths (8P RMG) | L R T L R T L R |
| prison-hero-v2-B-diff.h3m | be651a0bc0b5db041f2955f1cfa8b520 | 28636 | PRISON HERO v2 B - Diverse Paths (8P RMG) | T L R T L R T L |
| prison-hero-v2-C-diff.h3m | 66805a44b88db339a6b036119543cec9 | 28636 | PRISON HERO v2 C - Diverse Paths (8P RMG) | R T L R T L R T |

详细逐监狱表（各副本）：见 `build-report-v2.json` 的 `plans[].per_prison[]`（含等级/兵种数量/宝物清单/英雄名/class/name）。

## 验证（build_v2.py → build-report-v2.json）

- h3mtxt md5 = 4a77b5dc58bd9d33d338c6deff85716e（正确二进制）
- 每张副本：h3mtxt 回读 rc=0；8 个监狱字段逐项 == 预期；坐标/template_idx 未变；与原件逐对象比对仅这 8 个变化（`only_target_objects_changed=true`，changed_objects=[1222,1233,1257,1548,1608,1695,1699,1751]）；再次导出→重编码 payload 逐字节相等（`roundtrip_payload_identical=true`）
- 原件 md5 修改前后一致 101ab133dd10028432cab31835bb2170

## 隔离 prefix 游戏加载实测（gate_prison_v2.py → gate-result.json, gate-shots/）

- 环境：Xvfb :97 + WINEPREFIX=/home/nick/.wine32-h3m-gate97（未碰操作员 :0 / .wine32）
- 正控 `NEW_heroesportal_xied.h3m` → CRASH，日志 `Map file = NEW_heroesportal_xied.h3m`（ctrl_ok=true）
- 3 张 v2 副本进 SINGLE SCENARIO → **NO_CRASH**（无 HD_CRASH_LOG.txt），进程存活，截图 `gate-shots/list-variants.png`
- 测完清空 gate97 Maps + 删 HD_CRASH_LOG.txt + `WINEPREFIX=/home/nick/.wine32-h3m-gate97 wineserver -k`

## 交付位置与软链

- 交付目录：`/home/nick/diabloforum/maps/2026-12-19/`（v2 3 张 + v1 3 张 + MANIFEST.tsv 6 行）
- 软链（rmg-test-links/ 与游戏 Maps）：`rmg-prison-hero-v2-A-diverse.h3m` / `rmg-prison-hero-v2-B-diverse.h3m` / `rmg-prison-hero-v2-C-diverse.h3m`；游戏 Maps 当前共 15 个软链（原 9 + v1 3 + v2 3），h3m 计数 15
- 源文件/脚本：`/home/nick/workspace/h3m-i18n/agentA-workspace/2026-12-19-rmg/prison-hero-v2/`（build_v2.py / build-report-v2.json / gate_prison_v2.py / gate-result.json / gate-shots/）
- GitHub homm3-maps: `rmg/2026-12-19/`（与 v1 同目录）

## 局限（如实）

- 只验证到 SINGLE SCENARIO 列表/详情页加载不崩；进图释放英雄后的实际兵力/宝物/等级效果需要操作员试玩确认。
- 未改监狱位置（按要求 3）。
