# ASSET_CATALOG — 《兽裔王朝》建模资产总目录（R49 审计版）

> 生成：R49 只读盘点。只记录已验证事实；`报告支持`=来自历史 README/报告，未在本轮重开二进制逐项测量；`文件确认`=本轮现场路径/大小/MD5 或报告目录实际存在；`状态不明`=证据不足。所有 MD5 见 `key_checksums.json`、历史 manifest 原样保留。

## 0.1 历史快照属性与 R51/R52 状态补充（追加说明，不改写 R49 审计原文）

- **本文件是 R49 只读盘点快照（R49 审计版）**：保留 R49 审计时间点及 R49 现场条目，不为了标题统一而覆盖 R49 历史审计信息；`§0–§5` 的 R49 原文与原始证据继续保留。**当前资产状态总览以 `PROJECT_STATE.md` 与 `DECISION_LOG.md` 为准**；本文件在 R49 之后的变化只在本节追加说明，不回改历史条目。
- **R50 复核补充**：R48 B1_smooth 127°/130° 自交 17/24（H1=0），115°/125° 相对 H1 为确定性轻微负收益（minA −0.0034/−0.0092）；R50 预筛 P1/P2/P3 全部淘汰，无新候选优于 B1_smooth。
- **R51/R52 状态补充（B1_smooth 准确资产状态）**：**R48 实验候选；R51 在动作包络 ≤120° 条件下推荐用于下一阶段裤装适配准备；未冻结、不可直接作为正式生产资产。** R51 条件：≤120° 时 B1_smooth 为人体实验基线，H1 为 >120°/无上限安全回退；两者均未冻结。
- **R54 人体键异常补充（B1_smooth/H1/R47 B1/R53）**：R54 无键动态基线发现 R44 H1 起 R26_Thigh Knee30–110 修正键异常（R42 原键 235v/0.005–0.020 mu 膝上带 → R44 起 315–322v/0.2868–1.0103 mu 覆盖整条大腿；R26 自交 48–140、minA .2707、emax 20.04）；R27 指标仍有效，但 **B1_smooth 的“当前推荐人体基线”状态暂挂起，须先修复 R26 键并复验；H1 共享同缺陷，需同批复评**；R37 冻结与 R42 人体 R26 正常。
- **R55 追溯/修复补充（experimental）**：首次异常轮次 **R44**；根因 `r44_build_human.py` A2 共享 s 场 `'SOCKET' in g.name` 误匹配 **HIP_SOCKET**（s_eff=0→fshared=.528225→大腿根环绕膝旋转约 .528×膝角；含 bug 公式复现 B1_smooth 实际键误差 ≤2.9e-7）；R42 12% 原键不兼容 H1 R27 共享接口（A/B 接口分离 .1505 淘汰）；最终修复候选 **`R55_B1Smooth_R26_Fix_C.blend`（MD5 `efddc4ca48279fc1f09aa726b059a4dc`，experimental，未冻结）** 通过人体验收（R26 self 0/45 姿态、R27 指标与 B1_smooth 逐值相同、117–120 收益保留、接口 0/≤2e-6）；**原 B1_smooth 文件未改仍异常；H1 原件仍异常需同法修复；R53 裤装在 Fix_C 上的干净无键基线已复测（body −17.6%/pen −16.6%，仍等级 C）**。
- **R52 动作包络审计补充**：只读审计 `Echoes-of-Evolution` 游戏工程：纯 2D，0 个 3D/骨骼/动画节点，0 个 GLB/GLTF/FBX/OBJ/Blend/anim 资源，无可测膝角（详见 `ai3d_review_r52/game_action_envelope_audit.md`）。因此 ≤120° 只是**推荐设计约束（待用户/GPT 确认）**，不是游戏既定事实；B1_smooth 的条件推荐仍以该设计确认为前提。
- **裤装状态（不变）**：R40/R42 裤装均为 C 实验、非生产资产；R42 裤装仅在 R42 人体组合下验证有效，不能解释为 H1/B1_smooth 下的有效结果；R42 拓扑 A 可作为下一阶段静态适配工作副本起点，但膝/坐姿键与驱动必须按选定人体重新适配。

## 0.2 R53 裤装静态候选（experimental，追加登记；不改写 R49 目录）

| 字段 | 内容 |
|---|---|
| 资产名 | **R53_Pants_Static_B1Smooth**（R42 拓扑 A 的 B1_smooth 静态重适配实验候选） |
| 路径 | `/Users/wanshi/Documents/role/ai3d_review_r53/R53_Pants_Static_B1Smooth.blend`（同内容副本 `ai3d_review_r53/experiments/R53_Pants_Static_B1Smooth_FINAL.blend`） |
| 大小 / MD5 | 1,837,934 bytes / `b878073515a92de22e2c94723868342f` |
| 来源 | 人体：`R48_B1_smooth.blend`（89 个非裤装对象、51 骨、人体键/驱动/Rest/接口保持不变）；裤装：`R42_裤装候选.blend::R39_Pants_Base`（R42 拓扑 A，仅复制静态 Basis，剔除 R42 全部 31 个 shape keys 与驱动） |
| 对象/拓扑 | `R53_Pants_Static_B1Smooth` 对象：2383v / 4720e / 2336 quads（100%）、3 边界环（96 顶点，相对 R42 零位移）、2 材质槽（`M_R39_Pants_Cloth` 2208 面、`M_R39_Pants_Waistband` 128 面）、1 UVMap（3 UV 岛，右腿整岛镜像）；无任何 shape keys、无驱动、仅 Armature 修改器指向 `R37_Armature`；权重 8 组、max 3 影响、sum=1.0 |
| 静态适配 | 仅臀髋区 667 顶点局部平滑收紧（最大位移 0.05110 mu，1.75m 单位 mu）；未改腰口/大腿中下/膝/小腿/裤口及边界环 |
| 静态结果 | 0 穿透、0 裤装×人体三角相交、0 自交、0 非流形、0 法线翻转；最大间隙 .15545→.10948 mu、p95 .09579→.06338 mu；**静态等级 B**（残余局部宽松 36 顶点 >.080 mu，13 >.100；UV max 拉伸 .748）；三新进程持久化 JSON+像素一致 |
| 状态 | **experimental（C 实验/静态候选）；未冻结；非 production；未做膝/坐姿/髋动态键，未进入动态绑定；不得推断 H1 适用** |
| R54 动态基线补充 | R54 以 R53 为唯一裤装输入、B1_smooth 真实驱动做 60 姿态无键动态基线：A 级 36/36 姿态均出现裤装自交/裤装×人体相交/穿透（A 级中位自交 86/相交 466/穿透 110，最深 −0.196；sit_both110 自交 365/相交 2086/穿透 457/深 −0.187），B/C 同样严重；**动态预研等级 C**；裤装自身纯 LBS 折叠独立于人体键（自交 on/off 完全一致）；人体 R26 膝键异常显著污染结果；**仍无 Shape Keys/未冻结/非生产**，详见 `ai3d_review_r54/` |
| R55 干净基线补充 | 在修复候选 C 人体 + R53 原始裤装上重测同 60 姿态：body_pairs 总量 38,053→31,344（−17.6%）、穿透顶点 9,073→7,569（−16.6%）；37/60 姿态改善、23 不变、0 变差；A 级中位 self 86/body 321/pen 97.5；裤装自身 self/edge/area 60 姿态逐值不变；A 级仍 29/36 自交、35/36 相交/穿透；悬空≥.12 3630→4387（+20.9%，原有静态余量暴露）；**动态预研等级仍 C；仍无裤装 Shape Keys/未冻结/非生产**，详见 `ai3d_review_r55/` |
| 证据 | `ai3d_review_r53/{README.md,pants_static_adaptation.md,dynamic_readiness.md,asset_registry.md,data/,screenshots/,md5/}`；`ai3d_review_r54/` |

## 0.3 R54 实验资产（experimental/diagnostic，追加登记；不改写 R49 目录）

| 资产 | 路径（相对 role） | 大小 | MD5 | 状态/说明 |
|---|---|---:|---|---|
| R53 最终候选（只读输入） | `ai3d_review_r53/R53_Pants_Static_B1Smooth.blend` | 1,837,934 | `b878073515a92de22e2c94723868342f` | 未改；R54 唯一裤装输入 |
| R54 无键基线副本 | `ai3d_review_r54/experiments/R54_NoPantsKeys_Baseline.blend` | 1,838,064 | `359110e6bd0277938e0f75afbcbf482a` | **experimental**；R53 副本 + 场景标记；裤装 0 键/0 驱动；人体真实驱动；非生产/未冻结 |
| R54 人体键关闭诊断副本 | `ai3d_review_r54/experiments/R54_Diag_HumanKeysOff.blend` | 1,838,205 | `b6a7c71961a49b3d3ecc15679c5faa97` | **DIAGNOSTIC ONLY（非验收）**；R26/R27 38 个 shape key 驱动 mute、38 键值归零；已重开验证 |
| R54 持久化回存副本 1/2 | `ai3d_review_r54/experiments/R54_persist_roundtrip1.blend` / `...2.blend` | 1,838,043 / 1,838,067 | `b59dc628fde711f6f7365b998f24a10e` / `4781b3c145989a0eb7f9c09a120909ce` | 持久化验证用再次保存副本；数据指纹与基线一致；非新版本 |
| R54 数据/报告 | `ai3d_review_r54/{README.md,dynamic_baseline.md,weight_audit.md,deformation_diagnosis.md,shape_key_plan.md,document_sync_audit.md,data/,screenshots/,md5/}` | — | 见 `md5/r54_manifest.txt` | 证据；全部实验/诊断属性，**无新生产/冻结资产** |

## 0.4 R55 R26 修复实验候选与干净基线（experimental；追加登记，不改写 R49 目录）

