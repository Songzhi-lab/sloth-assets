# sloth-assets · 懒鬼素材库

**🦥 懒鬼系列 Sloth Series · 懒得找，懒得挑，懒得踩坑。**

**免费商用素材 | 素材筛选 | Free Stock Assets | Free Illustrations | AI Agent Skill**

> 一个给 AI Agent 用的免费可商用素材选配知识包：让 AI 帮你找素材时，**直接给你带缩略图和授权标注的筛选清单**，而不是甩一堆链接让你自己碰运气。

**English**: An Agent Skill that teaches AI assistants to find *license-safe, commercially-usable design assets* (photos, illustrations, icons, mockups, decorative elements, textures) and deliver them as a thumbnail contact sheet with license labels — not a pile of raw links. Part of the **Sloth Series** of lazy-friendly design skills.

---

## 为什么需要它 / Why

让 AI 找素材，常见问题一抓一把：

- 甩给你 10 个链接说"自己去挑"——结果一半是**付费站**（Shutterstock / Adobe Stock）
- 推荐"百度图片搜一下"——**侵权重灾区**
- 用 Freepik 免费图不提醒署名——**真的会收律师函**
- 装饰花纹边线这种需求，9 成搜到付费站，没人告诉你该去免费矢量站

这个 skill 把「去哪找、授权安不安全、国内能不能访问、怎么搜才找得到」固化成 AI 可直接执行的知识库。

## 核心机制 / Features

### 授权安全三级分类

| 等级 | 含义 | 示例 |
|---|---|---|
| **T0** | 免费商用、无需署名，闭眼用 | Unsplash、Pexels、Pixabay、unDraw、Lucide、SVG Silh |
| **T1** | 免费但需署名，标注清楚 | Freepik 免费版、Flaticon、Storyset |
| **T2** | 雷区别碰 | 百度图片、千图"免费"素材、站酷作品集、表情包 |

### 懒鬼模式：素材筛选图（默认输出）

不甩链接列表，默认输出**带缩略图的选品单**：每格 = 缩略图 + 编号 + 来源 + 授权标签 + 下载链接，用户报编号即可。付费/需署名的图只作风格方向参考并明确标红。

### 平台双模

- 支持网页预览的平台（如 Kimi）→ 对话内直接渲染预览页
- 终端类 Agent（Claude Code / Cursor / Codex）→ 生成本地 HTML 文件 + markdown 清单兜底

## 安装 / Install

符合 [Agent Skills 规范](https://agentskills.io)：

**Kimi**：导入 `.skill` 打包文件，或放入技能目录。

**Claude Code / Cursor / Codex 等**：

```bash
npx skills add Songzhi-lab/sloth-assets
# 或手动
cp -r free-asset-selector ~/.claude/skills/
```

## 使用示例 / Usage

- 「帮我找产品册的配图」
- 「有没有免费可商用的插画」
- 「找一些边线、花纹、纹理素材」
- 「小红书封面素材去哪找」

## 懒鬼系列 · Sloth Series

| 仓库 | 中文名 | 干什么 |
|---|---|---|
| [chinese-font-selector](https://github.com/Songzhi-lab/chinese-font-selector) | 懒鬼中文字库 | 免费商用中文字体选配 |
| **sloth-assets**（本仓库） | 懒鬼素材库 | 免费商用平面素材选配 |

## 数据来源与免责声明 / Disclaimer

- 素材站点授权信息整理自各站官方条款，**可能随时间变化**，商用前请到官网再确认一次
- 本项目内容为整理与参考，不构成法律意见

## License

本 skill 文档以 [MIT License](LICENSE) 开源。文档中提及的各素材站点内容遵循其各自授权协议。

## 贡献 / Contributing

发现新的优质免费素材站，或某站授权政策变化，欢迎提 Issue 或 PR。
