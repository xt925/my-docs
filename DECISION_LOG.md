# 项目决策日志（R1–R53）

> 只追加/记录已验证事实；R1–R43 为 R49 盘点补写的**历史摘要**（依据各轮 README/报告与现场目录，证据不足处标注），R44–R48 保留 R48 原文未改写；R49 为只读盘点记录。未来规划与报告结论分开。旧线 `tiger_warrior` 独立编号，不混入 R 编号。

## R1–R12｜AI 生成探索与头部/眼模块实验（全部实验/源，未生产冻结）
- R1：混元3D vs Tripo 横向审查；输入 `hunyuan3D_2.1/`、`tripo/`、`狼族少年.png`；两者不能直接作为单角色（混元带贴图但碎片/多人物；Tripo 干净但无UV/贴图）。证据 `ai3d_review_r1/`（报告+文件）。
- R2：单视图/多视图四样本 H-S/H-M/T-S/T-M 审计；均为无骨骼整身狼族男性；H-S 视效最贴稿。证据 `ai3d_review_r2/`。
- R3/R4：混元智能拓扑 Medium/High（JobId 1524273114463920128 / 1524336210981060608）；High 仅多~2.7%面。证据 `ai3d_review_r3/`、`ai3d_review_r4/`。
- R5：Blender 清理/局部四边重拓扑可行性；自动重拓扑不能替代手工。证据 `ai3d_review_r5/`。
- R6：头部低模试点（PolyOne clean/trunc 997v 模板→Head_Skin 1097v/1104f/96.01%quad）；偏中性、烘焙失败、PolyOne 许可待确认；实验/部分通过。证据 `ai3d_review_r6/`。
- R7：眼部重构有条件通过；男性化/纹理转移未通过；PolyOne 许可冲突记录。证据 `ai3d_review_r7/`。
- R8：新头部输入准备（单视图可用、多视图不完整）；未调平台。证据 `ai3d_input_r8/`、`ai3d_review_r8/`。
- R9：混元图生3D 头部单视图（JobId 1524691948539011072；748,390v/1,497,732tris；0开放边）。证据 `ai3d_review_r9/`。
- R10：R9 头部模块化审计；路线B（保留高模参考、重做模块化低模）。证据 `ai3d_review_r10/`。
- R11/R12：眼部模块化低模/双眼原型；R11 决策C（眼结构可行、R9不宜作烘焙源），R12 决策B（双眼结构通过、面部衔接待解）。证据 `ai3d_review_r11/`、`ai3d_review_r12/`。

## R13–R24｜头部模块与上半身生产化（历史只读，未生产冻结；R24=B）
- R13 面部皮肤低模+双眼 A；R14 左右狼耳 A；R15 狼族头发 A；R16 人耳 B；R17 头皮/侧颅 B；R18 颈部 B；R19 颈部拓扑修复 B；R20 上躯干 A；R21 手臂 B；R22 手掌 A；R23 五指 B。
- R24：上半身正式骨架/权重/动作验证；43 骨/36 网格；**报告原文 B**（审查包已更正此前误写 A）。证据 `ai3d_review_r13/`…`ai3d_review_r24/`、`ai3d_review_r13_r32_fullbody_audit/CORRECTION_R33.md`。

## R25–R37｜下半身、鞋靴、髋部收敛（历史只读；R37 候选→R38 冻结）
- R25 骨盆（B；PELVIS_SOCKET 122点+HIP_SOCKET 36点）；R26 大腿（Knee socket）；R27 膝（396v/360quads/11×36环；遗留90/110°腘窝问题）；R28 小腿（B）；R29 脚掌/五趾（B）；R30 脚部生产化收尾（A，拓扑/踝/UV/材质，未入正式冻结）；R31 基础鞋靴（B）；**R32 鞋靴优化（B级基础模块通过，51骨 R32_Armature，63MESH+25EMPTY+1ARM；非正式冻结）**。
- R33 全身整改（C；51骨/尺度/命名规范建立；1.75m 换算为提案；仅裤装静态设计可继续）；R34 髋方案（B；Scheme1 骨盆拆分失败留对照）；R35 髋驱动（B；60°达标）；R36 髋90°（A；渐进弯曲目标）；**R37 髋最终候选（A；R37_hip45_exact_final.blend MD5 8512de7d…；35–90°通过、自交0、接口0）**。证据 `ai3d_review_r25/`…`ai3d_review_r37/`。

