# Hubbamax for Obsidian

A dark theme for writing Markdown, with a charcoal background, gold and teal headings, blue links, and square desktop controls. It brings the palette of [Hubbamax for Zed](https://github.com/agrippa1027/zed-hubbamax) to Obsidian.

![A sample note with heading levels, a highlighted line, task checkboxes, a link, and inline code](./preview/editor.png)

## Editing

On desktop, the active line extends through the fold controls to the line number. A thin teal mark anchors the row in the gutter. Blue selections keep text legible across italics, links, and Markdown punctuation.

![A phrase selected in Vim visual mode on the active line](./preview/selection.png)

Hubbamax uses your Obsidian fonts and works with standard editing or the built-in Vim key bindings. The screenshots use JetBrains Mono and a separate local plugin for relative line numbers. The theme itself is CSS only and works offline.

## Install

Requires Obsidian 1.15.1 or later. Set the base color scheme to **Dark** in **Settings → Appearance**.

Open [Hubbamax in the community directory](https://community.obsidian.md/themes/hubbamax) and select **Add to Obsidian**. If the button is unavailable, install from GitHub below.

### Install from GitHub

1. Download [theme.css](https://github.com/agrippa1027/obsidian-hubbamax/releases/latest/download/theme.css) and [manifest.json](https://github.com/agrippa1027/obsidian-hubbamax/releases/latest/download/manifest.json) from the [latest release](https://github.com/agrippa1027/obsidian-hubbamax/releases/latest).
2. Put both files in the `.obsidian/themes/Hubbamax/` folder inside your vault. Create the folder if needed.
3. Reopen Obsidian. In **Settings → Appearance**, choose **Hubbamax** as your theme.

To show the gutter, enable **Show line number** in **Settings → Editor**. For a monospaced editor, choose an installed monospace font under **Settings → Appearance → Text font**.

## Credits and license

The palette comes from [Hubbamax for Zed](https://github.com/agrippa1027/zed-hubbamax), based on Alex Pasmantier’s [hubbamax.nvim](https://github.com/alexpasmantier/hubbamax.nvim) and [Vim’s habamax](https://github.com/habamax/vim-habamax). OpenAI Codex assisted with the Obsidian theme and release.

Released under the [MIT License](./LICENSE).
