# 官方参考板

用于建立 AINoSleep 火柴人 IP 的稳定视觉锚点。需要做风格样片、稳定性测试、团队交接、README 展示图或重新校准角色时读取本文件。普通单张正文配图不必每次读取。

## 目录

- 参考板目标
- 稳定动作库
- 稳定轻表情
- 禁用边界
- 官方参考板生图 Prompt
- 使用方式

## 参考板目标

生成一张 AINoSleep 自有风格参考板，而不是正文配图。它只用于校准：火柴人长相、动作幅度、轻表情强度、线条密度、标注方式和禁用边界。

当前官方 PNG 参考图保存在：

```text
assets/reference-board/ainosleep-stickman-reference-board.png
```

参考板是唯一允许在一张图里出现多个 AINoSleep 火柴人样例的场景。普通正文配图仍默认只出现一个火柴人，除非用户明确要求多人、分身或分镜。

参考板必须坚持：

- 纯白背景。
- 黑色手绘线稿。
- AINoSleep 火柴人只有黑色线条，没有任何身体标记。
- 可以有低强度极简黑色轻表情。
- 默认有短中文小标注，标注靠近动作或表情样例。
- 不使用任何彩色强调。
- 不模仿任何具体插画师、图库、素材库、平台模板或旧仓库角色。

## 稳定动作库

优先复用这些动作，动作要小、实用、像普通人在折腾工具：

- 接线：双手把一根线接到小盒子或入口。
- 拉线：身体微微后倾，拉动一根路径线。
- 整理：把散乱纸片放进托盘或抽屉。
- 测试：蹲下检查一个卡住的小节点。
- 重试：把皱纸拿回入口重新放进去。
- 折叠：在小桌上把一张纸折成几种输出。
- 分拣：把纸片按用途放进两个小盒。
- 推小装置：推一个简单低科技小机器，让输入变成输出。

## 稳定轻表情

参考板只展示 5 个最稳表情：

- 专注：短平眼 + 小直嘴。
- 困惑：一高一低短眉 + 小问号放在头外。
- 疲惫：下垂短眼 + 小平嘴。
- 认真：微皱短眉 + 小直嘴。
- 卡住：短横眼 + 头外少量小乱线。

表情必须小于动作的重要性。宁可接近无表情，也不要可爱、夸张或表情包化。

## 禁用边界

这些边界用于检查，不要在普通正文配图里画出来：

- 禁止动物化：不要耳朵、尾巴、爪子、角、毛绒感。
- 禁止机器人化：不要机械关节、金属身体、屏幕脸、天线。
- 禁止徽章化：不要胸牌、logo、方形徽章、身体颜色点、固定符号。

如果生成官方参考板，需要展示禁用边界，只用底部文字清单表达，不要把禁用形象画成角色样例。

## 官方参考板生图 Prompt

```text
Generate one official 16:9 horizontal reference board for the AINoSleep stickman IP.

Purpose:
This is a clean internal style reference board, not an article illustration, not a poster, not a commercial character sheet.

Visual DNA:
Pure white background. Minimalist black hand-drawn line art only. Slightly wobbly thin pen lines. Lots of empty white space. Quiet practical workflow-sketch feeling from an ordinary person's point of view. No color, no gradients, no shadows, no paper texture, no cute mascot poster, no children's illustration, no commercial vector style, no polished character design sheet.

Character rules:
Every AINoSleep stickman is drawn only with simple black stick-figure lines: round head, simple body line, thin arms, thin legs. No body mark, no badge, no logo, no clothing detail, no decoration, no filled body. Minimal black facial expressions only: tiny eye strokes, tiny eyebrows, simple mouth. Expressions must be understated and secondary to body pose.

Board layout:
Create a sparse hand-drawn reference board with two main rows.

Row 1: eight small action samples, evenly spaced but hand-drawn and loose. Multiple stickmen are allowed here only because this is a reference board:
1. 接线: the stickman connects a cord to a small box.
2. 拉线: the stickman pulls a simple path cord.
3. 整理: the stickman puts paper slips into a tray.
4. 测试: the stickman crouches to inspect a small stuck node.
5. 重试: the stickman sends one crumpled paper back into a small entrance.
6. 折叠: the stickman folds one paper on a small table.
7. 分拣: the stickman sorts paper slips into two small boxes.
8. 推动: the stickman pushes a tiny low-tech device.

Row 2: five tiny head-and-body expression samples, smaller than the action samples, not enlarged face close-ups:
专注 / 困惑 / 疲惫 / 认真 / 卡住
Each face uses only tiny black eye strokes, small eyebrows, and a simple mouth. No close-up face, no big eyes, no teeth, no tongue, no blush, no exaggerated smile.

Bottom note:
Add a very small handwritten avoid list at the bottom, text-only, no drawings of prohibited forms:
禁动物化 / 禁机器人化 / 禁徽章化

Chinese handwritten labels:
Use only the exact short labels listed above. Keep all labels small and placed beside their sample, not as large titles.

Constraints:
Pure black and white. Do not use accent colors. Do not draw animals, animal ears, tails, paws, robots, antennas, badges, chest tags, logos, square emblems, or body color marks. Do not copy or imitate any external illustrator, stock image library, Canva template, commercial asset style, or previous repository character. Keep the board sparse, practical, ordinary, handmade, and clearly AINoSleep stickman.
```

## 使用方式

- 生成样片前，先用这张参考板校准动作和表情。
- 生成正文配图时，不要把参考板布局照搬进正文图。
- 同一篇文章多张配图时，优先从 8 个动作中轮换，避免反复用同一个动作。
- 如输出开始可爱化、机器人化、徽章化或表情过强，回到本参考板 prompt 重新校准。