## R38–R43｜髋部冻结、裤装与膝部诊断
- R38：正式冻结 `character_base_frozen/hipbase_R37_frozen_v1.blend`（与 R37 源字节级同 MD5，双会话通过）；裤装静态候选 2255v/2208quads+实验权重。证据 `ai3d_review_r38/`、`character_base_frozen/`。
- R39：裤装整改；拓扑 A（2383v/2336quads，w4≤3影响，26键）优于 B；R39_pants_final_candidate；仍存膝/坐姿/踝不足；结论：未达正式动态绑定。证据 `ai3d_review_r39/`。
- R40：裤装膝/坐姿；DQS膝键+Knee110；膝90 body 28→0，膝110 212→154；拉伸 2.55–2.91 未<2.0；方案B/C淘汰；未达正式验收。证据 `ai3d_review_r40/`。
- R41：人体 R27 14渐进膝键；90/110/120 自交 17/17/14→0；minA .311/.290/.291；R26×R27 120=24/sit110=53；下游部分回归；实验。证据 `ai3d_review_r41/`。
- R42：R26协同收缩12% + R42裤装重适配30键；R42人体 minA同R41；R42裤装相对R42人体+R40裤装改善膝110/120/坐姿，但自交/拉伸仍存；结论D；最可靠组合 R42人体+R42裤装（同MD5 cd94e070…裤装/组合验证）。证据 `ai3d_review_r42/`。
- R43：DQ/Preserve Volume 无收益且与键冲突→淘汰；裤装拉伸2.45–3.01定位为膝前21–40条边极端值（P95 1.03–1.05），非整体拉伸；结论B；无新候选。证据 `ai3d_review_r43/`。

## R44–R48（保留 R48 原文，未改写）

> 只追加/记录已验证事实；历史轮次结论摘要，不复制全文；未来规划与报告结论分开。状态：全部为实验轮，无新正式冻结；H1、B1、B1_smooth 均为实验候选。

## R44｜人体共享渐进包络与裤装膝前局部修复
- 目标：R26/R27 共享包络改善膝部 minA/交叉；裤装膝前平滑/权重精修。
- 主要实验：A2 Lup .20/.32/全角度/hybrid；A3 膝后补偿；P1/P2。
- 关键数据：A2 hybrid 90 minA .311→.429/emax2.42→1.99；110 .290→.307/emax2.74→2.20；120 .291不变；sit110 cross53→40；A2全角度120 minA .249。P1/P2 拉伸未降（2.45–3.01）且相交变差；A2hybrid+R42裤装严重回归（sit_both body 174→922）。
- 保留：H1=A2 hybrid（人体实验参考，未冻结）；裤装保留 R42 P0 副本。
- 淘汰：A2 Lup.20、A3（接口0.042）、P1、P2、A2hybrid+R42裤装组合。
- 阶段等级：D（局部收益，不适合外部审查）。证据：`ai3d_review_r44/`。冻结：R13–R43未改。

## R45｜R27 120° 局部补偿与连续性
- 目标：改善 120° minA、消除 hybrid 阶跃。
- 主要实验：H3 径向/切向/收缩烘焙进 Knee120；H4 独立 KneeBackSmooth + smoothstep110–120。
- 关键数据：H1 120 minA .291；H3 各强度 .232/.137/.116/.220/.097/.246/.210；H4 115 .355 但 120 .220；接口多保持0，H3/H4 均未改善120 minA。
- 淘汰：H3/H4；保留 H1 参考。
- 阶段等级：无新候选通过。证据：`ai3d_review_r45/`。冻结：R13–R44未改（R45 manifest 自引用旧哈希行特例已记录）。

## R46｜R27 环线/权重梯度/面剪切机制诊断
- 目标：定位 120° minA 瓶颈根因。
- 主要实验：BFS 环线诊断；W1/W2/W3a/W3b 局部权重；拓扑分析（T1/T2未执行）、C未执行。
- 关键数据：11环×36列均匀；权重每环0.086–0.116均匀；120°最差面 ring1–2（shin0.1/0.2），非权重最陡、非拓扑异常；相关性弱。W1 无变化；W2 90/110/120 minA .183/.076/.203；W3a 120 backMinA .451 但90/110崩 .097/.116、emax3.73。
- 保留：无新候选；H1 仍最佳。淘汰：W2/W3a/W3b；W1 无收益。
- 阶段等级：无新方案。证据：`ai3d_review_r46/`。冻结：R13–R45核对一致（4446条）。

