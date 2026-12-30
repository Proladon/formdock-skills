# Formdock plugin

讓 AI 在 [Formdock](https://formdock.proladon.workers.dev) 建太空船。包含兩樣東西：

- **MCP 連線**：AI 直接在你開著的 Formdock 分頁新增、修改零件，也能截圖檢查
- **建模 skill**：教 AI 先做輪廓，再加細節，最後做活動部位

## 安裝

### Claude Code

```sh
claude plugin install formdock --marketplace Proladon/formdock-skills
```

重新開啟 Claude Code，輸入 `/mcp`，選 formdock 登入。也可以直接在 Claude Code 裡安裝：

```
/plugin install formdock --marketplace Proladon/formdock-skills
```

這行需要 Claude Code 2.1.292 以上，舊版改用：

```sh
claude plugin marketplace add Proladon/formdock-skills
claude plugin install formdock@formdock
```

以前用 `claude mcp add` 加過 Formdock 的，先執行 `claude mcp remove formdock`。

### Codex

需要 Codex CLI。

```sh
codex plugin marketplace add Proladon/formdock-skills
codex plugin add formdock@formdock
codex mcp login formdock
```

### Gemini CLI

```sh
gemini extensions install https://github.com/Proladon/formdock-skills
```

重新開啟 Gemini CLI，輸入 `/mcp auth formdock` 登入。

### 其他 AI

把 `https://formdock.proladon.workers.dev/mcp` 加進支援 MCP 的 AI，再安裝 skill：

```sh
npx skills add Proladon/formdock-skills
```

## 使用

1. 開啟 Formdock 並登入，按右上角的「AI」→「開啟連線」。分頁要一直開著。
2. 跟 AI 說「建一艘四引擎的轟炸機」。

AI 要用同一個帳號授權。授權可以在「AI」視窗撤銷。

## 更新

```sh
# Claude Code
claude plugin marketplace update formdock
claude plugin update formdock@formdock

# Codex
codex plugin marketplace upgrade formdock

# Gemini CLI
gemini extensions update formdock
```

## 開發

| 檔案                                                          | 給誰用                      |
| ------------------------------------------------------------- | --------------------------- |
| `skills/formdock/SKILL.md`                                    | 全部                        |
| `.claude-plugin/`                                             | Claude Code                 |
| `plugin.json`、`mcp.json`、`.agents/plugins/marketplace.json` | Codex（Agent Plugins 格式） |
| `gemini-extension.json`                                       | Gemini CLI                  |

Claude Code 和 Codex 的設定檔故意不寫 `version`，推送後使用者更新時就會拿到新內容。

## 授權

[AGPL-3.0](LICENSE)
