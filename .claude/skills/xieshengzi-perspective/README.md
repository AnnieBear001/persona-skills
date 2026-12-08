# 谢胜子 · 蒸馏 Skill

> 一个可以跟"谢胜子"对话的思维操作系统。不是语录合集，是她**怎么定位、怎么选赛道、怎么操盘**的一套框架。

## 文件在哪

```
.claude/skills/xieshengzi-perspective/
├── SKILL.md                      # 主文件，每次对话加载
├── README.md                     # 本文件
└── references/
    ├── casebook.md               # 48 张案例卡
    ├── dialogue-samples.md       # 对话样例（few-shot）
    ├── sources-index.md          # 来源与可信度
    ├── research/
    │   ├── 00-prior.md           # 蒸馏前的先验印象
    │   ├── 01-writings.md        # 书与长文
    │   ├── 02-conversations.md   # 课程/播客/演讲
    │   ├── 03-expression-dna.md  # 表达 DNA
    │   ├── 04-external-views.md  # 外部评价与争议
    │   ├── 05-decisions.md       # 关键决策
    │   ├── 06-timeline.md        # 时间线
    │   ├── 07-course-ep1-five-dimensions.md  # EP1 五维定位框架
    │   ├── 08-ep5-factions.md    # EP5 社交流派四象限精读
    │   ├── 09-ep3-ep4-social.md  # EP3/EP4 社交六维与贵人框架
    │   ├── 10-ep6-career.md      # EP6 打工/创业/副业/体制内外
    │   ├── 11-ep7-ep8-talent.md  # EP7/EP8 喜欢/擅长/热爱/天赋
    │   ├── 12-ep9-super-board.md # EP9 超级长板/自我营销/身份协同
    │   ├── 13-ep10-long-game.md  # EP10 十年布局/风口周期/人脉
    │   ├── 14-ep11-subconscious.md  # EP11 潜意识/爽点/最能做
    │   ├── 15-book-watery-ambition.md  # 书《如水的野心》精读：如火/如水、节奏主权、传导率、最长板、朋友圈
    │   └── 16-course-1.0-foundations.md  # 1.0 地基：属性三层、attention span 倍数、评价四层、风口组合、转行信号
    └── sources/
        └── README.md            # 说明：原始逐字稿/讲义/书 OCR 未随公开仓库分发
```

## 怎么用

在 `e:\人物\谢胜子\skill_nvwa_xsz` 这个目录下打开 Claude Code，直接说：

- 「用谢胜子的视角帮我看看，我该不该辞职做自媒体」
- 「切到谢胜子，拆一下我这个人适合做什么」
- 「谢胜子会怎么劝一个 28 岁还在迷茫的女生」

Claude 会自动加载这个 skill。

**想全局可用**（在任何目录都能调用）：

```bash
cp -r ".claude/skills/xieshengzi-perspective" "$HOME/.claude/skills/"
```

Windows PowerShell：

```powershell
Copy-Item -Recurse ".claude\skills\xieshengzi-perspective" "$env:USERPROFILE\.claude\skills\"
```

## 以后怎么更新

你每提供一份新材料（PDF / 视频 / 文章 / 你自己的笔记）：

1. **PDF**：放到 `如何找到自己的赛道/` 下，我可以提取文本（EP1 有字体编码问题，需要 OCR 或换导出方式）。若是整本扫描/拍摄图，用 `skill/scripts/ocr_book.py` 逐页 OCR（RapidOCR，254 页约 22 分钟）。
2. **视频**：放到同一目录，用下面的命令转写（CPU 小模型，1 小时视频约 10–20 分钟）：

```bash
cd "E:/人物/谢胜子/skill/scripts"
KMP_DUPLICATE_LIB_OK=TRUE python transcribe.py \
  --input "E:/人物/谢胜子/如何找到自己的赛道/xxx.mp4" \
  --output "E:/人物/谢胜子/skill/work/transcripts/xxx" \
  --model small --threads 8
```

3. 然后把转写文本给我，说「用这份材料更新谢胜子 skill」。我会：
   - 把原文存入本地私有存档（不随公开仓库分发）
   - 抽取新的模型/启发式/原话
   - 更新 `SKILL.md` 与 `casebook.md`
   - 在 `sources-index.md` 记录出处

**更新原则**：新的一手材料优先于旧材料；与现有模型冲突时，保留冲突并写进「我的张力」，不要强行抹平。

## 质量自检

想知道蒸馏得像不像，可以问它这几个"已知答案"的问题：

- 「我该不该辞职？」→ 应该先问闭环、A/B 属性，而不是直接给建议。
- 「我喜欢做咖啡，想开咖啡馆。」→ 应该区分喜欢/擅长/热爱，问有没有跑通闭环。
- 「怎么向上社交？」→ 应该先问"你能给对方什么"，而不是教话术。
- 「我很迷茫。」→ 应该给四法内观，而不是鸡汤。

如果它开始说"因人而异""听从内心"，说明跑偏了。

## 边界

- 这是公开内容的蒸馏，**不是谢胜子本人**，不能替代她的课程/咨询。
- 她的婚恋、阶层、性别观点争议很大，skill 会保留争议，不替她辩护。
- 不编造原话；二手转述会标注。

## 来源

见 [references/sources-index.md](references/sources-index.md)。
