# 2026-12-19 v4 随机地图「监狱英雄」小梯度版（4 张）

## 背景（操作员 12-19 试玩反馈）
操作员试玩 v2/v3 后反馈：**修改梯度太大、失去平衡**——监狱里英雄带的兵过于强大（7 队顶级兵几百个，几乎无敌），失去可玩性；并且 AI 会先打弱的一方，不会两个强 AI 先互拼，所以人类弱方难以生存。要求：**从平衡的小梯度开始，稍微增强一点点即可**，保留 L/R/T 三条路线差异化，但每条路线强度梯度要小、要平衡。

## 本版与 v3 的对比（当量 = Σ兵AI值/8776 × H，H=√(1+0.05A)(1+0.05D)，含已装备宝物加成）

| 路线 | v3（~118 当量） | **v4 mild（~25 当量，降 79%）** |
|---|---|---|
| L 重等级 | 39 级 30/30/30/30 + 30 大天使 | **20 级（81,961 exp）20/20/20/20 + 9 大天使，无宝** → 25.5 |
| R 重宝物 | 10 级 + Angelic Alliance(+21) + 25 大天使 | **10 级（14,700 exp）+ Angelic Alliance(+21)→有效 31/31 + 6 大天使** → 24.4 |
| T 重兵力 | 5 级 1200 剑士 + 105 骑士 | **5 级（5,000 exp）250 剑士 + 25 骑士，无宝** → 25.5 |

- v3 的梯度图（50/100/200/400）**已作废不再使用**；v4 三张平衡副本各把 L/R/T 轮转分给 8 个监狱（约 3/3/2），8 个监狱当量全在 **24.4–25.5**（互相差 < 5%）。
- 标尺：1 级英雄(1/1) + 1 大天使 ≈ 1.08 当量；25 当量 ≈ 25 只大天使当量（1 级英雄）/ 9 只大天使（20/20 英雄）/ 250 剑士+25 骑士（5/5 英雄）。

## v4 梯度图（prison-hero-v4-gradient-mild.h3m）
同一张图 4 个监狱放 4 档小梯度（其余 4 个不动），请操作员试玩后反馈哪档靠谱：

| 档 | 路线 | 等级 | 有效 A/D | 兵 | 宝物 | 当量 |
|---|---|---|---|---|---|---|
| 12-L | L | 20 级(81,961) | 20/20 | 4 大天使 | 无 | **11.3** |
| 20-R | R | 10 级(14,700) | 31/31 | 5 大天使 | Angelic Alliance(+21) 等 9 装备 + 5 背包 | **20.4** |
| 32-L | L | 20 级(81,961) | 20/20 | 11 大天使 | 无 | **31.1** |
| 46-T | T | 5 级(5,000) | 5/5 | 450 剑士 + 45 骑士 | 无 | **45.8** |

（相较 v3 梯度图 51.4/101.8/199.4/401.3，最高档降 88.6%，梯度跨度从 8 倍收窄到 4 倍。）

## 文件
| 文件 | md5 | 字节 | 场景标题 |
|---|---|---|---|
| prison-hero-v4-A-mild.h3m | e0edd507b7607c16050d37658f0d6529 | 28625 | PRISON HERO v4 A - Mild Paths (8P RMG) |
| prison-hero-v4-B-mild.h3m | ccb6fa6a1d07104b297df0c88215c116 | 28625 | PRISON HERO v4 B - Mild Paths (8P RMG) |
| prison-hero-v4-C-mild.h3m | a568ed2336ef235418846d66646ddf6d | 28626 | PRISON HERO v4 C - Mild Paths (8P RMG) |
| prison-hero-v4-gradient-mild.h3m | 3533473668659328b73814e5e89c3c54 | 28554 | PRISON HERO v4 GRADIENT mild - 12/20/32/46 (8P RMG) |

## 验证（同前纪律）
- 原件 `orig-rmg-8p-01.h3m` md5 `101ab133dd10028432cab31835bb2170` 未动；只改 8 个（gradient：前 4 个）监狱 object 的 properties；坐标/template_idx/其余对象未动；only_target_objects_changed=true；h3mtxt（md5 4a77b5dc）回读字段逐项一致；往返 payload 逐字节一致。
- 隔离 prefix gate97（:97 + /home/nick/.wine32-h3m-gate97，未碰 :0/.wine32）：正控 NEW_heroesportal_xied.h3m → CRASH 点名（ctrl_ok=true）→ 4 张 v4 → SINGLE SCENARIO NO_CRASH（无 HD_CRASH_LOG.txt）；测完清空 gate97 Maps。
- **旧文件全部保留未动**：/home/nick/diabloforum/maps/2026-12-19/ 原 10 张 + MANIFEST.tsv 未改；v4 以新文件名追加 4 张 + 新 MANIFEST-v4.tsv；游戏 Maps 原 19 个软链未动，新增 4 个软链（→23）。

## 交付与软链
- 交付：`/home/nick/diabloforum/maps/2026-12-19/` 追加 `prison-hero-v4-*.h3m` 4 张 + `MANIFEST-v4.tsv`
- 软链（rmg-test-links/ 与游戏 Maps）：`rmg-prison-hero-v4-A-mild.h3m` / `-B-mild.h3m` / `-C-mild.h3m` / `rmg-prison-hero-v4-gradient-mild.h3m`
- GitHub homm3-maps `rmg/2026-12-19/`（追加 commit）
- 源与报告：本目录 build_v4.py / build-report-v4.json / gate_prison_v4.py / gate-result.json / gate-shots/

## 局限
- 当量只算兵 AI 值 × H，未计技能与宝物特效（R 实际可能更强）。
- 只验证到列表/详情页加载不崩；实际战斗体验需操作员试玩。
- 换算依据与 URL 见 ../prison-hero-v3/README.md「换算依据」一节（同一公式与数据源）。
