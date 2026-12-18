# 2026-12-19 v3 随机地图「监狱英雄」换算平衡版 + 梯度实验（4 张）

## 背景（操作员 2026-12-19 反馈）

操作员：「你其实没有掌握好里面兵的数量差别。」指出 v2 的 700 顶级兵 vs 20-30 个差距太大、有宝物也对抗不了 700 天使、50 级英雄带一个小兵可能也打不过 1 级英雄带一个天使。要求先找粗略换算公式，再用同一单位把三条路线调到同量级，并做一张有梯度差的实验图。

## 换算依据（含 URL 与公式）

- **AI Value（兵种隐藏评分）**：`https://heroes.thelazy.net/index.php?title=AI_value`（AI/Fight Value 页）。Archangel 8776、Black Dragon 8721、Gold Dragon 8613、Titan 7500、Arch Devil 7115、Phoenix 6721、Ghost Dragon 4696、Cavalier 1946、Swordsman 445。同页：`RMG_Value = AI_value / 2.5 + 2300`，献祭坛经验 = AI 值 12.5%。
- **英雄系数 / 军队强度**：同页 Army Strength 节：`ASp = H × Σ AI Value`，`H = √(1 + 0.05×A) × (1 + 0.05×D)`。
- **等级经验表**：`https://heroes.thelazy.net/index.php?title=Experience`：L2=1,000 · L5=4,600 · L10=14,700 · L20=81,961 · L30=496,963 · L40=3,066,455。每级 +1 主属性点。
- **宝物属性加成**：本机 VCMI 数据 `/home/nick/workspace/vcmi/config/artifacts.json`（权威数据文件）+ `https://heroes.thelazy.net/index.php?title=Armor_of_the_Damned`：Angelic Alliance（index 129，6 件组合）= **+21 全属性**（Armor of Wonder 31 +1 / Sandals of the Saint 32 +2 / Celestial Necklace of Bliss 33 +3 / Lion's Shield of Courage 34 +4 / Sword of Judgement 35 +5 / Helm of Heavenly Enlightenment 36 +6）；Armor of the Damned 132 = +3A +3D +2P +2K（属性部分）+ 开战自动 4 法术；Ring of Vitality 94 / Ring of Life 95 = +1 生命（非主属性）；Boots of Speed 98 / Boots of Polarity 59 / Wizard's Well 138 / Ring of the Magi 139 / Cornucopia 140 / Cloak of the Undead King 130 = 无主属性加成。
- **统一单位**：`大天使当量 = Σ(兵 AI 值) / 8776 × H`，A/D 用「基础四维 + 已装备（equipped）宝物属性加成」；**背包（backpack）里的宝物在游戏中不加属性，不计入 H**（故 R 路线只把装备栏的宝物计入）。
- **标尺**：1 级英雄（1/1）带 1 只大天使 = 8776/8776 × H(1,1)=1.05 → **≈1.1 大天使当量**。操作员直觉对齐用：100 当量 ≈ 100 只大天使（1 级英雄）或 30 只大天使（30/30 英雄）或 1200 剑士+105 骑士（5/5 英雄）。

## 换算后的三条路线当量表（由 build_v3.py 算出，见 build-report-v3.json 的 per_prison[].equiv_archangel）

| 路线 | 等级(exp) | 基础四维 | 装备宝物→有效 A/D | 兵 | 宝物 | **大天使当量** |
|---|---|---|---|---|---|---|
| L-high-level | 3000000 | 30/30/30/30 | 30/30 | 30×Archangel | 无 | **118.6** |
| R-artifacts | 14700 | 10/10/10/10 | 31/31 | 29×Archangel | Angelic Alliance(+21) 等 9 装备 + 5 背包 | **118.1** |
| T-troops | 5000 | 5/5/5/5 | 5/5 | 1200×Swordsman, 105×Cavalier | 无 | **117.6** |

**三条路线当量 118.6 / 118.1 / 117.6 → 互相差 < 1%（目标 100–200 且 ±25% 以内，达成）。** 三张副本各把 L/R/T 轮转分配到 8 个监狱（约 3/3/2 配比），8 个监狱的当量全部落在 117.6–118.6。

## 梯度实验图（prison-hero-v3-gradient.h3m）

