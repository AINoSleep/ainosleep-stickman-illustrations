# AINoSleep Stickman Illustrations

> 把中文文章里的判断、流程、状态和隐喻，变成一张张白底、黑色火柴人线条、低强度轻表情、大量留白的正文配图。
>
> 16:9 横版 | AINoSleep 火柴人 IP | 纯白手绘 | 黑白草图 | Codex Skill

---

## 这个仓库是什么

AINoSleep Stickman Illustrations 是一个 Codex Skill，用来指导 AI Agent 为中文文章、帖子、博客、Notion 文档和方法论内容生成正文配图。

它不是通用插画 prompt，也不是 PPT 信息图模板。它的核心目标是：先理解文章里的认知锚点，再把其中一个判断、流程、结构、状态或隐喻，变成一张清爽、克制、能看懂的 16:9 手绘解释图。

默认视觉 IP 是 AINoSleep 火柴人：纯白背景、黑色火柴人线条、低强度极简黑色轻表情、身上没有任何固定标记。角色气质是普通人视角，安静、实用、爱折腾，不装专家。优先用身体姿态和手上动作表达状态，面部只做很小的辅助。画面默认黑白手绘，不使用固定品牌色。

一句话：**让 AI 不只是“配一张图”，而是把文章里的一个关键认知动作画出来。**

---

## 适合谁用

特别适合：

- 写中文文章，需要正文配图和文章插图的人
- 做知识型内容、方法论内容、AI 工作流内容的人
- 想把抽象判断画成具体隐喻的人
- 想用 AINoSleep 自有火柴人 IP 稳定复用一套视觉语言的人
- 用 Codex 做内容生产，希望先规划 shot list 再生成图片的人

不适合：

- 想要商业插画、品牌 KV 或精致扁平插画的人
- 想要传统 PPT 信息图、复杂架构图或流程图的人
- 想要儿童卡通、可爱 IP、表情包风格的人
- 想把大量正文、长段解释或完整课程页塞进一张图里的人
- 需要严格可编辑矢量源文件的人

---

## 它会产出什么

默认输出：

- 16:9 横版正文配图
- 一篇文章的 4-8 张 shot list
- 每张图的主题、核心意思、结构类型、火柴人动作和自动提炼的短标注词
- 最终 PNG 图片，保存到 workspace 的 `assets/<article-slug>-illustrations/`

默认不输出：

- PPTX / PDF / Keynote
- SVG / HTML / Canvas 可编辑图
- 商业海报或封面 KV
- 大段文字型信息图

---

## 视觉风格

这个 skill 默认使用 AINoSleep 火柴人正文配图风格：

- 纯白背景，不要纸纹、米色、阴影、渐变
- 黑色手绘火柴人线条，细线，轻微抖动
- 火柴人可以有低强度极简黑色轻表情，但只用短眼线、小眉毛和简单嘴型
- 优先用身体姿态和手上动作表达状态，面部表情只是小辅助
- 火柴人身上没有固定标记，不要徽章、胸牌、logo 或复杂服装
- 画面默认黑白手绘，箭头、按钮、连线、节点也用黑色线稿表达
- 大量留白，主体只占画面约 35%-55%
- 默认自动提炼 1-3 个物件旁的短中文手写小注释
- 不要把中文标注放在顶部或元素组上方写成标题
- 系统/流程默认用低科技物件，不要画成整齐矩形节点链
- 官方参考板固定 8 个稳定动作和 5 个低强度轻表情，便于风格校准
- 一张图只表达一个核心动作、结构、状态或隐喻
- 火柴人必须参与核心动作，不能只是装饰
- 安静、实用、清爽，有普通人折腾自动化的真实感

---

## 示例效果

官方参考板用于校准角色动作、轻表情和禁用边界：

![AINoSleep 火柴人官方参考板](examples/images/00-reference-board.png)

正文配图示例：

![信息过载](examples/images/01-information-overload.png)

![重复步骤接起来](examples/images/02-small-automation.png)

![失败后改一步再试](examples/images/03-failure-retry.png)

![一稿多用](examples/images/04-draft-reuse.png)

![小证据建立信任](examples/images/05-trust-evidence.png)

---

## 安装

复制真正的 skill 目录到 Codex skills 目录：

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R ./ainosleep-stickman-illustrations "${CODEX_HOME:-$HOME/.codex}/skills/"
```

安装后，在 Codex 里使用：

```text
Use $ainosleep-stickman-illustrations 为这篇中文文章设计并生成 5 张 AINoSleep 火柴人正文配图。
```

---

## 怎么用

### 只做配图规划

```text
Use $ainosleep-stickman-illustrations 先不要生图。
请分析下面这篇文章哪里值得配图，输出 5 张左右的 shot list。
每张图写清楚：放在哪段后、主题、核心意思、结构类型、AINoSleep 火柴人在做什么、自动提炼的 1-3 个短中文标注词。

