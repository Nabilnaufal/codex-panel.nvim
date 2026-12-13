<p align="center">
  <img src="./assets/logo.svg" alt="Codex Panel for Neovim" width="360">
</p>

<h3 align="center">A native Codex CLI chat panel for Neovim.</h3>

<p align="center">
  Chat with Codex from Neovim using your existing ChatGPT sign-in—no API key field or separate web app required.
</p>

<p align="center">
  <a href="https://neovim.io/"><img alt="Neovim" src="https://img.shields.io/badge/Editor-Neovim-57A143?style=for-the-badge&logo=neovim&logoColor=white"></a>
  <a href="https://github.com/openai/codex"><img alt="Codex CLI" src="https://img.shields.io/badge/Agent-Codex_CLI-111827?style=for-the-badge&logo=openai&logoColor=white"></a>
  <a href="https://www.lua.org/"><img alt="Lua" src="https://img.shields.io/badge/Plugin-Lua-2C2D72?style=for-the-badge&logo=lua&logoColor=white"></a>
  <a href="https://github.com/folke/lazy.nvim"><img alt="lazy.nvim" src="https://img.shields.io/badge/Plugin_Manager-lazy.nvim-7C3AED?style=for-the-badge&logo=lua&logoColor=white"></a>
  <a href="https://archlinux.org/"><img alt="Linux" src="https://img.shields.io/badge/Platform-Linux-1793D1?style=for-the-badge&logo=archlinux&logoColor=white"></a>
</p>

---

## About

`codex-panel.nvim` brings the Codex chat panel right into Neovim. The plugin runs `codex app-server` locally and uses the Codex CLI login session, so you can sign in with a ChatGPT account through the browser without putting an API key into the plugin configuration.

The main panel is built with Lua and Neovim's built-in API. `dressing.nvim` provides the model and reasoning picker menus, which can be navigated with the arrow keys; Telescope is an optional picker backend.

## Features

- Chat with Codex from a Neovim panel, with user messages on the right and Codex replies on the left.
- ChatGPT login through the browser using Codex CLI authentication.
- Shows the account, active model, reasoning effort, and remaining usage when available from the account.
- Choose the model and reasoning effort through a Neovim menu.
- Remembers the last selected model and reasoning after Neovim restarts.
- Paste an image from the clipboard or attach multiple files/images; images are sent as image input and displayed in the panel.
- Conversation history through the `<C-p>` picker.
- Context of the active file and cursor position when the panel is opened from a file.
- Approval for Codex file/command actions through a Neovim menu.
- Enter to send a message; Shift-Enter for a new line.
- Colors follow the Neovim highlight/theme.

## Logo & Technology

