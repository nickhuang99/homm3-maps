# 2026-12-19 XL + Impossible + 人类起始强化 + 潘多拉盒子 实验地图（4 张）

## 背景（操作员 12-19 两条补充）
1. 地图尺寸/难度：M 图腾挪空间太小 → 用 **XL 144x144** + 更多资源/野外兵/城市/英雄 + 难度 **Impossible**，给弱方（人类）积累机会，但敌人不能太强（承接 v4 小梯度）。
2. 人类起始强化：8（实际活跃玩家数）里指定 red 为唯一人类，给特殊技能/宝物/较强士兵/特定英雄。
3. 潘多拉盒子：城堡门口放潘多拉盒子（经验/宝物/兵）+ 全图其他 Pandora 也适度增强（随机事件留待评估，先用 Pandora 盒）。
4. 随机种子要变：三张**不同底图**（不同模板/种子，由 h3maped 144x144 RMG 各生一次），不是在同一张图上改。
5. AI 分组/结盟：`teams`（num_teams + team_for_player）**已能写入并被 h3mtxt 回读**，做了 free-for-all / 7 AI 同队打人类 / 2 个 AI 队 vs 人类 / 3 个 AI 队 vs 人类 四种。

## 4 张实验图

| 文件 | md5 | 字节 | 底图（模板/种子） | 人类 | 队伍 |
|---|---|---|---|---|---|
| XL-IMM-01-base-freemix.h3m | 7deb3adf903e21d8032dd0d58143e9d4 | 85791 | rmg-xl-8p-01：Meeting in Muzgob / seed 1797644674 | red=Arlach（Dungeon Overlord, 与红方城镇对齐） | num_teams=0 混战 |
| XL-IMM-01-ai2teams.h3m | 210e3d314d460b64c8463481ee22cbc9 | 85797 | 同上 | 同上 | 3 队：red 独队；6 AI 分 2 队 |
| XL-IMM-02-7v1.h3m | 28cf0bcf3e7e99a32e5502bacfc8bd34 | 65346 | rmg-xl-a：8XM12 / seed 1797645080 | red=Bron（Fortress Beastmaster） | 2 队：red 独队；其余 3 AI 一队 |
| XL-IMM-03-ai3teams.h3m | 5fb032d145441649b134cb5e21daec24 | 60652 | rmg-xl-b：Ring / seed 1797645096 | red=Mephala（Rampart Ranger） | 4 队：red 独队；6 AI 分 3 队 |

（底图 rmg-xl-8p-01 原文为"humans 5, computers 1"，rmg-xl-a 为 4 人，rmg-xl-b 为 7 人（Ring 环形图）。所有图 difficulty=4(Impossible)、map_size=144、两层。）

## 每张图改了什么（同一套改造，按底图自动套用）

1. **难度** basic_info.difficulty = 4（Impossible）。
2. **玩家**：所有在玩的非 red 玩家 → can_be_human=0 / can_be_computer=1 / behavior=2(Aggressive AI 值)；red → 唯一人类。不可玩的空位（teal/pink 在 01 图等）保持原样不动。
3. **人类起始强化**（heroes_settings + starting_hero）：
   - 指定英雄 = 与 red 主城种族对齐的 8 级物之一（01 图 red 城 Dungeon → Arlach id81；02 图 Fortress → Bron id112；03 图 Rampart → Mephala id16），而不是随机英雄。
   - 经验 34,500（约 15 级），四维 12/12/12/12，8 个专家技能，装备 Angelic Alliance（+21 A/D）+ 5 件配套宝物 + 5 件背包宝物，兵 4 大天使。
   - 相对 v4 的"人类无强化"、对比 AI 的 ~25 当量的监狱英雄（mild），人类起始更强但远不到"无敌"。
4. **潘多拉盒子**：red 主城最近 3 个 Pandora 盒增强——最近一个 50,000 exp + 10,000 金 + 4 大天使 + 1 宝物（Helm of Heavenly Enlightenment）；另 2 个 20,000 exp + 10,000 金；全图其余 Pandora 盒 experience 不足 20,000 的上调至 20,000 且 +5,000 金。（01 图共 38 个 Pandora 盒，02 图 8 个，03 图 5 个。）
5. **队伍**：见上表 team_for_player 逐色写入。
6. **地图名/描述**：basic_info.name 改为场景标题（见 MANIFEST.tsv），description 末尾追加本图改造摘要与底图模板/种子来源。

