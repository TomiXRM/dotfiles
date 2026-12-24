# chezmoi v2 設計

設計はこのドキュメントに書く。`README.md` は短く保ってこのドキュメントへ誘導し、`docs/ubuntu.md` と `docs/macos.md` は OS 固有メモに留める。

## 対象

- `Ubuntu`: 主対象
- `macOS`: 対応対象
- `Windows`: 未対応

Windows 用資産は `assets/windows/` に置いてよいが、`chezmoi` が `$HOME` に配置してはいけない。

## 原則

- セットアップには `chezmoi` の公式フローだけを使う
- `Ubuntu` と `macOS` を無理に同一化しない
- リポジトリ専用ファイルを `$HOME` に漏らさない
- ファイルの"存在"を OS で切り替える時は `.chezmoiignore.tmpl` を使う
- ファイルの"内容"を `chezmoi data` や機能フラグで切り替える時だけ `*.tmpl` を使う
- 暗黙の `hostname` や branch 分岐より `data.features` を優先する
- `chezmoi apply` は dotfiles 配置と軽量スクリプト実行までを担い、すべての runtime インストールを自動化しない

## 実行モデル

新規マシン:

```bash
sh -c "$(curl -fsLS get.chezmoi.io)" -- init --apply <github-user-or-repo-url>
```

`chezmoi` インストール済み:

```bash
chezmoi init --apply <github-user-or-repo-url>
```

`chezmoi apply` の責務:

- dotfiles を `$HOME` に配置する
- local data を使って template を render する
- `run_onchange_*`, `run_once_*`, `run_*` を実行する
- manifest に書かれたパッケージのうち、インストールされていないものをインストールする処理と、`mise` 本体の bootstrap を起動する

`chezmoi apply` の責務ではないもの:

- `mise install`
- `cargo install`
- ROS 2 のインストール
- 機能フラグを false にした時の自動アンインストール

ユーザー空間 runtime は `chezmoi apply` の後で明示的にインストールする。

```bash
mise install
```

現在は `rust`、`delta`、Node.js LTS、coding agent CLI も `mise install` 側で揃える。

## スクリプト方針

- `run_onchange_*`: manifest に書かれたパッケージやプラグインのうち、インストールされていないものをインストールする再実行可能な処理、共有 bootstrap、依存パッケージのインストール後に行う軽い idempotent 設定に使う
- `run_once_*`: 依存関係を持たない軽い一回処理だけに使う
- `run_*`: GUI セッション依存の軽い後処理だけに使う

追加ルール:

- パッケージのインストールは OS ごとの `run_onchange_*` スクリプトで扱う
- パッケージやプラグインの一覧は、ツール自身の manifest に書く。スクリプトは manifest を標準コマンドに渡すだけにし、一覧の読み込みやインストール済み判定を自作しない（macOS は `~/.Brewfile` と `brew bundle`、CLI は mise の `config.toml`、Skill と Claude Code の plugin は Skillshare）
- manifest から復元するコマンドを持たないものだけ、`packages/*.txt` と、その一覧を読み込んでインストールされていないものをインストールする自作の処理を残す（apt、snap、flatpak、herdr と omp のプラグイン）
- ツールが実行中に書き換える設定ファイル（`~/.claude/settings.json` の plugin、marketplace、hook など）は chezmoi で上書きしない。`modify_` スクリプトは個人の好みのキーだけを足す
- スクリプトは OS ごとに分離し、責務を狭く保つ
- `mise install` と `cargo install` は標準 apply flow に入れない
- plain `run_*` が `chezmoi status` で `R` と表示されるのは通常挙動

## 機能フラグ

機能フラグは各マシンのローカル設定で制御する。

`~/.config/chezmoi/chezmoi.toml`

```toml
[data.features]
ros2 = false
kicad = false
embedded = false
```

- `ros2`: Ubuntu 専用の設定分岐
- `kicad`: 任意
- `embedded`: 組み込み開発用の shell PATH 設定を有効にする
- `features.ros2` は ROS-aware な設定を有効にするだけで、ROS 2 自体はインストールしない
- `features.embedded` は `dot_zshrc.tmpl` 内では `embeddedEnabled` として扱い、toolchain 自体はインストールしない
- 機能フラグを false にしても自動アンインストールはしない

組み込み開発用 toolchain のバージョンは machine-local data で切り替える。

```toml
[data.embedded]
armNoneEabiVersion = "15.2.1-1.1.1"
```

## 秘密情報

秘密はリポジトリに置かない。**必要なマシンで手で作る**。

- 対象: `~/.config/ai/secrets.env`（0600、chezmoi 管理外）
- `dot_zshrc.tmpl` は存在する時だけ source するので、無いマシンでは何も起きない

```bash
mkdir -p ~/.config/ai
cat > ~/.config/ai/secrets.env <<'EOF'
export COSENSE_PAT=...
EOF
chmod 600 ~/.config/ai/secrets.env
```

以前は age で暗号化してリポジトリに入れていたが、やめた。実際に秘密が要るのは
Cosense を使う一部のマシンだけで、全マシンに鍵の復元を強いる（`chezmoi init`
の前に key.txt を置かないと apply が失敗する）コストに見合わなかった。
キーボード設定だけを会社の PC に入れる、といった軽い使い方の障害にもなっていた。

> 履歴には暗号化済みファイルが残る。復号鍵（Apple パスワードの
> 「age key (chezmoi)」）は消さずに保管しておく。

## Agent Skills

Skill の実体と外部 Skill の依存は、このリポジトリではなく `~/Dev/skills`（`tomixrm/skills`、private）が持つ。PC の設定と Skill では更新頻度が違い、Skill の編集のたびに `chezmoi apply` と PR を通すのが合わなかったため分けた。

