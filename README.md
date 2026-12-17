# Marpカスタマイズ用リポジトリ

このリポジトリは、MarpでJetBrains IDEのカラーテーマ (Darcula)を使うためのカスタムテーマと、それを使いやすくするスクリプトを設置したリポジトリです。

## セットアップ

1. 下記コマンドを実行

    ```bash
    npm ci
    ```

2. binにPATHを通す
3. mymarpに実行権限を付与

## 使い方

- mdファイルにカスタムテーマを指定
  - `gaia-darcula`: Darculaの配色を使った暗いテーマ

    ```markdown
    ---
    marp: true
    theme: gaia-darcula
    class: invert
    ---
    ```

  - `simple-white`: 白地に黒字のシンプルなテーマ

    ```markdown
    ---
    marp: true
    theme: simple-white
    ---
    ```

    - `<!-- _class: cover -->`: 表紙 (題名を縦中央、日付・会の名前・名前を下に置く)
    - `<!-- _class: lead -->`: 中央寄せの1枚 (`#` は太字の見出し、段落は大きめの細字)
    - `<section class="toc">` 内の `<span class="current">`: 目次で今の項目だけ濃く表示

- 変換したいmdファイルがあるディレクトリ上でmymarpコマンドを実行する事でスライドを生成できます
- コマンドを実行したディレクトリ上にある全てのmdファイルが変換されます
- mdファイルを変更するたびに再ビルドされます

### PDF出力

```bash
mymarp
```

or

```bash
mymarp pdf
```

### HTML出力

```bash
mymarp html
```
