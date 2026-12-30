# 一撃極 ICHIGEKI — 更新情報

Premiere Pro 用プラグイン「一撃極」のパネルが、**最新版があるかどうかだけ**を見に来るための置き場所です。

- 本体（購入・ダウンロード）: https://yas-tools.booth.pm/items/8705448
- パネルが読むファイル: [`version.json`](version.json)
- 単体版「音量調整」（yas-tools｜音量調整）のパネルが読むファイル: [`volume.json`](volume.json)（配布ページ https://yas-tools.booth.pm/items/8920310 ・形は version.json と同じ）
- 「PinTop」（ウィンドウを振って最前面に固定するアプリ）が読むファイル: [`pintop.json`](pintop.json)（Mac 版 https://yas-tools.booth.pm/items/8896405 ・Windows 版 https://yas-tools.booth.pm/items/8901258 ・形は version.json と同じ。Mac 版は 1.0.2 から読む／Windows 版はまだ読まない）
- 「チェックマン」（yas-tools｜チェックマン・無料版）のパネルが読むファイル: [`checkman.json`](checkman.json)（配布ページ https://yas-tools.booth.pm/items/8978840 ・形は version.json と同じ）
- 「Mr.Voice」（キーを押して話すと日本語が入る音声入力アプリ）が読むファイル: [`mrvoice.json`](mrvoice.json)（配布ページ https://yas-tools.booth.pm/items/9221723 ・Windows 版と Mac 版で1つの商品・形は version.json と同じ。2.0.2 から読む＝2.0.0・2.0.1 は読まない）
- 「構成一撃」（Premiere の拡張機能と Claude のプラグイン）が読むファイル: [`kousei.json`](kousei.json)（配布ページ https://yas-tools.booth.pm/items/9063806 ・形は version.json と同じ。パネルと、Claude が作業を始めるとき（`rules.mjs show`）の両方が読む）

## version.json の見かた

| 鍵 | 意味 |
|---|---|
| `latest` | 最新版の番号。**OS別が無いときに使われます**（下記） |
| `mac` / `win` | **OSごとの最新版。**あればこちらが優先されます |
| `url` | 「開く」で案内する配布ページ |
| `notes` | 一言の説明（空でもよい）。ポップアップに出ます。🔴 **`mac`・`win` は約100字、`fcp` は 220 字まで**（下記） |

🔴 **mac版とwin版は別々に出るので、OSごとに分けています。**
共通の `latest` だけにすると、Windows版がまだ 1.0.1 のときに
Windowsの人へ「1.0.2 があります」と案内してしまい、**落とせない版を教えることになります。**
`url` と `notes` も OS別に上書きできます。

🔴 **`notes` は短く。前の版の話を積み上げない**（2026-12-30）。Premiere 版 1.5.20 まで・Final Cut 版 1.0.11 までのお知らせの窓は中を送れないので、
長いと題名・「配布ページを開く」・「閉じる」がパネルの外に出て押せません（約1,900字のときは、初めの大きさ 400×860 でも3つとも見えなかった）。
103字なら 400×600・340×600 のパネルでも全部見えます。くわしい中身は配布ページの一番上に書きます。

## 新しい版を出したときの手順

1. BOOTH に新しい ZXP を上げる
2. **このファイルの、上げたOSの `latest` を書き換える**（`notes` も要れば1行）
   - mac版だけ出したなら `mac.latest` だけ
   - 両方出したなら `mac.latest` と `win.latest` の両方（`latest` も揃えておくと安全）
3. 以上。パネルは次の起動時に気づきます

⚠️ `latest` を先に上げるとダウンロードできない版を案内することになるので、**BOOTHが先**。
⚠️ 反映まで**数分**かかります（GitHubのキャッシュ）。すぐ出なくても正常です。

## 集めているもの

**ありません。**パネルはこのファイルを取りに来るだけで、こちらへ何も送りません。
（GitHub 側に通常のアクセスログが残るだけです。）