## 验证
- h3mtxt（md5 4a77b5dc）回读 rc=0；全部字段校验 ok=True（difficulty=4 / map_size 同原 / teams num_teams 同构建 / starting_hero type 同 / heroes_settings primary 同）。
- 往返 h3mtxt→JSON→h3mtxt payload 逐字节一致（roundtrip=True，4/4）。
- 改动对象 distinct：1/2 图 38 个（3 个 Pandora 盒 + 全图 Pandora 上调触及的 35 个），2 图 8，3 图 5；只改 Pandora 盒对象（及其 properties），未动 tile/其他对象。
- 底图 3 个 md5 未变（bases_unchanged=True）。
- 隔离 prefix gate97（:97 + /home/nick/.wine32-h3m-gate97，未碰 :0/.wine32）：正控 NEW_heroesportal_xied.h3m → CRASH 点名；4 张 → SINGLE SCENARIO 列表 NO_CRASH（HD_CRASH_LOG.txt 不存在）；测完清空 gate97 Maps，停 Xvfb。
- **旧文件未动**：/home/nick/diabloforum/maps/2026-12-19/ 16 个文件原样；v4 4 软链与旧 19 软链未动；游戏 Maps 原 23 软链未动，新增 4 个 → 27 个软链。

## 交付 / 落点 / 链接
- 交付新目录：`/home/nick/diabloforum/maps/2026-12-20/`（4 h3m + `MANIFEST.tsv`）
- 软链（rmg-test-links/ 与游戏 Maps）：
  `rmg-xl-imm-01-base-freemix.h3m` / `rmg-xl-imm-01-ai2teams.h3m` / `rmg-xl-imm-02-7v1.h3m` / `rmg-xl-imm-03-ai3teams.h3m`
- 场景名（SINGLE SCENARIO 列表中显示）：
  `XL IMPOSSIBLE 01 - Meeting in Muzgob (free-for-all)` / `(AI 2 teams vs human)` / `XL IMPOSSIBLE 02 - Template 8XM12 (AI team vs human)` / `XL IMPOSSIBLE 03 - Template Ring (3 AI teams vs human)`
- 源与报告：`/home/nick/workspace/h3m-i18n/agentA-workspace/2026-12-19-rmg/xl-impossible/`（build_xl.py / build-report-xl.json / gate_xl.py / gate-result.json / gate-shots/ / 3 张底图与 JSON）
- GitHub homm3-maps rmg/2026-12-20/（待 commit）

## 关于「种族排序固定」的说明（回应操作员第 3 条）
- 实测三张底图的玩家种族：01 图 red=Dungeon, blue=Necropolis, tan=Stronghold, green=Fortress, orange=Conflux, purple=Necropolis/Fortress；a 图 red=Fortress, blue=Dungeon, tan=Conflux, green=Fortress；b 图 red=Rampart, blue=Tower, tan=Tower, green=Stronghold, orange=Rampart, purple=Necropolis, teal=Necropolis。
- **不是固定排序**：每个底色玩家的 town_type/allowed_alignments 来自 RMG 模板的随机分配（同一模板 Meeting in Muzgob 生成的一张图 red=Dungeon；8XM12 生成 red=Fortress；Ring 生成 red=Rampart）。v1–v4 看起来"种族一样"是因为它们都基于**同一张底图** orig-rmg-8p-01（md5 101ab133…，操作员说对了），不是种族排序被写死。**换底图即换种族组合**。
- 人类英雄（starting_hero）在 v5 里按 red 城种族对齐选（不再用固定 hero id），避免"人类英雄种族与城不符"。

## 局限
- 潘多拉盒子奖励是"对话/事件式"消耗品——数值设置依据：50k exp ≈ 从 1 级升到约 15 级（1 级英雄 0 exp），与 AI 的 ~25 当量差距仍大，不构成"无敌"；需试玩后调。
- 队伍（7v1 / ai2teams / ai3teams）只写入 teams 字段、经 h3mtxt 校验，**尚未在游戏里逐张实测结盟行为**（加载层面 4/4 NO_CRASH 只证明能进列表/不崩）。
- "随机事件"（timed events / 地图事件）未做，只做了 Pandora 盒子。
- 02/03 图的底图人数据 RMG 原始设定（4 / 7 人），不是全都 8 人：因为 144x144 的 RMG 模板玩家数由模板定。01 图是 5+1 人（humans5/computers1，实际 6 个在玩位）。