このリポジトリが受け持つのは次の2つだけ。

- [Skillshare](https://skillshare.runkids.cc) 本体のインストール（mise の `github:runkids/skillshare`）
- `~/Dev/skills` のリポジトリの初回 clone と、それに続く最初の `scripts/sync` の実行（`run_35_skills.sh.tmpl`。clone 済みなら何もしない）

clone には `gh auth login` が要る。未ログインや `mise install` 前の apply では飛ばすので、済ませてから `chezmoi apply` を再実行する。以後の Skill の追加・編集・更新は `~/Dev/skills` のリポジトリ側の `scripts/sync` と `skillshare` で行い、chezmoi は使わない。配置先は `~/.claude/skills`（Claude Code）と `~/.agents/skills`（Codex、omp）。

Claude Code の plugin の一覧も `~/Dev/skills` のリポジトリが持つ（`global/config.yaml`）。`~/Dev/skills` のリポジトリの `scripts/sync` が `~/.config/skillshare/config.yaml` をそこへリンクし、`skillshare plugin sync -g` で足りない plugin をインストールする。このリポジトリは plugin の一覧を持たない。

例外は herdr の Skill で、`run_onchange_37_herdr_skill.sh.tmpl` がインストール済みバイナリから書き出す。CLI のバージョンと内容を一致させるためで、`~/Dev/skills` のリポジトリには入れない。

以前このリポジトリが置いていた Skill（`~/.claude/skills` の自作8件と pixi-*、`~/.codex/skills` の symlink）は、初回 clone 時に `~/.local/state/chezmoi-legacy-skills/` へ退避する。`~/.local/share/pixi-skills` と `~/.local/share/ros2-engineering-skills` の clone は消さないので、不要なら手で削除する。

## omp の共有設定

`mise install` で omp をインストールした後、`chezmoi apply` を再実行する。`run_onchange_38_omp.sh.tmpl` が、`packages/omp-plugins.txt` のプラグインのうちインストールされていないものを `omp plugin install` でインストールし、`omp config set` で表示設定を書き込み、`skills.enableClaudeUser` と `skills.enableCodexUser` を有効にする。omp は `~/.claude/skills`、`~/.codex/skills`、`~/.agents/skills` を直接探索するため、skill のコピーや追加 symlink は作らない。

`private_dot_omp/agent/modify_private_mcp.json.tmpl` は `~/.omp/agent/mcp.json` の既存項目を保ちながら Datadog の公開 MCP URL を設定する。認証は omp 側の OAuth で行う。接続認証はマシンごとに必要で、設定の配置だけでは接続成功を意味しない。環境変数を使う MCP の秘密は管理外の `~/.config/ai/secrets.env` に置き、シェルから読み込む。秘密が無くても apply は通る。

`~/.omp` の認証情報、会話履歴、プラグイン実体、キャッシュ、その他のランタイム状態は管理しない。`input` profile では omp、skill、MCP を配置しない。

## Yazi

`yazi` と Markdown renderer の `glow` は mise で管理する。`mise install` の後に `chezmoi apply` を再実行すると、`run_onchange_39_yazi_plugins.sh.tmpl` が `ya pkg install` で `package.toml` のプラグインをインストールする。`ya` が無い時はスキップし、インストール後は再評価する。

- zsh では `y` で起動する。`dot_zshrc.tmpl` の wrapper が `--cwd-file` を読み、`q` で終了すると Yazi の現在ディレクトリへ `cd` する。`Q` ならシェルのディレクトリは変えない
- `private_dot_config/yazi/yazi.toml` は `.md` / `.markdown` だけを `piper.yazi` 経由で glow に渡す。折り返し幅はプレビュー領域、配色は端末の light / dark に合わせる（判別できない時は dark）
- プラグインの一覧と固定 revision は `private_dot_config/yazi/package.toml`（`ya` の manifest 兼 lock）にある。追加は `ya pkg add`、更新は `ya pkg upgrade` で行い、その後 `chezmoi re-add ~/.config/yazi/package.toml` で取り込む。apply は固定された revision をインストールするだけで更新しない
- プラグイン実体とキャッシュは `ya` の管理に任せる
- `input` profile では Yazi の設定・wrapper・プラグインのインストールスクリプトを配置しない


## テンプレートと ignore

- ファイルの存在自体を OS で切り替える時は `.chezmoiignore.tmpl` を使う
- ファイルの内容を `chezmoi data` や機能フラグで切り替える時だけ `*.tmpl` を使う
- リポジトリ専用 path は `.chezmoiignore.tmpl` で除外する

## リポジトリ境界

配置対象:

- `dot_*`
- `private_*`
- `run_onchange_*`
- `run_once_*`
- `run_*`
- `.chezmoiexternal.toml`

リポジトリ専用:

- `Makefile`
- `.github/`
- `docs/`
- `packages/`
- `assets/`
- `.vscode/`
- `AGENTS.md`
- 一時的 local state

OS ごとのパッケージ manifest と補足資料はリポジトリ専用領域に置く。

## 保守ルール

- `README.md` は短く保ち、このドキュメントへ誘導する
- リポジトリ全体の非破壊検証には `make validate` を実行する
- GitHub Actions の validation も `make validate` だけを呼ぶ薄い wrapper に保つ
- root に新しいファイルを置く前に、配置対象かリポジトリ専用かを決める
- リポジトリ専用 path を追加したら `.chezmoiignore.tmpl` に反映する
- 設計変更時は `README.md` とこのドキュメントを合わせる
