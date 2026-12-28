# 项目状态总览（截至 R57 膝后七环结构化变形机制诊断后）

> 只写现场已核实事实；详细证据见各轮目录与 `ASSET_CATALOG.md`（**R49 审计快照，其 §0.1–§0.4 追加 R51–R55 状态，§0.5 追加 R56 实验资产，§0.6 追加 R57 诊断资产登记**）。最后更新：R57（膝后七环拓扑/逐环变形/弧长/离线模型/权重敏感性 D1；未产生原型、无生产/冻结；GitHub 文档同步见 R57 报告）。**“只读保护”不等于“正式生产冻结”。**

## 1. 项目定位与长期目标
《兽裔王朝》3D 战棋角色资产：正常比例二次元人形兽裔，模块化、可绑定、可复用；目标管线：基础人体（上下半身+髋/膝）→ 基础裤装/鞋靴 → 多族/职业服装 → Godot 集成（尚未开始）。当前线采用 51 骨 `R37_Armature` 与模型空间单位 `mu`（1.75 m 标准 = 4.936438 mu，0.354507 m/mu；1.70–1.80 m 为未来身高变体范围；禁止缩放冻结人体解决服装问题）。

## 2. 当前生产基线（严格区分）
- **当前 51 骨 AI 3D 线唯一正式生产冻结**：`character_base_frozen/hipbase_R37_frozen_v1.blend`（A，R38 冻结，MD5 `8512de7d…`；51 骨、89 对象、Hip45/60/75/90 精确驱动、接口偏差0、双会话通过）。范围是髋部基础人体；不含 R41–R48 膝部实验键，不含正式裤装/鞋靴定版。
- **旧线 `tiger_warrior/`（独立、不兼容当前 51 骨/mu 线）正式冻结**：`72_round67/baseline/base_human_v1.blend`（旧 55 骨女性基础人体 v1，A，MD5 `60f87351…`）+ `asset_registry.json` 中 12 件 production/frozen 虎族战士装备/发型/兽耳（旧 BONESTD_v1 55 骨，1.70m 级）。当前线**不得**直接混用旧线骨架/装备。