| 资产 | 路径（相对 role） | MD5 | 状态/说明 |
|---|---|---|---|
| **Fix_C（最终修复候选）** | `ai3d_review_r55/experiments/R55_B1Smooth_R26_Fix_C.blend` | `efddc4ca48279fc1f09aa726b059a4dc` | **experimental 人体修复候选，未冻结**；仅修 R26 Knee30–110（A2 HIP_SOCKET 误匹配修复）；R27/B1Angle/Knee120/Hip/驱动不变；通过人体验收（R26 self 0、R27 指标全等 B1_smooth、接口 0/≤2e-6）；非 production |
| Fix_A（淘汰） | `ai3d_review_r55/experiments/R55_B1Smooth_R26_Fix_A.blend` | `c7f842b7c2409a4f674652cb6aaa3876` | 严格恢复 R42 R26 键；KNEE 接口分离 .150539、R26×R27 交叉新增 → 淘汰 |
| Fix_B（淘汰） | `ai3d_review_r55/experiments/R55_B1Smooth_R26_Fix_B.blend` | `3fdcfe5ce3dcd245cfa69aa383c072ef` | R42 公式独立重算（与 R42 ≤6e-8 等价 A）→ 同接口问题淘汰 |
| C0 零位移对照（淘汰） | `ai3d_review_r55/experiments/R55_Trial_C0_zero_R26Knee.blend` | `93f5f12c5af5933bf30b4c51e97e6ba5` | 关闭 R26 Knee30–110；接口分离 .150539/R26×R27 交叉 84/100 → 淘汰 |
| R55 干净裤装基线 | `ai3d_review_r55/experiments/R55_Pants_CleanBaseline_FixC.blend` | `0af453ccb5c8a7b74ede4fe1b4ab22cf` | **experimental**；Fix_C 人体 + R53 原始裤装（0 键/0 驱动/原权重/原拓扑）；R55 60 姿态复测用；非生产/未冻结 |
| R55 持久化副本 | `ai3d_review_r55/experiments/R55_persist_{FixC,PantsClean}_{1,2}.blend` | 见 `data/key_files_md5.json` | 持久化验证回存副本；非新版本；非生产 |
| R55 数据/报告 | `ai3d_review_r55/{README.md,r26_root_cause_audit.md,r26_fix_comparison.md,human_validation.md,pants_clean_baseline.md,next_stage_plan.md,document_sync_audit.md,data/,screenshots/,md5/}` | 见 `md5/r55_manifest.txt` | 证据；全部 experimental/diagnostic，**无新生产/冻结资产** |

## 0.5 R56 裤装局部机制预研实验资产（experimental；追加登记，不改写 R49 目录）

| 资产 | 路径（相对 role） | MD5 | 状态/说明 |
|---|---|---|---|
| R56 主基线 W0 | `ai3d_review_r56/experiments/R56_Baseline_W0.blend` | `0af453ccb5c8a7b74ede4fe1b4ab22cf` | = R55 CleanBaseline 字节副本（Fix_C 人体 + R53 原始裤装 0 键 0 驱动）；唯一主对照；experimental/未冻结/非生产 |
| W1 knee_back 权重 | `ai3d_review_r56/experiments/R56_W1_knee_back.blend` | `efcc1d2e8a47515733d1ee8f45c13341` | experimental；仅 90 knee_back 顶点权重平滑；**无净收益淘汰**；非生产/未冻结 |
| W2 front_hip 权重 | `ai3d_review_r56/experiments/R56_W2_front_hip.blend` | `acef29a4e31640694add6ff58c8339d9` | experimental；front_hip 317v+1环 60v thigh 偏置；**严重回归淘汰**；非生产/未冻结 |
| K1 膝原型（受限版） | `ai3d_review_r56/experiments/R56_K1.blend` | `24d94b32c9e3210a5fc074f85fa8db02` | experimental；13 块（Basis+12 键）仅膝前碰撞外推；**无净收益/emax 恶化淘汰**；非生产/未冻结 |
| K2 髋/裆原型 | `ai3d_review_r56/experiments/R56_K2.blend` | `23256599b8eeb36e46abb4cc0c808f78` | experimental；8 键+Basis；**自交/拉伸回归淘汰**；非生产/未冻结 |
| K4 坐姿原型 | `ai3d_review_r56/experiments/R56_K4.blend` | `00a9142e2c0dd84c16ce50fd3b71b14c` | experimental；6 键+Basis；穿透降但**自交/拉伸/翻转崩坏淘汰**；非生产/未冻结 |
| R56 组合候选 | 未生成 | — | 单原型均无净收益/触发停止规则，按任务规则未执行组合 |
| R56 持久化副本 | `ai3d_review_r56/experiments/R56_persist_{W0,K1,K2,K4}_*.blend` | 见 `data/key_files_md5.json` | 持久化回存副本；非新版本；非生产 |
| R56 数据/报告 | `ai3d_review_r56/{README.md,baseline_reproduction.md,acceptance_thresholds.md,weight_comparison.md,static_clearance_audit.md,K1_knee_prototype.md,K2_hip_crotch_prototype.md,K4_sitting_prototype.md,combined_prototype_audit.md,final_comparison.md,next_stage_plan.md,document_sync_audit.md,data/,screenshots/,md5/,manifest/}` | 见 `md5/r56_manifest.txt` | 证据；全部 experimental/diagnostic，**无新生产/冻结资产** |

## 0.6 R57 膝后七环机制诊断资产（experimental/diagnostic；追加登记，不改写 R49 目录）

| 资产 | 路径（相对 role） | MD5 | 状态/说明 |
|---|---|---|---|
| R57 W0 基线副本 | `ai3d_review_r57/experiments/R57_W0.blend` | `0af453ccb5c8a7b74ede4fe1b4ab22cf` | = R56 W0 字节副本（Fix_C 人体 + R53 原始裤装 0 键 0 驱动）；experimental/未冻结/非生产 |
| R57 D1 权重敏感性诊断 | `ai3d_review_r57/experiments/R57_W_D1_localband.blend` | `3a0366fb041e61aa5ca8a3124ba0774e` | **仅诊断**；band1 后扇区 44v shin 权重向配对均值收敛 50%；无净收益、权重方向停止；非候选/非生产/未冻结 |
| R57 结构化原型 | **未生成** | — | 离线模型证明现有七环在 110/120° 几何不可行（L=.320<θr .367/.400；R_center<r），按任务优先拓扑/结构方案、未用 Shape Keys 掩盖；无原型 Blend |
| R57 持久化副本 | `ai3d_review_r57/experiments/R57_persist_{W0,D1_1}.blend` | 见 `data/key_files_md5.json` | 持久化回存副本；非新版本；非生产 |
| R57 数据/报告 | `ai3d_review_r57/{README.md,baseline_reproduction.md,seven_ring_topology_audit.md,ring_deformation_analysis.md,arc_length_analysis.md,weight_sensitivity_audit.md,fold_mechanism_research.md,prototype_validation.md,final_comparison.md,next_stage_plan.md,document_sync_audit.md,data/,screenshots/,md5/,manifest/}` | 见 `md5/r57_manifest.txt` | 证据；全部 experimental/diagnostic，**无新生产/冻结资产** |

## 0.7 R58 膝后结构方案比较实验资产（experimental/diagnostic；追加登记，不改写 R49 目录）

| 资产 | 路径（相对 role） | MD5 | 状态/说明 |
|---|---|---|---|
| R58 W0 基线副本 | `ai3d_review_r58/experiments/R58_W0.blend` | `0af453ccb5c8a7b74ede4fe1b4ab22cf` | =R57 W0 字节副本；实验/未冻结/非生产 |
| A1 增环1/腿 | `ai3d_review_r58/experiments/R58_A1.blend` | `ed01a1e3a2fd8d4679a65802a93b7b96` | experimental；band1 加1环+后鼓.035，静态通过、动态严重回归→D 淘汰 |
| A2 增环2/腿 | `ai3d_review_r58/experiments/R58_A2.blend` | `d1cb825c4bdfe00f0bbe5b7777336e1b` | experimental；band1 加2环+后鼓.032，静态通过、动态严重回归→D 淘汰 |
| B1 非均匀重排 α.35 | `ai3d_review_r58/experiments/R58_B1.blend` | `2888f6dc08f8b414787166b718adcb1f` | experimental；静态通过，局部混合收益无整体净收益→诊断淘汰 |
| **B2 非均匀重排 α.70（最佳C诊断）** | `ai3d_review_r58/experiments/R58_B2.blend` | `68bda74a74470892f2aff0b247686838` | **experimental C级诊断候选**；knee90 self41→0、A self −16.4%/pen −5.7%，但110/115 body/fold/sit 限制、未达R56阈值；非生产/未冻结 |
| C1 后缩5% | `ai3d_review_r58/experiments/R58_C1.blend` | `2323775f6fb81bc2e56c056349878a30` | experimental；无净收益→淘汰 |
| C2 后外鼓.03 | `ai3d_review_r58/experiments/R58_C2.blend` | `0c764aff8a4efa637f85a1af9bdf36d6` | experimental；高角自交/折叠暴增→D 淘汰 |
| C3 后外+前内 | `ai3d_review_r58/experiments/R58_C3.blend` | `914307f0089deb2889cac744d87f34a9` | experimental；严重回归→D 淘汰 |
| 组合候选 | 未生成 | — | 无路线达明确整体净收益/阈值，未进入组合 |
| R58 AI 输入/输出 | `ai3d_review_r58/ai_inputs/`、`ai_outputs/` | 空清单 | 混元/Tripo 已核验凭据/余额，均 0 次生成提交；未保存任何密钥 |
| R58 持久化副本 | `ai3d_review_r58/experiments/R58_persist_{W0_1,B2_1,B2_2}.blend` | 见 `data/key_files_md5.json` | 持久化回存副本；非新版本/非生产 |
| R58 数据/报告 | `ai3d_review_r58/{README.md,baseline_reproduction.md,arc_length_model_review.md,structure_design_comparison.md,ring_addition_audit.md,ring_redistribution_audit.md,cross_section_geometry_audit.md,ai_geometry_exploration.md,weight_mapping_audit.md,dynamic_validation.md,final_comparison.md,next_stage_plan.md,document_sync_audit.md,data/,screenshots/,md5/,manifest/}` | 见 `md5/r58_manifest.txt` | 证据；全部 experimental/diagnostic，**无新生产/冻结资产** |

## 0.8 R59 膝后有效弯曲路径与中性轴重构实验资产（experimental/diagnostic；追加登记，不改写 R49 目录）

