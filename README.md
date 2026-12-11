# shade-view-render（学生 Skill 仓库）

课程：2609 Computer-Aided Design II ｜ 期末 Part II
作者：汪杨文锦　1250030549
项目：澳门大堂前地—板樟堂前地—议事亭前地之间约 6.2 ha 街区（遮荫序列研究）

## Purpose

把一张 Rhino 固定机位的场地白模视图，转换成可以用于方案比较和汇报的"遮荫表现图"：几何、投影、构图保持不变，只改变材质、植被、遮阳构件与光照条件。

**不适用于**：从零生成或改动建筑体量与街道走向、结构或热工性能计算、没有源视图的纯概念绘图、以及需要正射平面／剖面投影的出图（本版只覆盖同一轴测机位）。

## Skill Location

```
.agents/skills/shade-view-render/SKILL.md
.agents/skills/shade-view-render/references/locked-anchors.md
```

## Requirements

- 一个支持仓库级 Skill 的 Agent 环境（本仓库按 `.agents/skills/<name>/SKILL.md` 组织）。
- 一个**真实可用**的图像生成工具。本次运行使用的是 `image_edit / seedream 5.5`（豆包 Agent 环境内置）。本条只是本次运行的记录，不代表唯一依赖。
- 不需要 Python 脚本，本 Skill 为 instruction-only。

## Inputs and Outputs

| 类型 | 路径 | 说明 |
|---|---|---|
| 输入 | `examples/input/source-view.png` | 1419×964 px，Rhino 固定轴测机位，白模，无着色 |
| 输出 | `examples/output/run-01.png` | 日间，加入前地树阵与遮阳廊架 |
| 输出 | `examples/output/run-02.png` | 同几何，仅改光照（夏季正午、暖色调） |

输出始终写入新文件，输入只读，不覆盖。

## How to Run

1. 把本仓库作为工作项目打开，确认 `.agents/skills/shade-view-render/SKILL.md` 可被识别。
2. 检查图像生成工具是否实际可用（能返回文件，而不是只返回文字）。
3. 显式调用技能，并把锚点清单原文粘进请求：

   ```
   使用 $shade-view-render。
   输入：examples/input/source-view.png（1419×964，固定轴测，自西南向东北看）
   不可变：建筑位置与体量、右侧三栋檐口高度层级（3/3/2 层，不得合并）、
           三条街巷交点、前地空地边界、街区外轮廓、投影角度与构图。
   可变：仅光照——上午柔和侧光改为夏季正午强日照。
   输出：examples/output/run-03.png
   完成后报告：实际工具、输出路径、锚点逐条判定（通过／未通过／待核验）。
   ```

4. 打开 `examples/output/` 中的实际图片核对；结果记入 `tests/test-log.md`。

## Testing

见 `tests/test-log.md`。含 T1 正常输入（部分通过）、T2 合理变化（通过）、T3 缺项／边界（通过）。

## Limitations and Sources

- **几何漂移是本方法的主要风险**：生成式工具在密集街区块群中会合并相邻体量、简化檐口层级。T1 中右侧三栋相邻建筑被并成一栋，判定为几何项未通过；目前只能靠"逐栋点名"降低概率，无法保证逐栋一致。若任务要求几何严格一致，应改用 Path A（可调用的渲染引擎）。
- 本版只覆盖同一轴测机位的画面内编辑；正射平面、剖面、换机位均未测试。
- 输入源视图由 Rhino 白模视图经一次"去着色标准化"得到；该步骤本身会轻微改变画面细节，已在 README 中声明。
- 参考格式与规范：Agent Skills Specification（https://agentskills.io/specification ）、OpenAI Build skills（https://learn.chatgpt.com/docs/build-skills ）；目录结构与测试口径依据课程任务书。
- 未使用任何第三方 Skill 源码；`references/locked-anchors.md` 为本项目自建。

## 提交信息

- Repository URL：https://github.com/wangyangwenjin-spec/student-render-skill
- 最终 Commit ID：见本仓库 Latest commit（本行所在提交即为提交版本）
