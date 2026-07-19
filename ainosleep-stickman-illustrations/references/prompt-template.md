# 生图提示词模板

每张图单独生成。根据正文内容替换变量，不要把多张图拼在一起。

```text
Generate one standalone 16:9 horizontal Chinese article illustration.

Visual DNA:
Pure white background. Minimalist black hand-drawn line art. Slightly wobbly pen lines. Lots of empty white space. Quiet practical workflow-sketch feeling from an ordinary person's point of view. No gradients, no shadows, no paper texture, no complex background, no commercial vector style, no PPT infographic look, no cute mascot poster, no children's illustration, no realistic UI.

Recurring IP character required:
Exactly one AINoSleep stickman by default, unless the user explicitly asks for multiple characters. Draw it only with simple black stick-figure lines: round head, simple body line, thin arms, thin legs. The stickman may have a subtle low-intensity black facial expression made only of tiny eye strokes, small eyebrows, and a simple mouth. Prefer focused, confused, tired, serious, or stuck expressions; use relieved, surprised, or awkward only very subtly. The face should be secondary to the body pose and hand action. The stickman has no fixed body mark, badge, logo, clothing detail, or decoration. The stickman must perform the core conceptual action, not decorate the scene. Make the character quiet, practical, experimental, and non-expert.

Theme:
{正文配图主题}

Structure type:
{结构类型：Workflow / 系统局部 / 前后对比 / 角色状态 / 概念隐喻 / 方法分层 / 地图路线 / 小漫画分镜}

Core idea:
{这张图要表达的核心意思}

Composition:
{具体画面：AINoSleep 火柴人在哪里、正在做什么、主要物件是什么、信息如何流动}

Suggested elements:
{元素1} / {元素2} / {元素3} / {元素4}

Stickman expression:
{表情：focused / confused / tired / serious / stuck 优先；relieved / surprised / awkward 只在必要时轻微使用}

Chinese handwritten object labels:
{自动从文章和这张图核心意思中提炼的标注词1} / {标注词2} / {标注词3}
Unless the user explicitly asks for a no-text image, include 1-3 short handwritten Chinese object labels. Use them only as small local labels placed beside the object they describe. Do not place labels at the top-left, top-center, or above a group like a title.

Color use:
Black for line art, structure, objects, arrows, buttons, connecting lines, progress dots, tool nodes, automation trigger points, labels, and the stickman. Do not use any accent color unless the user explicitly asks for color.

Constraints:
One image explains only one core structure. Keep the main subject around 35%-55% of the canvas. Preserve at least 40% blank white space. Include 1-3 short handwritten Chinese labels by default, each placed beside a specific object as a small note. The labels should be extracted from the article's own key words or compressed into simple everyday words. Do not write floating headings, section titles, captions above groups, top-left titles, or top-center titles. Do not write the structure type on the image. Avoid neat rows of equal rectangular nodes; if showing a system or workflow, use 3-4 necessary low-tech objects with slight hand-drawn irregularity. Do not make it a formal diagram, course slide, software architecture map, automation platform UI, or dense explainer. No mascot, animal, robot, logo, badge, costume, filled-body character, color mark on the stickman, realistic facial features, cute big eyes, teeth, tongue, blush, meme face, close-up face, or exaggerated smile. Keep facial marks tiny and understated; if unsure, make the face nearly neutral. Keep the image black-and-white by default. Do not copy prior examples or reuse non-AINoSleep character settings; invent a fresh, quiet, practical visual metaphor for this specific article.
```

## 图像编辑提示

去掉左上角标题：

```text
Edit the provided image. Remove only the handwritten title "{要删除的文字}" and its underline from the top-left corner. Fill that area with the same clean white background, matching the surrounding blank paper. Preserve everything else exactly: stickman, labels, paths, line style, composition, aspect ratio, and image quality. Do not add any new text or objects.
```

去掉标题感标注：

```text
Edit the provided image. Remove or shrink any handwritten label that reads like a floating title, section heading, or caption above a group. Keep only small object-side labels that explain a nearby item. Preserve the stickman, core action, line style, white background, aspect ratio, and image quality. Do not add color, logos, badges, decorations, extra characters, or new UI elements.
```

增强火柴人参与感：

```text
Regenerate this illustration with the same core meaning and simple layout, but make the AINoSleep stickman more central to the conceptual action. The stickman should be doing the practical work that explains the idea, not standing beside the diagram. Add only a tiny low-intensity black facial expression if it helps show the article state; prioritize body pose and hand action over facial expression. Keep it clean, sparse, hand-drawn, quiet, and not cute. Do not put any color mark on the stickman. Keep arrows, nodes, buttons, and flow elements in black line art unless the user explicitly asks for color. Do not add badges, logos, ears, tails, complex decoration, realistic facial features, cute big eyes, exaggerated smiles, close-up faces, or meme-like expressions.
```

降低流程图/PPT 感：

```text
Regenerate this illustration with the same core idea, but make it less like a formal flowchart or software architecture diagram. Replace neat aligned rectangular nodes with 2-4 sparse low-tech hand-drawn objects such as a drawer, paper tray, cord, funnel, small door, or simple workbench. Keep exactly one AINoSleep stickman doing the core action. Keep labels local, compact, and beside objects, never as titles. Preserve pure white background, black-only hand-drawn line art, lots of blank space, and quiet practical ordinary-person feeling.
Use 1-3 short Chinese object-side labels by default unless the user explicitly requested no text.
```

IP 纠偏：

```text
Regenerate this illustration as a pure black-and-white AINoSleep stickman article illustration. Keep the core idea and simple composition, but use exactly one plain black-line stickman by default. The face may use only tiny black eye strokes, small eyebrows, and a simple mouth, and it should remain understated or nearly neutral. Remove any color, mascot-like styling, animal or robot traits, logo, badge, costume, filled body, body mark, realistic facial features, cute big eyes, exaggerated smile, close-up face, or meme-like expression. The stickman must actively perform the core action. Keep the background pure white, sparse, quiet, practical, and hand-drawn.
```
