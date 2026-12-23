# Lumen Drift

A VS Code theme family with Dark, Light, Midnight, Slate, and Mist variants.

Lumen Drift uses luminous syntax colors, restrained interface contrast, and a subtle active-line highlight to make code easy to scan without turning the whole editor into a wall of color.

Lumen Drift 是一套包含深色、浅色、午夜蓝、雾蓝灰与浅雾灰五款配色的 VS Code 主题。它使用鲜明但有层次的语法配色，并让编辑器、侧边栏、面板和弹窗保持统一。

## Theme variants / 主题模式

### Lumen Drift Dark

- Near-black violet editor background `#12111B` with a slightly lighter header
- Soft green strings, pale lavender-blue text, and muted mauve-gray comments
- Subtle violet active-line highlight
- Coordinated title bar, activity bar, side bar, panel, terminal, and widgets

![Lumen Drift Dark preview from version 1.0.1](./dark-theme.png)

*Preview from version 1.0.1. The colors above describe the current Dark palette.*

### Lumen Drift Light

- Soft near-white editor background: `#F7F8FC`
- Darker syntax accents for comfortable daytime use
- Matching light workbench colors with clear borders and selection states
- The same syntax roles as the dark variant for a consistent experience

![Lumen Drift Light theme preview](./light-theme.png)

### Lumen Drift Midnight

- Deep navy editor background `#111827` with layered blue workbench surfaces
- Violet keywords, sky-blue functions, cyan types, mint strings, and amber numbers
- Blue keyboard focus for Quick Fix menus and the Command Palette

### Lumen Drift Slate

- Blue-gray editor and terminal background `#2E3440` with a lighter active tab
- Bright ice-blue functions, pale green strings, pink keywords, and peach numbers
- Steel-blue focus rows with a pale outline in Quick Fix menus

### Lumen Drift Mist

- Pale blue-gray editor and terminal background `#D5DDE0` with navy text
- Berry-purple keywords, deep blue functions, forest-green strings, and burnt-orange numbers
- Steel-blue selection rows with a darker keyboard focus outline

## Highlights / 特色

- Five themes in one extension
- Semantic highlighting and TextMate scope support
- Complete workbench styling, including tabs, lists, inputs, notifications, Git decorations, diffs, terminal colors, and minimap markers
- Clear comments and readable secondary text
- Distinct colors for keywords, functions, strings, numbers, types, properties, and operators
- Subtle glow-like contrast using standard VS Code theme capabilities

## Syntax palette / 语法配色

| Syntax role | Dark | Light | Midnight | Slate | Mist |
| --- | --- | --- | --- | --- | --- |
| Keywords | `#CBA6F7` | `#C43E5A` | `#B89AFF` | `#FFAED6` | `#842969` |
| Functions | `#89B4FA` | `#7157B8` | `#77B7FF` | `#AAD9FF` | `#204F77` |
| Strings | `#A6E3A1` | `#8A6824` | `#5CE1B2` | `#C4E6A2` | `#1D583B` |
| Numbers | `#F9E2AF` | `#2377A6` | `#FFC36C` | `#FFD1AC` | `#82411F` |
| Types | `#94E2D5` | `#277A70` | `#68D9EB` | `#A2E2EA` | `#1D555D` |
| Properties | `#BAC2DE` | `#B74978` | `#C2CCE9` | `#ECE7F5` | `#664575` |
| Namespaces | `#B4BEFE` | `#B74978` | `#A5B9F5` | `#C8CCF6` | `#4E4C7C` |
| Operators | `#89D1C6` | `#596984` | `#B5C4DA` | `#D5DFEB` | `#3D556A` |
| Comments | `#84889F` | `#697187` | `#93A4BE` | `#B2BFD2` | `#465462` |

## Installation / 安装

### From the VS Code Marketplace

After the extension is published:

1. Open the Extensions view in VS Code.
2. Search for `Lumen Drift`.
3. Select **Install**.

### Install a local VSIX

Package the extension from this repository:

```bash
npx @vscode/vsce package
```

Then open the Command Palette and run **Extensions: Install from VSIX...**.

## Choose a theme / 切换主题

1. Open the Command Palette with `Ctrl+Shift+P` or `Cmd+Shift+P`.
2. Run **Preferences: Color Theme**.
3. Choose **Lumen Drift Dark**, **Lumen Drift Light**, **Lumen Drift Midnight**, **Lumen Drift Slate**, or **Lumen Drift Mist**.

You can also open the theme picker with `Ctrl+K Ctrl+T` on Windows/Linux or `Cmd+K Cmd+T` on macOS.

## Development / 本地调试

1. Open this repository in VS Code.
2. Press `F5` to start an Extension Development Host window.
3. In that window, open **Preferences: Color Theme** and select a Lumen Drift theme.
4. After editing a theme file, run **Developer: Reload Window** in the development window.

To inspect how a token is being colored, run **Developer: Inspect Editor Tokens and Scopes** and click the token in the editor.

## Customization / 自定义

VS Code settings can override any theme color. For example:

```json
{
  "workbench.colorCustomizations": {
    "[Lumen Drift Dark]": {
      "editor.lineHighlightBackground": "#FFFFFF18"
    }
  },
  "editor.tokenColorCustomizations": {
    "[Lumen Drift Dark]": {
      "comments": "#B7C2D2"
    }
  }
}
```

If the theme does not look as expected, check whether global `workbench.colorCustomizations`, `editor.tokenColorCustomizations`, or `editor.semanticTokenColorCustomizations` settings are overriding it.

## About the glow effect / 关于发光效果

Standard VS Code color themes cannot apply CSS effects such as `text-shadow`. Lumen Drift creates a glow-like appearance through bright syntax colors, controlled contrast, and a subtle active-line highlight, while remaining compatible with normal VS Code theme installation and Marketplace publishing.

## Feedback

When reporting a color issue, include the programming language, a screenshot, and the output of **Developer: Inspect Editor Tokens and Scopes** for the affected token. This makes scope-specific fixes much easier.