## 3. 当前实验基线（全部未冻结，不可当生产资产）
- **人体综合参考 H1**：`ai3d_review_r44/human_shared_envelope/R44_人体候选.blend`（MD5 `99a85540…`；R26/R27 共享包络 30–110° + 120° R42 键）：90 minA .429/emax1.99、110 .307/2.20、120 .291/2.91、sit110 cross40、接口0；仅人体参考，**不能直接配 R42 裤装**（R44 组合严重回归）。
- **R47 B1**：`ai3d_review_r47/experiments/B_interface_constraint/R47_B1.blend`（MD5 `3eda0d03…`）：120° Hermite 位移约束，120 minA .327/maxE 2.906/cross24 不变/接口0；115 .292、125 .207 轻微副作用。
- **R48 B1_smooth**：`ai3d_review_r48/experiments/B1_angle_adaptation/R48_B1_smooth.blend`（MD5 `4c42ef0a…`）：120 .327、117/118/119 .340/.3544/.3492、maxE 2.906、cross 24/68、接口0、90/110/sit110 保留；115 .292、125 .207 轻微副作用仍在；未冻结。**R50 复核**：127/130° 自交 17/24（H1=0）；P1/P2/P3 角度方案预筛失败。**R51 决策：在动作包络 ≤120°（设计待确认）前提下，选为下一阶段裤装适配准备的推荐人体实验基线；若需 >120°/无法确认上限，则改用 H1（无自交至130°）作蓝本。R52 审计补充：Echoes-of-Evolution 游戏工程为纯 2D、无任何可测骨骼/动画资源，≤120° 仍为待确认的推荐设计约束，不是游戏既定事实；B1_smooth 状态准确表述为“R48 实验候选；R51 在动作包络 ≤120° 条件下推荐用于下一阶段裤装适配准备；未冻结、不可直接作为正式生产资产”。R54 重大发现（`ai3d_review_r54/`）：B1_smooth 的 R26_Thigh Knee30–110 修正键异常（最大位移 0.287–1.010 mu、覆盖整条大腿、R26 自交 48–140、emax 20.04；R42 原键仅 0.005–0.020 mu 膝上带）；R44 H1 起 H1/R47 B1/B1_smooth/R53 均继承该异常。R27 指标仍有效；但 B1_smooth 整体在 R26 修复前不适合作为裤装动态基线。**R55 追溯/修复补充（`ai3d_review_r55/`）：首次异常轮次=R44，根因=`r44_build_human.py` A2 共享 s 场 `'SOCKET' in g.name` 误匹配 HIP_SOCKET（s_eff 被强制 0，fshared=.528225→大腿根环绕膝旋转约 0.528×膝角，复现误差≤2.9e-7）；R42 12% 原键虽正确但不兼容 H1 R27 共享接口（A/B 接口分离 .1505 淘汰）；最终修复候选 C=`R55_B1Smooth_R26_Fix_C.blend`（MD5 `efddc4ca48279fc1f09aa726b059a4dc`，仅重算 R26 Knee30–110，仅 KNEE_SOCKET 映射 s=0、HIP_SOCKET 用真实 s；R27/B1Angle/Knee120/Hip/驱动/权重/拓扑/Rest/接口不变）。修复候选通过人体验收：R26 self 0（45 姿态；原 29 姿态最大 368）、R27 全部指标与 B1_smooth 逐值相同（117–120 收益保留）、接口 0/≤2e-6；但 Candidate C 仍为 experimental 人体实验基线（未冻结），原 B1_smooth 文件仍异常；H1 原件仍异常（需同法修复后方可作回退）。**
- **裤装实验**：R40 `ai3d_review_r40/experiments/candidates/R40_pants_final_candidate.blend`（历史膝键基线）；R42 `ai3d_review_r42/R42_裤装候选.blend`（与 R42 人体配套；与组合验证同 MD5 `cd94e070…`）；均未达正式动态绑定，拉伸 2.45–3.01 未<2.0、自交未清零；R44 P1/P2 局部平滑无净收益淘汰。
- **R53 裤装静态候选（B1_smooth，experimental）**：`ai3d_review_r53/R53_Pants_Static_B1Smooth.blend`（MD5 `b878073515a92de22e2c94723868342f`；1,837,934 bytes）：来自 R42 拓扑 A（2383v/2336 quads/3 边界环/2 材质/UVMap），复制 Basis 并剔除 R42 全部 31 键/驱动；仅局部平滑收紧臀髋区 667 顶点（最大位移 .0511 mu，边界环 0 偏差）；B1_smooth 89 个非裤装对象/51 骨/人体键与驱动完全保留；静态 0 穿透/0 三角形相交/0 自交/0 非流形/0 法线翻转，最大间隙 .15545→.10948 mu、p95 .09579→.06338 mu；**静态等级 B**（残余局部宽松 36 顶点 >.080 mu、其中 13 >.100；UV 右腿整岛镜像；max 拉伸 .748）；三新进程持久化 JSON+像素一致。**未冻结、非生产、无任何膝/坐姿/髋动态键、未进入动态绑定；不得把本结果推断为 H1 适用。R54 无键动态基线补充：60 姿态（A 36/B 16/C 7）下 A 级 36/36 均同时出现裤装自交/裤装×人体相交/穿透，A 级中位自交 86/相交 466/穿透 110、最深 −0.196；sit_both110 自交 365/相交 2086/穿透 457/深 −0.187；B/C 同样严重；动态预研等级 C。结果被人体 R26 异常显著污染，且裤装自身纯 LBS 折叠独立存在（自交在人体键开/关 60 姿态完全一致）。**R55 修复后干净基线补充（`R55_Pants_CleanBaseline_FixC.blend` = Fix_C 人体 + R53 原始裤装；同 60 姿态）：body 总量 38,053→31,344（−17.6%）、穿透总量 9,073→7,569（−16.6%），37/60 姿态改善、23 不变、0 变差；A 级中位 body 466→321、pen 110→97.5；knee45/75/90/110 body −51/−47/−42/−29%、sit110 −29%、sit_both110 −29%；裤装自身 self/edge/area 60 姿态逐值不变（7,524 自交总和；A 级 self 中位 86/max365）；R55 干净 A 级仍为 29/36 姿态自交、35/36 相交/穿透，悬空总量 3630→4387（+20.9%，front_hip/sacrum/thigh_front 静态余量在 R26 异常穿透消失后暴露）；动态预研等级仍 C。仍为静态候选，无任何裤装键，未进入动态绑定。**
- **R56 裤装局部机制预研（experimental；无保留候选）**：以 R55 Fix_C + R53 裤装 CleanBaseline W0（`ai3d_review_r56/experiments/R56_Baseline_W0.blend`，MD5 `0af453cc…`）为唯一主对照；预注册 A/B 阈值（`ai3d_review_r56/data/acceptance_thresholds.json`）；W1（knee_back 平滑）无净收益、W2（front_hip thigh 偏置）严重回归（A body +15.3%/pen +27.2%/emax 5.54）→ 均淘汰；静态余量评估：Rest 前髋 max .116/sacrum .101/crotch .109 局部偏松，动态 thigh_front .31–.32 为跟随不足、front_hip/sacrum .26–.27 且与穿透并存；本轮未做静态几何修改；K1 膝原型（受限版 body 仅 −2～9、120 emax→3.60；较广版 self 41→137/emax4.75）、K2 髋/裆（A self +16.7%、hip60 emax 5.04、hip90 self 117→178）、K4 坐姿（sit90 pen 146→2 但 sit self 158→373/365→695、emax6.64–6.66、flip 35–81）→ 全部淘汰、分支停止；**因单原型无净收益/触发停止规则未执行 K1+K2/K1+K4/K1+K2+K4 组合**；W0 基线复现 60 姿态 diff=0、repeat3 逐字段一致、W0 3 进程/K1/K2/K4 各 2 进程持久化通过；**裤装仍 C 级，无保留候选，W0 仍为唯一可信对照；Fix_C 仍为唯一人体实验基线（未冻结）**。
- **R57 膝后七环机制诊断（experimental；无新增原型）**：以 W0（`ai3d_review_r57/experiments/R57_W0.blend`，MD5 `0af453cc…`）为基线；确认每腿 7 条闭合环 R0–R6（z −2.865…−2.55，32v/环，6 带×32 quads；关节在 R3/R4 间；权重 R0 thigh.455/shin.545→R4 shin.021→R5/R6≈0；注意 R54 knee_back 仅覆盖下4环，窗口下 −2.915..−3.02 仍有 shin .725→.967）。实测异常集中在 **band0 前侧拉伸 1.52→1.86、band1 后侧压缩 .417→.052→.084**，R0 在110/120面积比 .653/.584、法线旋转59/65°，自交为 R4/R5/R6↔R0/R1 非相邻环折叠（knee90/110/120 self 41/65/84、七环内10/9/15、fold20/21/21）。离线圆弧模型：L_back .3196、r .19095；90°需L≥.300（勉强可行但余量极小）、110°需.367（缺15.3%）、120°需.400（缺25.8%，R_center<r、内侧弧长为负→几何不可行）；权重铺满七环也不能救110/120。D1（band1后扇区44v shin趋中50%）无净收益（knee90 self41→56、120 84→91、A self 2489→2691 +8.1%）→停止权重方向；按任务“优先拓扑改进、不得叠键掩盖结构缺陷”**未生成纯 Shape Key 原型**，转局部环带重排/增环（L≥.40 mu≈+1.6–2个.05环距）+权重全跨度重排/局部减薄13–20%结构方案；W0 基线/持久化/冻结5481项校验通过；Fix_C 仍唯一人体实验基线（未冻结）。**
- **最可靠组合**：R42 人体 + R42 裤装（`ai3d_review_r42/R42_组合验证.blend`，历史组合）；R53 静态候选为 B1_smooth 上的独立静态起点，二者不可混作动态验证。R32 基础靴为 B 级历史只读参照（`ai3d_review_r32/experiments/R32_boot_assembly.blend`，MD5 `48433dd5…`），不是正式生产冻结，踝口动态问题未修。

