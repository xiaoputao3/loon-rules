# loon-rules（私有，自用）

自用的 Loon 规则与配置，合并自以下公开来源，仅供个人使用，非商业用途。

## 来源

- iKeLee 进阶配置（luestr/ProxyResource）：`Loon_Advanced_Config_By_iKeLee.lcf`，2025-11-08，CC BY-NC-SA 4.0
- fmz200 / 奶思 `wool_scripts`：服务分流规则、AI.list、去广告插件，GPLv3
- Cue / Manus 规则：RikkaSaiko1/clash_config `rules/cue.txt`，2026-11-25

## 文件

- `Loon_iKeLee_plus_fmz.lcf` — 合并版 Loon 配置：iKeLee 自动分流 + fmz200 服务分流 + Muse / Meta AI 等补全的 AI 规则。导入会覆盖原配置，先备份；`[Proxy]` / `[Remote Proxy]` 仍需自行加节点订阅。
- `rules/my.list` — 自托管规则：Cue / Manus（8 条）+ Muse / Meta AI（7 条）。在 Loon `[Remote Rule]` 里引用，策略写 `人工智能`（或你自己的 AI 策略组名）。
- `rules/AI.list` — 国外 AI（ChatGPT、Claude、Gemini、Groq、Ollama 等）以及中国公司的国际站。两个配置用远程规则 `policy=人工智能` 引用它。大陆 AI 不写在这个文件里。
- 大陆 AI（DeepSeek、Kimi 中国站、通义、豆包、智谱中国站、MiniMax 中国站、文心、元宝、星火、可灵中国站、海螺、阶跃中国站、硅基流动中国站、Trae 国内版）写在两个配置的本地 `[Rule]`，策略 `DIRECT`。

## Loon 引用（仓库私有，需在 Loon 里登录 GitHub 账号才能拉取 Raw）

```
https://raw.githubusercontent.com/xiaoputao3/loon-rules/main/rules/my.list, policy=人工智能, tag=MyRules, enabled=true
```

## 注意

- 私有仓库 Raw 链接需要认证，Loon 直接拉取可能会 404；如需在 Loon 里直接用，建议改用公开仓库，或用本地文件导入 `Loon_iKeLee_plus_fmz.lcf`。
- 去广告插件需开 MitM 并装好证书才生效；证书跟着手机 / Loon 走，换配置不用重装。
