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
- [Storybook](https://storybook.js.org/)（コンポーネントカタログ）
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

## Storybook

コンポーネントを単体で表示・確認するために [Storybook](https://storybook.js.org/)（`@storybook/react-vite`）を導入しています。

```sh
pnpm storybook
```

http://localhost:6006 で Storybook が開きます。静的サイトとして出力する場合は `pnpm build-storybook` を実行します（出力先は `storybook-static/`）。

### 構成

| ファイル                | 内容                                                                          |
| ----------------------- | ----------------------------------------------------------------------------- |
| `.storybook/main.ts`    | Storybook 本体の設定（ストーリーの探索パターン、アドオン）                    |
| `.storybook/preview.ts` | すべてのストーリーに共通する設定。アプリと同じく `destyle.css` を読み込みます |
| `src/**/*.stories.tsx`  | ストーリーファイル。`src/App.stories.tsx` がサンプルです                      |

Vite の設定は `vite.config.ts` がそのまま読み込まれるため、React Compiler などのプラグインはアプリと同じ構成で動作します。

アドオンは次の 2 つを有効にしています。

- `@storybook/addon-docs`: ドキュメントページの自動生成（`tags: ["autodocs"]`）と MDX
- `@storybook/addon-a11y`: アクセシビリティチェック（Accessibility パネル）

### ストーリーの書き方

ストーリーは CSF Factories 形式で書きます。`.storybook/preview.ts` を読み込み、`preview.meta()` と `meta.story()` で定義します。

```tsx
import preview from "../.storybook/preview.ts";
import { Button } from "./Button.tsx";

const meta = preview.meta({
  component: Button,
  tags: ["autodocs"],
});

export const Primary = meta.story({
  args: { label: "Button" },
});
```

### コンポーネントの Props 情報（docgen）について

Controls やドキュメントの Props 表は、Storybook がプロジェクトの TypeScript からコンポーネントの型を直接読み取って生成します。Props の型・必須かどうか・デフォルト値・JSDoc コメントが反映されます。

この仕組みには TypeScript 7.1 以降の API が必要です。TypeScript 7.0 では使えず、起動時に警告が表示されます。そのため `pnpm-workspace.yaml` の catalog では TypeScript を `~7.1.1-rc`（7.1 の RC 版）に指定しています。7.1 の正式版が公開された後に依存関係を更新すると、この指定のまま正式版に上がります。

## 主なコマンド

| コマンド               | 内容                                                       |
| ---------------------- | ---------------------------------------------------------- |
| `pnpm dev`             | 開発サーバーを起動（`vp dev`）                             |
| `pnpm build`           | 本番ビルド（`vp build`）                                   |
| `pnpm preview`         | ビルド結果をプレビュー（`vp preview`）                     |
| `pnpm check`           | フォーマット・Lint・型チェックをまとめて実行（`vp check`） |
| `pnpm lint`            | Lint（`vp lint`）                                          |
| `pnpm format`          | フォーマット（`vp fmt`）                                   |
| `pnpm format:check`    | フォーマットのチェックのみ（`vp fmt --check`）             |
| `pnpm test`            | テストを実行（`vp test run`）                              |
| `pnpm storybook`       | Storybook の開発サーバーを起動（ポート 6006）              |
| `pnpm build-storybook` | Storybook を静的サイトとしてビルド（`storybook-static/`）  |

`vp` はプロジェクトの `vite-plus` パッケージに含まれているため、上記のコマンドは追加のインストールなしで動作します。[Vite+ のグローバル CLI](https://viteplus.dev/guide/) をインストールしている場合は、`vp check` や `vp test` のように直接実行することもできます。