## 4. 各模块生产状态
- 上半身：R13–R24 模块链完成；R24 上半身 43 骨/36 网格，等级 **B**（审查包已更正误写 A）；R37 冻结人体继承其上半身。
- 下半身：R25 骨盆（PELVIS_SOCKET 122点）→ R26 大腿 → R27 膝（396v/360quads/11环×36列，KNEE_SOCKET/SHIN_SOCKET）→ R28 小腿 → R29/R30 脚掌+五趾（R30 阶段等级 A，未入正式冻结）→ R31/R32 鞋靴（B 级基础模块通过）；接口环各 36 点，Rest 偏差 0。
- 髋部：R34–R37 收敛，R37 候选于 R38 正式冻结（见 §2）。
- 膝部：R41 渐进键→R42 协同→R43 诊断→R44 H1→R45/R46 淘汰/机理性诊断→R47 B1→R48 B1_smooth→R49 盘点→R50 稳定性复核→R51 动作范围评估与基线选择；均实验；120° minA 最佳 .327（未达 .45/.35），115/125 轻微副作用，127/130° 自交 17/24（仅 B1_smooth）。根因为 ring0 接口运动/ring1–2 权重过渡/渐进目标边界层耦合（R46/R48）。
- 动作范围分级（R51，游戏实际膝角上限设计待确认）：**A 常规 0–110°（含 sit90/110）必须可靠；B 极限 115–120°（含 sit120）允许有限形变但零自交/无严重穿帮；C 压力 125–130° 仅验证边界，不要求牺牲常规质量**。H1 与 B1_smooth 在 A 级相同且可靠；B 级 B1_smooth 117–120 minA .340/.3544/.3492/.327 显著优于 H1 .294/.292/.291（maxE/cross 相同、无自交）；C 级 H1 无自交，B1_smooth 127/130 自交 17/24。**R52 游戏工程只读审计（`ai3d_review_r52/`）：Echoes-of-Evolution 为纯 2D（0 个 3D/骨骼/动画节点、0 个 GLB/FBX/OBJ/Blend/anim 资源），无实际动画膝角证据；上述分级仅为资产侧验收/设计建议，动作包络上限仍需设计确认，不得写成游戏已确定要求。**
- 旧线其他：猫娘旧成品 `tiger_warrior/05_final/catgirl_final.glb`（20骨验证）；男性基础人体 round80 候选（B，experimental）；男性头 round83 B（PolyOne 视觉基准）/84–87 C失败/91 根因；尾巴/尾孔裤/控制器 experimental；旧线全部明细见 `ASSET_CATALOG.md` §4。
- 裤装静态：R53 在 B1_smooth Rest 上建立静态候选（拓扑 A，局部臀髋收紧，等级 B）；R54 完成无键动态基线与权重审计（动态预研等级 C）；R55 在修复后人体上完成干净无键复测（body −17.6%/pen −16.6%，仍为等级 C；无裤装键）；膝/坐姿/髋动态键与正式动态绑定尚未开始。
- 人体 R26 缺陷与修复（R54 发现，R55 定位/修复）：R44 A2 脚本 HIP_SOCKET 误匹配导致 R26 Knee30–110 异常；影响 H1/R47 B1/B1_smooth/R53；R37/R42 R26 正常。R55 Fix_C 修复候选通过人体验收（R26 self 0、R27 指标/B1Angle/117–120 收益保留、接口 0/≤2e-6），但 H1 原件仍异常、需同法修复复验；Fix_C 为 experimental、未冻结。
- 未开始/无可靠生产基线：正式裤装动态绑定、膝部最终机制、R32 踝口修复、当前线正式鞋靴/护具/头发/兽耳/尾巴/武器、多族与职业服装、Godot 集成。