| 资产 | 路径（相对 role） | MD5 | 状态/说明 |
|---|---|---|---|
| R59 G1 后侧纵向重分布（D淘汰） | `ai3d_review_r59/experiments/R59_G1.blend` | `7e18e1bea47d7754ff2c9cc3e42f1f54` | experimental；后扇区路径延长显著但动态严重回归（A self 2803、90/110/120 self 51/87/127、emax>2.8）→D 淘汰留档 |
| **R59 G2 中性轴/截面中心前移（R59新最佳C诊断）** | `ai3d_review_r59/experiments/R59_G2.blend` | `c3482a8321be20db4cc32ba4f3b7560b` | **experimental C级诊断**；A self 2364/fold453、75/90/110/120 self 0/29/64/77、110 body288/pen72；120 body+10/front拉伸增，未达阈值；非生产/未冻结 |
| R59 W1 全跨度权重实验（C诊断） | `ai3d_review_r59/experiments/R59_W1.blend` | `161881d7d169e761405b80c65be8aa14` | experimental；G2 几何不变，R0–R6 全跨度 thigh/shin α=.25（384顶点变化）；无明确整体净收益→停止权重线、不组合；C 留档 |
| R59 对照（只读输入） | `ai3d_review_r58/experiments/R58_W0.blend`、`R58_B2.blend` | `0af453ccb5c8a7b74ede4fe1b4ab22cf` / `68bda74a74470892f2aff0b247686838` | W0 主对照；B2 整体仍最佳 C 诊断；均未改 |
| R59 数据/报告 | `ai3d_review_r59/{README.md,input_audit.md,path_geometry_model.md,b2_attribution.md,candidate_design.md,static_validation.md,dynamic_validation.md,weight_validation.md,candidate_comparison.md,persistence_validation.md,document_sync_audit.md,data/,screenshots/,renders/,md5/,manifest/}` | 见 `md5/r59_manifest.txt` | 证据；全部 experimental/diagnostic，**无新生产/冻结资产** |

## 0.9 R60 膝部实际弯曲区—环带位置—权重过渡联合匹配实验资产与训练数据（experimental/diagnostic；追加登记，不改写 R49 目录）

| 资产 | 路径（相对 role） | MD5 | 状态/说明 |
|---|---|---|---|
| **R60 M1 环带位置—弯曲区匹配（B实验级）** | `ai3d_review_r60/experiments/R60_M1.blend` | `a71a605703657aaae4cc3833927614f7` | **experimental B（实验级整体净收益，非生产/未冻结）**；A self 2082/body 9888/pen 2554/fold 446，knee90 self 41→0，120 self84→75，sit改善；限制：R56阈值未过、110 body+40、127 aspect19.2、sit120 pen/fold 回退；待GPT审查 |
| R60 M2 旋转分数权重匹配（D淘汰） | `ai3d_review_r60/experiments/R60_M2.blend` | `7a8b384e77caae072704894ae839aec3` | experimental；几何同W0，448环 thigh/shin 按实测旋转分数缩放；fold降但A self/body/pen变差、120 body+52、130 self+28→D淘汰 |
| R60 M3 组合候选 | 未生成 | — | not_executed（非失败样本）；M1后无残余权重错位、M2为负，拒绝简单叠加/猜测 |
| R60 对照（只读输入） | `ai3d_review_r58/experiments/R58_W0.blend`、`R58_B2.blend`、`ai3d_review_r59/experiments/R59_{G2,W1}.blend` | `0af453cc…`/`68bda74a…`/`c3482a83…`/`161881d7…` | 均未改；只读对照 |
| R60 训练数据（第一版轻量案例） | `ai3d_review_r60/training/{training_cases.jsonl,training_manifest.json,training_data_readme.md}` | 见 `training_manifest.json` | 8条案例（R58/R59/R60），label=human_review_pending；无Blend复制/无凭据；登记≠模型训练完成 |
| R60 数据/报告 | `ai3d_review_r60/{README.md,input_audit.md,deformation_region_mapping.md,ring_weight_alignment.md,neutral_layer_analysis.md,experiment_design.md,static_validation.md,dynamic_validation.md,candidate_comparison.md,training_data_audit.md,persistence_validation.md,document_sync_audit.md,data/,screenshots/,renders/,md5/,manifest/,training/}` | 见 `md5/r60_manifest.txt` | 证据；全部 experimental/diagnostic/training-extract，**无新生产/冻结资产** |

## 0.10 R61 M1 风险收敛专项实验资产与训练追加（experimental/diagnostic；追加登记，不改写 R49 目录）

| 资产 | 路径（相对 role） | MD5 | 状态/说明 |
|---|---|---|---|
| R61 G1 110局部前膝间隙修正（C诊断） | `ai3d_review_r61/experiments/R61_G1.blend` | `29fb3a00da1c69bc4a041e8be08cecb9` | experimental；M1上R1–R3前扇区−y .010mu（102v）；110 body 348→314（W0+6）、A body 9888→9790；127 aspect19.25与sit120 pen/fold未解；C，非生产/未冻结 |
| R61 G2 坐姿/压力局部R1下移（C诊断） | `ai3d_review_r61/experiments/R61_G2.blend` | `68323ad1868bcdc09a987a12a9827719` | experimental；M1上R1 z−.010mu（64v）；127 aspect19.25→6.13、fold降低、sit_both110 fold56→50；但sit120 pen不变、120/sit120 aspect变差、A pen/flip回退；C，非生产/未冻结 |
| R61 W1/组合 | 未生成 | — | not_executed（W1无局部权重错位证据；组合无独立净收益/禁止简单叠加） |
| R61 对照（只读输入） | `ai3d_review_r58/experiments/R58_W0.blend`、`ai3d_review_r60/experiments/R60_M1.blend` 等 | `0af453cc…`/`a71a6057…` | W0唯一主对照；M1 B实验级（R60，风险未收敛，非生产/未冻结）；均未改 |
| R61 训练数据追加 | `ai3d_review_r61/training/{training_cases.jsonl(12行),training_manifest.json,training_data_readme.md}` | 见 manifest | R60 8条保留+R61 G1/G2/W1/COMBINE；全部 human_review_pending；无Blend复制/无凭据；登记≠模型训练完成 |
| R61 数据/报告 | `ai3d_review_r61/{README.md,input_audit.md,remote_document_audit.md,m1_baseline_reproduction.md,risk_region_mapping.md,knee110_diagnosis.md,sitting_diagnosis.md,pressure_pose_diagnosis.md,candidate_design.md,static_validation.md,dynamic_validation.md,candidate_comparison.md,training_data_audit.md,persistence_validation.md,document_sync_audit.md,data/,screenshots/,renders/,md5/,manifest/,training/}` | 见 `md5/r61_manifest.txt` | 证据；全部 experimental/diagnostic，**无新生产/冻结资产** |

## 0.11 R62 M1/G1 后侧局部支撑与间距专项实验资产（experimental/diagnostic；追加登记，不改写 R49 目录）

| 资产 | 路径（相对 role） | MD5 | 状态/说明 |
|---|---|---|---|
| R62 A 局部带1后侧R2支撑（C诊断） | `ai3d_review_r62/experiments/R62_A.blend` | `200bb6c689c2ec88de87091ca5c6cb2d` | experimental；G1上R2后侧L19–27/R镜像21–29（18v）+z .010mu；左右127 aspect→5.30/5.30、130→7.61、120 7.00无转移、110 314/90 0/120 75/332保留；sit120 pen193/386不变、fold略增、flip回退；C，非生产/未冻结 |
| R62 B 局部带1后侧R1下移（C诊断） | `ai3d_review_r62/experiments/R62_B.blend` | `a6515e5c3a3ae37ae91e81b05e6666ef` | experimental；同列18v −z .010mu；127 aspect6.13、sit fold30/60/52改善；但120/sit120 aspect12.4峰转移、sit pen不变、A pen/flip回退；C，非生产/未冻结 |
| R62 权重/组合 | 未生成 | — | not_executed（任务禁止权重/驱动/人体修改；A+B无独立整体净收益/禁止叠加） |
| R62 训练数据 | `ai3d_review_r62/training/{training_cases.jsonl(16行),training_manifest.json,training_data_readme.md}` | 见 manifest | R60 8+R61 4保留+R62 A/B/W/COMBINE；全部 human_review_pending；无Blend复制/无凭据；登记≠模型训练完成 |
| R62 数据/报告 | `ai3d_review_r62/{README.md,input_audit.md,diagnosis_report.md,candidate_design.md,static_validation.md,dynamic_validation.md,candidate_comparison.md,training_data_audit.md,persistence_validation.md,document_sync_audit.md,data/,screenshots/,renders/,md5/,manifest/,training/}` | 见 `md5/r62_manifest.txt` | 证据；全部 experimental/diagnostic，**无新生产/冻结资产** |

## 0.12 R63 R3–R5 坐姿贴身机制诊断（experimental/diagnostic；0几何候选）

| 资产 | 路径（相对 role） | MD5/状态 | 说明 |
|---|---|---|---|
| R63 候选 | 无（0个） | not_executed | R63_A局部间隙(H3不支持)、R63_B连续性(H5不支持且根因权重/驱动/LBS，禁止修改)；仅记录诊断证据 |
| R63 数据/报告 | `ai3d_review_r63/{README.md,input_audit.md,diagnosis_report.md,candidate_status.md,dynamic_validation.md,training_data_audit.md,persistence_validation.md,document_sync_audit.md,scripts/,data/,md5/,manifest/,training/}` | 见 `md5/r63_manifest.txt` | `diag_G1.json`/`diag_A.json`、`eval_*.json`、`candidate_params.json`；全部 experimental/diagnostic，**无生产/冻结** |
| R63 训练数据 | `ai3d_review_r63/training/{training_cases.jsonl(18行),training_manifest.json,training_data_readme.md}` | 见 manifest | 保留R60–R62共16条+R63_A/B_NOT_EXECUTED；全部 human_review_pending；无Blend复制/无凭据；登记≠模型训练完成 |

## 0.13 R64 R3–R5 局部权重/LBS 跟随专项（experimental；P1/P2 D淘汰）

