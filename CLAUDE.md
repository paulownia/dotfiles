# dotfiles

## Overview

macOS向けの個人dotfilesリポジトリ。Linuxでも使用可能。

## 前提

`~/.dotfiles` にクローンされている想定

## セットアップ

`README.md` を参照。

## 対応OS

macOS/Linux。

コマンドやzsh関数にmacOS固有の機能を使用するスクリプトがある。これらをLinuxで実行した場合はエラーメッセージを出して終了する方針。


## ディレクトリ構成

- `CLAUDE.md` — Claude Code向け指示
- `AGENTS.md` — Codex向け指示（CLAUDE.mdのシンボリックリンク）
- `README.md` — リポジトリの概要と使用方法
- `README.nvim.md` — Neovim設定の詳細
- `README.claude.md` — Claude Code設定の詳細と方針
- `setup.sh` — 初期セットアップスクリプト。シンボリックリンクの作成や必要なディレクトリの作成を行う。繰り返し実行可能。
- `dots/` — ホームディレクトリにリンクされるドットファイル群（`dots/zshrc` → `~/.zshrc` 等）
  - `*.example` はリンクせず、拡張子を除いた名前でホームディレクトリにコピーされる（マシン固有設定の雛形）
- `claude/` — `~/.claude/` 以下にファイル毎にリンクされるClaude Code設定（CLAUDE.md）
- `config/` — `~/.config/` 以下にリンクされるXDG設定（nvim, yamllint）
- `bin/` — PATHに追加されるユーティリティスクリプト群。.zprofileで`~/.dotfiles/bin/` がPATHに追加される。
- `share/` — リンクせず、各種設定ファイルから `~/.dotfiles/share/...` のパスで直接参照される、またはXDG設定ファイルの雛形として使用されるファイル群
  - `share/zsh/` — Zsh autoload関数、補完定義。.zshrcで fpath に追加される
  - `share/git/` — gitのglobal設定。
    - `share/git/config` — setup.shで `include.path` に追加される
    - `share/git/ignore` — setup.sh で `~/.config/git/ignore` にコピー（存在していない場合）
  - `share/claude/` — Claude Code設定。`settings.json` は `bin/claude` が `--settings` で読み込む（`~/.claude/settings.json` はClaude Codeに書き換えられるためリンクしない）
    
- `~/.config/git/config` はリンクでなく、`~/.gitconfig` を移動して作成される（このリポジトリの管理外ファイル）

### 前提コマンド類

bin、share/zsh以下のツール・関数は次のコマンドの存在が前提となる。インストールされていない場合はエラーメッセージを出して終了する方針

- git
- jq
- fzf
- nvim

