# Obsidian Nix Packages

Nix derivations for every [Obsidian](https://obsidian.md) community plugin and theme,
automatically kept up-to-date from
[obsidianmd/obsidian-releases](https://github.com/obsidianmd/obsidian-releases).

_Last updated: July 06, 2026_

---

## Quick Start

```nix
# flake.nix
inputs.obsidian-nix.url = "github:soulvice/obsidian-nix";
nixpkgs.overlays = [ inputs.obsidian-nix.overlays.default ];
```

```nix
# anywhere pkgs is in scope — no ${system} needed
programs.obsidian.vaults.<name>.settings.communityPlugins = with pkgs.obsidianPlugins; [
  { enabled = true; pkg = dataview; }
  {enabled = true; pkg = templater-obsidian; }
];
programs.obsidian.vaults.<name>.settings.themes = with pkgs.obsidianThemes; [
  {enable = true; pkg = catppuccin; }
];
```

**Custom plugins/themes** (private repos, forks, unreleased):

```nix
nixpkgs.overlays = [
  inputs.obsidian-nix.overlays.default
  (final: prev: {
    obsidianPlugins = prev.obsidianPlugins // {
      my-plugin = inputs.obsidian-nix.lib.mkPlugin final {
        id       = "my-plugin";
        repo     = "myorg/obsidian-my-plugin";
        version  = "1.0.0";
        mainJs   = "sha256-...";
        manifest = "sha256-...";
      };
    };
  })
];
```

---

## Stats

| | |
|--|--|
| **Plugins packaged** | 5,613 |
| **Themes packaged** | 618 |
| **Total plugin downloads** | 127.1M |
| **Most popular plugin** | [Excalidraw](https://github.com/zsviczian/obsidian-excalidraw-plugin) — 6.6M |
| **Most recently updated** | [Latex Styled Callouts](https://github.com/bailey-moir/latex-callouts) — Jul 05, 2026 |

---

## Top 5 Most Popular Plugins

| Rank | Name | Package ID | Downloads | Last Updated | Description |
|------|------|-----------|-----------|--------------|-------------|
| 1 | [Excalidraw](https://github.com/zsviczian/obsidian-excalidraw-plugin) | `obsidian-excalidraw-plugin` | 6.6M | Jul 04, 2026 | Sketch Your Mind. Edit and view Excalidraw drawings. Enter the world of 4D Visual PKM. |
| 2 | [Templater](https://github.com/silentvoid13/Templater) | `templater-obsidian` | 4.8M | Jul 03, 2026 | Advanced templating and automation using handlebars-like syntax. |
| 3 | [Dataview](https://github.com/blacksmithgu/obsidian-dataview) | `dataview` | 4.5M | Apr 07, 2025 | Complex data views for the data-obsessed. |
| 4 | [Tasks](https://github.com/obsidian-tasks-group/obsidian-tasks) | `obsidian-tasks-plugin` | 3.8M | Jun 22, 2026 | Track tasks across your vault. Supports due dates, recurring tasks, done dates, sub-set of checklist items, and filtering. |
| 5 | [Advanced Tables](https://github.com/tgrosinger/advanced-tables-obsidian) | `table-editor-obsidian` | 3.0M | May 13, 2026 | Improved table navigation, formatting, manipulation, and formulas. |

---

## Pages

| Page | Description |
|------|-------------|
| [[All-Packages]] | All 5,613 plugins — alphabetical, with download stats |
| [[All-Themes]] | All 618 themes — alphabetical |
| [[Packages-by-Popularity]] | Plugins ranked by total downloads |
| [[Packages-by-Last-Updated]] | Most recently updated plugins first |