| 资产 | 路径（相对 role） | MD5/状态 | 说明 |
|---|---|---|---|
| R64 P1 局部权重（D淘汰） | `ai3d_review_r64/experiments/R64_P1.blend` | `de846a91d60a860ed6170ce62e90a59f` | G1副本，R3–R4 backcore cols21–27 28v thigh +.025/shin转移；几何不变；sit pen −2/−4但knee90 self0→20、整体body/pen回归；D，非生产/未冻结 |
| R64 P2 局部权重（D淘汰） | `ai3d_review_r64/experiments/R64_P2.blend` | `0318c9442977654f44cf0df58fb4f5d1` | 同28v thigh +.050；sit pen −5/−10但knee90 self0→28、整体body/pen回归更大；D，非生产/未冻结 |
| R64 训练数据 | `ai3d_review_r64/training/{training_cases.jsonl(21行),training_manifest.json,training_data_readme.md}` | 见 manifest | 保留R60–R63 18条+R64_LBS_DIAG(C diagnostic)/P1(D reject)/P2(D reject)；全部human_review_pending；无Blend复制/无凭据；登记≠模型训练完成 |
| R64 数据/报告 | `ai3d_review_r64/{README.md,input_audit.md,lbs_analysis.md,candidate_comparison.md,persistence_validation.md,training_data_audit.md,document_sync_audit.md,data/,renders/,screenshots/,md5/,manifest/,training/}` | 见 `md5/r64_manifest.txt` | 全部 experimental/diagnostic，**无生产/冻结** |

## 0.14 R65 Pose Space Corrective 架构对照实验（experimental；P1/P2 C诊断，无保留）

| 资产 | 路径（相对 role） | MD5/状态 | 说明 |
|---|---|---|---|
| R65 P1 单髋驱动校正（C诊断） | `ai3d_review_r65/experiments/R65_P1.blend` | `0263a77971d252aa6cb431a4a091f094` | G1副本；新增临时Shape Key R65_Corrective(42v,max .0103mu)+单髋driver；sit120 pen−2/−3/−5但误触发sit90knee90（A self+88）、sit120 body+16/+12/+28；C，非保留/非生产/未冻结 |
| R65 P2 髋×膝组合驱动校正（C诊断） | `ai3d_review_r65/experiments/R65_P2.blend` | `6cf018b94aeab98185a69c7565f2899d` | 同校正场+组合driver；A类同G1/隔离站立；sit pen−2/−3/−5但sit120 body+16/+12/+28、全44 body+86；C，非保留/非生产/未冻结 |
| R65 训练数据 | `ai3d_review_r65/training/{training_cases.jsonl(24行),training_manifest.json,training_data_readme.md}` | 见manifest | 保留前21条+R65_ARCHITECTURE_DIAG/P1/P2(C diagnostic)；全部human_review_pending；无Blend复制/无凭据；登记≠训练完成 |
| R65 数据/报告 | `ai3d_review_r65/{README.md,input_audit.md,architecture_analysis.md,corrective_shape_key_design.md,candidate_comparison.md,dynamic_validation.md,persistence_validation.md,training_data_audit.md,document_sync_audit.md,data/,renders/,screenshots/,md5/,manifest/,training/}` | 见 `md5/r65_manifest.txt` | 全部 experimental/diagnostic，**无生产/冻结** |

## 0.15 R66 多姿态联合校正与左右独立通道实验（experimental；P1/P2 C诊断，无保留）

| 资产 | 路径（相对 role） | MD5/状态 | 说明 |
|---|---|---|---|
| R66 P1 左右独立单髋驱动（C诊断） | `ai3d_review_r66/experiments/R66_P1.blend` | `7e6c1b3111ea21e7627c6bfe66983987` | G1副本；R66_Corrective_L/R两个临时Key各21v+每腿单髋driver；sit120 pen194/192/386无实质改善；A body−12/pen−4、fold/flip不变；C，无保留/非生产/未冻结 |
| R66 P2 左右独立髋×膝组合驱动（C诊断） | `ai3d_review_r66/experiments/R66_P2.blend` | `8db7f58ac35aa6749f197990781bfd03` | 同左右独立场+每腿髋×膝driver；A类完全同G1；sit pen194/192/386无实质改善；P2相对P1无独立收益；C，无保留/非生产/未冻结 |
| R66 数据/报告 | `ai3d_review_r66/{README.md,input_audit.md,multipose_diagnosis.md,multipose_optimization.md,corrective_shape_key_design.md,candidate_comparison.md,dynamic_validation.md,persistence_validation.md,training_data_audit.md,document_sync_audit.md,reports/,data/,renders/,screenshots/,md5/,manifest/,training/}` | 见 `md5/r66_manifest.txt` | 全部experimental/diagnostic，**无生产/冻结** |
| R66 训练数据 | `ai3d_review_r66/training/{training_cases.jsonl(27行),training_manifest.json,training_data_readme.md}` | 见manifest | 保留24条+R66_MULTIPOSE_DIAG/P1/P2；全部human_review_pending；无Blend复制/无凭据；登记≠训练完成 |

## 0.16 R67 多姿态分离校正通道实验（experimental；四通道P1 C诊断，无保留）

| 资产 | 路径（相对 role） | MD5/状态 | 说明 |
|---|---|---|---|
| R67 P1 四通道独立校正（C诊断） | `ai3d_review_r67/experiments/R67_P1.blend` | `bbd5a5dc5e81c8a23baa5f177f79354f` | G1副本；R67_Sit110_L/R67_Sit120_L/R67_Sit110_R/R67_Sit120_R 四个临时Key（各本腿21目标），髋×膝2D驱动B；sit110 pen−4/−4/−8、sit120 pen−10/−11/−21但body+48/+46/+94；全70 body+416/pen−136；中间117.5/118退化；C，无保留/非生产/未冻结 |
| R67 P2（未执行E） | — | not_executed | 按停止规则P1无净收益且整体body回归，未制作第二候选；E not_executed非失败样本 |
| R67 数据/报告 | `ai3d_review_r67/{README.md,input_audit.md,separate_field_diagnosis.md,corrective_field_110.md,corrective_field_120.md,driver_architecture.md,candidate_comparison.md,dynamic_validation.md,persistence_validation.md,training_data_audit.md,document_sync_audit.md,reports/,data/,renders/,screenshots/,md5/,manifest/,training/}` | 见 `md5/r67_manifest.txt` | 全部experimental/diagnostic，**无生产/冻结** |
| R67 训练数据 | `ai3d_review_r67/training/{training_cases.jsonl(30行),training_manifest.json,training_data_readme.md}` | 见manifest | 保留27条+R67_SEPARATE_FIELDS_DIAG/R67_P1(C diagnostic)/R67_P2(E not_executed)；全部human_review_pending；无Blend复制/无凭据；登记≠训练完成 |

## 0.17 R68 坐姿校正场空间支持域敏感性实验（experimental/diagnostic；B0–B3 C级离线诊断，无新候选）

| 资产 | 路径（相对 role） | MD5/状态 | 说明 |
|---|---|---|---|
| R68 P1/P2 候选 | — | 未生成（E not_executed） | 阶段D门控any_pass=false，无B1/B2/B3通过；未创建任何R68候选Blend或空候选文件；无可保留候选 |
| R68 B0–B3 离线诊断变体 | `ai3d_review_r68/data/fields_B0..B3.json`（字段数据，无Blend） | diagnostic/C | 目标21/腿；B1/B2/B3支持34/49/59顶点/腿，w_r=1/(r+1)^2，目标内部保持R67；全70 body47942/47932/47928/47928、pen10348/10344/10343/10343、flip666/679/686/686；均未达R56 A/B；非资产/非生产/未冻结 |
| R68 数据/报告 | `ai3d_review_r68/{README.md,reports/{r67_reproduction,support_domain_analysis,offline_geometry_comparison,final_acceptance,document_sync_audit}.md,scripts/,data/,renders/,screenshots/,logs/,manifests/,md5/}` | 见 `md5/r68_manifest.txt` | 全部experimental/diagnostic；renders/offline_B2仅为离线诊断临时渲染，不是候选资产；**无生产/冻结** |
| R68 训练数据 | `ai3d_review_r68/{training_cases.jsonl(34行),training_manifest.json,training_data_readme.md}` | 见manifest | 保留R67 30条+R68_R67_REPRO_DIAG/SUPPORT_DOMAIN_DIAG/OFFLINE_GEOMETRY_DIAG(C diagnostic)/R68_P1(E not_executed)；全部human_review_pending；无Blend复制/无凭据；登记≠训练完成 |

## 0.18 R69 裤装动态失效归因与替代架构可行性门控（diagnostic；无原型/无新候选E）

| 资产 | 路径（相对 role） | MD5/状态 | 说明 |
|---|---|---|---|
| R69 最小原型/P1/P2 | — | 未执行（E not_executed） | 阶段D门控未通过/未执行；**无任何R69实验原型Blend或候选**；无experiments空文件 |
| R69 诊断数据/区域总表/架构比较 | `ai3d_review_r69/{reports/,scripts/,data/,renders/,screenshots/,logs/,manifests/,md5/}` | diagnostic/C | G1 active vs human_off、12区域表、四架构比较与路线门控；仅只读诊断/非资产/非生产/未冻结 |
| R69 报告 | `ai3d_review_r69/{README.md,reports/failure_decomposition.md,reports/geometry_region_analysis.md,reports/architecture_comparison.md,reports/minimal_prototype.md,reports/route_gate.md,reports/document_sync_audit.md}` | 见 `md5/r69_manifest.txt` | 全部experimental/diagnostic；A为下一阶段优先研发假设，不是已验证/生产路线 |
| R69 训练数据 | `ai3d_review_r69/{training_cases.jsonl(38行),training_manifest.json,training_data_readme.md}` | 见manifest | 保留R68 34条+3条C diagnostic+R69_MINIMAL_PROTOTYPE(E not_executed)；全部human_review_pending；无Blend复制/无凭据；登记≠训练完成 |

## 0.19 R70 膝区几何结构重设计与全跨度权重实验（experimental；K1 C不保留、K2 D淘汰）

