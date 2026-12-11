# chris-publish-html

一个用于制作独立 HTML 文档的 Codex skill：暖白纸色、墨绿主题、细边框、清晰的文字层级，以及可编辑的原生 SVG 流程图。

适合报告、方案、说明、计划等以阅读为主的静态页面。输出默认无需联网、无需构建工具，可直接在浏览器打开。

## 视觉特色

- 暖白页面与近白面板，搭配深墨绿正文、森林绿与陶土色分组。
- 编辑式标题、充足留白、细边框和适度圆角。
- 流程图使用淡点阵底纹、圆角节点、直角实线、虚线反馈及深绿汇总条。
- 支持页内导航、节点跳转、手机重排、宽图内部滚动及打印样式。
- 复用视觉风格，章节、卡片数量与流程关系随内容调整。

## 效果预览

![HTML 页面与流程图预览](assets/preview.png)

完整底稿：[assets/template.html](assets/template.html)。下载仓库后，可直接在浏览器打开。

## 安装

将本仓库克隆到 Codex 的个人 skills 目录，文件夹名为 `chris-publish-html`。

Windows PowerShell：

```powershell
git clone https://github.com/ChrisZZeng/chris-publish-html-skill.git "$env:USERPROFILE/.codex/skills/chris-publish-html"
```

macOS / Linux：

```bash
git clone https://github.com/ChrisZZeng/chris-publish-html-skill.git ~/.codex/skills/chris-publish-html
```

如果设置了 `CODEX_HOME`，则安装到该目录下的 `skills/chris-publish-html`。如果目标文件夹已存在，先检查现有版本，不要直接覆盖。

## 使用

在 Codex 中调用：

```text
使用 $chris-publish-html，把以下内容制作成一个独立 HTML 页面。
保留完整内容，按实际关系绘制同风格流程图：

……你的内容……
```

也可以要求重排现有 HTML，或只使用这套排版与配色。流程图按内容需要添加，不强制固定结构。

本 skill 的 publish 表示生成成品 HTML；上传、部署或公开发布需要另行明确要求。

## 文件结构

```text
SKILL.md                     Skill 入口与制作要求
agents/openai.yaml           Codex 界面信息与默认调用提示
assets/template.html        可直接改写的独立 HTML 底稿
assets/preview.png          底稿效果预览
references/design-system.md 配色、排版和流程图规范
```

制作流程及详细要求见 [SKILL.md](SKILL.md)，视觉参数见 [设计规范](references/design-system.md)。
