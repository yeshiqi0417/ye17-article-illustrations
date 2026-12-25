# 叶十七 · 怪诞正文配图（ye17-article-illustrations）

> 把中文文章里的判断、流程、状态和隐喻，变成一张张白底、手绘、怪诞但清爽的正文配图。
> 16:9 横版 ｜ 叶十七 IP ｜ 纯白手绘草图世界 ｜ 彩色主角 + 少量红 / 橘金 / 蓝手写批注

本仓库是 [helloianneo/ian-xiaohei-illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations) 的品牌定制版（Fork，MIT License）：沿用它的工作流、风格 DNA 与 QA 体系，把固定主角从 Ian 的「小黑」换成了叶十七，并重写了角色设定、配色分工、动作库与提示词模板。

- 原作者：Ian（[GitHub](https://github.com/helloianneo) · [X](https://x.com/ianneo_ai)）
- 定制与维护：yeshiqi0417

## 固定主角：叶十七

约 2.7 头身的 Q 版年轻男生：深棕蓬松短卷发、黑色长方框眼镜（上框粗下框细）、炭紫灰连帽卫衣（胸口细白色空心方框 + 深色帽绳）、棕灰阔腿裤、奶白厚底鞋；发梢画面右侧顶着一组短胖圆润的橘金色数字「17」+ 7 右上角一片小绿叶，是整张图的记忆点。

**视觉总原则**：角色保留品牌原色（水彩手绘），其余世界是纯白纸上的黑色手绘线稿；橘金 `#FDAF3D` 是主流程色（呼应发梢 17），红色只留给问题 / 结果，蓝色只留给补充说明 / 系统状态。

角色参考图、色值、九表情、动作库与禁忌见 [`ye17-article-illustrations/references/ye17-ip.md`](ye17-article-illustrations/references/ye17-ip.md)。

## 安装

**WorkBuddy**：把仓库里的子目录 `ye17-article-illustrations/` 放到 `~/.workbuddy/skills/` 下（或用目录联接指向本仓库，`git pull` 后自动生效）：

```powershell
New-Item -ItemType Junction -Path "$env:USERPROFILE\.workbuddy\skills\ye17-article-illustrations" `
  -Target "D:\叶十七的AI工作台\ye17-skills\ye17-article-illustrations\ye17-article-illustrations"
```

**Codex**：

```bash
cp -R ./ye17-article-illustrations "${CODEX_HOME:-$HOME/.codex}/skills/"
```

## 怎么用

```
Use $ye17-article-illustrations 用叶十七配图，给下面这篇文章出 4 张正文配图。

<粘贴文章>
```

- 只做规划：「先出一版叶十七配图建议 / shot list，不要生图」
- 单张概念：「为『……』生成一张叶十七正文配图」
- 改图：「去掉左上角的标题，其他保持不动」「17 跑位了，按参考图修正角色」

## 示例效果

### 透明作者

![透明作者](examples/images/01-transparent-author.png)

### 头顶长出 17

![头顶长出 17](examples/images/02-head-17.png)

### 复印怪机器

![复印怪机器](examples/images/03-copy-machine.png)

### 全程都有我

![全程都有我](examples/images/04-always-there.png)

### 盖章记忆点

![盖章记忆点](examples/images/05-memory-stamp.png)

## 目录结构

```
.
├── README.md
├── LICENSE                 # MIT（Ian）
├── NOTICE.md               # 致谢与改编说明
├── examples/images/        # README 示例效果图
└── ye17-article-illustrations/     # 真正要安装到 skills 目录的子目录
    ├── SKILL.md
    ├── LICENSE
    ├── NOTICE.md
    ├── agents/openai.yaml
    ├── assets/ref-*.png            # 叶十七官方参考图（头像 / 正立全身 / 挥手 / 写代码 / 九表情…）
    └── references/
        ├── ye17-ip.md              # 叶十七角色设定（外形 / 色值 / 表情 / 动作 / 禁忌）
        ├── style-dna.md            # 风格 DNA 与配色分工
        ├── composition-patterns.md # 结构类型、原创隐喻法、反复刻规则
        ├── prompt-template.md      # 生图提示词模板 + 编辑提示
        └── qa-checklist.md         # 生成后检查清单
```

## 分支与上游同步

| 分支 | 作用 | 规则 |
| --- | --- | --- |
| `main` | 上游 `helloianneo/ian-xiaohei-illustrations` 的镜像 | 不改动，只做 fast-forward；可在 GitHub 点 **Sync fork** |
| `ye17`（默认） | 叶十七品牌线 | 所有定制都在这里；同步上游时 `git rebase main` |

```bash
git fetch upstream
git switch main && git merge --ff-only upstream/main && git push origin main
git switch ye17 && git rebase main
git push --force-with-lease origin ye17
```

> 本仓库 `ye17` 分支已移除上游的小黑示例图与作者个人二维码（它们在 `main` 分支和上游仓库里随时可查）；如需对照风格，请切到 `main` 查看。

## 许可与致谢

- 工作流、风格框架与部分文档改写自 **Ian / ian-xiaohei-illustrations**（MIT License），特此致谢。原「小黑」角色与示例图版权归 Ian 所有，本仓库 `ye17` 分支未包含这些示例图。
- 叶十七 IP 形象、参考图与定制文档归 yeshiqi0417 所有。