| 资产 | 路径（相对 role） | MD5/状态 | 说明 |
|---|---|---|---|
| R70 K1 几何only实验候选（C不保留） | `ai3d_review_r70/experiments/R70_K1_GeometryOnly.blend` | `97d4d232763d5820061a12620f3e41ea` | G1副本；膝活动区6环z按Δshin比例重分布（384v maxdz .02411），拓扑/权重/UV/材质/人体不变；静态通过但active body+230/fold+50、human_off body+2838；局部aspect/area/self/pen改善不足；C不保留/非生产/未冻结 |
| R70 K2 全跨度权重实验候选（D淘汰） | `ai3d_review_r70/experiments/R70_K2_GeometryWeight.blend` | `3adb68af5fdb6330fff8d3a74f83a1dc` | K1几何+11环704v线性权重ramp（640v变化，梯度1.85/mu，≤2影响、对称）；局部edge/area/aspect改善但active body+5178/pen+774/fold+605/flip+104、human_off body+11676严重回归；D淘汰/非生产/未冻结 |
| R70 GLB完整性导出 | `ai3d_review_r70/exports/R70_K1_GeometryOnly.glb`、`R70_K2_GeometryWeight.glb` | `108ac3612bef956118c9bf9e037d53cc` / `95e57b42951e9e1bddc3a06630f61955` | 仅完整性检查（mesh/bones51/mats2/bbox一致）；非Godot运行时验收/非生产 |
| R70 数据/报告 | `ai3d_review_r70/{README.md,reports/{pre_registration,knee_geometry_analysis,K1_geometry_only,K2_geometry_weight,static_gate,dynamic_acceptance,final_comparison,document_sync_audit}.md,scripts/,data/,renders/,screenshots/,logs/,manifests/,md5/}` | 见 `md5/r70_manifest.txt` | 全部experimental/diagnostic；未冻结/非生产 |
| R70 训练数据 | `ai3d_review_r70/{training_cases.jsonl(41行),training_manifest.json,training_data_readme.md}` | 见manifest | 保留R69 38条+R70_PRE_REG_DIAG/R70_K1_GEOMETRY(C diagnostic)/R70_K2_WEIGHT(D reject)；全部human_review_pending；无Blend复制/无凭据；登记≠训练完成 |

## 0.20 R71 分区式/模块化替代结构路线可行性审计（experimental；总体D/暂停）

| 资产 | 路径（相对 role） | MD5/状态 | 说明 |
|---|---|---|---|
| R71 B1 保守分区原型（C不保留） | `ai3d_review_r71/experiments/R71_B1.blend` | `d573bfbff3b1d012a8310510d08cf208` | 3模块腰臀+左右腿，2464面（重叠复制128），内层收缩0.96，G1原权重复制；rest无穿透但无收益，新增层间穿透16、sit110 body+34/pen+8、坐姿人体穿出；C不保留/非生产/未冻结 |
| R71 B2 细分区原型（D淘汰） | `ai3d_review_r71/experiments/R71_B2.blend` | `ef4c8e3b6094060095cf961d34a3c9d2` | 7模块腰臀+左右大腿/膝/小腿裤口，2976面（重叠复制640）；rest层间相交7，active12 total self733→1788(between1237)/body+2846/pen+736/fold+71，膝前/坐姿视觉穿出；D淘汰/非生产/未冻结 |
| R71 数据/报告/渲染 | `ai3d_review_r71/{README.md,reports/,scripts/,data/,renders/,screenshots/,logs/,manifests/,md5/,exports/}` | 见 `md5/r71_manifest.txt` | 各原型34张渲染（失败姿态全保留）；全部experimental；无生产/冻结 |
| R71 训练数据 | `ai3d_review_r71/{training_cases.jsonl(47行),training_manifest.json,training_data_readme.md}` | 见manifest | 保留R70 41条+新增6条（R71_ARCHITECTURE_ANALYSIS/PARTITION_B1/VISUAL_SEAM C diagnostic、R71_PARTITION_B2/FINAL_DECISION D reject、R71_MODULE_INTERFACE E not_executed）；全部human_review_pending；无Blend复制/无凭据 |

## 0.21 R72 首个完整兽裔角色闭环：资产盘点与组装验证（experimental；试点组装B带条件）

| 资产 | 路径（相对 role） | MD5/状态 | 说明 |
|---|---|---|---|
| R72 虎族女性完整角色装配原型（B带条件，非生产） | `ai3d_review_r72/experiments/R72_TigerFemale_Assembly.blend` | `e5efa463791d4ffc9af8ab3bb345d15d` | 旧线 base_human_v1 冻结副本+12件production模块+实验尾巴/尾孔裤；36对象=31 MESH+1 ARMATURE(59骨)+4灯/相机；62,067v/62,055f；与旧线 v77 逐对象几何/权重MD5 0差异；双进程指纹一致/33渲染像素一致；**未冻结/非生产/未绑定/未接Godot**；尾孔裤64顶点权重缺陷见报告 |
| R72 数据/报告/脚本/渲染 | `ai3d_review_r72/{README.md,reports/,scripts/,data/,renders/,screenshots/,logs/,md5/,exports/}` | 见 `md5/r72_manifest.txt` | 资产盘点/模块缺口/试点选择/装配/验证/生产流程6报告；33张渲染（失败全保留）；data含 asset_inventory_r72/build_R72/validate_R72/fp/persistence/frozen_end 与16份审计JSON；全部experimental/diagnostic；无生产/冻结 |
| R72 训练数据 | `ai3d_review_r72/{training_cases.jsonl(53行),training_manifest.json,training_data_readme.md}` | 见manifest | 保留R71 47条+新增6条（R72_ASSET_INVENTORY/CHARACTER_SELECTION/MODULE_ASSEMBLY/VISUAL_REVIEW/DYNAMIC_VALIDATION/FINAL_DECISION）；全部human_review_pending；无Blend复制/无凭据 |
| R72 输入资产（只读引用，未改） | 旧线 `tiger_warrior/72_round67/baseline/base_human_v1.blend`（`60f87351…`）、12件production、`81_round76/exp/cl_tail_tiger_warrior_v1.blend`（`665068f0…`）、`82_round77/exp/cl_legs_warrior_pants_tail_v1.blend`（`21c6186b…`） | 见 `ai3d_review_r72/data/asset_inventory_r72.json` | 仅作装配输入；全部保持原状（冻结核验 R13–R71 7956项 ALL_OK）；旧线尾巴/尾孔裤维持 experimental，不因 R72 升级 |

## 0.22 R73 尾孔裤权重归一化 64 顶点异常修复与动态复测（experimental；方案A C 仅数据卫生）

| 资产 | 路径（相对 role） | MD5/状态 | 说明 |
|---|---|---|---|
| R73 基线副本（C对照） | `ai3d_review_r73/experiments/R73_Baseline.blend` | `e5efa463791d4ffc9af8ab3bb345d15d` | 与 R72 装配源字节相同；用于同口径动态对照；非生产/未冻结 |
| R73 方案A归一化候选（C：数据卫生修复，动态零收益） | `ai3d_review_r73/experiments/R73_A_Normalized.blend` | `73cdba90995157de364741876a69b356` | 仅64异常顶点骨组权重等比归一化（64/64=1，factor 2.00–2.08，max变化0.5，shell_outer保持0.5）；指纹仅 `CL_legs_warrior_pants_tail.weights_md5` 变；9姿态动态指标与基线0差异；**不修复动态、不通过、非生产/未冻结、不升级尾孔裤** |
| R73 方案A GLB（完整性检查） | `ai3d_review_r73/exports/R73_A_Normalized.glb` | `4bb7d267db2d8a14d72596639df4bb8d` | 7,962,344B；nodes91/meshes31/skins1/joints59/materials27/images0/animations0；仅完整性、非Godot运行时验收 |
| R73 数据/报告/脚本/渲染 | `ai3d_review_r73/{README.md,reports/,scripts/,data/,renders/,screenshots/,logs/,md5/,exports/}` | 见 `md5/r73_manifest.txt` | 审计/异常分析/权重前后/weightdiff/指纹/评估/对比/持久化/冻结/同步 JSON；50张渲染（baseline21/A21/orig8）；全部experimental/diagnostic；无生产/冻结 |
| R73 训练数据 | `ai3d_review_r73/{training_cases.jsonl(58行),training_manifest.json,training_data_readme.md}` | 见manifest | 保留R72 53条+新增5条（R73_WEIGHT_AUDIT/WEIGHT_NORMALIZATION/DYNAMIC_VALIDATION/TAIL_HOLE_VISUAL/FINAL_DECISION）；全部human_review_pending；无Blend复制/无凭据 |
| R73 输入资产（只读引用，未改） | `ai3d_review_r72/experiments/R72_TigerFemale_Assembly.blend`（`e5efa463…`）、`tiger_warrior/72_round67/baseline/base_human_v1.blend`（`60f87351…`）、`82_round77/exp/cl_legs_warrior_pants_tail_v1.blend`（`21c6186b…`）、`81_round76/exp/cl_tail_tiger_warrior_v1.blend`（`665068f0…`） | 见 `ai3d_review_r73/data/audit_weights_r73.json`、`data/R73_orig_pants_ref.json` | 仅作只读输入；冻结核验 R13–R72 8045项 ALL_OK；旧线尾巴/尾孔裤维持 experimental，不因 R73 升级/修复 |

## 0. 资产根目录与两条并行管线
- 主根目录：`/Users/wanshi/Documents/role`
- **当前 AI 3D 主线（ai3d_review_r1–r48 + input/audit）**：狼族男性、51 骨、模型空间单位 `mu`（1.75 m = 4.936438 mu，换算 0.354507 m/mu）；R37 髋部基础人体已正式冻结（`character_base_frozen/`），裤装与膝部机制仍实验（R38–R48）。
- **早期完整管线（`tiger_warrior/`，107 个子目录：01–21 阶段 + 22_round17…96_round91 + legacy_tiger）**：旧 55 骨 `BONESTD_v1`（54 标准 + ext_jaw；另 54 骨 BoneStandard v1 文档）、1.70 m 级 MakeHuman/自定义流程，产出虎族女性基础人体 v1、12 件正式冻结 production/frozen 模块（胸衣、皮裤、腰带、靴、护腕、左右肩甲、额箍、短披风、发型、兽耳、耳区发片；尾巴/尾孔裤/控制器为 experimental，不计入 12 件）、猫娘旧原型、PolyOne 男性头等；与当前 51 骨/mu 线**骨架/单位/权重/接口均不兼容**，不得直接混用。
- 外部 AI 源与输入：`hunyuan3D_2.1/`、`tripo/`、`meshy/`（空）、`狼族少年多视图-tripo生成/`、`狼族少年.png`、`ai3d_input_r1/`、`ai3d_input_r8/`。
- 其他位置：`/Users/wanshi/Documents/github/Echoes-of-Evolution`（Godot 游戏工程；**R52 只读审计确认纯 2D、无 3D/骨骼/动画资源**，见 §0.1；有用户既有未提交修改，R52 未触碰）；`/Users/wanshi/Documents/github/my-docs`（公共文档仓库，branch main，origin `https://github.com/xt925/my-docs.git`，R52 文档更新前工作区干净）。

