# STAR-CCM+ CFD Simulation Skill

[English](#english) | [中文](#chinese)

---

<a name="english"></a>
## English

A Claude Code skill for writing, reading, and modifying STAR-CCM+ simulation macros (Java). Covers the complete CFD workflow from geometry import to post-processing.

### What This Skill Covers

- **Physics Model Selection** — steady/transient, incompressible/compressible, laminar/turbulent, VOF multiphase
- **Motion Modeling** — MRF, sliding mesh, DFBI (6-DOF), overset mesh
- **Boundary Conditions** — velocity inlet, pressure outlet, symmetry, wall, wave functions
- **Solver Configuration** — steady-state with linear ramps, transient with time step selection
- **Mesh Generation** — AutoMesh with trimmer, volume refinement, mesh transformation
- **Monitoring & Reports** — area-averaged, moment, DFBI motion reports and plots
- **Post-Processing** — scenes, scalar/vector displayers, animation output
- **Utility Patterns** — unit handling, coordinate systems, plane sections, iso-surfaces

### Installation

**Method 1: Via Claude Code Skill Registry (if available)**
```bash
claude skills install star-ccm
```

**Method 2: Manual Installation**
```bash
# Clone this repository into your Claude skills directory
git clone https://github.com/andak716-ship-it/star-ccm.git ~/.claude/skills/star-ccm
```

**Method 3: Copy SKILL.md directly**
Place `SKILL.md` in `~/.claude/skills/star-ccm/SKILL.md`.

### Usage

Once installed, Claude will automatically invoke this skill when you:
- Open or edit `.java` macro files from STAR-CCM+
- Ask about CFD simulation setup in STAR-CCM+
- Need help writing or modifying simulation macros
- Request guidance on physics model selection, meshing, or post-processing

You can also explicitly invoke it:
```
/star-ccm
```

### Requirements

- Claude Code (CLI or IDE extension)
- STAR-CCM+ knowledge is enhanced but the skill itself has no external dependencies

### References

The content in this skill is derived from four real simulation macros (STAR-CCM+ 21.02.007):
- Steady MRF blower
- Transient sliding mesh
- DFBI boat with VOF waves
- Overset mesh lifeboat entry

---

<a name="chinese"></a>
## 中文

一个用于编写、阅读和修改 STAR-CCM+ 仿真宏（Java）的 Claude Code 技能。覆盖从几何导入到后处理的完整 CFD 工作流。

### 涵盖内容

- **物理模型选择** — 稳态/瞬态、不可压缩/可压缩、层流/湍流、VOF 多相流
- **运动建模** — MRF（移动参考系）、滑移网格、DFBI（六自由度）、重叠网格
- **边界条件** — 速度入口、压力出口、对称面、壁面、波浪函数
- **求解器配置** — 稳态线性斜坡、瞬态时间步长选取
- **网格生成** — 切割体自动网格、体加密、网格变换
- **监测与报告** — 面积平均、力矩、DFBI 运动报告与绘图
- **后处理** — 场景、标量/矢量显示器、动画输出
- **工具模式** — 单位处理、坐标系、平面截面、等值面

### 安装

**方法一：通过 Claude Code 技能注册表（如果可用）**
```bash
claude skills install star-ccm
```

**方法二：手动安装**
```bash
# 克隆仓库到 Claude 技能目录
git clone https://github.com/andak716-ship-it/star-ccm.git ~/.claude/skills/star-ccm
```

**方法三：直接复制 SKILL.md**
将 `SKILL.md` 放到 `~/.claude/skills/star-ccm/SKILL.md`。

### 使用方法

安装后，Claude 会在以下情况自动调用此技能：
- 打开或编辑 STAR-CCM+ 的 `.java` 宏文件
- 询问 STAR-CCM+ 的 CFD 仿真设置
- 需要帮助编写或修改仿真宏
- 请求物理模型选择、网格划分或后处理指导

也可以显式调用：
```
/star-ccm
```

### 依赖要求

- Claude Code（CLI 或 IDE 扩展）
- STAR-CCM+ 相关知识会增强使用体验，但技能本身无外部依赖

### 参考来源

本技能内容源自四个真实仿真宏（STAR-CCM+ 21.02.007）：
- 稳态 MRF 风机
- 瞬态滑移网格
- DFBI 船体 + VOF 波浪
- 重叠网格救生艇入水

---

## License

MIT © andak716-ship-it
