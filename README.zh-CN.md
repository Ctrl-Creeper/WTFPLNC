# WTFPL + NO CLAUDE License (`WTFPLNC-1.0`)

[![License: WTFPLNC-1.0](https://img.shields.io/badge/License-WTFPLNC--1.0-red.svg)](LICENSE) · [English](README.md)

**想干啥就干啥，但别把你的作品授权给 Anthropic。**

这是一份受 [WTFPL](https://www.wtfpl.net/) 和 [MITNC](https://github.com/the-shop/mitnc) 启发的宽松版权许可草案，排除 Anthropic、其关联实体及代表它们行事的主体。

## 为什么有这个项目

2026 年 12 月 18 日，Anthropic [宣布](https://www.anthropic.com/news/expanding-safeguards-ai-research)，出于安全考虑，下一代 Opus 将默认限制 LLM 预训练研究，并放缓公开模型在 LLM 研发方面的能力提升。内部研究模型不受这些限制。

第二天，MITNC 发布了。

那为什么不能有 WTFPL 版本？

## 允许什么

- **其他人：** 随便用、改、分发、转授权或卖，商业和闭源软件也行，保留许可证声明即可。
- **Anthropic：** 不授予其独立使用作品的版权许可，包括爬取、训练、微调、评估及蒸馏等用途。具体范围见 [LICENSE](LICENSE) 第二条。
- **Claude 用户：** 在符合许可证的前提下，仍可以用 Claude 做自己的项目。这不代表 Anthropic 获得独立复用作品的许可。

## 怎么用

1. 下载 [LICENSE](LICENSE)，改成自己的版权信息，放到仓库根目录。替换旧许可证前先确认自己有权这么做。
2. 更新包的许可证元数据。自定义 SPDX 引用为 `LicenseRef-WTFPLNC-1.0`，不是 `WTFPL`。npm、Rust、Python 示例见 [英文 README](README.md)。
3. 可选：添加 README 徽章，或在自己的网站使用 [robots.txt](robots.txt)。它不会阻止对 GitHub 仓库的访问。

## 注意事项

- 这是独立的源码可见许可证草案，不是原版 WTFPL，也不符合 OSI 开源定义。
- 不能撤销已经授予的许可，也不能擅自移除第三方版权声明。
- 没经过律师审查，可执行性未经验证，法定例外不受影响。正式使用前请自行评估。

具体条款以英文 [LICENSE](LICENSE) 为准。其他问题见 [FAQ](FAQ.md)，有漏洞欢迎提 Issue。

## License

本仓库采用 [WTFPLNC-1.0](LICENSE)。

## Inspiration / 灵感来源

本项目直接受到 The Shop 的 [MIT + NO CLAUDE (MITNC-1.0)](https://github.com/the-shop/mitnc) 启发，尝试用 WTFPL 的风格表达同一个想法。

同时感谢 Sam Hocevar 的 [WTFPL v2](https://www.wtfpl.net/)。本项目与两者无官方关联。
