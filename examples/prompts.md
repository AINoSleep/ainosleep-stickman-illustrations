# Prompt Examples

下面这些 prompt 可以直接复制到 Codex 里使用。

## 只做配图规划

```text
Use $ainosleep-stickman-illustrations 先不要生图。
请分析下面这篇文章哪里值得配图，输出 5 张左右的 shot list。
每张图写清楚：
- 放在哪个段落后
- 图的主题
- 核心意思
- 结构类型
- AINoSleep 火柴人在图里做什么
- 建议元素
- 自动提炼的 1-3 个短中文标注词

<粘贴文章>
```

## 文章正文配图

```text
Use $ainosleep-stickman-illustrations 把下面这篇文章生成 4 张 AINoSleep 火柴人正文配图。
要求：16:9 横版、纯白背景、黑色手绘火柴人线条；可以有低强度极简黑色轻表情，但表情不能抢走动作；火柴人身上不要任何固定标记。
每张图只讲一个核心结构，不要做 PPT 信息图，不要可爱卡通，不要徽章、文字胸牌或 logo。默认黑白手绘，不要使用固定品牌色。中文标注只做物件旁的小注释，不要写成顶部标题。

<粘贴文章>
```

## 长文配图策略

```text
Use $ainosleep-stickman-illustrations 给这篇长文做配图策略。
不要平均配图，只挑认知锚点：核心判断、输入输出闭环、前后对比、常见坑、自动化接手点。
默认 6-8 张，先输出 shot list，不要生成图片。

<粘贴文章>
```

## 单个观点生成一张图

```text
Use $ainosleep-stickman-illustrations 为这个观点生成一张 16:9 正文配图：

信任不是喊出来的，而是一块证据一块证据铺过去。

画面要安静、清爽、实用。AINoSleep 火柴人必须承担核心动作。
角色只用黑色线条，可以有“认真”或“专注”的低强度极简黑色轻表情，身上不要任何固定标记。优先用动作表达状态，默认黑白手绘，不要使用固定品牌色。
```

## 工作流主题

```text
Use $ainosleep-stickman-illustrations 为“把一条原始素材加工成流量、信任、转化三种内容”生成一张图。
不要画正式流程图，不要整齐矩形节点链。请重新发明一个低科技隐喻，让 AINoSleep 火柴人参与核心动作。请自动提炼 1-3 个短中文标注，只放在具体物件旁边，不要写顶部标题。
```

## 改图：去掉标题

```text
Use $ainosleep-stickman-illustrations 帮我编辑这张图。
去掉左上角的“Workflow / 流程图”标题和下划线，其他内容保持不变。
不要新增任何文字或物件。
```

## 改图：增强火柴人参与感

```text
Use $ainosleep-stickman-illustrations 这张图方向对，但火柴人有点像装饰。
请保持核心意思不变，重生成一版：让 AINoSleep 火柴人成为真正推动结构运转的人。
画面更安静、更实用，仍然纯白、清爽、少字。
```

## 改图：去掉标题感标注

```text
Use $ainosleep-stickman-illustrations 这张图方向对，但中文标注有点像标题。
请只删除或缩小标题感标注，保留物件旁的小注释。
不要新增颜色、logo、徽章、角色或复杂 UI。
```

## 改图：降低流程图感

```text
Use $ainosleep-stickman-illustrations 这张图有点像 PPT 流程图。
请保留核心意思，重生成一版：把整齐矩形节点换成 2-4 个低科技手绘物件，比如抽屉、纸箱、漏斗、线、门或托盘。
AINoSleep 火柴人必须在其中做核心动作，中文标注只放在物件旁边。
```

## 生成一组风格样片

```text
Use $ainosleep-stickman-illustrations 输出 5 个不同主题的 AINoSleep 火柴人正文配图效果。
主题分别覆盖：信息过载、产品验证、内容复利、一人公司、信任建立。
每张单独生成，不要拼成一张。
```

## 生成官方参考板

```text
Use $ainosleep-stickman-illustrations 读取 references/official-reference-board.md。
请生成一张 AINoSleep 火柴人官方参考板，用来校准动作、轻表情、线条密度和禁用边界。
注意：参考板可以展示多个动作样例；普通正文配图仍默认只出现一个火柴人。
```

## 测试：单观点图

```text
Use $ainosleep-stickman-illustrations 为这个观点生成一张 16:9 正文配图：

AI 自动化不是替你变成专家，而是把重复的小步骤接起来。

测试目标：白底、黑色线条、默认只出现一个 AINoSleep 火柴人、允许低强度极简黑色轻表情但不能可爱化、角色身上无任何固定标记、无颜色、无徽章、无 logo、无动物化或机器人化。火柴人必须参与核心动作。
```

## 测试：长文 shot list

```text
Use $ainosleep-stickman-illustrations 先不要生图。
请分析下面这篇文章哪里值得配图，输出 5 张 shot list。

测试目标：每张图都围绕 AINoSleep 黑线火柴人；默认单角色；白底黑白；不要平均配图，只挑认知锚点。

<粘贴文章>
```

## 测试：IP 稳定性

```text
Use $ainosleep-stickman-illustrations

请用同一篇文章连续生成 5 张 16:9 横版正文配图，做 IP 稳定性测试。

固定要求：
1. 白底。
2. 黑色手绘火柴人线条。
3. 默认每张图只出现一个 AINoSleep 火柴人。
4. 火柴人可以有低强度极简黑色轻表情，但不要表情包脸、写实五官、可爱大眼、夸张笑脸或面部特写。
5. 火柴人身上不要任何固定标记、颜色、徽章、胸牌、logo 或复杂服装。
6. 不要旧 IP 残留、动物元素、机器人化或吉祥物化。
7. 火柴人必须参与核心动作，不要只是站旁边装饰。
8. 中文标注只能是物件旁小注释，不要顶部标题或组标题。
9. 系统/流程不要变成整齐矩形节点链、PPT 或软件架构图。

生成后逐张自检，并给出“稳定 / 基本稳定 / 不稳定”的结论。

<粘贴文章>
```