## 5. 关键遗留问题
1. 膝部 120° minA（最佳 .327）未达目标、115/125 副作用；110→120 接口机制切换未消除；H1/B1/B1_smooth 均实验。**R54 发现 R26 异常，R55 定位根因为 R44 A2 脚本 HIP_SOCKET 误匹配并产出修复候选 C（R26 self 0、R27 指标/117–120 收益保留、接口 0）；H1 原件仍异常不可作安全回退；Fix_C 未冻结。**
2. 裤装动态自交/拉伸 >2.0 未解；R53 静态 B 级保留；R55 干净无键基线 A 级 29/36 自交、35/36 相交/穿透（A 级中位 self 86/body 321/pen 97.5、最深 −.181；sit_both110 self365/body1484/pen337），动态预研等级 C；裤装 0 Shape Keys，尚未做任何修正键；R42 裤装键与 R42 膝形强耦合，不能用于 H1/B1。
3. R32 鞋靴踝口：鞋筒 100% ankle vs 小腿 shin，±20° 鞋筒×小腿约 88/86 对相交，未修、未标通过。
4. 旧线男性二次元头未通过（PolyOne 颈残段/许可待确认）；旧线 55 骨/单位与当前线不兼容。
5. 历史文档冲突：R33 尺度文档 1.75m 仍写提案；R45–R48 manifest 自引用条目旧哈希；R44 组合验证文件与 H1 同 MD5（对象级待确认）。
6. 游戏动作包络无实际动画证据（R52）：`Echoes-of-Evolution` 纯 2D、无 3D/骨骼/动画资源，无法实测膝角；R52 后已确认采用方案 A：当前资产生产验收约束 ≤120°（A 0–110°/B 115–120°/C 125–130° 仅压力记录），此约束不代表游戏已实现或永久确定该动作范围。
7. R53 静态裤装候选为 B 级：臀髋残余局部宽松 36 顶点 >.080 mu（13 >.100，max .10948 mu）、UV 右腿整岛镜像、UV max 拉伸 .748（基线 .649）；R54/R55 动态显示前髋/骶臀/thigh_front 静态余量在屈髋/坐姿放大到 .26–.32 mu、A 级悬空累计 3056；未做任何修正键；R32 踝口仍独立未修、不得标通过。
8. R55 干净基线问题排序：裤装自身纯 LBS 折叠（knee_back 自交752/折叠527、front_hip 自交2314/折叠181、thigh_back 878、shin 574、crotch 332；与人体键无关）为首位；裤装缺对应修正键（R27/R26-Hip 键跟随不足：knee45/75/90/110 body 78/124/166/308；hip90 388 vs 骨架254；sit110 736 vs 466）；静态/动态间隙（front_hip .272/sacrum .260/thigh_front .321；R55 悬空 +20.9%）次之；权重规范无 >0.4 突变（ankle_L/R 空组），不建议先全面改权重；拓扑非首要（quads/无自交/非流形、7环×32列）。
9. R55 人体残留限制：R27 127/130 自交 17/24（C 压力，与 R50 一致）；Fix_C 的 R26 近膝带 minA 90/110=.2707/.2644（跟随 R27 共享接口的取舍，无自交）；R26/R27 接口 ≤2e-6；H1 仍需修复。