## 1. 统一状态分类（A–F）
| 类别 | 含义 | 本轮确认的代表资产 |
|---|---|---|
| **A 正式生产冻结** | 有冻结声明+真实文件+MD5/验证；可作为后续生产基线 | 当前线：`character_base_frozen/hipbase_R37_frozen_v1.blend`（R38 正式冻结，A）；旧线：`tiger_warrior/72_round67/baseline/base_human_v1.blend`（A，旧 55 骨管线）及其 registry 12 件 production/frozen（胸衣/皮裤/腰带/靴/护腕/左右肩甲/额箍/披风/发型/兽耳/耳区发片） |
| **B 历史冻结/只读保留** | 历史上要求只读保护或曾为阶段最终候选，但不是正式生产冻结 | R13–R36 全部历史目录资产；R37 源候选（同 MD5 后被 R38 冻结）；R32 基础靴（B级基础模块通过，非正式冻结；仅历史只读保护） |
| **C 实验候选** | 有实验价值、未冻结，不能直接生产（历史只读保护≠通过/冻结） | H1（R44 人体候选）；R42 裤装候选；R40 裤装候选；R38/R39 裤装静态/权重候选（实验；历史只读保护）；R41/R42 人体与裤装候选；R44–R48 全部实验候选/报告（含 H3/H4、W2/W3、A1a/A1b、B1、B1_smooth 等，均已淘汰者另见 D）；R47 B1；R48 B1_smooth；旧线男性人体 bundle（`85_round80/exp/base_human_male_v1_candidate.blend`，B 有条件通过，experimental）；男性头部 A/B/C（实验/未注册）；尾巴/尾孔裤/控制器（experimental） |
| **D 已淘汰** | 有明确淘汰结论与原因 | R43 DQ/Preserve Volume；R45 H3/H4；R46 W2/W3（W1 无收益）；R47 A1a/A1b；R48 A2/B2/B3；R44 P1/P2 裤装局部修复；R33 全身候选（C级失败实验）；R34 Scheme1 骨盆拆分；R6 PolyOne 头直接烘焙；旧线 MarFab 高模、PolyOne 男性头 round84/86/87 失败候选、程序化发型/椭球耳、男性头部程序生成等 |
| **E 原始来源资产** | 外部源/参考/AI 重建输入，非成品 | MakeHuman hm08 `base.obj`+`rig.default.json`（CC0）；PolyOne `free_pack_anime_head.blend`（许可说法冲突，实验）；`狼族少年.png` 参考设定板；`hunyuan3D_2.1/*`（单图/多视图/部件拆分 GLB/FBX/OBJ，含 4K PBR）、`tripo/*`（单图/多视图/狼耳人设 FBX/GLB/OBJ）、`狼族少年多视图-tripo生成/*.jpeg`；旧线 `01_refs`、`02_sf3d`（Stable Fast3D 多角色试验） |
| **F 状态待确认** | 文件存在但来源/最终版本证据不足 | `hunyuan3D_2.1/部件拆分/*`（来源轮次未确认）；`tripo/狼耳人设3d模型*` 与 `tripo/部件拆分/*`（未在报告找到明确验收）；旧线大量中间轮次实验 blend/glb（未逐项登记 registry）；`legacy_tiger/`（早期9号老虎全套，状态不明/历史保留）；`ai3d_review_r6/head_retopology.glb/obj`（实验导出，是否被采用无证据）；`PROJECT_STATE` 中未列出的历史文件 |

## 2. 原始来源与 AI 生成资产
| 资产 | 路径 | 关键信息 | 状态/证据 | 来源与继承 |
|---|---|---|---|---|
| MakeHuman hm08 底模 | `tiger_warrior/02b_base_human/base.obj` | 19,158 v / 18,486 四边面 / 172 组；MD5 `89848fdd9706aa0c9d33b12361a9e407`；CC0 | **E 原始来源**；文件确认+SOURCE.md | mpfb2 v2.0.18；旧线女性 `base_human_v1`、男性 round80 身体均源自 hm08；当前 51 骨线未直接用此 obj（自带建模链） |
| MakeHuman 关节表 | `tiger_warrior/02b_base_human/rig.default.json` | 163 骨（含手指）；MD5 `506ac6a46afb4c04882ab2b989b7e098` | E；文件确认 | 仅作旧线参考；旧线采用 54/55 骨 BONESTD |
| PolyOne 动漫男性头 | `tiger_warrior/19_external_base/polyone_anime_head/free_pack_anime_head.blend` | 3028v/2858f 含 OutLine；主皮肤 997v；MD5 `69a1922b2a335c773e826ac49b8312aa` | E/外部来源；许可说法冲突（`license_pending`，R6 记录） | 旧线 round83 男性头视觉基准来源；当前线 R6 曾仅作拓扑模板（PolyOne clean/trunc），未生产化 |
| 狼族少年设定板 | `狼族少年.png` | 1536×1024 多视图设定稿（4 全身+头部面板+细节） | E；文件确认/报告支持 | R1/R2 输入参考；单视图裁剪见 `ai3d_input_r1/`、R8 规范化输入 `ai3d_input_r8/` |
| 混元 3D 2.1 输出 | `hunyuan3D_2.1/{单图生成,多视图生成,部件拆分}/` | 单图/多视图 GLB/FBX；早期整身输入 H-S/H-M；4K PBR 贴图 | E/C（实验源）；R1/R2 报告 | R1/R2 审查对象；R3/R4 用 H-S 做智能拓扑；R9 用单视图头部输入另生成高模头（JobId 1524691948539011072） |
| Tripo 输出 | `tripo/{单图生成,多视图生成,部件拆分,狼耳人设3d模型*}` | 单图/多视图 GLB；狼耳人设 FBX/GLB/OBJ | E/F（部分来源未登记） | R1/R2 审查对象；多为整身/并列人物，未进入最终生产 |
| R1/R2 审查 Blend | `ai3d_review_r1/single_figure/{hunyuan/hunyuan_single.blend,tripo/tripo_single.blend}` 等 | 单视图/多视图四样本审计；无骨骼/动画 | C 实验/审查留档；报告支持 | 驱动后续 R3/R4 低模路线 |
| R3/R4 智能拓扑导出 | `ai3d_review_r3/hunyuan_lowpoly_exports/`、`ai3d_review_r4/hunyuan_topology_exports/` | Medium JobId 1524273114463920128；High JobId 1524336210981060608；16k 三角当量级 | C 实验；报告支持 | R5 清理/重拓扑实验对象；均未作为最终低模 |
| R6 头部低模试点 | `ai3d_review_r6/head_retopology.blend/.glb/.obj` | Head_Skin 1097v/1104f/96.01% quad；Head_Eyes 768v；总计 2131v/1950f；PolyOne 模板 | C 实验（路线D/部分通过）；文件存在 | 依赖 PolyOne clean + H-S 参考；未进入 R13 后主线 |
| R9 混元头部高模 | `ai3d_review_r9/exports/raw/`（及 raw_obj） | 748,390 v / 1,497,732 tris；0 开放/非流形边；2 闭合壳；MD5 107/107 | C/E 实验源；报告+文件 | R10–R12 审计/眼模块参考；R13 后头部结构参考链 |
| R11/R12 眼模块 | `ai3d_review_r11/experiments/R11_eye_module_pilot.blend`；`ai3d_review_r12/experiments/R12_eye_modules_both.blend` | R11 单眼+Blink；R12 双眼 8 网格+R12_EyeRig_Ctrl+4 Blink | C 实验；报告支持 | 被 R13 面部+双眼整合继承（报告支持） |

## 3. 当前 AI 3D 主线（ai3d_review_r1–r48）
### 3.1 头部与上半身（R13–R24）
| 阶段 | 代表文件/路径 | 关键数据/结论 | 状态/继承 |
|---|---|---|---|
| R13 面部皮肤+双眼 | `ai3d_review_r13/experiments/` | 决策 A；完整面部低模+双眼整合 | C→历史只读；进入 R14+ |
| R14 狼耳 | `ai3d_review_r14/` | 决策 A；左右独立狼耳模块通过 | 进入头部装配 |
| R15 头发 | `ai3d_review_r15/` | A；狼族头发+头部装配通过 | 进入 R16+ |
| R16 人耳 | `ai3d_review_r16/` | B 有条件；人耳模块+接口地图 | 依赖 R13 侧颅；后续 R17 装配 |
| R17 头皮/侧颅 | `ai3d_review_r17/` | B；头皮/侧颅+人耳装配 | 进入完整头 |
| R18/R19 颈部 | `ai3d_review_r18/`、`ai3d_review_r19/` | R18 B；R19 颈部拓扑修复 B（自交30→0等） | 进入 R20 躯干 |
| R20 上躯干 | `ai3d_review_r20/` | A；颈根/胸廓/肩/腰上段 | 上半身基础 |
| R21 手臂 | `ai3d_review_r21/` | B；左右上臂/肘/前臂/腕 | 进入手掌 |
| R22 手掌 | `ai3d_review_r22/` | A；掌+五指根接口 | 进入手指 |
| R23 五指 | `ai3d_review_r23/` | B；十指（拇指2节、其余3节） | 进入 R24 骨架 |
| **R24 上半身正式骨架/权重** | `ai3d_review_r24/experiments/R24_upper_body_bound.blend`（MD5 `77bdd75831a7490ef4cb1a388c5dcb7c`）；`R24_pose_test.blend` 等 | **报告等级 B**（阶段审查包已更正误写 A，见 `ai3d_review_r13_r32_fullbody_audit/CORRECTION_R33.md`）；43 骨 / 36 网格 | B 历史只读；后续 R37 冻结人体继承其上半身 |

