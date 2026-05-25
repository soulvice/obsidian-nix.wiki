# Obsidian Nix Packages

Nix derivations for every [Obsidian](https://obsidian.md) community plugin and theme,
automatically kept up-to-date from
[obsidianmd/obsidian-releases](https://github.com/obsidianmd/obsidian-releases).

_Last updated: May 25, 2026_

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
| **Plugins packaged** | 4,256 |
| **Themes packaged** | 533 |
| **Total plugin downloads** | 120.7M |
| **Most popular plugin** | [Excalidraw](https://github.com/zsviczian/obsidian-excalidraw-plugin) — 6.2M |
| **Most recently updated** | [Health.md Visualizations](https://github.com/codybontecou/health-md-visualizations) — May 25, 2026 |

---

## Top 5 Most Popular Plugins

| Rank | Name | Package ID | Downloads | Last Updated | Description |
|------|------|-----------|-----------|--------------|-------------|
| 1 | [Excalidraw](https://github.com/zsviczian/obsidian-excalidraw-plugin) | `obsidian-excalidraw-plugin` | 6.2M | May 24, 2026 | Sketch Your Mind. Edit and view Excalidraw drawings. Enter the world of 4D Visual PKM. |
| 2 | [Templater](https://github.com/silentvoid13/Templater) | `templater-obsidian` | 4.4M | May 20, 2026 | Advanced templating and automation using handlebars-like syntax. |
| 3 | [Dataview](https://github.com/blacksmithgu/obsidian-dataview) | `dataview` | 4.2M | Apr 07, 2025 | Complex data views for the data-obsessed. |
| 4 | [Tasks](https://github.com/obsidian-tasks-group/obsidian-tasks) | `obsidian-tasks-plugin` | 3.5M | May 07, 2026 | Track tasks across your vault. Supports due dates, recurring tasks, done dates, sub-set of checklist items, and filtering. |
| 5 | [Advanced Tables](https://github.com/tgrosinger/advanced-tables-obsidian) | `table-editor-obsidian` | 2.9M | May 13, 2026 | Improved table navigation, formatting, manipulation, and formulas. |

---

## Pages

| Page | Description |
|------|-------------|
| [[All-Packages]] | All 4,256 plugins — alphabetical, with download stats |
| [[All-Themes]] | All 533 themes — alphabetical |
| [[Packages-by-Popularity]] | Plugins ranked by total downloads |
| [[Packages-by-Last-Updated]] | Most recently updated plugins first |