10. R56 预研结果：W1/W2/K1/K2/K4 均无净收益或严重回归（W2/K2/K4 自交或 emax 暴增；K1 仅外推降 body 但自交/emax 恶化）；自动“碰撞外推+边长/Laplacian”键方法不可直接沿用；组合未执行；静态余量局部偏松与动态跟随不足/不匹配并存；裤装仍 C，W0 仍唯一对照。

11. R57 机制结论：膝后问题非权重主因，而是**有效弯曲段长度不足/截面半径过大**（L .320 vs θr 110°.367/120°.400；r .191/半深 .198）+ 环带/权重过渡分配失衡（band0–2集中、R4–R6闲置、窗口下仍有过渡）叠加 LBS 体积损失；单靠 Shape Key 或局部权重不能解决，需局部环带/几何结构实验。

## 6. 下一阶段方向（R57 后，待审查/确认，未启动 R58）
- 包络约束（R52 已确认方案 A）：当前资产生产采用 ≤120°（常规 0–110°、极限 115–120°、压力 125–130° 仅记录）；B1_smooth 原推荐人体基线状态**因 R54 发现 R26 异常暂挂起**；H1 同缺陷，修复后与 B1_smooth 一起复评；两者均未冻结。
- **R55 已完成（人体修复+干净基线）**：Fix_C（`R55_B1Smooth_R26_Fix_C.blend`，MD5 `efddc4ca…`）通过人体验收；R53 裤装干净无键基线已建立（`R55_Pants_CleanBaseline_FixC.blend`），动态预研等级仍 C；H1 若需回退须先同法修复 R26 并复验。
- **R56 已完成（无保留候选）**：阈值预注册、W1/W2 权重对照、静态余量审计、K1/K2/K4 单独原型均完成；全部新候选淘汰/分支停止（W1 无净收益；W2/K2/K4 严重回归；K1 无净收益且 emax 恶化/初版自交暴增）；按停止规则未执行组合；W0 基线（C 级）仍唯一对照；详见 `ai3d_review_r56/`。
- **R57 已完成（无新增原型）**：七环拓扑/逐环变形/弧长/离线模型/D1 权重敏感性完成；证实 110/120° 在当前七环 L=.320、r=.191 下几何不可行；未制作纯键原型，转结构方案；详见 `ai3d_review_r57/`。
- **R58 建议（待 GPT/用户审查）**：开展**局部膝后环带/几何/拓扑结构实验**（独立副本，不改原件）：① 主推在弯曲段增环/重排使有效弯曲长度 L≥.40 mu（约 +.08≈1.6–2.0 个 .05 环距）并把权重过渡均匀铺到全部有效环；② 并行/备选局部减薄 13–20%（110°/120°）或后侧外鼓折量/非对称环距；③ 不改 R27/B1Angle/Fix_C/R37/R53；不混键声称解决；按 R56 预注册阈值验 45/75/90/110/115/120、接口/边界/比例/静态外观；通过后才考虑少量键辅助；不得纯键掩盖几何缺陷/正式绑定/生产/冻结；H1 若用需先修 R26 并复验；R32 踝口仍未修。
- 风险控制：R32 踝口问题仍独立未修，不得标通过；鞋靴/踝部动态验收需单独立项；ankle 空组待需求明确后处理；H1 原件异常未修。
- 禁止：改冻结资产/历史报告/模型脚本；调用外部模型；进 Godot；自动启动下一轮。