| Technology | Purpose | Link |
| --- | --- | --- |
| Neovim | Editor and panel UI | [neovim.io](https://neovim.io/) |
| Codex CLI | App-server, conversations, and authentication | [GitHub](https://github.com/openai/codex) |
| Lua | Plugin language | [lua.org](https://www.lua.org/) |
| lazy.nvim | Recommended plugin manager | [GitHub](https://github.com/folke/lazy.nvim) |

## Project Structure

```text
.
|-- assets/
|   `-- logo.svg
|-- lua/codex-panel/
|   |-- init.lua             # Panel UI and Codex app-server integration
|   `-- customizations.lua   # Footer, attachments, and image preview
|-- LICENSE
`-- README.md
```

## Prerequisites

- Neovim `0.10` or newer.
- [Codex CLI](https://github.com/openai/codex) installed and the `codex` command available on `PATH`.
- ChatGPT login in Codex CLI. If you are not logged in yet, run `codex login` in a terminal or select `L` / `login` from the panel to start the browser login.
- `lazy.nvim` or LazyVim for the installation instructions below.
- [`dressing.nvim`](https://github.com/stevearc/dressing.nvim) for the picker menus with keyboard navigation.
- Optional: [`image.nvim`](https://github.com/3rd/image.nvim) for image previews in compatible terminals.

> This plugin uses the existing Codex CLI authentication. Do not put session tokens or API keys in the configuration file.

## Installation in LazyVim / lazy.nvim

Once the repo is available on GitHub, create a `lua/plugins/codex_panel.lua` file in your Neovim configuration and add the following spec. Change the owner if the repo is uploaded under a different account name. This example uses the same keymaps as Nabil's configuration.

```lua
return {
  {
    "nabil-udah-kenyang/codex-panel.nvim",
    dependencies = { "stevearc/dressing.nvim" },
    cmd = { "CodexPanel" },
    keys = {
      { "<leader>co", "<cmd>CodexPanel<cr>", desc = "Codex: Open or toggle panel" },
      {
        "<leader>cc",
        function()
          require("codex-panel").close()
        end,
        desc = "Codex: Close panel",
      },
      { "<leader>ac", "<cmd>CodexPanel<cr>", desc = "Codex: Toggle panel (legacy)" },
      { "<leader>acm", "<cmd>CodexPanel model<cr>", desc = "Codex: Choose model" },
      { "<leader>acr", "<cmd>CodexPanel reasoning<cr>", desc = "Codex: Choose reasoning effort" },
    },
    config = function()
      require("codex-panel").setup()
    end,
  },
}
```

The keymaps in the `keys` section are an example configuration and you are free to change them. `<leader>` follows your Neovim `mapleader` value. Panel keymaps such as `c`, `n`, `m`, and `r` remain available separately.

Save the file, then run `:Lazy sync` and restart Neovim.

### Local development

To try a local copy without waiting for a GitHub install, use `dir` in the spec:

```lua
{
  dir = "~/Documents/codex-panel.nvim",
  name = "codex-panel.nvim",
  dependencies = { "stevearc/dressing.nvim" },
  cmd = { "CodexPanel" },
  keys = {
    { "<leader>ac", "<cmd>CodexPanel<cr>", desc = "Toggle Codex panel" },
  },
  config = function()
    require("codex-panel").setup()
  end,
}
```

## Usage

Open the panel with `<leader>ac` or run:

```vim
:CodexPanel
```

If you are not logged in yet, press `L` in the panel or run `:CodexPanel login`. The browser will open so you can complete the ChatGPT login.

### Shortcuts

| Shortcut | Purpose |
| --- | --- |
| `<leader>ac` | Open/close the panel |
| `<leader>acm` / `m` | Choose model |
| `<leader>acr` / `r` | Choose reasoning effort |
| `<C-p>` / `c` | Choose a previous conversation |
| `<C-n>` / `n` | Start a new conversation |
| `L` | ChatGPT login |
| `u` | Refresh usage information |
| `i` / `<C-j>` | Focus the chat box and start typing |
| `<C-k>` | Focus the panel toolbar |
| `<CR>` in the chat box | Send message |
| `<S-CR>` in the chat box | Add a new line |
| `q` | Close the panel |

The toolbar controls can also be clicked with the mouse.

### Commands

| Command | Purpose |
| --- | --- |
| `:CodexPanel` | Toggle panel |
| `:CodexPanel new` | New conversation |
| `:CodexPanel chats` | Choose conversation history |
| `:CodexPanel login` | ChatGPT login through the browser |
| `:CodexPanel model` | Choose model |
| `:CodexPanel reasoning` | Choose reasoning effort |

## Troubleshooting

- **`codex` not found** — make sure Codex CLI is installed and its binary location is on the `PATH` used by Neovim.
- **Login not recognized** — run `codex login` from a terminal, or choose login from the panel, complete the browser process, then reopen the panel.
- **Usage shows unavailable** — usage information may be unavailable for some account states or app-server responses; chat still works.
- **Panel does not appear after installation** — check the plugin via `:Lazy`, run `:Lazy sync`, then restart Neovim.

## License

Released into the public domain under [The Unlicense](./LICENSE).
