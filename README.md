# Vite React Template

React アプリケーションを素早く立ち上げるための、再利用可能なプロジェクトテンプレートです。

必要最小限の構成を保ちつつ、開発・テスト・静的解析・フォーマット・ビルドに必要なツールをあらかじめ設定しています。このリポジトリから新しいプロジェクトを作成し、用途に応じてライブラリやディレクトリを追加していくことを想定しています。

## 主な構成

- React 19
- TypeScript
- [Vite+](https://viteplus.dev/)（Vite / Vitest / Oxlint / Oxfmt を `vp` コマンドに統合したツールチェーン）
- React Compiler
- Happy DOM（テスト環境）
- destyle.css
- mise による Node.js / pnpm のバージョン管理

ビルド・テスト・Lint・フォーマットの設定は `vite.config.ts` に集約しています（`test` / `lint` / `fmt` ブロック）。

ルーティング、状態管理、UI ライブラリなどは含めていません。派生プロジェクトの要件に合わせて選択してください。

## 新しいプロジェクトを始める

GitHub でこのリポジトリの **Use this template** から、派生先となる新しいリポジトリを作成します。その後、作成した新しいリポジトリをローカルにクローンしてください。

クローン時に設定される `origin` は新しいリポジトリを指すため、元のテンプレートからリモートを付け替える必要はありません。

### 1. プロジェクト情報を変更する

`package.json` の `name` と `index.html` の `<title>` を、作成したプロジェクトに合わせて変更します。サイトの表示言語が英語以外の場合は、`index.html` の `<html lang="en">` も適切な言語へ変更してください。

`public/favicon.svg` をプロジェクトのファビコンに差し替え、この README もプロジェクト固有の内容へ書き換えます。

### 2. 開発環境を準備する

[mise](https://mise.jdx.dev/) を利用する場合は、プロジェクトで使用する Node.js と pnpm をまとめてインストールできます。

```sh
mise install
```

mise を利用しない場合は、`mise.toml` に記載されたバージョンの Node.js と pnpm を用意してください。

### 3. 依存関係をインストールする

```sh
pnpm install
```

### 4. 開発サーバーを起動する

```sh
pnpm dev
```

ターミナルに表示された URL をブラウザで開いてください。

## 依存パッケージの管理

依存パッケージのバージョンは、すべて `pnpm-workspace.yaml` の [catalog](https://pnpm.io/catalogs) で管理しています。`package.json` には `"catalog:"` とだけ記載し、実際のバージョンは catalog 側に書きます。

パッケージの追加には `vp add` を使います。`catalogMode: strict` を設定しているため、追加するだけで catalog に登録されます。

```sh
vp add <package>
vp add -D <package>
```

Vite+ のグローバル CLI をインストールしていない場合は、`pnpm exec vp add <package>` のようにプロジェクトの `vp` を実行してください。

バージョンを上げるときは `pnpm-workspace.yaml` の catalog を書き換えてから `vp install` を実行します。catalog の範囲外のバージョンを直接指定して追加しようとするとエラーになります。不要になったパッケージを `vp remove` すると、catalog のエントリも自動で削除されます（`cleanupUnusedCatalogs: true`）。

## 主なコマンド

| コマンド            | 内容                                                       |
| ------------------- | ---------------------------------------------------------- |
| `pnpm dev`          | 開発サーバーを起動（`vp dev`）                             |
| `pnpm build`        | 本番ビルド（`vp build`）                                   |
| `pnpm preview`      | ビルド結果をプレビュー（`vp preview`）                     |
| `pnpm check`        | フォーマット・Lint・型チェックをまとめて実行（`vp check`） |
| `pnpm lint`         | Lint（`vp lint`）                                          |
| `pnpm format`       | フォーマット（`vp fmt`）                                   |
| `pnpm format:check` | フォーマットのチェックのみ（`vp fmt --check`）             |
| `pnpm test`         | テストを実行（`vp test run`）                              |
| `pnpm typecheck`    | TypeScript の型チェック（`tsc -b`）                        |

`vp` はプロジェクトの `vite-plus` パッケージに含まれているため、上記のコマンドは追加のインストールなしで動作します。[Vite+ のグローバル CLI](https://viteplus.dev/guide/) をインストールしている場合は、`vp check` や `vp test` のように直接実行することもできます。