<粘贴文章>
```

### 直接生成正文配图

```text
Use $ainosleep-stickman-illustrations 把下面这篇文章生成 4 张 AINoSleep 火柴人正文配图。
要求：16:9 横版、纯白背景、黑色手绘火柴人线条；可以有低强度极简黑色轻表情，但表情不能抢走动作；火柴人身上不要任何固定标记。默认黑白手绘，不要使用固定品牌色。中文标注只做物件旁的小注释，不要像标题。

<粘贴文章>
```

### 为单个概念生成一张图

```text
Use $ainosleep-stickman-illustrations 为“信任不是喊出来的，而是一块证据一块证据铺过去”生成一张正文配图。
画面要安静、清爽、实用。AINoSleep 火柴人必须承担核心动作。
```

### 去掉图里的标题或错误文字

```text
Use $ainosleep-stickman-illustrations 帮我编辑这张图，去掉左上角的“流程图”标题，其他内容保持不变。
```

更多示例见 [examples/prompts.md](examples/prompts.md)。

---

## 工作流程

这个 skill 的流程是：

1. 读取文章、Markdown、Notion 内容、截图或用户给的主题
2. 提炼核心观点、认知转折、流程结构和适合视觉化的段落
3. 先输出 shot list：每张图只选一个认知锚点
4. 为每张图选择结构类型：Workflow、系统局部、前后对比、角色状态、概念隐喻、方法分层、地图路线或小漫画分镜
5. 重新发明一个低科技、安静但成立的物理隐喻
6. 让 AINoSleep 火柴人承担核心动作
7. 每张图单独调用图像模型生成
8. 按 QA checklist 检查：白底、留白、火柴人动作、低强度轻表情、角色无固定标记、黑白手绘、非 PPT 感、非旧案例复刻
9. 保存最终 PNG，并报告用途和路径

---

## 目录结构

```text
.
├── README.md
├── LICENSE
├── NOTICE.md
├── examples/
│   ├── images/
│   │   ├── 00-reference-board.png
│   │   ├── 01-information-overload.png
│   │   ├── 02-small-automation.png
│   │   ├── 03-failure-retry.png
│   │   ├── 04-draft-reuse.png
│   │   └── 05-trust-evidence.png
│   └── prompts.md
└── ainosleep-stickman-illustrations/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    ├── assets/
    │   ├── examples/
    │   │   ├── 01-information-overload.png
    │   │   ├── 02-small-automation.png
    │   │   ├── 03-failure-retry.png
    │   │   ├── 04-draft-reuse.png
    │   │   └── 05-trust-evidence.png
    │   └── reference-board/
    │       └── ainosleep-stickman-reference-board.png
    └── references/
        ├── style-dna.md
        ├── ainosleep-stickman-ip.md
        ├── official-reference-board.md
        ├── composition-patterns.md
        ├── prompt-template.md
        └── qa-checklist.md
```

真正需要安装到 Codex 的是子目录：

```text
ainosleep-stickman-illustrations/
```

根目录的 README、LICENSE、NOTICE 和 examples 是分享文档。

---

## 注意事项

- 图片里的中文文字越短越稳定，默认自动提炼 1-3 个短中文标注词。
- 中文标注只放在具体物件旁边，不要放在顶部、顶部居中或元素组上方当标题。
- 每张图只讲一个核心结构，不要把文章做成说明书。
- 系统/流程图只保留 3-4 个必要节点，优先画成抽屉、纸箱、漏斗、线、门、托盘等低科技物件。
- 火柴人必须承担核心动作；如果去掉角色画面仍然完全成立，说明角色太装饰了。
- 火柴人可以有低强度极简黑色轻表情，但不要写实五官、大眼睛、牙齿、舌头、脸颊红晕、面部特写、夸张笑脸或表情包脸。
- 火柴人身上不要颜色标记、徽章、文字胸牌、logo 或复杂装饰。
- 默认黑白手绘；除非用户明确要求彩色版本，否则不要使用固定品牌色或强调色。
- 不要生成动物拟人、耳朵、尾巴、复杂服装或旧角色特征。
- AI 图像模型可能出现错字、幻觉标签、风格漂移或多余标题，生成后需要检查。
- 如果中文错字严重，优先减少到 1 个最稳短词并重生成；只有用户明确要求无字或连续重生成仍严重错字时，才改无字并说明原因。

---

## 作者 / 维护者

Created and maintained by AINoSleep.

Homepage: [ainosleep.com](https://ainosleep.com)

---

## License

MIT License. See [LICENSE](LICENSE).

This repository is adapted from a MIT-licensed article-illustration Skill. The original copyright notice is retained in the license file.
