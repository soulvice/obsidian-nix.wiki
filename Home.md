# Obsidian Nix Packages

Nix derivations for every [Obsidian](https://obsidian.md) community plugin and theme,
automatically kept up-to-date from
[obsidianmd/obsidian-releases](https://github.com/obsidianmd/obsidian-releases).

_Last updated: November 02, 2026_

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
| **Plugins packaged** | 10,373 |
| **Themes packaged** | 1,015 |
| **Total plugin downloads** | 167.0M |
| **Most popular plugin** | [Excalidraw](https://github.com/zsviczian/obsidian-excalidraw-plugin) — 8.8M |
| **Most recently updated** | [AI Note Agent](https://github.com/open-center/obsidian-ai-note-agent) — Nov 01, 2026 |

---

## Top 5 Most Popular Plugins

| Rank | Name | Package ID | Downloads | Last Updated | Description |
|------|------|-----------|-----------|--------------|-------------|
| 1 | [Excalidraw](https://github.com/zsviczian/obsidian-excalidraw-plugin) | `obsidian-excalidraw-plugin` | 8.8M | Nov 01, 2026 | Sketch Your Mind. Edit and view Excalidraw drawings. Enter the world of 4D Visual PKM. |
| 2 | [Templater](https://github.com/silentvoid13/Templater) | `templater-obsidian` | 6.1M | Oct 11, 2026 | Advanced templating and automation using handlebars-like syntax. |
| 3 | [Dataview](https://github.com/blacksmithgu/obsidian-dataview) | `dataview` | 5.2M | Apr 07, 2025 | Complex data views for the data-obsessed. |
| 4 | [Tasks](https://github.com/obsidian-tasks-group/obsidian-tasks) | `obsidian-tasks-plugin` | 4.5M | Oct 16, 2026 | Track tasks across your vault. Supports due dates, recurring tasks, done dates, sub-set of checklist items, and filtering. |
| 5 | [Git](https://github.com/vinzent03/obsidian-git) | `obsidian-git` | 3.4M | Oct 18, 2026 | Integrate Git version control with automatic backup and other advanced features. |

---

## Pages

| Page | Description |
|------|-------------|
| [[All-Packages]] | All 10,373 plugins — alphabetical, with download stats |
| [[All-Themes]] | All 1,015 themes — alphabetical |
| [[Packages-by-Popularity]] | Plugins ranked by total downloads |
| [[Packages-by-Last-Updated]] | Most recently updated plugins first |
