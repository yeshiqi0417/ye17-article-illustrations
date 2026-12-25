# 生图提示词模板

## 调用方式（ImageGen）

每张图单独生成。参数建议：

- `prompt`：套用下方模板，把 `{}` 变量替换成当前文章内容
- `images`：按顺序传本地参考图，默认
  1. `assets/ref-stand-fullbody.png`（正立全身：头身比、服装、配色）
  2. `assets/ref-avatar.png`（正面头像：脸、发型、眼镜、发梢 17）
  - 需要大笑 / 兴奋 → 把 image 2 换成 `assets/ref-wave-fullbody.png`
  - 需要伏案 / 用电脑 → 追加 `assets/ref-coding-action.png`
  - 需要指定表情 → 追加 `assets/ref-expressions.png`，并强调只参考表情不抄排版
- `aspect_ratio`: `"16:9"`
- `name`：`主题词`（≤7 个汉字，例如「断点搭桥」）

提示词第一段必须写明每张参考图是什么、只参考什么。彼此独立的图可以并行发起多个调用。

> **字数上限（实测）**：当前图像模型单次提示词上限约 **4000 字符**，超出会直接报错且不消耗积分。本模板整段套用约 3700–3900 字符；填入 `{}` 变量后若接近 4000，优先压缩 Composition 的修饰语和 Negative 的次要项，**不要删** References 第一段和 Character lock。中文按 1 字符计，尽量少写重复形容。

---

## 标准模板（英文为主 + 中文标注词，推荐）

```text
Generate one standalone 16:9 horizontal Chinese article illustration on pure white paper.

References (identity only): image 1 is 叶十七's neutral standing full-body sheet = head-to-body ratio, outfit and colors; image 2 is his face close-up = face, hair, half-rim glasses and the orange-gold "17"+green leaf mark. Use them ONLY as character identity, outfit and palette reference. Do NOT copy their pose, page layout, annotations, background texture or size — redraw 叶十七 fresh, in a new pose and action, inside the scene below.

Character lock (must appear exactly once, in color):
叶十七 — a gentle, deadpan chibi young man about 2.7 heads tall: fluffy dark-brown (#45332D) short curly hair with warm highlights; thick brows, warm brown eyes, peach skin (#FDDBC5) with faint blush; black rectangular glasses with a thick upper rim and a very thin lower rim; a chunky rounded orange-gold (#FDAF3D) number "17" with one small olive-green (#A29C36) leaf at the top-right of the 7, sprouting from the hair on the VIEWER'S RIGHT side above his right eye, about 29% of head width, bottom tips tucked into a curl — never centered, never stretched, never mirrored, never repeated; charcoal-purple (#4C4048) loose hoodie with dark charcoal drawstrings, a small thin white hollow horizontal rectangle on the chest, kangaroo pocket; warm brown-grey (#614B46) wide-leg pants; cream thick-sole sneakers. Keep the original hand-drawn watercolor look: warm dark-brown ink outlines, soft flat watercolor fills, subtle paper grain inside the character only.

World style (everything except 叶十七):
Pure white (#FFFFFF) background. Minimalist black hand-drawn ink line art with slightly wobbly pen lines, like a quick product sketch on white paper. Sparse handwritten Chinese annotations in red, orange-gold and blue felt-tip pen. Lots of empty white space, at least 35% of the canvas. No gradients, no drop shadows, no paper texture outside the character, no complex background, no commercial vector style, no PPT infographic look, no course slide, no children's illustration, no realistic UI screenshot.

Theme:
{正文配图主题}

Structure type (for internal guidance only, never written on the image):
{Workflow / 系统局部 / 前后对比 / 角色状态 / 概念隐喻 / 方法分层 / 地图路线 / 小漫画分镜 之一}

Core idea:
{这张图要表达的核心意思}

Composition (叶十七 must do the core action himself with hands and body):
{叶十七的位置与朝向}；{他的姿态：蹲 / 探身 / 抱 / 举 / 拉 / 推……}；{双手具体在做什么}；{表情：日常微笑 / 开心 / 好奇 / 惊讶 / 思考 / 小得意 / 委屈 / 不满 / 困倦}；{主要怪道具 1–2 个}；{信息或物件如何从哪流到哪}

Props (black ink line art only):
{怪道具1} / {怪道具2}

Handwritten Chinese labels (5–8 short labels, 2–8 characters each, no title):
{标注词1} / {标注词2} / {标注词3} / {标注词4} / {标注词5}

Color use:
Black for all props, machines, borders and lines. Orange-gold (#FDAF3D) for the main flow arrows and paths. Red only for key warnings, problems, emotions or results. Blue only for secondary notes, feedback or system state. 叶十七 keeps his own brand colors — do not recolor or desaturate him.

Constraints:
One image explains only one core structure. 叶十七 must perform the core conceptual action — never stand at the side as decoration. Keep the main subject around 40%–60% of the canvas and at least 35% blank white space. Use at most 5–8 short handwritten Chinese labels. Do not write a title in the top-left corner. Do not write the structure type on the image. Do not copy the reference sheets' layout or any prior example composition; invent one fresh, slightly absurd but logically valid visual metaphor for this article. Clear but not instructional, funny but not childish, strange but clean.
```

