<img src="icon-192.png" width="72" alt="">

# 次講座未設定チェック

**▶ 開く：https://selo-git.github.io/jikouza-misettei/**

教室システムの「次講座未設定者一覧」と、その日の予約一覧（「教室予約一覧表」または「受講生予約一覧」）を読み込んで、**その日に来る・次講座が未設定の受講生**を朝・昼・晩に分けて表示する Web アプリです。

「次講座管理」の「🗒 次講座未設定」ページを、単体で使えるように切り出したものです。受講生マスタや講座の登録データがなくても、2つのファイルだけで動きます。

## 画面

| 1. 2つのファイルを読み込む | 3. 済んだらチェック |
|---|---|
| ![読み込み](img/step1-upload.webp) | ![チェック](img/step3-check.webp) |

![時間帯ごとの表示](img/step2-view.webp)

使い方はアプリ右上の「❓ 使い方」に、画像つきで載っています。

## できること

- 2つの .xlsx をまとめて読み込み（どちらのファイルかは中身を見て自動で振り分け）
- 予約一覧に載っている人だけに絞り込み／全員表示の切り替え
- 朝（〜13:00）・昼（13:00〜17:00）・晩（17:00〜）に分けて表示（区切りの時刻は変更可）
- 「聞いた」「入力（電子カルテに記録）」「取り置き（テキスト）」の3つのチェック（ページを開いている間だけ。印刷・Excel出力にも反映）
- A4 1枚に収まるように文字の大きさを合わせて印刷（時間帯ごと／1枚にまとめる、縦／横）
- Excel に出力

## 個人情報について

読み込んだファイルは**ブラウザの中だけで処理**し、サーバーへの送信も、ブラウザ（localStorage など）への保存もしません。ページを閉じる・開き直すと、読み込んだ内容とチェックは消えます。ブラウザに残るのは、朝・昼・晩の区切りの時刻と印刷の向きといった表示設定だけです。

このリポジトリには受講生のデータを**入れないでください**（`.gitignore` で .xlsx 類は除外しています）。

## アイコン

Gemini で生成した絵柄を加工したもの。`favicon.ico` / `favicon-32.png`（タブ用。小さくても読めるよう余白を詰めたもの）、`apple-touch-icon.png`（iPhone のホーム画面用）、`icon-192.png` / `icon-512.png` / `icon-maskable-512.png`（`manifest.webmanifest` 用）、`img/logo-96.png`（画面左上のロゴ）、`img/og.png`（リンクを共有したときのプレビュー画像）。

## 公開方法（GitHub Pages）

1. GitHub で新しいリポジトリを作成（例：`jikouza-misettei`）
2. このフォルダを push

   ```bash
   git remote add origin https://github.com/<ユーザー名>/jikouza-misettei.git
   git push -u origin main
   ```

3. リポジトリの **Settings → Pages** で、Source を「Deploy from a branch」、Branch を `main` / `/ (root)` にして Save
4. 1〜2分後に `https://<ユーザー名>.github.io/jikouza-misettei/` で開けます

## 使っているもの

- [xlsx-js-style](https://github.com/gitbrent/xlsx-js-style)（CDN: jsDelivr）… Excel の読み書き
- Noto Sans JP（Google Fonts）

ビルドは不要です。`index.html` 1枚で動きます（ローカルでダブルクリックして開いても使えます）。
