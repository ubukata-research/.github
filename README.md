# `ubukata-research/.github` Organization Setup Guide

このリポジトリを GitHub 上に **Public リポジトリ名 `.github`** として作成・push すると、`https://github.com/ubukata-research` のトップページに `profile/README.md` が自動表示されます。

## GitHub Web UI（Organization Settings）の推奨設定チェックリスト

1. **Profile 設定**（Settings → Profile）
   - **Display name**: `Ubukata Research`
   - **Description**: `Independent research in combinatorics, equivariant algebra, theoretical CS, statistics, and formal models of concept formation.`
   - **Location**: `Kawasaki, Japan`
   - **Email**: `touya18.u@gmail.com`
2. **デフォルト権限＆匿名保護**（Settings → Member privileges）
   - Base permissions: `Read`（または単独運用のため Owner のみ）
   - ダブルブラインド査読対象論文は必ず **Private** で作成し、初回査読中は `.github/profile/README.md` へタイトルを記載しない。
3. **Pinned Repositories（最大6件）**
   - 既投稿または最初の arXiv/Zenodo 公開論文（例：`M01` Lean 4 10,589宣言、`M_A03`、`M_A11`、`M_C07` 等）が Public になり次第、組織トップへピン留めする。
4. **Zenodo 連携**（https://zenodo.org/account/settings/github/）
   - GitHub アカウントで Zenodo にサインインし、`ubukata-research` 組織へのアクセスを許可。
   - Public 化したリポジトリごとに Zenodo のトグルを ON → GitHub で Release (`v1.0.0`) を作成すると、公式 DOI が自動発行される。
5. **公開手順（初回コマンド例）**
   ```powershell
   gh repo create ubukata-research/.github --public --description "Organization profile for Ubukata Research"
   cd h:\papers\github_staging\ubukata-research\.github
   git init -b main
   git add .
   git -c user.name="Touya Ubukata" -c user.email="touya18.u@gmail.com" commit -m "Initialize Ubukata Research organization profile"
   git remote add origin https://github.com/ubukata-research/.github.git
   git push -u origin main
   ```