同一张图里 4 个监狱放 4 档梯度（各走不同路线），其余 4 个监狱不动；请操作员试玩后反馈哪些靠谱：

| 档位 | 路线 | 等级(exp) | 有效 A/D | 兵 | 宝物 | 当量 |
|---|---|---|---|---|---|---|
| 50-L | Gradient 50 - Level Master Axsis | 3000000 | 30/30 | 13×Archangel | 无 | **51.4** |
| 100-R | Gradient 100 - Relic Bearer Styg | 14700 | 31/31 | 25×Archangel | Angelic Alliance(+21) 等 9 装备 + 5 背包 | **101.8** |
| 200-T | Gradient 200 - Horde Commander Ciele | 5000 | 5/5 | 2000×Swordsman, 186×Cavalier | 无 | **199.4** |
| 400-M | Gradient 400 - Warlord Xarfax | 3000000 | 51/51 | 60×Archangel | Angelic Alliance(+21) 6 装备 + 2 背包 | **401.3** |

（50-L 与 400-M 都走「高等级」路线，区别是 400-M 额外给 60 大天使 + Angelic Alliance，另两个走 R/T 路线。各档的当量按同一公式算出：51.4 / 101.8 / 199.4 / 401.3。）

## 四张文件

| 文件 | md5 | 字节 | 说明 |
|---|---|---|---|
| prison-hero-v3-A-balanced.h3m | 5d15ab6af519d8a46c97f30df74506b0 | 28682 | PRISON HERO v3 A - Balanced Paths (8P RMG) |
| prison-hero-v3-B-balanced.h3m | 2e59e27304193b239b27f2ed7def695b | 28685 | PRISON HERO v3 B - Balanced Paths (8P RMG) |
| prison-hero-v3-C-balanced.h3m | b7a15dc3170d28e6067bac10d590bf13 | 28682 | PRISON HERO v3 C - Balanced Paths (8P RMG) |
| prison-hero-v3-gradient.h3m | 29d3065ace2fa74f63c93eecfa1f8230 | 28599 | PRISON HERO v3 GRADIENT - 50/100/200/400 (8P RMG) |

## 验证

- h3mtxt md5 = 4a77b5dc58bd9d33d338c6deff85716e；每张副本回读 rc=0、字段逐项一致、坐标/template_idx 未变、only_target_objects_changed=true（仅对应的监狱 object 变化：balanced 副本 = 8 个监狱；gradient = 前 4 个监狱 1222/1233/1257/1548）、往返 payload 逐字节一致；原件 md5 101ab133dd10028432cab31835bb2170 未动。
- 隔离 prefix gate97 实测（:97 + /home/nick/.wine32-h3m-gate97，未碰 :0 / .wine32）：正控 NEW_heroesportal_xied.h3m → CRASH 且日志点名（ctrl_ok=true）→ 4 张 v3 副本进 SINGLE SCENARIO → NO_CRASH（无 HD_CRASH_LOG.txt）；测完清空 gate97 Maps + 删日志 + wineserver -k。截图 gate-shots/list-variants.png。

## 交付与软链

- 交付目录 `/home/nick/diabloforum/maps/2026-12-19/`（v3 4 张 + v1 3 + v2 3 + MANIFEST.tsv 10 行）
- 软链（rmg-test-links/ 与游戏 Maps）：`rmg-prison-hero-v3-A-balanced.h3m` / `-B-` / `-C-` / `rmg-prison-hero-v3-gradient.h3m`；游戏 Maps 软链 15 → 19
- GitHub homm3-maps `rmg/2026-12-19/`
- 脚本与报告：本目录 build_v3.py / build-report-v3.json / gate_prison_v3.py / gate-result.json / gate-shots/

## 局限（如实）

- 当量只算「兵 AI 值 × H」，**未计入**：技能（智慧/土/气/水/火/进攻/防御/后勤等）、宝物特殊效果（Angelic Alliance 祈祷、Armor of the Damned 开场四法术、Ring of the Magi 魔法持续 +50%）、英雄等级带来的法术知识（spell_power/knowledge 已部分体现在四维里）。因此 R 路线实际可能比当量显示更强。
- 只验证到 SINGLE SCENARIO 列表/详情页加载不崩；实际进图战斗体验需要操作员试玩反馈。
- 未改监狱位置/坐标（纪律同前）。