## R47｜固定接口边界层约束机制实验
- 目标：ring0固定下改善 ring1–3 过渡。
- 主要实验：A1a/A1b 刚性环渐进；B1 列向 Hermite 位移约束（仅 Knee120 ring1–3，ring0/ring4+不变）。
- 关键数据：H1 120 .291/2.906/cross24；A1a 120 .302 但 emax3.93；A1b .240/emax4.83；B1 120 minA **.327**/maxE2.906/maxA2.89/cross24不变/接口0/90 .429/110 .307/sit110 40保留；115 .292、125 .207轻微副作用。
- 保留：B1 局部机制实验候选；H1 综合最稳。淘汰：A1a/A1b；C未执行（A无净收益）。
- 阶段等级：局部有限净收益。证据：`ai3d_review_r47/`。冻结：R13–R46 4497条一致；B1双会话JSON+像素持久化passed。

## R48｜接口运动连续性与 B1 角度适配
- 目标：研究 110→120 接口随动→固定切换，扩展 B1 角度连续权重。
- 主要实验：A1≡H1（R27 ring0受R26耦合不能独立变化，已线性过渡）；A2 持续随动=共享120；B1 smoothstep、B2 集中、B3 窗口（独立 KneeB1Angle 键）。
- 关键数据：A2 120 minA .249/cross26（淘汰）；B0 B1复现 .327/2.906/24；B1_smooth 115 .292/117 **.340**/120 **.327**/122 .277/125 .207；B2 115 .275/117 .271（淘汰）；B3 122 .181（淘汰）；接口全0；90/110/sit110/120保留；B1_smooth双会话JSON+像素持久化 passed=true。
- 保留：**R48 B1_smooth（角度适配新实验候选，未冻结）**；H1 仍整体最稳；B1 原候选保留对照。
- 淘汰：A2、B2、B3；C线未执行（A线无净收益，避免重复补偿）。
- 阶段等级：B1 角度适配有限改进（117改善，120持平B1；115/125副作用未解）。
- 证据：`ai3d_review_r48/`（README、comparison/*.json、statistics/*、renders/*）。冻结：R13–R47复核见 `ai3d_review_r48/md5/frozen_end.txt`。

## R49｜全量建模资产盘点与历史档案补全
- 性质：只读审计 + 项目文档整理；无建模/拓扑/权重/骨架/材质修改，未启动 R50，未调用外部模型/API，未进 Godot。
- 主要发现：全量扫描 role 11,896 文件 / 13.2GB / 59 个非隐藏顶层目录（R49 扫描快照，不含交付目录；含交付目录 60；R50 新增 ai3d_review_r50 后当前 61）其中 59 均为建模相关/审查/输入目录 + tiger_warrior 107 子目录；R13–R48 manifest 4599 条一致；关键 37 项 MD5 核对（冻结/候选/旧线 registry 全部一致）；PROJECT_STATE 原把只读保护误归正式冻结、遗漏 R1–R12 与旧线 `tiger_warrior`、R40“最佳裤装”表述需修正；旧线 registry 29 条（1 baseline+12 production+16 experimental；更新至round87，round88–91未入）；PolyOne 许可待确认；my-docs 更新前干净，本轮更新三文档未提交/未推送；Echoes-of-Evolution 用户既有修改未触碰。
- 保留/状态：当前线正式冻结仅 `character_base_frozen/hipbase_R37_frozen_v1.blend`（A）；旧线正式冻结 `base_human_v1`+12件装备（A，独立不兼容）；H1/R47 B1/R48 B1_smooth/R42裤装均实验未冻结。
- 交付：`/Users/wanshi/Documents/role/ai3d_asset_catalog_r49/`（README、FULL_DIRECTORY_INVENTORY、ASSET_CATALOG、HISTORICAL_ROUND_INDEX、ASSET_DEPENDENCY_MAP、DISCREPANCY_REPORT、inventory.json/csv、key_checksums.json、manifest_integrity_R13_R48.json、UPDATES.md）；同步文档：role 根与 `/Users/wanshi/Documents/github/my-docs/{PROJECT_STATE,DECISION_LOG,ASSET_CATALOG}.md`。
- 阶段等级：本轮为审计/档案补全，不改变任何技术候选阶段；旧线/当前线证据缺口见 DISCREPANCY_REPORT。

## R50｜膝部角度适配稳定性与局部优化 + R49 文档勘误
- 性质：文档勘误 + 只读基线复核 + 最多 3 个角度门控预筛；不改冻结人体/裤装/鞋靴/R27 拓扑权重Rest/接口；无新候选通过预筛。
- R49 勘误：ASSET_CATALOG 旧线 production/frozen 统一为 **12 件**（胸衣/皮裤/腰带/靴/护腕/左右肩甲/额箍/披风/发型/兽耳/耳区发片；尾巴/尾孔裤/控制器 experimental 不计入）；顶层目录数由误写 58 更正为 **59**（R49扫描时不含交付目录；含交付目录60；R50后61）；R38/R39 裤装候选统一归 **C 实验**（历史只读保护不等于 B 级通过/正式冻结），B 类仅保留历史只读/阶段冻结非正式项（R13–R36归档、R37源候选、R32靴B级）；PROJECT_STATE 修正 `R45/H46`→`R45/R46`；R49 交付目录文件与 manifest 未改（保持历史 manifest 完整），勘误写入当前项目文档（role+my-docs）与 R50 README/UPDATES。
- Git 核查（R50 开始时只读）：my-docs branch main，HEAD=origin=`acb7ea6f26f9bdd7a5a2ea035245ecd867aed24f`，ASSET_CATALOG.md 已在 HEAD，工作树干净；git ls-remote origin 与 HEAD 一致；此前网页/Raw 不一致无法从本地复现，按远端 ref 已一致记录（网页缓存可能滞后，不断言）。
- 基线复现（两独立 Blender 进程）：H1/B1/B1_smooth 90/110/115/117/120/122/125 数值与 R48 一致（如 115 .29562/.29225、117 .29419/.34021、120 .29068/.32696、125 .21638/.20720）；B1_smooth 门控实测 115=.5/117=.784/120=1/≥120=1；接口最大分离 ≤1e-6 mu（浮点误差），R27 自交 0（≤125°），但 127/130° 自交 17/24（H1=0）为新发现。
- 稳定性诊断：H1 vs B1_smooth 115/125 差异是确定性局部几何差异（非浮点噪声/采样误差）：最差面索引切换（115: H1 face54 ring1 → B1s face126 ring3；125: H1 face88 ring2 → B1s face127 ring3）；108 顶点位移，最大 0.0226/0.0436 mu、均值 0.0034/0.0065；ring0/ring4 不变，ring2/3 旋转变化（115: 25.69→28.74 / 34.28→38.50；125: 10.49→14.92 / 19.58→26.73）；ring3-4 面面积比下降未转移为自交（≤125），但 127/130 自交新增。
- R50 新方案预筛（均淘汰，未进入完整验证）：P1 gate 后移 ss((A-112)/8)：115 .280（差于 B1smooth .292/H1 .296）、117 .294（丢失 .340 收益）、120 .327、125 .207；P2 120°后向 0.55 衰减（125/130 保持0.55，非归零）：115/117/120 保持，但 122 .180/123 .129/125 .126/130 .066 崩坏；P3=P1+P2：115 .280/117 .294 且 122–130 崩坏；均淘汰。
- 最终：无新候选；保留 **R48 B1_smooth** 为角度适配实验候选（限制：115/125 轻微负收益、127/130 自交 17/24、120 .327 未达 .35/.45），H1 仍为整体最稳参考；不建议进入裤装重适配；R32 鞋靴问题独立未修。
- 持久化：B1_smooth 双全新进程 JSON 一致、关键渲染逐像素一致，`ai3d_review_r50/persistence_validation.json` passed=true。冻结校验 R13–R49 `md5/frozen_end.txt` ALL_OK=true（4599+ 条，历史 manifest 未改）。证据：`ai3d_review_r50/`。

## R51｜膝部实际动作范围评估与人体实验基线收敛
- 性质：GitHub 同步核查 + 动作需求分级 + H1/B1_smooth 综合比较 + 裤装准备度评估 + 基线选择；未修改冻结资产、未建模/改拓扑权重、未做新材料、未启动 R52。
- GitHub 同步核查：R50 结束时本地 HEAD=origin=2eaab28；R51 开始时 `git ls-remote origin`、GitHub API `/commits/main` 与 Raw 读取均确认远端 main = `2eaab28103b74299f6cffe8163ec1f9a1ab96ee1`；三份文档 Raw 与本地 MD5 完全一致（PROJECT_STATE cb6c…、DECISION_LOG 3e56…待更新前缀、ASSET_CATALOG 908a…），且 DECISION_LOG 含 R50 段、ASSET_CATALOG 已为 12 件。GPT 读到旧版本的原因是：文档标题/页眉仍写“截至 R49 / R1–R49 / R49 审计版”，且 PROJECT_STATE §6 仍写 R49 未启动 R50，易被按标题误判为旧版（并非 R50 未推送；旧 11 件文本已不在远端 Raw）。R51 已将三份文档标题/状态更新到 R51 并重新 commit+push；推送后经 commit-pinned Raw 与 GitHub contents API 校验三份 MD5 与本地一致（`git ls-remote` 指向新 HEAD）；注意分支名 Raw URL 存在 CDN 缓存滞后，校验时需用 commit-pinned Raw 或 contents API（详见 `ai3d_review_r51/github_sync_audit.md`）。
- 动作范围分级（游戏实际膝角上限在项目文件中未找到，设计待确认）：A 常规 0–110°（含 sit90/110）必须可靠；B 极限 115–120°（含 sit120）允许有限形变但零自交/无严重穿帮；C 压力 125–130° 仅验证边界。按固定斜俯视战棋站/走/跑/攻/受/倒地/起身/蹲伏/坐姿等定性需求，以 ≤120° 为保守假设。
- H1 vs B1_smooth（R50 复现数据）：A 级完全相同（90 .4287/1.985、110 .3068/2.204、sit110 .3068/cross40）；B 级 B1_smooth 117/118/119/120 minA .3402/.3544/.3492/.3270 优于 H1 .2942/.2932/.2921/.2907，maxE/cross/maxA 相同、无自交、接口 ≤1e-6；115 低 .0034、125 低 .0092（确定性局部真实差异）；C 级 B1_smooth 127/130 自交 17/24，H1 0。
- 几何实验：不新增；R50 P2/P3 已证明 120 后削弱补偿会致 122–130 面级崩坏，无可靠方案避免 127/130 同时保留 117–120 收益；不重复 P2/P3、不强造新候选。
- 基线决策：**推荐 B1_smooth 为下一阶段裤装适配准备的实验人体基线（条件：动作包络上限 ≤120°，设计待确认）；H1 为无上限/≥125° 压力安全备选**；R37 冻结不动；B1_smooth 未冻结。
- 裤装准备度：有条件具备进入下一阶段“裤装适配准备/静态重适配”；R42/R40 裤装均非生产资产、不得直接与 H1/B1_smooth 组合宣称通过；以复制 R42 拓扑 A 为起点按选定人体重算膝/坐姿键与权重；分级验收 A+B（≤120°），C 压力仅记录；R32 鞋靴踝口问题仍独立未修。
- 阶段结论：完成人体实验基线选择与裤装准备度评估；非正式冻结；证据 `ai3d_review_r51/`；项目文档已同步 my-docs 并 push（见 github_sync_audit.md）。

## R52｜游戏动作包络证据审计与人体基线决策准备
- 性质：只读审计 + R50/R51 复数据复核 + 公共文档一致性补充；未修改冻结资产/H1/B1/B1_smooth/R40/R42 裤装、未生成新 Blend、未进 Godot、未调用外部模型、未启动 R53；Echoes-of-Evolution 用户既有修改未触碰。
- 现场审计：Echoes-of-Evolution branch `main` HEAD `1a8f02cf…f02b`，有 6 项用户既有未提交修改（未触碰）；my-docs branch `main` HEAD `57dc716f…528d`，工作区干净；role 非 git 仓库。游戏工程 assets 134（仅 .import/.png/.wav/.jpg）、scenes 10、scripts 178、resources 0、docs 25；全工程 0 个 `.glb/.gltf/.fbx/.obj/.blend/.tres/.anim`；场景节点仅 Node2D/Control/Sprite2D/Camera2D/TileMap 等 2D/UI；scenes/scripts 检索 AnimationPlayer/AnimationTree/AnimationLibrary/Skeleton3D/Skeleton2D/Node3D/MeshInstance3D/Camera3D/CharacterBody3D 命中 0；`battle_unit.tscn` 为 Node2D+Sprite2D，`unit.gd` 移动直接设 position、攻击/受击仅 2D 飘字/闪红、死亡直接 visible=false；家族大厅为 Control UI。
- 证据结论：**游戏工程不存在任何可测骨骼/动画资源，无法实测膝角**；动作证据表全部“无实际资源/不可测量”，站立待机/行走/驻守仅有 `docs/3d_roadmap.md`【暂定】轻量展示意图（B 级，非动画规格），奔跑/起身/蹲伏/深蹲/坐姿等为 D 级；不得把 C/D 级推断写成游戏既定要求。对 `docs/3d_roadmap.md`/`progress_and_todo.md` 等的引用见 `ai3d_review_r52/game_action_envelope_audit.md`。
- 包络建议：方案 A 保守（常规 0–110°、极限 115–120°、压力 125–130°，B1_smooth 优先实验基线）、方案 B 宽包络（>120°，H1 基线）、方案 C 暂不冻结（仅静态拓扑准备、暂停动态绑定）；三方案已比较战棋/家族/倒地起身深蹲/成本/基线/自由度/返工。**推荐方案 A 作为设计约束（待用户/GPT 确认），明确不是已验证游戏事实**；确认前不进入动态绑定生产。
- H1 vs B1_smooth 复核（复用 R50/R51 数据，无新几何）：A 级 90/110/sit110 完全一致；B 级 117/118/119/120 minA B1s `.3402/.3544/.3492/.3270` vs H1 `.2942/.2932/.2921/.2907`，sit120 `.3270/.2907`，maxE/p95/cross/maxA 与 H1 相同、self=0、接口 H1=0/B1s ≤1e-6 mu；115 轻微负收益 −0.0034、125 −0.00918 为确定性局部差异；C 级 127/130 B1s self 17/24（H1=0）。**不推翻 R51：B1_smooth 仍为 ≤120° 首选，H1 仍为 >120° 安全回退**；B1_smooth 状态明确为“R48 实验候选；R51 在动作包络 ≤120° 条件下推荐用于下一阶段裤装适配准备；未冻结、不可直接作为正式生产资产”。
- 裤装准备度：R42 拓扑 A（2383v/2336 quads/3 边界环）可作静态起点副本；几何/拓扑/UV/材质/边界环可继承，16 个髋/外展/内收/交叉键保留参考并需复测；**14 个膝/坐姿修正键及其驱动/DQS/碰撞参数不能直接继承**，须按选定人体重算；需重建人体-裤装膝/坐姿形变对应；可先做静态间隙/拓扑/接口验证；最终人体绑定与动态验收待包络/人体验证确认；R32 鞋踝问题独立未修；不改 R40/R42 原件。
- 文档一致性修正：**保留 `ASSET_CATALOG.md` R49 审计版标题及 R49 审计时间点，不覆盖历史快照**；追加 §0.1 “历史快照属性与 R51/R52 状态补充”，明确 B1_smooth 条件推荐状态与游戏无动画证据；`PROJECT_STATE.md` 更新至 R52；`DECISION_LOG.md` 更新至 R1–R52 并追加本条。三份文档已同步 my-docs 并 push；commit-pinned Raw 核验见 `ai3d_review_r52/document_sync_audit.md`。
- 阶段结论：动作包络证据审计完成（无实际动画证据）；人体基线复核支持 R51 条件推荐；可进入裤装静态拓扑/间隙/接口准备，不可进入动态绑定生产；证据 `ai3d_review_r52/`。

## R53｜裤装静态重适配与基础结构验证
- 性质：R42 拓扑 A → B1_smooth Rest 的静态重适配实验；允许新实验 Blend；未修改 R13–R37/R40/R42/R37 冻结/H1/B1/B1_smooth/R32 等历史资产，未制作膝/坐姿修正键，未进入正式动态绑定，未处理 R32 踝口、未进 Godot、未调用外部模型、未启动 R54。R52 后已确认当前资产生产采用方案 A（常规 0–110°、极限 115–120°、压力 125–130°；仅为资产验收约束）。
- 现场/空间核对：B1_smooth（MD5 `4c42ef0a…`）、H1（`99a85540…`）、R42 人体（`c1a53e21…`）、R42 裤装/组合（`cd94e070…`）、R40 裤装（`6da66437…`）、R37 冻结（`8512de7d…`）、R32 靴（`48433dd5…`）文件实际存在且 MD5 正确；B1_smooth、R42 人体/裤装、R40 裤装、R37 冻结的 Rest 世界坐标逐对象哈希、51 骨 Rest 哈希、原点/缩放/模型空间完全一致（无坐标差异，无需缩放平移）。
- 继承复核：R42 拓扑 A 为 `R39_Pants_Base`：2383v/4720e/2336 quads（100% 四边）、3 边界环（腰口 z=-1.2、左/右裤口 z=-3.61，各 32 顶点，共 96）、2 材质槽（Cloth 2208/Waistband 128）、UVMap 1 层、权重 8 组（max 3 影响、sum=1.0）；可作为 B1_smooth 静态起点，无需重建拓扑。三边界环相对 R42 零位移；人体 89 个非裤装对象签名与 B1_smooth 完全一致（51 骨；R26 12 键/11 驱动×2、R27 9 键/8 驱动×2 保留）。
- 静态重适配：新 `ai3d_review_r53/R53_Pants_Static_B1Smooth.blend`（1,837,934 bytes，MD5 `b878073515a92de22e2c94723868342f`，experimental）：复制 R42 拓扑 A Basis，剔除 R42 全部 31 个 shape keys/驱动（不继承 14 个膝/坐姿键、旧驱动、DQS/碰撞参数）；仅对臀髋带 z∈[-2.04,-1.36] 667 顶点做局部平滑收紧（目标余量 .040 mu、factor .92、smooth 5、1 pass；最大位移 .05110 mu；边界环/腰口/大腿中下/膝/小腿/裤口不动）。淘汰试验：P3/P4 多轮收紧（长宽比 8.95/7.01、UV 拉伸 1.08/.985）、P5 迭代发散（穿透 −.168）、X1–X3 水平收紧（自交 1/18/51、长宽比 37–285）；P10=FINAL 采用。
- 静态结果（等级 **B**）：0 穿透顶点、0 裤装×人体三角相交、0 自交、0 非流形、0 法线翻转（基线 1→0）、100% 四边、长宽比 max 4.13（基线 4.18）、UV 0 越界/0 重叠/0 零面积；间隙 min/median/mean/p95/max = .02053/.03806/.04138/.06338/.10948（基线 .02407/.03821/.04575/.09579/.15545）；最大间隙 −29.6%、p95 −33.8%；残余局部宽松 36 顶点 >.080 mu（13 >.100，max .10948≈38.8mm）；UV 右腿整岛镜像绕向、max 拉伸 .748（基线 .649）；静态等级 B（基本合格、有明确局部问题，可进入有限动态预研）。裤口对靴筒静态间隙 .0150–.0165、0 相交；R32 踝口问题仍未修。
- 持久化：3 个全新 Blender 进程（构建保存 → 进程1 打开/另存 → 进程2 打开/另存 → 进程3 打开）；对象/拓扑/材质/UV/位置尺寸指纹完全一致（90 对象/64 mesh/1 armature/44 材质/0 action；裤装 0 键/0 驱动），关键渲染 pixel_hash 一致（`edd11029…`）；`data/persistence_verification.json` passed=true。
- 动态预研（仅假设，未验证）：膝带 7 环×32 列/腿（间距 .0525 mu，前 280/后 168 顶点）、裆髋对角过渡（305 对角边）、前髋收紧后 min gap .0205 需重点测 hip45/60/75/90 穿透风险；下一轮建议先无键动态基线→按 B1_smooth 重算膝/坐姿/髋键与权重，严禁继承 R42 键/驱动/DQS/碰撞参数，A+B 分级验收、C 仅压力记录；不把静态 B 级当动态通过，不进入正式动态绑定。B1_smooth 仍为当前实验人体基线（未冻结）；H1 保留回退、无需重新评估、不得推断适用。
- 文档更新：`PROJECT_STATE.md` 更新至 R53；`DECISION_LOG.md` 更新至 R1–R53 并追加本条；`ASSET_CATALOG.md` 保留 R49 审计版标题与历史条目，新增 §0.2 R53 裤装静态候选（experimental；来源/路径/MD5/状态）。三份文档同步 my-docs 并 push，commit-pinned Raw 核验见 `ai3d_review_r53/document_sync_audit.md`。
- 冻结校验：开始/结束 R13–R52 历史 manifest + 输入资产全部一致（ALL_OK=true，详见 `md5/frozen_start.json`/`md5/frozen_end.json`）；证据：`ai3d_review_r53/`。
