# 项目状态总览（截至 R51 动作范围决策后）

> 只写现场已核实事实；详细证据见各轮目录与 `ASSET_CATALOG.md`。最后更新：R51（全量盘点之后的动作范围评估与人体基线选择；GitHub 文档同步见 R51 报告）。**“只读保护”不等于“正式生产冻结”。**

## 1. 项目定位与长期目标
《兽裔王朝》3D 战棋角色资产：正常比例二次元人形兽裔，模块化、可绑定、可复用；目标管线：基础人体（上下半身+髋/膝）→ 基础裤装/鞋靴 → 多族/职业服装 → Godot 集成（尚未开始）。当前线采用 51 骨 `R37_Armature` 与模型空间单位 `mu`（1.75 m 标准 = 4.936438 mu，0.354507 m/mu；1.70–1.80 m 为未来身高变体范围；禁止缩放冻结人体解决服装问题）。

## 2. 当前生产基线（严格区分）
- **当前 51 骨 AI 3D 线唯一正式生产冻结**：`character_base_frozen/hipbase_R37_frozen_v1.blend`（A，R38 冻结，MD5 `8512de7d…`；51 骨、89 对象、Hip45/60/75/90 精确驱动、接口偏差0、双会话通过）。范围是髋部基础人体；不含 R41–R48 膝部实验键，不含正式裤装/鞋靴定版。
- **旧线 `tiger_warrior/`（独立、不兼容当前 51 骨/mu 线）正式冻结**：`72_round67/baseline/base_human_v1.blend`（旧 55 骨女性基础人体 v1，A，MD5 `60f87351…`）+ `asset_registry.json` 中 12 件 production/frozen 虎族战士装备/发型/兽耳（旧 BONESTD_v1 55 骨，1.70m 级）。当前线**不得**直接混用旧线骨架/装备。

## 3. 当前实验基线（全部未冻结，不可当生产资产）
- **人体综合参考 H1**：`ai3d_review_r44/human_shared_envelope/R44_人体候选.blend`（MD5 `99a85540…`；R26/R27 共享包络 30–110° + 120° R42 键）：90 minA .429/emax1.99、110 .307/2.20、120 .291/2.91、sit110 cross40、接口0；仅人体参考，**不能直接配 R42 裤装**（R44 组合严重回归）。
- **R47 B1**：`ai3d_review_r47/experiments/B_interface_constraint/R47_B1.blend`（MD5 `3eda0d03…`）：120° Hermite 位移约束，120 minA .327/maxE 2.906/cross24 不变/接口0；115 .292、125 .207 轻微副作用。
- **R48 B1_smooth**：`ai3d_review_r48/experiments/B1_angle_adaptation/R48_B1_smooth.blend`（MD5 `4c42ef0a…`）：120 .327、117/118/119 .340/.3544/.3492、maxE 2.906、cross 24/68、接口0、90/110/sit110 保留；115 .292、125 .207 轻微副作用仍在；未冻结。**R50 复核**：127/130° 自交 17/24（H1=0）；P1/P2/P3 角度方案预筛失败。**R51 决策：在动作包络 ≤120°（设计待确认）前提下，选为下一阶段裤装适配准备的推荐人体实验基线；若需 >120°/无法确认上限，则改用 H1（无自交至130°）作蓝本。**
- **裤装实验**：R40 `ai3d_review_r40/experiments/candidates/R40_pants_final_candidate.blend`（历史膝键基线）；R42 `ai3d_review_r42/R42_裤装候选.blend`（与 R42 人体配套；与组合验证同 MD5 `cd94e070…`）；均未达正式动态绑定，拉伸 2.45–3.01 未<2.0、自交未清零；R44 P1/P2 局部平滑无净收益淘汰。
- **最可靠组合**：R42 人体 + R42 裤装（`ai3d_review_r42/R42_组合验证.blend`）；R32 基础靴为 B 级历史只读参照（`ai3d_review_r32/experiments/R32_boot_assembly.blend`，MD5 `48433dd5…`），不是正式生产冻结，踝口动态问题未修。

