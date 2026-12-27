# Hermes GPT Light Theme

A clean, light-mode dashboard theme for [Hermes Agent](https://github.com/NousResearch/hermes-agent), inspired by the OpenAI ChatGPT / Codex interface.

![Preview](preview.png)

## Features

- 🎨 Pure white canvas (`#FFFFFF`) with high-contrast text (`#1F1F1F`)
- 🟢 OpenAI-green accent (`#10A37F`)
- 🔤 Inter font stack, 16px base size for comfortable reading
- 🎯 Rounded corners (0.75rem) with subtle card shadows
- 📊 Fixed Analytics token-series colors for readable contrast on white
- 🧹 Clean sidebar — flat light gray, minimal decoration
- 💻 Terminal pane styled for light mode

## Installation

1. Copy the theme file to your Hermes dashboard themes directory:

   ```bash
   themes="${HERMES_HOME:-$HOME/.hermes}/dashboard-themes"
   mkdir -p "$themes"
   cp gpt-light.yaml "$themes/"
   ```

2. Activate it:

   ```bash
   hermes config set dashboard.theme gpt-light
   ```

3. Refresh the dashboard — or pick **GPT Light** from the theme switcher in the sidebar (this also persists the choice to your browser).

## Theme Details

| Token | Value |
|-------|-------|
| `background` | `#FFFFFF` |
| `midground` (text) | `#1F1F1F` |
| `accent` (primary) | `#10A37F` |
| `border` | `#E5E5E5` |
| `radius` | `0.75rem` |
| font | Inter, 16px, 1.6 line-height |

## Notes

- This theme targets the [standalone Hermes web dashboard](https://github.com/NousResearch/hermes-agent/blob/main/apps/docs/content/en/user-guide/features/extending-the-dashboard.md). The `fontUrl` field requests Google Fonts. For offline use, omit that field and use the local font fallbacks.

- User themes are loaded automatically from `$HERMES_HOME/dashboard-themes/*.yaml` — no rebuild needed.
- The theme uses `customCSS` to override the Analytics series colors (`--series-input-token` / `--series-output-token`) for readable contrast on the white canvas.

## License

MIT
