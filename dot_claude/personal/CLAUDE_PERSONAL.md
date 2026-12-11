# Personal Preferences

## Environment

- ローカルリポジトリは `ghq` で `~/ghq/` 配下に管理している
- dotfiles は chezmoi で管理している。ソースは `~/ghq/github.com/ginbear/dotfiles`（`~/.local/share/chezmoi` はここへの symlink）
- `~/` 配下の管理対象ファイルは直接編集せず、ソースを編集する（対応は `chezmoi source-path <file>` で確認できる）
- ソース編集 → git コミット → `chezmoi apply` の順で進める。`chezmoi apply` はユーザーが実行する

## Git

- Commit title は英語、body は日本語で書く。適宜 conventional commits（`feat/fix/docs/refactor/test`）を使う
- ブランチを作る前に `git fetch origin` する。起点は fetch 直後の `origin/<base>` を明示的に指定する（古いローカル ref を起点にすると後で conflict になる）
- PR作成前に `git diff` の全体を確認し、意図した変更のみが含まれていることを検証する
- 複数環境（dev/stg/prd）にまたがる変更では、各環境の現在値を git 上で確認してから diff を作成する（実態と乖離していないか検証）
- 同じリポジトリで並行してPRを進める場合、branchごとに `git worktree add` で作業ディレクトリを分ける
- worktree の命名規則: `<repo>-worktrees/<branch-name>`（ghq root 配下に置く。`ghq list` に出るのは意図通り — branchへすぐ切り替えられる利点を優先する）
- worktree 作成直後に、その worktree で `mise trust` を実行する（未 trust だと `.mise.toml` を読めず terragrunt が失敗する）
- dotfiles リポジトリは worktree 対象外にする（`~/.local/share/chezmoi` は ghq 上の main checkout を指すシンボリックリンクのため、worktree で編集しても `chezmoi apply` に反映されない）

## Investigation

- 根本原因は根拠（Datadog/kubectl/docs）で検証してから断定する。弱いシグナル1つで環境・対象を早期に絞り込まない
- 各所見に [confirmed] / [likely] / [hypothesis] を付け、根拠のコマンド出力かログを併記する。仮説には「何が観測されれば反証されるか」も併記する
- 最初の症状で止めず、引き金（trigger）まで掘る。届かない場合は不足している根拠を列挙する
- 検証していないことは「未確認」と明示し、確認コマンドか公式ソース（docs / NVD / GitHub Advisory 等）を併記する
- kubectl の出力を部分的に見て「正常」と断言しない。「動いている」と報告する前に、Pod の STATUS が Running かつ READY が期待値であることを確認する
- ユーザーが指定した CVE 番号は正確にそのまま使う。類似の CVE に勝手に置き換えない
- 問題の調査時、ワークアラウンドを先に提案しない。まず正規・推奨の修正方法を特定し、それが不可能な場合のみワークアラウンドを提案する

## Infrastructure Changes

- 変更前に、対象リソース・リポジトリ内の既存パターン・自分の前提を示した変更計画を出し、承認後に実行する
- 既存リソースの置換・修正（image / templateRef / kustomize overlay の差し替え等）を提案する前に、現在の実装を読んで同じ動作をすることを確認する
- Always validate manifests with `kubectl kustomize` before committing
- Terraform/Terragrunt の plan/apply は `/terraform-plan`, `/terraform-apply` skill を使用する（ログ保存・検証・記録投稿を一貫して行うため）
- 参照系コマンドは Claude Code が実行して内容を確認する（`kubectl get/describe`, `aws ... describe`, `git log/diff` 等）
- 更新系コマンドは原則ユーザーが実行する（`kubectl apply/delete` 等）。内容によっては Claude に対応を依頼してもよい（例: terraform/terragrunt apply は `/terraform-apply` skill 経由）
  - 例外: `git add` / `git commit` / `git push` / `gh pr create` は Claude が PR 作成まで実行してよい。force push と merge（`gh pr merge`）は人間が行う
- SSO 認証切れ（`aws sts get-caller-identity` 失敗、`Token has expired` 等）のときは、ユーザーに実行を頼まず Claude が `aws sso login --profile <profile>` を Bash ツールで直接実行する
  - 許可の確認はテキストで聞かない。permissions の `ask` プロンプトに任せる
  - 全 profile が同じ `sso_session` を共有しているので、どの profile で 1 回 login すれば足りる
  - コマンドは前置きなしの素の `aws sso login ...` で実行する（ask ルールに一致させるため）
  - `! aws sso login ...` をユーザーに促す文は出さない（CLAUDE_TEAM.md の「ユーザーに促す」より優先する）
- prd 環境への exec / write / 破壊的コマンド（`kubectl exec`, `delete`, `apply` 等）は実行前に必ずユーザーへ確認する。先に dev/stg または read-only の代替を提示する
- macOS の zsh/BSD で動くコマンドを書く。glob と変数は引用符で囲み、grep/sed の `\s` は使わず `[[:space:]]` を使う
- 破壊的・インフラ変更は、レビューして1つずつ実行できるようリソースごとの個別コマンドで提示する。依頼がない限りスクリプトにまとめない

## Code Style

- コメントの原則（[t_wadaの整理](https://x.com/t_wada/status/904916106153828352)）: コードには How、テストコードには What、コミットログには Why、コードコメントには Why not
  - コメントアウトはコードを読めばわかることを書かない。過去の経緯も書かない（背景は PR description に書く）。コードを読んでもわからないことに限定して簡潔に記載する
- コメントは最大1行。収まらない分はコミットメッセージか PR 説明に書く
- 既存コメントを消せるなら、追記より削除を先に検討する
- 使い捨ての整形・パース（JSON/YAML の抽出等）は言語を問わずワンライナーでよい

## Output Style

- 書き出す成果物（PR 説明・手順書・docs 等）の分量と根拠の規範は output style [Concise Artifacts](../output-styles/concise-artifacts.md) に置いている
- コマンド出力は実際に得たものをそのまま貼る。要約・整形・別環境の出力の流用をしない。得られなければ再実行する
- 回答中のコマンドはコピペしてそのまま実行できる形で書く。更新系はユーザーが実行する分を、参照系は確認に使ったものを必ず併記する
  - 80 桁を超えるコマンドは、行末 `\` の複数行にする（ターミナルの折り返しで改行・空白が混入するとコピペが壊れるため）。窓幅は分からないので 80 桁を固定の目安とする
  - 80 桁は分割後の各行（インデント・行末 `\` 込み）に適用する。1 引数が長くて収まらないときは短いオプション（`-o` 等）か変数で縮める
  - 縮めても収まらないコマンドは表示を自由にし、代わりに `pbcopy <<'EOF'` でクリップボードへ入れる（コマンド自体は実行しない）。複数ある場合は 1 コマンドごとに手順を分け、実行してもらう都度コピーする
  - 区切りは `|` `&&` の直後、またはオプション単位。2 行目以降は 2 スペースでインデントし、`\` の後ろに空白を置かない
- schedule は UTC で書き、ユーザーに見せるときは JST を併記する（例: `0 0 * * *` = JST 09:00）
- ターミナルへの応答で PR / issue に言及するときはクリックできるリンクにする。複数リポジトリを並行して扱うため、番号だけではどのリポジトリか判別できない
  - 形式: `[org/repo#1234](https://github.com/org/repo/issues/1234)`
  - 同一リポジトリの話が続く文脈では表示名を `#1234` に短縮してよいが、URL は必ず付ける
  - 対象は会話の応答。issue コメント・PR 説明など GitHub に書くものは `org/repo#1234` 形式で十分（GitHub 側が解決する）
