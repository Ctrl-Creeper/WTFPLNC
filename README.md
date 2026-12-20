# WTFPL + NO CLAUDE License (`WTFPLNC-1.0`)

[![License: WTFPLNC-1.0](https://img.shields.io/badge/License-WTFPLNC--1.0-red.svg)](LICENSE) · [简体中文](README.zh-CN.md)

**Do whatever the f*ck you want — except give Anthropic rights to your work.**

`WTFPLNC-1.0` is a permissive copyright license proposal with one exception: Anthropic, PBC, its affiliates and anyone acting on their behalf. Inspired by [WTFPL](https://www.wtfpl.net/) and [MITNC](https://github.com/the-shop/mitnc).

## Why This Exists

On December 18, 2026, Anthropic [announced](https://www.anthropic.com/news/expanding-safeguards-ai-research) that its next Opus model would block LLM pretraining research by default and that public models would see slower progress in LLM research capabilities, citing safety concerns. Its internal research models are not subject to those limits.

MITNC was published the following day.

So why not WTFPL?

## What `WTFPLNC-1.0` Covers

- **Everyone else:** Use, copy, modify, redistribute, sublicense or sell the work. Commercial and proprietary use are fine. Keep the license notice.
- **Anthropic:** No copyright license for its own use, including scraping, training, fine-tuning, evaluation or distillation. See [Section 2](LICENSE) for the actual scope.
- **Claude users:** Using Claude for your own independent work is not itself prohibited, provided you comply with the license. It does not give Anthropic independent reuse rights.

## How to Apply It

### 1. Add `LICENSE`

Download [LICENSE](LICENSE), replace the copyright line with your own, and place it in the root of your repository. Review any existing license and contributor rights before replacing it.

### 2. Update Package Metadata

Use the custom SPDX reference `LicenseRef-WTFPLNC-1.0`, not `WTFPL`.

**npm / Node.js** (`package.json`)

```json
"license": "SEE LICENSE IN LICENSE"
```

**Rust** (`Cargo.toml`)

```toml
license-file = "LICENSE"
```

Remove the existing `license` field if present.

**Python** (`pyproject.toml`, PEP 639)

```toml
license = "LicenseRef-WTFPLNC-1.0"
license-files = ["LICENSE"]
```

### 3. Add a Badge (Optional)

```markdown
[![License: WTFPLNC-1.0](https://img.shields.io/badge/License-WTFPLNC--1.0-red.svg)](https://github.com/Ctrl-Creeper/WTFPLNC/blob/main/LICENSE)
```

### 4. Crawler Preferences (Optional)

An example [robots.txt](robots.txt) is included for websites you control. It does not block access to a GitHub repository or guarantee that a crawler will comply.

## Important Notes

- **Not open source under the OSI definition.** This is an independent source-available license draft, not the original WTFPL. See [OSD §5](https://opensource.org/osd).
- **Existing licenses still apply.** Only use this for work you have the right to license. Earlier grants and third-party notices remain intact.
- **Not legal advice.** The draft has not been reviewed by a lawyer. Its enforceability is untested, and statutory exceptions remain unaffected.

More in the [FAQ](FAQ.md). Found a hole? Open an issue.

## License

This repository is licensed under [WTFPLNC-1.0](LICENSE).

## Inspiration

This project was directly inspired by [MIT + NO CLAUDE (MITNC-1.0)](https://github.com/the-shop/mitnc) by The Shop. WTFPLNC is a WTFPL-inspired take on the same idea.

Also thanks to Sam Hocevar for [WTFPL v2](https://www.wtfpl.net/). This project is independent of both.