## 7. 重要资产索引入口
- 全量资产目录与分类：`ASSET_CATALOG.md`（R49 审计快照，保留 R49 时间点；§0.1 追加 R51/R52 状态补充，§0.2 R53 裤装静态候选，§0.3 R54 实验资产与人体 R26 缺陷登记，§0.4 R55 修复候选与干净基线；公共文档仓库同步）
- 决策历史：`DECISION_LOG.md`；全量盘点：`ai3d_asset_catalog_r49/README.md`
- R1–R12/R13–R48 轮次索引：`ai3d_asset_catalog_r49/HISTORICAL_ROUND_INDEX.md`；依赖/风险：`ASSET_DEPENDENCY_MAP.md`；差异清单：`DISCREPANCY_REPORT.md`；文件清单：`ai3d_asset_catalog_r49/inventory.json`
- 正式冻结：`character_base_frozen/hipbase_R37_frozen_v1.blend`（当前线）；`tiger_warrior/72_round67/baseline/base_human_v1.blend` + `tiger_warrior/asset_registry.json`（旧线）
- R51 动作范围/基线决策/裤装准备度：`ai3d_review_r51/{README.md,motion_range_requirements.md,H1_B1_smooth_comparison.md,pants_readiness_assessment.md,baseline_decision.md,github_sync_audit.md}`
- R52 游戏动作包络审计/人体基线复核/裤装准备度/文档同步：`ai3d_review_r52/{README.md,game_action_envelope_audit.md,human_baseline_review.md,pants_adaptation_readiness.md,document_sync_audit.md,data/}`
- **R53 裤装静态重适配（experimental）**：`ai3d_review_r53/{README.md,pants_static_adaptation.md,dynamic_readiness.md,asset_registry.md,R53_Pants_Static_B1Smooth.blend,screenshots/,data/,md5/}`
- **R54 无键动态基线与权重诊断（experimental）**：`ai3d_review_r54/{README.md,dynamic_baseline.md,weight_audit.md,deformation_diagnosis.md,shape_key_plan.md,experiments/,screenshots/,data/,md5/}`（实验副本 `experiments/R54_NoPantsKeys_Baseline.blend`、`R54_Diag_HumanKeysOff.blend`、`R54_persist_roundtrip{1,2}.blend`；均非生产/未冻结）
- **R55 R26 追溯与修复（experimental）**：`ai3d_review_r55/{README.md,r26_root_cause_audit.md,r26_fix_comparison.md,human_validation.md,pants_clean_baseline.md,next_stage_plan.md,experiments/,screenshots/,data/,md5/}`（修复候选 `experiments/R55_B1Smooth_R26_Fix_C.blend` MD5 `efddc4ca…`；干净基线 `experiments/R55_Pants_CleanBaseline_FixC.blend` MD5 `0af453cc…`；淘汰 A/B/C0；均非生产/未冻结）
- **R56 裤装机制预研（experimental；无保留候选）**：`ai3d_review_r56/{README.md,baseline_reproduction.md,acceptance_thresholds.md,weight_comparison.md,static_clearance_audit.md,K1_knee_prototype.md,K2_hip_crotch_prototype.md,K4_sitting_prototype.md,combined_prototype_audit.md,final_comparison.md,next_stage_plan.md,experiments/,screenshots/,data/,md5/,manifest/}`（主对照 W0=CleanBaseline 字节副本 MD5 `0af453cc…`；W1/W2/K1/K2/K4 均淘汰；无组合；均 experimental/未冻结/非生产）
- **R57 膝后七环机制诊断（experimental；无新原型）**：`ai3d_review_r57/{README.md,baseline_reproduction.md,seven_ring_topology_audit.md,ring_deformation_analysis.md,arc_length_analysis.md,weight_sensitivity_audit.md,fold_mechanism_research.md,prototype_validation.md,final_comparison.md,next_stage_plan.md,experiments/,scripts/,data/,screenshots/,md5/,manifest/}`（W0 副本 MD5 `0af453cc…`；D1 诊断 `R57_W_D1_localband.blend` MD5 `3a0366fb…`；无原型 Blend；均 experimental/diagnostic、未冻结/非生产）
- 实验：H1 `ai3d_review_r44/human_shared_envelope/R44_人体候选.blend`；B1 `ai3d_review_r47/experiments/B_interface_constraint/R47_B1.blend`；B1_smooth `ai3d_review_r48/experiments/B1_angle_adaptation/R48_B1_smooth.blend`；R55 Fix_C `ai3d_review_r55/experiments/R55_B1Smooth_R26_Fix_C.blend`（人体修复实验候选，未冻结）；裤装 `ai3d_review_r40/experiments/candidates/R40_pants_final_candidate.blend`、`ai3d_review_r42/R42_裤装候选.blend`、`ai3d_review_r53/R53_Pants_Static_B1Smooth.blend`（静态候选，非生产）、`ai3d_review_r55/experiments/R55_Pants_CleanBaseline_FixC.blend`（干净基线实验副本，非生产）
- 历史轮次目录：`ai3d_review_r1/`…`ai3d_review_r57/`；早期管线：`tiger_warrior/`
