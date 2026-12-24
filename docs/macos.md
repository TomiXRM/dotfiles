# macOS メモ

macOS 用の設定ファイルとスクリプトはリポジトリにあり、2026年3月時点で主要フローの実機検証を進めています。

## 想定している挙動

- `brew` は事前インストール済みを前提にする
- formula と cask の一覧は [dot_Brewfile.tmpl](../dot_Brewfile.tmpl) に書き、`~/.Brewfile` として配置する
- [run_onchange_10_macos_brew.sh.tmpl](../run_onchange_10_macos_brew.sh.tmpl) が Brewfile の変更時に `brew bundle install --global --no-upgrade` を実行する。手で反映するときも同じコマンドを使う
- [run_onchange_15_mise_install.sh.tmpl](../run_onchange_15_mise_install.sh.tmpl) が `mise` を `~/.local/bin/mise` に bootstrap する
- `git-delta` は Homebrew ではなく [private_dot_config/mise/config.toml](../private_dot_config/mise/config.toml) の `github:dandavison/delta` として `mise install` でインストールする
- Node.js LTS と Codex / Claude Code も [private_dot_config/mise/config.toml](../private_dot_config/mise/config.toml) から `mise install` でインストールする
- `features.kicad = true` の時だけ Brewfile に `kicad` の cask を加える
- `features.ros2` は macOS では無視する
- `features.embedded = true` の時、xPack の `arm-none-eabi-gcc` と STM32CubeProgrammer の PATH を shell に追加する
- `arm-none-eabi-gcc` のバージョンは machine-local data の `[data.embedded] armNoneEabiVersion` で切り替える
- Ghostty の設定は macOS / Linux 共通で `~/.config/ghostty/config` に配置し、keybind だけ OS 分岐する

## Ghostty 用フォント方針

- Ghostty の設定では `JetBrainsMono Nerd Font Mono` と `BIZ UDGothic` を使う
- 指定するのは cask 名ではなく**フォントファミリ名**である点に注意する。
  cask `font-jetbrains-mono-nerd-font` が供給するファミリ名は `JetBrains Mono` ではなく
  `JetBrainsMono Nerd Font Mono` で、取り違えると Ghostty は解決できない `font-family` を
  黙って捨て、次の候補 (`BIZ UDGothic`) が英数字まで担当してしまう
- 確認は `ghostty +list-fonts` と `ghostty +show-face --string="Hello 日本語"` で行う
- 再現性のため、macOS では [dot_Brewfile.tmpl](../dot_Brewfile.tmpl) のフォント cask をインストールする
- 現在の対象:
  - `font-jetbrains-mono-nerd-font`
  - `font-biz-udgothic`
- フォントは、`chezmoi apply` が実行する `brew bundle` でインストールする
- Ubuntu 側は同じ2ファミリを [run_onchange_26_ubuntu_fonts.sh.tmpl](../run_onchange_26_ubuntu_fonts.sh.tmpl) で揃える
  (詳細は [docs/ubuntu.md](ubuntu.md) の「4.5. フォント」)

## 実機検証でわかったこと

- `brew install --cask` を複数 app に一括で投げると、Homebrew 管理外の既存 `.app` が `/Applications` にあるだけでスクリプト全体が失敗する
  - 例: `visual-studio-code` がすでに `/Applications/Visual Studio Code.app` として存在すると、他の cask まで巻き込んで `chezmoi apply` が落ちる
- `--adopt` は app ごとの差分で失敗しうる
  - 例: `zed` は既存 `Zed.app` に対する adopt 中に app bundle 内の `xattr` 更新で失敗した
  - `zed` では `/opt/homebrew/bin/zed` のような既存 binary artifact でもインストールが失敗する
- `font-biz-udgothic` では `~/Library/Fonts` に既存 font artifact があるだけでインストールが失敗する
- 以前は自作スクリプトが artifact の衝突を調べて skip していた。今は `brew bundle` に任せる。1件ずつインストールして失敗しても残りを続けるので、衝突した cask だけが失敗として表示され、apply は止めない
- 既存 artifact を Homebrew で管理したい場合は、その app / font / binary を整理してから `chezmoi apply` を再実行する