## 4. 各模块生产状态
- 上半身：R13–R24 模块链完成；R24 上半身 43 骨/36 网格，等级 **B**（审查包已更正误写 A）；R37 冻结人体继承其上半身。
- 下半身：R25 骨盆（PELVIS_SOCKET 122点）→ R26 大腿 → R27 膝（396v/360quads/11环×36列，KNEE_SOCKET/SHIN_SOCKET）→ R28 小腿 → R29/R30 脚掌+五趾（R30 阶段等级 A，未入正式冻结）→ R31/R32 鞋靴（B 级基础模块通过）；接口环各 36 点，Rest 偏差 0。
- 髋部：R34–R37 收敛，R37 候选于 R38 正式冻结（见 §2）。
- 膝部：R41 渐进键→R42 协同→R43 诊断→R44 H1→R45/R46 淘汰/机理性诊断→R47 B1→R48 B1_smooth→R49 盘点→R50 稳定性复核→R51 动作范围评估与基线选择；均实验；120° minA 最佳 .327（未达 .45/.35），115/125 轻微副作用，127/130° 自交 17/24（仅 B1_smooth）。根因为 ring0 接口运动/ring1–2 权重过渡/渐进目标边界层耦合（R46/R48）。
- 动作范围分级（R51，游戏实际膝角上限设计待确认）：**A 常规 0–110°（含 sit90/110）必须可靠；B 极限 115–120°（含 sit120）允许有限形变但零自交/无严重穿帮；C 压力 125–130° 仅验证边界，不要求牺牲常规质量**。H1 与 B1_smooth 在 A 级相同且可靠；B 级 B1_smooth 117–120 minA .340/.3544/.3492/.327 显著优于 H1 .294/.292/.291（maxE/cross 相同、无自交）；C 级 H1 无自交，B1_smooth 127/130 自交 17/24。
- 旧线其他：猫娘旧成品 `tiger_warrior/05_final/catgirl_final.glb`（20骨验证）；男性基础人体 round80 候选（B，experimental）；男性头 round83 B（PolyOne 视觉基准）/84–87 C失败/91 根因；尾巴/尾孔裤/控制器 experimental；旧线全部明细见 `ASSET_CATALOG.md` §4。
- 未开始/无可靠生产基线：正式裤装动态绑定、膝部最终机制、R32 踝口修复、当前线正式鞋靴/护具/头发/兽耳/尾巴/武器、多族与职业服装、Godot 集成。

## 5. 关键遗留问题
1. 膝部 120° minA（最佳 .327）未达目标、115/125 副作用；110→120 接口机制切换未消除；H1/B1/B1_smooth 均实验。
2. 裤装自交/拉伸 >2.0 未解；R42 裤装键与 R42 膝形强耦合，不能用于 H1/B1；需按最终人体重适配。
3. R32 鞋靴踝口：鞋筒 100% ankle vs 小腿 shin，±20° 鞋筒×小腿约 88/86 对相交，未修、未标通过。
4. 旧线男性二次元头未通过（PolyOne 颈残段/许可待确认）；旧线 55 骨/单位与当前线不兼容。
5. 历史文档冲突：R33 尺度文档 1.75m 仍写提案；R45–R48 manifest 自引用条目旧哈希；R44 组合验证文件与 H1 同 MD5（对象级待确认）。

## 6. 下一步方向（R51 后，待审查下发，未启动 R52）
- 人体/裤装：先确认游戏膝部实际动作包络（设计待确认）；若确认 ≤120°，以 B1_smooth 为人体实验基线、以 R42 裤装拓扑 A 副本为起点重适配裤装膝/坐姿键与权重并做分级验收（常规 A + 极限 B）；若需 ≥125°，改用 H1 并另立大角度膝部机制任务。不得直接把 H1/B1_smooth 与 R42 裤装组合宣称通过；R42/R40 裤装均非生产资产；R32 鞋靴踝口问题独立未修。
- 裤装：待人体稳定后重算膝/坐姿键并做动态验收；不重做整套/不拆模块，除非证据。
- 禁止：改冻结资产/历史报告/模型脚本；调用外部模型；进 Godot；自动启动下一轮。

## 7. 重要资产索引入口
- 全量资产目录与分类：`ASSET_CATALOG.md`（R49 产出，公共文档仓库同步）
- 决策历史：`DECISION_LOG.md`；全量盘点：`ai3d_asset_catalog_r49/README.md`
- R1–R12/R13–R48 轮次索引：`ai3d_asset_catalog_r49/HISTORICAL_ROUND_INDEX.md`；依赖/风险：`ASSET_DEPENDENCY_MAP.md`；差异清单：`DISCREPANCY_REPORT.md`；文件清单：`ai3d_asset_catalog_r49/inventory.json`
- 正式冻结：`character_base_frozen/hipbase_R37_frozen_v1.blend`（当前线）；`tiger_warrior/72_round67/baseline/base_human_v1.blend` + `tiger_warrior/asset_registry.json`（旧线）
- R51 动作范围/基线决策/裤装准备度：`ai3d_review_r51/{README.md,motion_range_requirements.md,H1_B1_smooth_comparison.md,pants_readiness_assessment.md,baseline_decision.md,github_sync_audit.md}`
- 实验：H1 `ai3d_review_r44/human_shared_envelope/R44_人体候选.blend`；B1 `ai3d_review_r47/experiments/B_interface_constraint/R47_B1.blend`；B1_smooth `ai3d_review_r48/experiments/B1_angle_adaptation/R48_B1_smooth.blend`；裤装 `ai3d_review_r40/experiments/candidates/R40_pants_final_candidate.blend`、`ai3d_review_r42/R42_裤装候选.blend`
- 历史轮次目录：`ai3d_review_r1/`…`ai3d_review_r48/`；早期管线：`tiger_warrior/`
