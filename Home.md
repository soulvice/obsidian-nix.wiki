# Obsidian Nix Packages

Nix derivations for every [Obsidian](https://obsidian.md) community plugin and theme,
automatically kept up-to-date from
[obsidianmd/obsidian-releases](https://github.com/obsidianmd/obsidian-releases).

_Last updated: April 04, 2026_

---

## Quick Start

```nix
# flake.nix
inputs.obsidian-nix.url = "github:soulvice/obsidian-nix";
nixpkgs.overlays = [ inputs.obsidian-nix.overlays.default ];
```

```nix
# anywhere pkgs is in scope — no ${system} needed
programs.obsidian.myVault.communityPlugins = with pkgs.obsidianPlugins; [
  dataview
  templater-obsidian
];
programs.obsidian.myVault.communityThemes = with pkgs.obsidianThemes; [
  catppuccin
];
```

Or via direct package reference:

```nix
inputs.obsidian-nix.packages.${system}.plugin.dataview
inputs.obsidian-nix.packages.${system}.theme.catppuccin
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
| **Plugins packaged** | 2,725 |
| **Themes packaged** | 416 |
| **Total plugin downloads** | 110.8M |
| **Most popular plugin** | [Excalidraw](https://github.com/zsviczian/obsidian-excalidraw-plugin) — 5.7M |
| **Most recently updated** | [Storyteller suite](https://github.com/Maws7140/obsidian-storyteller-suite) — Apr 03, 2026 |

---

## Top 5 Most Popular Plugins

| Rank | Name | Package ID | Downloads | Last Updated | Description |
|------|------|-----------|-----------|--------------|-------------|
|
 
1
 
|
 
[
E
x
c
a
l
i
d
r
a
w
]
(
h
t
t
p
s
:
/
/
g
i
t
h
u
b
.
c
o
m
/
z
s
v
i
c
z
i
a
n
/
o
b
s
i
d
i
a
n
-
e
x
c
a
l
i
d
r
a
w
-
p
l
u
g
i
n
)
 
|
 
`
o
b
s
i
d
i
a
n
-
e
x
c
a
l
i
d
r
a
w
-
p
l
u
g
i
n
`
 
|
 
5
.
7
M
 
|
 
A
p
r
 
0
2
,
 
2
0
2
6
 
|
 
S
k
e
t
c
h
 
Y
o
u
r
 
M
i
n
d
.
 
A
n
 
O
b
s
i
d
i
a
n
 
p
l
u
g
i
n
 
t
o
 
e
d
i
t
 
a
n
d
 
v
i
e
w
 
E
x
c
a
l
i
d
r
a
w
 
d
r
a
w
i
n
g
s
.
 
E
n
t
e
r
 
t
h
e
 
w
o
r
l
d
 
o
f
 
4
D
 
V
i
s
u
a
l
 
P
K
M
.
 
|


|
 
2
 
|
 
[
T
e
m
p
l
a
t
e
r
]
(
h
t
t
p
s
:
/
/
g
i
t
h
u
b
.
c
o
m
/
S
i
l
e
n
t
V
o
i
d
1
3
/
T
e
m
p
l
a
t
e
r
)
 
|
 
`
t
e
m
p
l
a
t
e
r
-
o
b
s
i
d
i
a
n
`
 
|
 
3
.
9
M
 
|
 
J
a
n
 
2
9
,
 
2
0
2
6
 
|
 
C
r
e
a
t
e
 
a
n
d
 
u
s
e
 
t
e
m
p
l
a
t
e
s
 
|


|
 
3
 
|
 
[
D
a
t
a
v
i
e
w
]
(
h
t
t
p
s
:
/
/
g
i
t
h
u
b
.
c
o
m
/
b
l
a
c
k
s
m
i
t
h
g
u
/
o
b
s
i
d
i
a
n
-
d
a
t
a
v
i
e
w
)
 
|
 
`
d
a
t
a
v
i
e
w
`
 
|
 
3
.
9
M
 
|
 
A
p
r
 
0
7
,
 
2
0
2
5
 
|
 
C
o
m
p
l
e
x
 
d
a
t
a
 
v
i
e
w
s
 
f
o
r
 
t
h
e
 
d
a
t
a
-
o
b
s
e
s
s
e
d
.
 
|


|
 
4
 
|
 
[
T
a
s
k
s
]
(
h
t
t
p
s
:
/
/
g
i
t
h
u
b
.
c
o
m
/
o
b
s
i
d
i
a
n
-
t
a
s
k
s
-
g
r
o
u
p
/
o
b
s
i
d
i
a
n
-
t
a
s
k
s
)
 
|
 
`
o
b
s
i
d
i
a
n
-
t
a
s
k
s
-
p
l
u
g
i
n
`
 
|
 
3
.
3
M
 
|
 
F
e
b
 
2
7
,
 
2
0
2
6
 
|
 
T
r
a
c
k
 
t
a
s
k
s
 
a
c
r
o
s
s
 
y
o
u
r
 
v
a
u
l
t
.
 
S
u
p
p
o
r
t
s
 
d
u
e
 
d
a
t
e
s
,
 
r
e
c
u
r
r
i
n
g
 
t
a
s
k
s
,
 
d
o
n
e
 
d
a
t
e
s
,
 
s
u
b
-
s
e
t
 
o
f
 
c
h
e
c
k
l
i
s
t
 
i
t
e
m
s
,
 
a
n
d
 
f
i
l
t
e
r
i
n
g
.
 
|


|
 
5
 
|
 
[
A
d
v
a
n
c
e
d
 
T
a
b
l
e
s
]
(
h
t
t
p
s
:
/
/
g
i
t
h
u
b
.
c
o
m
/
t
g
r
o
s
i
n
g
e
r
/
a
d
v
a
n
c
e
d
-
t
a
b
l
e
s
-
o
b
s
i
d
i
a
n
)
 
|
 
`
t
a
b
l
e
-
e
d
i
t
o
r
-
o
b
s
i
d
i
a
n
`
 
|
 
2
.
7
M
 
|
 
O
c
t
 
2
3
,
 
2
0
2
4
 
|
 
I
m
p
r
o
v
e
d
 
t
a
b
l
e
 
n
a
v
i
g
a
t
i
o
n
,
 
f
o
r
m
a
t
t
i
n
g
,
 
m
a
n
i
p
u
l
a
t
i
o
n
,
 
a
n
d
 
f
o
r
m
u
l
a
s
 
|

---

## Pages

| Page | Description |
|------|-------------|
| [[All-Packages]] | All 2,725 plugins — alphabetical, with download stats |
| [[All-Themes]] | All 416 themes — alphabetical |
| [[Packages-by-Popularity]] | Plugins ranked by total downloads |
| [[Packages-by-Last-Updated]] | Most recently updated plugins first |
