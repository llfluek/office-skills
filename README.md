# Office Agent Skills

办公场景可复用的 Agent Skill 集合。每个 Skill 为独立文件夹，包含 `SKILL.md`、模板与示例，可直接推送到 GitHub 分发。

## 目录结构

```
office-skills/
├── README.md
├── LICENSE
└── skills/
    └── drafting-meeting-minutes/
        ├── SKILL.md
        ├── templates/
        │   └── meeting-minutes-template.md
        └── examples/
            └── example-minutes.md
```

| Skill | 用途 | 触发场景 |
|-------|------|----------|
| drafting-meeting-minutes | 整理会议纪要、提取结论与待办 | 会议纪要、会议记录、会后待办跟进、录音转写整理 |

## 安装

使用 skills CLI 从 GitHub 安装（支持 Claude Code、Cursor、Codex 等主流 Agent）：

```bash
# 安装指定 Skill（长形式）
npx skills add llfluek/office-skills --skill drafting-meeting-minutes

# 等价简写（@ 后接 SKILL.md 里的 name 字段）
npx skills add llfluek/office-skills@drafting-meeting-minutes

# 全局安装（所有项目可用）
npx skills add llfluek/office-skills --skill drafting-meeting-minutes -g
```

手动安装：把 `skills/drafting-meeting-minutes/` 文件夹复制到对应 Agent 的技能目录，例如：

- Claude Code：`~/.claude/skills/`（个人）或项目 `.claude/skills/`
- 通用 Agent：`~/.agents/skills/` 或项目 `.agents/skills/`

## 使用

直接把录音转写稿、笔记或聊天记录发给 Agent，描述“整理会议纪要”，Skill 会按模板输出：会议基本信息、议题与结论、待办清单（责任人 / 截止时间）、遗留问题、下次会议安排。材料里没有的责任人、日期会标注“待确认”，不会编造。

## 入库前自检

- 文件夹名 `drafting-meeting-minutes` 为 kebab-case，`SKILL.md` 文件名全大写。
- frontmatter 的 `name` 与文件夹名、安装名一致；`description` 同时写清“做什么”和“什么时候触发”，含中文触发词。
- 模板和示例路径在 `SKILL.md` 中相对正确，只引用一层。
- 测试两类说法：“整理这份会议纪要”与“把录音转成待办清单”，确认都能命中；无关话题（周报、合同）不应触发。
- 确认无虚构决议和待办后再推送。

## 合规说明

本 Skill 参考公开 Agent Skills 的目录结构与写法（如 anthropics/skills），但指令、模板与示例均为自行重写，未复制他人原创文本、脚本或素材。