## 中文 IP 锁定块（中文提示词模型 / 局部编辑时用）

```text
叶十七，约2.7头身的Q版年轻男生，深棕色（#45332D）蓬松分层短卷发带暖棕挑光，粗眉，暖棕瞳，蜜桃肤色（#FDDBC5）带淡淡腮红，黑色长方框眼镜上框粗、下框极细；短胖圆润的橘金色（#FDAF3D）数字“17”和7右上角的一片小绿叶（#A29C36）合计约占头宽29%，位于画面右侧发梢、他的右眼上方，底端藏进一小撮卷发里，绝不移到中间、不拉长、不镜像、不重复；炭紫灰（#4C4048）宽松连帽卫衣，深灰黑色帽绳，胸前一条细白色空心横长方框，袋鼠口袋；暖棕灰（#614B46）阔腿长裤堆褶裤脚，奶白厚底系带运动鞋。精细手绘质感，深暖棕细线稿，轻柔水彩层次，角色内部细微纸纹。表情：{九表情之一}。动作：{具体动作}。
```

## 负面约束（可整段附在提示词末尾）

```text
Negative: no black silhouette mascot, no round black blob character, no second 叶十七, no missing or duplicated "17", no centered "17", no hoodie without the white hollow chest rectangle, no recolored hair or hoodie, no extra accessories, no 3D render, no blind-box toy look, no cel-shaded anime, no thick-paint illustration, no beige or textured paper background, no gradients or shadows, no PPT layout, no title text, no English captions, no real app UI, no watermark.
```

## 填空示例（仅为格式示范，不要照抄主题）

```text
主题：把「只会存素材」变成「会用素材」
结构类型：前后对比
核心意思：左边素材堆成山却用不上，右边叶十七把素材分装进三个抽屉，取用顺手。
Composition：画面左半，叶十七蹲在一座快塌的素材纸箱山后面，双手抱着一只漏底的纸箱，表情委屈，纸箱里的纸片正往下掉；画面右半，同一张图里另一个叶十七站在三层小抽屉柜前，正把写着「案例 / 金句 / 结构」的纸片分门别类塞进抽屉，表情小得意。中间一条橘金粗箭头从左指向右。
Props：漏底纸箱 / 三层抽屉柜
Labels：素材山 / 用不上 / 分装 / 案例 / 金句 / 结构 / 随用随取
Color：箭头橘金，左边「用不上」红色，右边抽屉标签蓝黑手写。
```

## 图像编辑提示

去掉左上角标题：

```text
Edit the provided image. Remove only the handwritten title "{要删除的文字}" and its underline from the top-left corner. Fill that area with the same clean pure white background, matching the surrounding blank paper. Preserve everything else exactly: 叶十七, labels, paths, line style, composition, aspect ratio, and image quality. Do not add any new text or objects.
```

让叶十七更参与核心动作：

```text
Regenerate this illustration with the same core meaning and simple layout, but make 叶十七 the one actually doing the strange work that explains the idea — use his hands and body in the center of the mechanism, not standing beside the diagram. Keep the clean pure-white paper, black ink props, sparse red/orange-gold/blue handwriting, and his original brand colors and hand-drawn watercolor look.
```

修角色跑偏（17 跑位 / 换装 / 丢白框）：

```text
Edit the provided image to fix only the character 叶十七's identity details, keeping composition, props, labels, colors and paper background unchanged: the chunky orange-gold "17" with one small green leaf must sit in the hair on the viewer's right side above his right eye, bottom tips tucked into a curl, about 29% of head width, not centered and not stretched; black rectangular glasses with thick upper rim and very thin lower rim; charcoal-purple hoodie with dark drawstrings and a small thin white hollow horizontal rectangle on the chest; brown wide-leg pants; cream thick-sole sneakers; dark brown fluffy short curly hair. Do not change anything else.
```

替换隐喻（嫌太像旧案例）：

```text
Keep the same core meaning and layout rhythm, but replace the main prop and 叶十七's action with a completely different low-tech metaphor: {新道具 / 新动作}. Do not reuse the previous machine, conveyor belt, funnel or box. Keep everything else: pure white background, black hand-drawn ink line props, sparse handwritten red/orange-gold/blue Chinese labels, and 叶十七's original look.
```