### 3.2 下半身与髋部冻结（R25–R37）
| 阶段 | 代表文件/路径 | 关键数据/结论 | 状态/继承 |
|---|---|---|---|
| R25 骨盆 | `ai3d_review_r25/` | B；骨盆主体+`PELVIS_SOCKET` 122点+`HIP_SOCKET_L/R`；45骨派生 | B 历史只读；进入 R26 |
| R26 大腿 | `ai3d_review_r26/` | 左右大腿+`KNEE_SOCKET_L/R`+thigh 权重 | B 历史只读；R37 冻结含其网格，R41+ 膝键作用于此 |
| R27 膝 | `ai3d_review_r27/` | 左右膝 396v/360 quads/528 edges/11环×36列；`SHIN_SOCKET_L/R`；历史遗留 90°/110° 腘窝自交/接触 | B 历史只读；保留原基线，R41+ 修正键追加 |
| R28 小腿 | `ai3d_review_r28/` | B 有条件；小腿+`ANKLE_SOCKET`；R27 既往问题隔离 | B；进入脚 |
| R29 脚掌/五趾 | `ai3d_review_r29/` | B 有条件；脚部+踝接口+五趾+51骨 | 进入 R30/31 |
| **R30 脚部生产化收尾** | `ai3d_review_r30/experiments/R30_foot_module.blend` 等 | **A**；前掌拓扑优化、踝±20°、UV/材质、51骨 | 阶段最佳脚模块；历史只读 |
| R31 基础鞋靴 | `ai3d_review_r31/experiments/` | B 基础模块通过（鞋口/鞋面极限姿态限制） | 进入 R32 |
| **R32 基础鞋靴优化** | `ai3d_review_r32/experiments/R32_boot_assembly.blend`（MD5 `48433dd5b374c3a146b3160ab66f16d4`） | **B 级基础模块通过**；63 MESH+25 EMPTY+1 ARMATURE，51 骨 `R32_Armature` | **B 历史只读/冻结参照，不是正式生产冻结**；踝部动态问题（鞋筒100% ankle vs 小腿 shin，±20°相交约88/86对）留待后续 |
| R33 全身整改 | `ai3d_review_r33/candidates/R33_fullbody_candidate.blend` | **C**；建立51骨/尺度/命名规范；1.75m换算提案（未定案）；仅裤装静态设计可继续 | C/失败实验；历史只读 |
| R34 髋方案 | `ai3d_review_r34/` | B；Scheme1 骨盆拆分失败保留对照，Scheme3 方向有价值 | 历史只读；Scheme1 淘汰 |
| R35 髋驱动 | `ai3d_review_r35/` | B；真实驱动+60°达标，90°未达 | 进入 R36 |
| R36 髋 90° | `ai3d_review_r36/` | A；渐进弯曲目标几何（0.7 smoothstep+0.3t）；保留接口 delta=0 | 进入 R37 |
| **R37 髋部最终候选** | `ai3d_review_r37/experiments/R37_hip45_exact_final.blend`，MD5 `8512de7dea3ff7080fbca3ab0ccc2821` | A；51骨/89对象，Hip45/60/75/90 精确四元数驱动，35–90°验证、自交0、接口0 | **R38 在 `character_base_frozen/` 字节级正式冻结为 A 基线**；源候选保留 |

### 3.3 正式冻结髋部基础人体（A）
- 文件：`character_base_frozen/hipbase_R37_frozen_v1.blend`，MD5 **`8512de7dea3ff7080fbca3ab0ccc2821`**（与 R37 源一致，只读 0444）。
- 结构：89 对象（63 MESH+25 EMPTY+1 ARMATURE）、`R37_Armature` 51 骨；`R26_Thigh_L/R` 有 Hip45/60/75/90 Corrective 与精确四元数驱动；接口 `PELVIS_SOCKET` 122点，`HIP/KNEE/SHIN/ANKLE_SOCKET` 各36点；Rest 接口偏差0；尺度 4.936438 mu / 1.75m=0.354507 m/mu。
- 附属：`frozen_manifest.json`、`MD5SUMS.txt`、`dual_session_persistence.json`（R38 双会话通过）。
- 限制：这是**髋部基础人体冻结**，不含后续膝部修正键；R41–R48 的膝部修正均为实验，未写回冻结文件。

### 3.4 裤装实验（R38–R40、R42–R44）
| 资产 | 路径 | 关键数据/结论 | 状态 |
|---|---|---|---|
| R38 裤装静态候选 | `ai3d_review_r38/experiments/R38_pants_static_candidate.blend`（MD5 `223955eb4596cfec191bc585d590bb23`） | 2255v/4464e/2208 全四边；3 边界环；R38 静态空间报告通过、动态未做 | C 实验；历史只读 |
| R38 权重预研 | `ai3d_review_r38/experiments/R38_pants_weights_preresearch.blend` | 迁移人体权重+实验髋键；标注为实验权重 | C |
| **R39 裤装最终候选** | `ai3d_review_r39/experiments/candidates/R39_pants_final_candidate.blend`（MD5 `6ef3e8a0e00893e42e0dae5531de0c8c`） | 拓扑 A（2383v/2336 quads）+ ≤3 骨影响权重 w4 + 26 键；外展/交叉/膝仍不足（报告通过项/未通过项明确） | C 实验；未达正式动态绑定 |
| R39 对照方案 | `ai3d_review_r39/experiments/schemes/R39_A_core_w2_deform.blend`、`R39_B_core_w4_deform.blend` 等 | 拓扑 A/B、w2/w4 对照；A 优于 B | 实验；历史只读 |
| R40 裤装候选 | `ai3d_review_r40/experiments/candidates/R40_pants_final_candidate.blend`（MD5 `6da6643775faf317a35c8017bfcd9869`） | 基于 R39 拓扑 A + w4 + DQS 膝键 + Knee110；膝90 body 28→0，膝110 body 212→154（拉伸 2.55–2.91 未<2.0）；淘汰方案 B/C | C 实验；未达正式验收 |
| R42 裤装候选 | `ai3d_review_r42/R42_裤装候选.blend`（与 `R42_组合验证.blend` 文件 MD5 相同 `cd94e070e48582279fdd1798d9350837`） | 基于 R42 人体重算膝键(30键)；相对 R42人体+R40裤装膝110/120、坐姿相交显著下降，但自交/拉伸仍存在 | C 实验；与 R42 人体配套；与 H1 不兼容（R44 组合严重回归） |
| R44 裤装对照 | `ai3d_review_r44/combination/R44_裤装候选_P0baseline.blend`、`experiments/pants_local_refinement/R44_pants_P1/P2` | P1/P2 局部平滑无净收益淘汰；保留 R42 P0 | C/淘汰留档 |

### 3.5 膝部机制实验（R41–R48，均未冻结）
| 候选 | 路径 | 关键数据/关系 | 状态 |
|---|---|---|---|
| R41 人体候选 | `ai3d_review_r41/experiments/candidates/R41_human_final_candidate.blend` | R40 候选副本 + R27 14 个渐进膝键；90/110/120 自交 0；minA 0.311/0.290/0.291；R26×R27 120=24/sit110=53 | C 实验；H1 前身 |
| R42 人体候选（H0） | `ai3d_review_r42/R42_人体候选.blend`（MD5 `c1a53e21a05aa5b2bfcb3496a6d0cf41`） | R41 + R26 膝上协同收缩 12%（14 键）；minA同 R41；sit90 sit 改善 | C 实验；H1 来源 |
| **H1 = R44 人体候选** | `ai3d_review_r44/human_shared_envelope/R44_人体候选.blend`（= `R44_human_A2_hybrid.blend`，MD5 `99a85540862754c9696af8cf90703c23`；与 `R44_组合验证.blend` MD5 相同） | R26/R27 共享包络 30–110° + 120° R42 键；90 minA .429/emax1.99、110 .307/2.20、120 .291/2.91；sit110 cross40；接口0；R26×R27 120=24 | **C 当前综合最佳人体实验参考（未冻结）** |
| R44 A2 全角度 | `ai3d_review_r44/human_shared_envelope/R44_human_A2_L032.blend`（MD5 `b038c6835fd0855b43002418df2060b6`） | 30–120 全共享；120 minA .249/emax2.32/cross26 | C 实验；R48 A2 淘汰（120 minA下降） |
| R44 A3 膝后补偿 | `R44_human_A3_bc04.blend` | 接口偏差 0.042 → 淘汰 | D |
| R45 H3/H4 | `ai3d_review_r45/human/experiments/R45_H3_*.blend`、`R45_H4_f020.blend` | H3 各强度 120 minA .097–.246；H4 115 .355 但 120 .220；淘汰 | D |
| R46 W1–W3 | `ai3d_review_r46/experiments/weight/R46_W_W1/W2/W3a/W3b.blend` | W1 指标同 H1；W2/W3 恶化/转移 | D（W1 无收益） |
| **R47 B1** | `ai3d_review_r47/experiments/B_interface_constraint/R47_B1.blend`（MD5 `3eda0d030d1cf59b4966a34b1dd8cc91`） | 120 键 ring1–3 Hermite 位移约束；120 minA .327/maxE2.906/cross24不变/接口0；115 .292、125 .207 轻微副作用；A1a/A1b 淘汰 | C 局部机制候选；未冻结 |
| **R48 B1_smooth** | `ai3d_review_r48/experiments/B1_angle_adaptation/R48_B1_smooth.blend`（MD5 `4c42ef0a3224b2d341108b6eb9d0bc5c`） | H1 + `KneeB1Angle_{L,R}` 独立键 + smoothstep 110–120 门控；120 .327/2.906/cross24；117 .340；115 .292/125 .207 副作用仍在；A2/B2/B3 淘汰；**R50 复核新增：117/118/119 收益 .340/.354/.349，但 127/130° 自交 17/24（H1=0），115/125 与 H1 差 -.0034/-.0092 为确定性局部几何差异（非噪声）；R50 无新候选优于它** | **C 角度适配实验候选（R50 后仍保留但未冻结；127/130° 自交 17/24 限制；R51 条件推荐为 ≤120° 动作包络下裤装适配准备的人体实验基线，H1 为 >120° 回退）** |

