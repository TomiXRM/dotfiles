# Ubuntu メモ

このドキュメントは Ubuntu 向けの v2 運用メモです。

2026年3月13日に Ubuntu 実機で検証済みです。

## 前提

- 対象 distro: Ubuntu 24.04 (`noble`)
- desktop environment: GNOME
- shell: `zsh`
- 入力系: `fcitx5` + `mozc` + `Toshy` + `xremap` GNOME extension

## Ubuntu のスクリプトと実行順

```mermaid
flowchart TB
    A["10_ubuntu_apt<br/>core apt / third-party apt"]
    A2["12_shell<br/>default shell"]
    B["15_mise_install<br/>mise bootstrap"]
    C["20_ubuntu_gui<br/>GUI apt / flatpak"]
    C2["25_ubuntu_snap<br/>snap packages"]
    D["30_ubuntu_input<br/>input apt / Toshy"]
    E["40_ubuntu_gnome_input<br/>GNOME extension 有効化"]
    F["手動<br/>mise install / ROS 2"]

    A --> A2 --> B --> C --> C2 --> D --> E --> F
```

### 1. Core apt

管理対象:

- [run_onchange_10_ubuntu_apt.sh.tmpl](../run_onchange_10_ubuntu_apt.sh.tmpl)
- [packages/ubuntu/apt/core.txt](../packages/ubuntu/apt/core.txt)
- [packages/ubuntu/apt_thirdparty/core.txt](../packages/ubuntu/apt_thirdparty/core.txt)

役割:

- どの Ubuntu マシンにも必要な CLI / system パッケージを揃える
- `tailscale` や `code` のようなサードパーティのパッケージを扱う

補足:

- manifest が満たされていれば `apt-get update` をスキップする
- サードパーティのパッケージは apt リポジトリ追加済みであることを前提にする

### 1.5. Default shell

管理対象:

- [run_onchange_12_shell.sh.tmpl](../run_onchange_12_shell.sh.tmpl)

役割:

- `zsh` を login shell に設定する

補足:

- `zsh` は Core apt でインストールされるため、shell 設定は Core apt の後に実行する
- すでに login shell が `zsh` の時は何もしない
- shell 変更後はログアウトして入り直す

### 2. `mise` bootstrap

管理対象:

- [run_onchange_15_mise_install.sh.tmpl](../run_onchange_15_mise_install.sh.tmpl)

役割:

- `mise` 本体を `~/.local/bin/mise` に bootstrap する
- 既存の `mise` があれば共有 installer で上書き更新する

補足:

- `mise install` は引き続き手動実行
- `git-delta` は apt ではなく [private_dot_config/mise/config.toml](../private_dot_config/mise/config.toml) の `github:dandavison/delta` として `mise install` でインストールする
- Node.js LTS と Codex / Claude Code も [private_dot_config/mise/config.toml](../private_dot_config/mise/config.toml) から `mise install` でインストールする
- `dot_zprofile` が `~/.local/bin` を `PATH` に入れる

### 3. GUI apt と flatpak

管理対象:

- [run_onchange_20_ubuntu_gui.sh.tmpl](../run_onchange_20_ubuntu_gui.sh.tmpl)
- [packages/ubuntu/apt/gui.txt](../packages/ubuntu/apt/gui.txt)
- [packages/ubuntu/flatpak/core.txt](../packages/ubuntu/flatpak/core.txt)
- [packages/ubuntu/flatpak/kicad.txt](../packages/ubuntu/flatpak/kicad.txt)

役割:

- `flatpak` など GUI 基盤を揃える
- `features.kicad = true` の時だけ KiCad をインストールする

補足:

- apt と flatpak の両方が満たされていれば、update / インストールをスキップする
- flatpak manifest は `<app-id> [supported-flatpak-arch...]` 形式を許す
- Apple Silicon 上の Ubuntu など `aarch64` 環境では、Flathub が `x86_64` だけ提供している app を skip する
- `com.google.Chrome` と `com.axosoft.GitKraken` は `x86_64` のみ。`aarch64` では `app.zen_browser.zen` を使う
- flatpak app のインストールに失敗しても `chezmoi apply` 全体は止めず、失敗した app を警告として出す

### 4. snap パッケージ

管理対象:

- [run_onchange_25_ubuntu_snap.sh.tmpl](../run_onchange_25_ubuntu_snap.sh.tmpl)
- [packages/ubuntu/snap/core.txt](../packages/ubuntu/snap/core.txt)

役割:

- apt リポジトリ追加不要でインストールできるツールを snap で管理する
- Ubuntu apt にない `zellij` をインストールする

補足:

- インストール済みであれば再インストールをスキップする
- `--classic` confinement が必要なパッケージは自動的にフォールバックする

### 4.5. フォント

管理対象:

- [run_onchange_26_ubuntu_fonts.sh.tmpl](../run_onchange_26_ubuntu_fonts.sh.tmpl)
- [packages/ubuntu/apt/fonts.txt](../packages/ubuntu/apt/fonts.txt)

役割:

- Ghostty の設定が要求するフォントファミリを Ubuntu 側でも揃える
- `BIZ UDGothic` を apt (`fonts-morisawa-bizud-gothic`) でインストールする
- `JetBrainsMono Nerd Font Mono` を Nerd Fonts の upstream release から `~/.local/share/fonts` にインストールする

補足:

- apt の `fonts-jetbrains-mono` は Nerd Font パッチ版ではなく、ファミリ名が `JetBrains Mono` になるため使わない
- Nerd Fonts の archive はバージョン固定 + SHA-256 検証でインストールし、`.installed-version` を見て再ダウンロードを避ける
- バージョンを上げるときは release の `SHA-256.txt` からチェックサムも一緒に更新する
- フォントをインストールした時だけ `fc-cache -f` を走らせる
- 最後に `fc-list` で Ghostty が要求するファミリ名が解決できるかを検証し、駄目なら警告を出す
  （Ghostty は解決できない `font-family` を黙って捨てて次の候補にフォールバックするため、
  パッケージ名とファミリ名の取り違えに気付きにくい）

### 5. Input stack

管理対象:

- [run_onchange_30_ubuntu_input.sh.tmpl](../run_onchange_30_ubuntu_input.sh.tmpl)
- [run_40_ubuntu_gnome_input.sh.tmpl](../run_40_ubuntu_gnome_input.sh.tmpl)
- [packages/ubuntu/apt/input.txt](../packages/ubuntu/apt/input.txt)

役割:

- `fcitx5`
- `fcitx5-mozc`
- `fcitx5-config-qt`
- Toshy のインストール / 状態管理
- xremap GNOME extension の有効化

補足:

- input パッケージがインストールされていれば `apt-get update` をスキップする
- Toshy は `TOSHY_REF` を見て状態を管理する
- 既存のインストールが desired ref を満たしていれば再インストールしない
- GNOME extension の有効化は `run_*` に分け、GUI セッションがある時に再試行できるようにしている

## 配置される設定ファイル

- [config.tmpl](../private_dot_config/ghostty/config.tmpl) (Ghostty。macOS と共通で、keybind だけ OS 分岐する)
- [dot_xinputrc](../dot_xinputrc)
- [private_profile](../private_dot_config/private_fcitx5/private_profile)
- [private_config](../private_dot_config/private_fcitx5/private_config)
- [org.fcitx.Fcitx5.desktop](../private_dot_config/autostart/org.fcitx.Fcitx5.desktop)
- [toshy_config.py](../private_dot_config/toshy/toshy_config.py)
- [extension.js](../private_dot_local/private_share/gnome-shell/extensions/xremap@k0kubun.com/extension.js)

## 機能フラグ

マシンローカルな機能フラグ:

`~/.config/chezmoi/chezmoi.toml`

```toml
[data.features]
ros2 = false
kicad = false
embedded = false
```

### `kicad`

- Ubuntu 任意
- `true` の時、[packages/ubuntu/flatpak/kicad.txt](../packages/ubuntu/flatpak/kicad.txt) から KiCad をインストールする

### `ros2`

- Ubuntu 任意
- 通常の `run_onchange` manifest ではインストールしない
- 生成される shell config で ROS-aware な挙動を有効にする
- ROS 2 のインストール自体は公式手順に従う

公式ドキュメント:

- ROS 2 Jazzy overview: https://docs.ros.org/en/jazzy/Installation.html
- Ubuntu deb install: https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html

推奨パッケージ:

- `ros-jazzy-desktop`
- `ros-jazzy-ros-base`

重要:

- `features.ros2 = true` だけでは ROS 2 はインストールされない
- `/opt/ros/*/setup.zsh` が存在する時だけ shell 側で有効化される

### `embedded`

- Ubuntu 任意
- `dot_zshrc.tmpl` 内では `embeddedEnabled` として扱われる
- `true` の時、`~/.local/xPacks/@xpack-dev-tools/arm-none-eabi-gcc/${ARM_NONE_EABI_VERSION}/.content/bin` と STM32CubeProgrammer の PATH を追加する
- toolchain と STM32CubeProgrammer 自体はインストールしない
- `arm-none-eabi-gcc` のバージョンは machine-local data の `[data.embedded] armNoneEabiVersion` で切り替える

## サードパーティのパッケージ

管理対象:

- [packages/ubuntu/apt_thirdparty/core.txt](../packages/ubuntu/apt_thirdparty/core.txt)

現在の対象:

- `code`
- `gh`

公式インストールページ:

- VS Code: https://code.visualstudio.com/download
- GitHub CLI: https://github.com/cli/cli/blob/trunk/docs/install_linux.md
- Tailscale: https://tailscale.com/docs/install/linux （install.sh で手動）
- Zed: https://zed.dev/docs/installation

Zed は今のところ Ubuntu では手動後処理扱いです。

## apply 後の手動手順

```mermaid
sequenceDiagram
    participant U as User
    participant C as chezmoi
    participant M as mise
    participant R as ROS 2
    participant G as GNOME

    U->>C: chezmoi apply
    C-->>U: Ubuntu スクリプト完了 (mise 本体を含む)
    U->>M: mise install
    U->>R: 必要なら公式手順で ROS 2 インストール
    U->>G: 必要ならログインし直し / apply 再実行
```

手順:

1. login shell が変わった場合はログアウトして入り直す
2. `mise install` を実行する
   `mise` コマンド自体は `chezmoi apply` でインストールされるので、ここでは runtime だけを揃える
3. `features.ros2 = true` の場合は公式 ROS 2 手順を実行する
4. xremap extension が有効になっていなければ、GNOME セッションを再起動して `chezmoi apply` を再実行する

## 確認項目

基本確認:

- `echo "$SHELL"`
- `command -v zellij`
- `command -v mise`
- `command -v node`
- `command -v npm`
- `command -v codex`
- `command -v claude`
- `command -v fcitx5`
- `test -f ~/.config/toshy/toshy_config.py`
- `gsettings get org.gnome.shell enabled-extensions`

任意確認:

- `flatpak list | grep org.kicad.KiCad`
- `flatpak list | grep com.google.Chrome` (`x86_64` のみ)
- `ros2 --help`
