# 论文方法图与网络架构图

一个中文 Agent Skill，让 AI 根据真实代码和方法说明画出能放进论文的独立架构图。它会追踪输入输出、条件注入和训练监督，把改动落到具体算子和连线上，保留已认可的构图。也能只写绘图指令或检查已有图稿。

## 发给新会话 AI

复制下面这一行。安装后可直接接着提供代码、方法段落或旧图。

```text
请从 https://github.com/Rayan0508/paper-method-figures 的 skills/paper-method-figures 子目录安装并验证 paper-method-figures，保留已有同名版本。安装后用它处理我接下来发的方法。
```

**给执行安装的 AI**　用户要安装时，先读 [技能入口](https://github.com/Rayan0508/paper-method-figures/blob/main/skills/paper-method-figures/SKILL.md)。若收到仓库首页链接，请定位到唯一的 [技能目录](https://github.com/Rayan0508/paper-method-figures/tree/main/skills/paper-method-figures)。Codex 安装器需要含子目录的完整链接，直接传首页会报缺少路径。

安装前检查是否已有同名技能。仅安装 `skills/paper-method-figures` 整个目录，保留 `agents/` 和 `references/`。无需执行示例、安装其他技能、上传用户文件或修改全局配置。若用户只要求看内容，直接阅读即可。

### 在 Codex 中安装

将这一行作为消息发给有内置安装器的 Codex。它是会话指令，无需在终端运行。

```text
$skill-installer install https://github.com/Rayan0508/paper-method-figures/tree/main/skills/paper-method-figures
```

如安装器要求分别填写仓库与路径，使用 `--repo Rayan0508/paper-method-figures --path skills/paper-method-figures`。可查阅 [OpenAI 安装器说明](https://github.com/openai/codex/blob/main/codex-rs/skills/src/assets/samples/skill-installer/SKILL.md)。

### 手动安装或使用其他客户端

若没有内置安装器，从仓库的 **Code → Download ZIP** 下载并解压，或在临时目录用 `git clone --depth 1 https://github.com/Rayan0508/paper-method-figures.git` 获取副本。取出 `skills/paper-method-figures` 文件夹。选一个位置即可，已有同名目录时不要直接覆盖。

| 使用范围 | 复制后应看到的入口 |
| --- | --- |
| Codex 当前项目 | `<项目根目录>/.agents/skills/paper-method-figures/SKILL.md` |
| Codex 当前用户 | `~/.agents/skills/paper-method-figures/SKILL.md` |
| 其他支持 Agent Skills 的客户端 | 在该客户端指定的技能目录下保留 `paper-method-figures/SKILL.md` |

内置安装器的默认目录与手动发现目录可能不同，以安装器实际返回的路径为准。无需复制第二份。参见 [Codex 技能文档](https://developers.openai.com/codex/skills/) 和 [Agent Skills 规范](https://agentskills.io/specification)。若当前会话无权写文件，可让它直接读取入口和相关参考文件，按这一次的任务使用。

## 验证是否可用

确认技能目录内有 `SKILL.md`、`agents/openai.yaml` 和 `references/` 中的四个 Markdown 文件。再查看客户端技能列表，说明实际路径和是否已识别。若尚未识别，当前会话可以直接读取刚安装的 `SKILL.md` 和所需参考文件完成任务。新开会话后再检查，必要时重启客户端。

复制下面的请求可检查用法，无需生成图片。示例中的 `$paper-method-figures` 是 Codex 的调用方式。其他客户端可用对应语法，或直接要求 AI 读取并使用 `paper-method-figures`。

```text
请用 $paper-method-figures 读取随包的跳连实例。只告诉我条件向量应该接到哪里，去掉哪些训练专用内容后还能推理，不要出图。
```

预期回答应指出，条件向量经过线性层和 sigmoid 得到通道权重，乘法位于分叉后的高分辨率跳连。推理保留输入图像与拍摄参数，移除真值、损失和监督连线。

## 使用示例

**按代码出图**　提供实际配置、前向计算、训练目标和推理入口。已有喜欢的构图时也一并给出。

```text
请用 $paper-method-figures 根据附件画一张论文通栏架构图。指出新条件具体进入哪些层，分清网络预测量和最终输出。图内只放必要标签，图注用中文解释问题、原理和已有证据。
```

**局部修图**　提供原图与能核实连接的代码或说明。

```text
请用 $paper-method-figures 校对这张图。两个预测器都读同一个输入，只在融合器汇合。请修正误画的串联关系，保留其余布局和标注，原图另存。
```

**比较版本**　提供各版实现、同一样本的原图与推理输出及评测表。

```text
请用 $paper-method-figures 先按同一尺度对照原图和各版结果，在指标旁标出优劣方向。再对齐各版架构，只展开真正改变的运算。缺失的结果请留缺并说明。
```

## 包含哪些画图技巧

- [论文图例与六种结构画法](https://github.com/Rayan0508/paper-method-figures/blob/main/skills/paper-method-figures/references/figure-patterns.md)涵盖物理投影、多尺度跳连、条件注入、训练与推理、迭代采样及并行修正。
- [出图与局部修正](https://github.com/Rayan0508/paper-method-figures/blob/main/skills/paper-method-figures/references/draw-and-repair.md)提供配色、连线、字号检查、可改写的绘图指令和常见错线修法。
- [从实现到绘图的完整实例](https://github.com/Rayan0508/paper-method-figures/blob/main/skills/paper-method-figures/references/worked-example.md)用一个虚构的小网络演示怎样从代码确定运算落点。
- [版本与结果对照](https://github.com/Rayan0508/paper-method-figures/blob/main/skills/paper-method-figures/references/comparisons.md)说明怎样排列实测与推理图、标注指标方向、避免混淆评测条件。

技能本身是文字指令和参考资料。实际出图和位图编辑依赖客户端提供的图像工具。没有图像工具时仍可生成绘图说明、检查连线并撰写图注。只有自行运行实例中的数值代码才需要 NumPy。