## 4. 早期 `tiger_warrior` 管线资产（旧 55 骨/BONESTD，独立于当前 51 骨线）
### 4.1 基准与全身角色
| 资产 | 路径 | 关键数据 | 状态/来源 |
|---|---|---|---|
| **基础人体 v1（女性）** | `tiger_warrior/72_round67/baseline/base_human_v1.blend` / `.glb` | MD5 blend `60f8735111dd259cb61d0fb1fa288c03`、glb `d71e10f4421557fa06ef69373e3f88d3`；19 meshes 41,437v/41,249f（R6 报告）；BONESTD 55 骨；女性身体 MHBaseStd 9,174v；头 RetopoFlow 8,871v/8,798f（含 mouth_open/Eyelid 形态键）；已知头颈非水密、眼材质偏灰 | **A 正式冻结 Official Baseline v1（旧线）**；registry baseline/frozen；不适合当前 51 骨线直接使用 |
| 猫娘旧成品 | `tiger_warrior/05_final/catgirl_final.glb`（MD5 `2b7212820360f5a0a82ca7cfcc377b1e`）；`06_godot/` | README 报告 7,668 面/5,409 顶点/20 骨+Idle；早期管线验证 | B/C 历史成品；非当前角色基线；配套 `03_blender` 脚本、`04_textures` |
| 虎族女性战士完整组合 | `tiger_warrior/82_round77/cl_warrior_full_v77.glb`（MD5 `7b2c93721884a831d224a3995e0157c9`）；`83_round78/godot/` | 59 骨（BONESTD+4 尾骨实验）、31 蒙皮网格，含尾/尾孔裤/全套冻结装备/发型/兽耳；Godot 单 Skeleton | 旧线最新组合（含 experimental 尾）；非当前线 |
| 旧线服装/装备（12 件 production frozen） | 见 §4.2 registry 表 | 均 BONESTD_v1 / base_human_v1 | **A 正式冻结（旧线）**（见 registry `tiger_warrior/asset_registry.json`） |
| 男性基础人体候选 | `tiger_warrior/85_round80/exp/base_human_male_v1_candidate.blend` | 同源 MakeHuman hm08 + caucasian-male-young target；身体有条件通过，头/服装迁移未通过；整体 B；experimental 未入 registry | C 实验；未冻结 |
| 男性头 A/B/C | `88_round83/exp/male_anime_head_body_v2.blend`（MD5 `12d51df000a58031593bf7b67939ad1d`，B 有条件，视觉基准）；`89_round84/exp/male_head_r84.blend`（C）；`92_round87/exp/male_headneck_schemeC_v1.blend`（C）；`96_round91/exp_trunc/head_trunc_z1530.blend`（可救性路线A） | PolyOne 头源派生；A 的颈残段领圈问题根因在 R91 查明；程序化男性化/耳/发失败 | C/D 实验；均未生产；PolyOne 许可待确认 |
| 二次元头程序生成 | `16_anime_face/anime_head_female.blend`（MD5 `a0fdd1a4d11aeef7d83c6fc1bf500108`）、`anime_head_male.blend`（`532ac761b5495ff67fddbf707ec256e3`）；`17_female_head/female_head_v4.blend`（`ecf7f61b1b39f7aed2b55af1db5f600f`） | round11/12 实验；male 视觉不合格（round80 记录）；female v4 历史候选 | C/D 历史实验；未生产 |
| 早期龙/犬/人形头 | `13_species_head/`、`14_dog_head/`、`15_humanoid_head/` | 犬头/物种头/人形头接口实验；round10 后转向二次元 | C/D 历史实验；未进入最终猫/虎角色 |

### 4.2 tiger_warrior 正式冻结装备/模块（registry production/frozen；旧线）
| 资产 ID | 名称 | 源文件 | MD5(blend) | 备注/已知问题 |
|---|---|---|---|---|
| `cl_torso_cuirass_v1` | 战士皮甲胸衣 | `65_round60/cl_warrior_cuirass_v1.blend` | `ea49721b…` | 领口折边近距轻微不规则 |
| `cl_legs_pants_v1` | 战士皮裤 | `66_round61/cl_warrior_pants_v1.blend` | `10ff831f…` | 无记录；旧55骨体系，**不可用于当前51骨线** |
| `cl_waist_belt_v1` | 腰带含扣具 | `67_round62/cl_warrior_belt_v1.blend` | `57c6bd33…` | 扣具多骨 LBS 极端轻漂移 |
| `cl_feet_boots_v1` | 战士标准靴 | `73_round68/exp/cl_warrior_boots_v1.blend` | `4b82d964…` | 靴头近距轻微脚趾轮廓 |
| `cl_hands_bracers_v1` | 皮革护腕/轻型护手 | `74_round69/exp/cl_hands_warrior_gloves_v1.blend` | `80687c2f…` | 非全指手套（文件名遗留） |
| `cl_shoulder_pauldron_v1` | 左肩甲 | `75_round70/exp/cl_shoulder_warrior_pauldron_v1.blend` | `ca90713c…` | 单侧；静息上缘 ~18mm 嵌入胸衣；极限交臂可触胸 |
| `cl_shoulder_pauldron_r_v1` | 右肩甲 | `76_round71/exp/cl_shoulder_warrior_pauldron_R_v1.blend` | `702a4763…` | 左肩镜像；继承左限制 |
| `cl_head_warrior_circlet_v1` | 开放式额箍 | `77_round72/exp/cl_head_warrior_circlet_v1.blend` | `1bcf7c0d…` | 仅虎族头验证；近距下缘折角 |
| `cl_back_warrior_cape_v1` | 短披风 | `78_round73/exp/cl_back_warrior_cape_v1.blend` | `d9e7215a…` | 布片悬垂；尾/披风交互已测 |
| `cl_hair_tiger_warrior_v1` | 虎族女性短发 | `79_round74/exp/cl_hair_tiger_warrior_v1.blend` | `a2431b0a…` | 风格化发壳边缘较硬 |
| `cl_ears_tiger_warrior_v1` | 虎族女性兽耳 | `80_round75/exp/cl_ears_tiger_warrior_v1.blend` | `24930acd…` | 厚壳三角虎耳 |
| `cl_hair_tiger_warrior_earfit_v1` | 耳区适配发片 | `80_round75/exp/cl_hair_tiger_warrior_earfit_v1.blend` | `b9bd1d0c…` | 遮盖人耳 100%（报告） |
| `cl_tail_tiger_warrior_v1` | 虎族女性尾巴 | `81_round76/exp/cl_tail_tiger_warrior_v1.blend` | `665068f0…` | **experimental**，需 ext_tail_01..04 衍生骨 |
| `cl_legs_warrior_pants_tail_v1` | 尾孔裤变体 | `82_round77/exp/cl_legs_warrior_pants_tail_v1.blend` | `21c6186b…` | **experimental**（不改冻结裤原版） |
| 尾巴控制器/适配器 | `82_round77/godot/tail_controller.gd`、`83_round78/godot/{runtime_adapter.gd,controller_procedural.gd,tail_profiles.gd}` | registry experimental/prototype | 未接入正式运行时（2D 战棋过渡） |
| 其他 registry experimental | 见 `tiger_warrior/asset_registry.json`（共 29 条：1 baseline + 12 production + 16 experimental；13 frozen、12 experimental、2 rejected、1 prototype、1 superseded；登记更新至 round87；后续 round88–91 候选未入 registry） | — | 状态以 registry 与各轮 README 为准 |

- **武器资产**：在 `role` 全量文件名与 tiger_warrior registry/装备目录中未发现独立武器/剑盾资产文件；如需武器属“尚未制作/未登记”，不要凭空补。
- **其他兽耳/尾巴/发型/服装**：production 仅虎族女性短发、兽耳、耳区发片；尾巴/尾孔裤为 experimental；男性耳/发（round86/87）均淘汰实验；猫娘早期有发型/猫耳（`03_blender`/`05_final`，旧线实验，不是虎族 production）。

## 5. 当前生产基线 vs 实验候选（回答关键问题）
1. **可作为正式生产基线的资产**：
   - 当前 AI 3D 线：**仅** `character_base_frozen/hipbase_R37_frozen_v1.blend`（A，范围=51骨基础人体髋部/上半身+下半身基础网格；不含膝部后续修正、不含正式裤装/鞋靴改进）。
   - 旧线（不兼容当前线）：`tiger_warrior/72_round67/baseline/base_human_v1.blend`（旧 55 骨基础人体 v1）及 registry 12 件 production/frozen 虎族战士装备/发型/兽耳。
2. **只通过历史专项测试、不是正式生产基线**：R30 脚部模块（A 级阶段收尾，未列正式冻结目录）；R36/R37 髋部候选（R37 源在 R38 才冻结）；R32 靴（B级基础模块通过）；R39/R40/R42 裤装（未达正式动态绑定）；R44 H1 / R47 B1 / R48 B1_smooth（人体膝部实验）。
3. **文件只读但不应当当前最佳**：R13–R36 历史只读归档；R33/R34/R35 旧髋路线；R38–R48 淘汰方案留档（H3/H4/W2/W3/A1a/A1b/A2/B2/B3/P1/P2/DQ 等）；旧线 tiger_warrior 旧版本/失败男头。
4. **尚无可靠生产基线的模块**：正式裤装动态绑定与裤装最终定版；膝部最终机制（R27 120° minA/115/125 连续性未收敛）；R32 鞋靴踝口动态修复；正式鞋靴/护具接入当前 51 骨线；正式多族/职业服装；男性二次元头部（旧线未通过）；当前线头发/兽耳/尾巴/武器/装饰未进入正式生产（R14/R15 等为历史头部阶段，未冻结）。
5. **多候选必须分主/实验**：
   - 人体：正式冻结 R37 髋部（`character_base_frozen`）；实验 H1（综合参考）、R47 B1、R48 B1_smooth（局部/角度适配）；R42/R41 为祖先对照。
   - 裤装：R40 裤装 = 历史膝键基线；R42 裤装 = 对 R42 人体重适配版（与 R42 人体配套）；R39 A/w2/w4 为拓扑/权重方案；均未定版。**不要**将 R40 或 R42 单独称“正式冻结”。
6. **历史重要资产/报告缺失**：核心报告与模型均能找到（R13–R48 manifest 4599 条一致）；未发现关键冻结文件丢失。历史 manifest 自引用条目（R45/R46/R47/R48 的 `md5/r*_manifest.txt` 自身旧哈希）是记录特性，非文件缺失；旧线部分轮次中间产物未逐一登记（状态不明）。`tiger_warrior/96_round91` 为旧线最新，2026-12-10 后无新轮（当前 ai3d 线从 2026-12-14 起）。
7. **兼容风险**：见 `ASSET_DEPENDENCY_MAP.md` §兼容风险（51 vs 55/59骨、mu vs m、R26/MH 体量、R27 膝键版本、R42裤装键绑定R42人体 vs H1/B1、R32靴踝权重、R39拓扑A与裤装权重、尺度文档、PolyOne 许可）。
