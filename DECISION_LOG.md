# 项目决策日志（R1–R49）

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
- 主要发现：全量扫描 role 11,896 文件 / 13.2GB / 58 个建模相关顶层目录 + tiger_warrior 107 子目录；R13–R48 manifest 4599 条一致；关键 37 项 MD5 核对（冻结/候选/旧线 registry 全部一致）；PROJECT_STATE 原把只读保护误归正式冻结、遗漏 R1–R12 与旧线 `tiger_warrior`、R40“最佳裤装”表述需修正；旧线 registry 29 条（1 baseline+12 production+16 experimental；更新至round87，round88–91未入）；PolyOne 许可待确认；my-docs 更新前干净，本轮更新三文档未提交/未推送；Echoes-of-Evolution 用户既有修改未触碰。
- 保留/状态：当前线正式冻结仅 `character_base_frozen/hipbase_R37_frozen_v1.blend`（A）；旧线正式冻结 `base_human_v1`+12件装备（A，独立不兼容）；H1/R47 B1/R48 B1_smooth/R42裤装均实验未冻结。
- 交付：`/Users/wanshi/Documents/role/ai3d_asset_catalog_r49/`（README、FULL_DIRECTORY_INVENTORY、ASSET_CATALOG、HISTORICAL_ROUND_INDEX、ASSET_DEPENDENCY_MAP、DISCREPANCY_REPORT、inventory.json/csv、key_checksums.json、manifest_integrity_R13_R48.json、UPDATES.md）；同步文档：role 根与 `/Users/wanshi/Documents/github/my-docs/{PROJECT_STATE,DECISION_LOG,ASSET_CATALOG}.md`。
- 阶段等级：本轮为审计/档案补全，不改变任何技术候选阶段；旧线/当前线证据缺口见 DISCREPANCY_REPORT。
