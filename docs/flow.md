# 手続きの流れ

何かを足す・更新する・新しい PC に入れるとき、どこから触るかをまとめる。設計の理由は [architecture.md](architecture.md) に書く。

## 全体像

2つのリポジトリが一覧(正本)を持ち、各ツールの標準コマンドが実物を入れる。

```mermaid
flowchart LR
  subgraph dot["dotfiles (この repo)"]
    brewfile["dot_Brewfile.tmpl"]
    apt["packages/ubuntu/*.txt"]
    mise["mise/config.toml"]
    yazi["yazi/package.toml"]
    ptxt["packages/herdr-plugins.txt<br>packages/omp-plugins.txt"]
    modify["modify_ script<br>(好みの設定キーだけ)"]
  end
  subgraph vault["skills (~/Dev/skills)"]
    skillcfg[".skillshare/config.yaml<br>skills.lock.json"]
    own["自作 Skill の実体"]
    plugcfg["global/config.yaml"]
  end

  brewfile -->|brew bundle| pkgs["アプリと CLI"]
  apt -->|apt / snap / flatpak| pkgs
  mise -->|mise install| pkgs
  yazi -->|ya pkg install| yp["Yazi の plugin"]
  ptxt -->|herdr / omp| hp["herdr と omp の plugin"]
  modify --> settings["~/.claude/settings.json など"]
  skillcfg -->|skillshare install -p| ext["外部 Skill"]
  own -->|skillshare sync -p| dirs["~/.claude/skills<br>~/.agents/skills"]
  ext -->|skillshare sync -p| dirs
  plugcfg -->|skillshare plugin sync -g| cp["Claude Code の plugin"]
```

`chezmoi apply` は dotfiles 側の矢印を動かす。skills 側の矢印は保管庫の `scripts/sync` が動かす。

## 入口は3通りある

足すときに最初に触る場所が、ものによって違う。

| 型 | 順序 | 当てはまるもの |
|---|---|---|
| A. 一覧が先 | 一覧に書く → コマンドが実物を入れる | brew、apt、mise の CLI、herdr と omp の plugin、Skill |
| B. 実物が先 | ツールで入れる → 一覧に取り込む | Claude Code の plugin、Yazi の plugin |
| C. 記録しない | ツールが自分で設定を書く。PC ごとに入れ直す | hook、MCP サーバー、アプリが入れる plugin |

```mermaid
flowchart TD
  q1{"何を足す?"}
  q1 -->|アプリ, CLI| a1["A: dotfiles の一覧を編集<br>→ chezmoi apply (CLI は mise install)"]
  q1 -->|Skill| a2["A: ~/Dev/skills で作る / skillshare install -p<br>→ skillshare sync -p → commit, push"]
  q1 -->|Claude Code の plugin| b1["B: Claude Code の /plugin で入れる<br>→ skillshare plugin import ... -g<br>→ ~/Dev/skills で commit, push"]
  q1 -->|Yazi の plugin| b2["B: ya pkg add<br>→ chezmoi re-add ~/.config/yazi/package.toml"]
  q1 -->|hook, MCP| c1["C: ツールの手順どおりに入れる<br>どこにも記録しない"]
```

B 型で取り込みを忘れると、この PC では動くが新しい PC には入らない。

## 足し方の早見表

| 足すもの | 入口 | 一覧に残す操作 | 正本 |
|---|---|---|---|
| macOS のアプリ、CLI | `dot_Brewfile.tmpl` を編集 | `chezmoi apply` | dotfiles |
| Ubuntu の package | `packages/ubuntu/` の txt を編集 | `chezmoi apply` | dotfiles |
| mise で入れる CLI | `private_dot_config/mise/config.toml` を編集 | `chezmoi apply` → `mise install` | dotfiles |
| herdr、omp の plugin | `packages/*-plugins.txt` を編集 | `chezmoi apply` | dotfiles |
| Yazi の plugin | `ya pkg add <plugin>` | `chezmoi re-add ~/.config/yazi/package.toml` | dotfiles |
| 自作 Skill | `~/Dev/skills/.skillshare/skills/<category>/<name>/` に作る | `skillshare sync -p` → commit、push | skills |
| 外部 Skill | `skillshare install <owner/repo> -s <skill> --into external -p` | `skillshare sync -p` → commit、push | skills |
| Claude Code の plugin | Claude Code の `/plugin` | `skillshare plugin import <plugin>@<marketplace> --from claude --name <plugin> --share -g --no-tui` → commit、push | skills |
| Claude Code の好みの設定 | `private_dot_claude/modify_private_settings.json.tmpl` を編集 | `chezmoi apply` | dotfiles |
| hook、MCP サーバー | 各ツールの手順 | なし | なし |

dotfiles の変更は PR を通す。skills の変更は main へ直接 push する。Skill の操作は `~/Dev/skills` の中で実行する。

## 新しい PC

```mermaid
sequenceDiagram
  actor U as 自分
  participant C as chezmoi
  participant M as mise
  participant S as scripts/sync (skills)

  U->>C: chezmoi init --apply TomiXRM
  C-->>U: 設定を配置、brew / apt を同期
  Note over C: skillshare も gh の認証も無いので<br>Skill の clone は飛ばす
  U->>M: mise install
  M-->>U: CLI (skillshare, claude, omp, yazi など)
  U->>U: gh auth login
  U->>C: chezmoi apply (2回目)
  C->>S: ~/Dev/skills を clone して実行
  S-->>U: Skill を配り、Claude Code の plugin を入れる
  C-->>U: omp、Yazi、herdr の plugin を入れる
  U->>U: 各エージェントにログイン、hook と MCP を入れ直す
```

2回目の apply が要るのは、plugin や Skill を入れるコマンド自体を `mise install` が入れるため。

## 更新

復元と更新は分けている。`chezmoi apply` と `scripts/sync` は足りないものを入れるだけで、新しい版には上げない。

| 対象 | 更新する操作 | 版の固定 |
|---|---|---|
| brew | `brew upgrade` | しない |
| mise の CLI | `mise upgrade` | `config.toml` の指定による |
| 外部 Skill | `skillshare update external/<name> -p` → `skillshare sync -p` → commit | `skills.lock.json` |
| Claude Code の plugin | `/plugin` か `claude plugin update <plugin>@<marketplace>` | しない (PC ごとに違ってよい) |
| Yazi の plugin | `ya pkg upgrade` → `chezmoi re-add ~/.config/yazi/package.toml` | `package.toml` |
| herdr の plugin | `herdr plugin update` | しない |

Claude Code の plugin は Skillshare では更新できない。一覧は「どれを入れるか」だけを持ち、版は Claude Code の marketplace が決める。

## 外し方

| 対象 | 操作 |
|---|---|
| 外部 Skill | `skillshare uninstall external/<name> -p` → `skillshare sync -p` → commit |
| Claude Code の plugin | `skillshare plugin remove <name> -g` → commit。`/plugin` で消すだけだと次の `scripts/sync` で戻る |
| brew、mise、txt の一覧 | 一覧から消して apply。実物は自動では消えないので手で uninstall する |
