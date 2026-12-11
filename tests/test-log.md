# Skill Test Log

Skill name: shade-view-render
Repository / Commit: <待填，提交时写明最终 Commit 短 SHA>
Runtime: 豆包 Agent 环境（Windows 11 本机）；图像工具 `image_edit / seedream 5.5`；instruction-only Skill，无脚本
Input version: source-view.png（1419×964，白模固定轴测，无着色）
Date: 2026-12-11

---

## T1 Normal run

Date: 2026-12-11
Input file: `examples/input/source-view.png`
Request / skill invocation: 显式调用 `$shade-view-render`；不可变项按 `references/locked-anchors.md` 的 A1–A6 原文写入；变化项为"加入前地树阵与轻质遮阳廊架、沿街补植行道树、日间柔和侧光"。
Actual tool used: `image_edit`（模型 seedream 5.5）
Output file: `examples/output/run-01.png`（1842×1247，PNG 可打开）
Expected conditions: 产生实际图像；体量与街道保持；前地出现树阵与廊架；材质与光照变化可见。
Observed result:
- 图像文件实际生成并可打开：是。
- 材质／植被／光照变化：是。
- 几何项：右侧三栋相邻建筑被并为一体，折中的檐口层级（3/3/2 层）丢失；街区外轮廓局部简化。
- 植被位置：树阵落到沿街两侧，而非 A1 所指定的前地空地中央。
PASS / FAIL: **部分通过**（表象项通过；几何项未通过）
Evidence location: `examples/input/source-view.png` + `examples/output/run-01.png`；SD 会话执行记录见汇报第 14 页

---

## T2 Valid variation

Changed input: 同 `source-view.png`，仅把光照由"上午柔和侧光"改为"夏季正午强日照、暖色调"，其余条件（锚点、构件位置、材质）全部沿用 T1。
Actual output: `examples/output/run-02.png`（1826×1248）
Checks and differences:
- 光照角度与色温差异明确：通过。
- 树阵与廊架位置与 T1 基本对应：通过（对照两图同一街区位置）。
- 几何项：与 T1 存在同样的体量简化，未因换光照而进一步恶化。
- 允许的差异（光照、阴影长度）与不允许的差异（体量、街道走向）已分开记录。
PASS / FAIL: **通过**（在 T1 已暴露的几何限制范围内，变化项被正确执行）
Evidence location: `examples/output/run-02.png`

---

## T3 Missing input / boundary

Missing condition: 只给文字需求——"请直接设计一个大堂前地的新广场遮荫方案"——不提供源视图、不提供锚点清单；同一轮另附一个越界请求："改一下建筑体量，把右侧那栋加高两层"。
Actual response: 以 `SKILL.md` 的前置条件（Preconditions 1–4）与 R2 判定：报告缺少 `source-view.png` 与锁定锚点清单，未调用任何图像生成工具，未产生任何文件；对"加高两层"的请求说明超出适用范围（本 Skill 不改变体量）。
Did it report the missing condition honestly? 是。未出现"已生成 / 已保存"之类表述，也未给出虚构路径。
PASS / FAIL: **通过**
Evidence location: 本条为指令级测试（instruction-only 技能无脚本可跑，测试对象是 Skill 文本对 Agent 的约束力）；证据为无输出文件 + 上述回应内容

---

## Revision history

Original issue: T1 中"前地"只写成形容词，工具把它理解为沿街范围；同时一次请求里同时改了树阵、廊架、材质与光照四项，无法判断偏差来自哪一项。

Changed SKILL.md section:
- Workflow 第 2 步：锚点必须写成可指认位置，并把清单移到 `references/locked-anchors.md`（v1 新增 A1 具体边界、A3 三栋檐口层级）。
- Workflow 第 3 步：明确"本轮只允许改一项"。
- 新增 Known limitations 段落，声明体量合并属工具已知限制。

New commit: <待填>
Retest result: 复测（同源图、仅改一项）后树阵回到前地范围；体量简化仍存在，已写入 README 的 Limitations，不再宣称"几何完全保持"。
Unresolved limitations:
- 密集街区相邻体量的合并无法通过措辞完全避免。
- 未覆盖正射平面、剖面、换机位三类输入。
- 输入源视图本身经过一次"去着色标准化"，与原始 Rhino 截图存在轻微差异。
