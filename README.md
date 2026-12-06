# Action Text サンプルアプリ

[![CI ステータス](https://github.com/maangie/action_text_sample/actions/workflows/ci.yml/badge.svg)](https://github.com/maangie/action_text_sample/actions/workflows/ci.yml)

Rails の [Action Text](https://guides.rubyonrails.org/action_text_overview.html) を試すための小さなアプリです。
`Message` モデルに `has_rich_text :content` を設定しており、Trix エディタでリッチテキスト（太字・リンク・箇条書き・画像の貼り付けなど）を書いて保存できます。

## できること

- メッセージの一覧・詳細・新規作成・編集・削除（`/messages`。トップページも一覧）
- Trix エディタによる本文の入力。貼り付けた画像は Active Storage に保存される
- 一覧と詳細の JSON 出力（`/messages.json`、`/messages/:id.json`）

## 技術スタック

| 項目 | 内容 |
| --- | --- |
| Ruby | 4.0.10（`.ruby-version`） |
| Rails | 8.1.4.1 |
| データベース | SQLite3 |
| リッチテキスト | Action Text、Trix |
| 画像の保存 | Active Storage（開発環境ではローカルディスク）、image_processing |
| CSS | Tailwind CSS（`tailwindcss-rails`） |
| JavaScript | importmap-rails、Turbo、Stimulus |
| アセット配信 | Propshaft |
| Web サーバー | Puma |

バージョンの正確な値は `.ruby-version` と `Gemfile.lock` を参照してください。

## セットアップ

Ruby 4.0.10 を用意してから、次を実行します。

```bash
git clone https://github.com/maangie/action_text_sample.git
cd action_text_sample
bundle install
bin/rails db:prepare
bin/dev
```

`bin/dev` は `Procfile.dev` に従って、Rails サーバーと Tailwind CSS の監視プロセスを同時に起動します。
起動したらブラウザで <http://localhost:3000> を開いてください。

## テスト

```bash
bin/rails test          # モデルとコントローラーのテスト
bin/rails test:system   # システムテスト
```

システムテストは `rack_test` ドライバで動くため、ブラウザは要りません。

## CI

GitHub Actions（`.github/workflows/ci.yml`）で、`main` への push と `main` 向けの pull request のたびに
`bin/rails db:prepare` と `bin/rails test` を実行します。
このほか GitHub の CodeQL によるコード解析と、Dependabot による依存関係の脆弱性チェックが動いています。

## ディレクトリ

| パス | 内容 |
| --- | --- |
| `app/models/message.rb` | `has_rich_text :content` を持つモデル |
| `app/controllers/messages_controller.rb` | メッセージの CRUD |
| `app/views/messages/` | 画面（`_form.html.erb` で `rich_text_area` を使う）と JSON |
| `docs/` | 作業メモ（Ruby のバージョンアップ手順など） |
