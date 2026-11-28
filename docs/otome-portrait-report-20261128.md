# 報告書：『Heart Refrain ～あの日の声～』一枚絵の縦画面専用絵（ポートレート版）導入（2026-11-28）

依頼者：ベル（ヴェルダンディ／Muse）、承認：マスター
作業ブランチ：`bell/otome-portrait-20261128`（`origin/main` の a3cd51c から作成）
プルリクエスト：https://github.com/KurokiriChampr/web-game-pilot/pull/32

## 1. 要約

- エンジン（`js/assets.js`）に、背景・一枚絵の任意項目 **`imagePortrait`**（縦画面専用の絵）を追加した。縦向きの画面（`matchMedia("(orientation: portrait)")`）では専用絵を中央固定（`50% 50%`）で表示し、読み込めなければ従来どおり横版＋`positionPortrait` に戻る。表示中に向きが変わると、その向きの絵へクロスフェードで掛け替える。
- 乙女作品のグッド蓮・グッド陽太・トゥルーの縦専用絵 3 枚を WebP（quality 90）で追加し、manifest に `imagePortrait` を登録した（`positionPortrait` はフォールバック用に残した）。
- 公開フォルダ `ano-hi-no-koe/` を build-work の出力で差し替えた（別コミット）。**この差し替えで、これまで公開していなかった改稿第1〜3便の内容も一緒に公開状態になる**（§6-1）。
- 検証はすべて合格。ただし本編 e2e のうち `e2e-p6.js` は**変更前の main でも時々タイムアウトする既存の不安定さ**があり、今回のブランチでも 7 回中 3 回落ちた（§5-2。今回の変更とは無関係と判断した根拠を記載）。

## 2. 変更したファイル

| ファイル | 内容 |
|---|---|
| `js/assets.js` | `imagePortrait` の対応（URL の選択・中央固定・フォールバック・向き変更での掛け替え・先読み） |
| `.claude/skills/novel-work/scripts/build-work.js` | manifest が指すファイルの収集（`manifestFiles`）に `imagePortrait` を追加（`image` と同じ扱いで、無い素材の検出・本作素材の借用の対象にする） |
| `docs/ASSETS.md`、`.claude/skills/novel-work/references/assets.md` | `imagePortrait` の説明を 1 行ずつ追加 |
| `works/ano-hi-no-koe/assets/images/bg/cg_good_ren-portrait.webp` ほか 2 点（新規） | 縦専用絵（下表） |
| `works/ano-hi-no-koe/assets/manifest.json` | `cg_good_ren`・`cg_good_yota`・`cg_true` に `imagePortrait` を追加（3 行） |
| `ano-hi-no-koe/`（公開フォルダ） | build-work の出力で丸ごと差し替え（`README.md` だけ残した） |

変更していないもの：本編（リポジトリ直下）の `js/story.js`・`assets/manifest.json`・素材、`index.html`・`css/`・`js/` のうち `assets.js` 以外、乙女作品の `js/story.js`・`work.js`・`work.css`、`tools/`、版表記 3.0-p4、localStorage の保存キー、保存データの形式。

### 縦専用絵

`ffmpeg -i <in> -c:v libwebp -quality 90 <out>` で変換。

| 元画像（768×1024 PNG） | 置いたファイル | 大きさ | 論理名 |
|---|---|---|---|
| `cgport_ren_b.png` | `cg_good_ren-portrait.webp` | 768×1024・62,302 B | `cg_good_ren` |
| `cgport_yota_final3_6361.png` | `cg_good_yota-portrait.webp` | 768×1024・118,932 B | `cg_good_yota` |
| `cgport_true_a.png` | `cg_true-portrait.webp` | 768×1024・111,760 B | `cg_true` |

### コミット

| コミット | 内容 |
|---|---|
| b83d117 | エンジン：`imagePortrait` の追加（`js/assets.js`・build-work・説明書） |
| 5494170 | 乙女作品：縦専用絵 3 点と manifest |
| f6772f0 | 公開フォルダ `ano-hi-no-koe/` の再生成（エンジン変更とは別コミット） |
| （このコミット） | 報告書 |

## 3. 設計判断

### 3-1. URL の選択：候補の並びで決める

背景の候補 item の形を `{ url, portrait, position, positionPortrait }` にそろえ、項目（manifest の `backgrounds[名前]` でも、シーン側の `image` でも）から候補を作る処理を 1 つの関数 `bgItems(def)` にまとめた。`namedBgCandidates`（論理名）と `bgCandidates` の entry 側（シーンの `image`）は両方ともこれを使う。

- 縦向きのとき：`imagePortrait` の候補（`portrait: true`）→ `image` の候補（`portrait: false`）の順に並べる。
- 横向きのとき・`imagePortrait` が無いとき：従来どおり `image` の候補だけ（item に `portrait: false` が増えるだけで、並び・URL・焦点は従来と同じ）。
- シーン側でも効くように、`entryFor` が読む項目名に `imagePortrait` を加えた（`defaults` にも書ける。従来の他の項目と同じ扱い）。

最終的な並びは「論理名の縦専用絵 → 論理名の横版 → シーンの縦専用絵 → シーンの横版」。

### 3-2. 読み込み失敗時のフォールバック：既存の `loadFirst` に任せる

縦専用絵を候補の先頭に置くだけで、読み込みは既存の `loadFirst`（先頭から順に試し、失敗した URL は `missing` に記録）がそのまま行う。縦専用絵が 404 などで読めなければ次の候補＝横版へ進み、横版の item には `positionPortrait` が入っているので、従来どおりの「横版＋焦点ずらし」になる。一度失敗した縦専用絵は `missing` に入るので、以後は取りに行かない。新しい分岐やタイマーは足していない。

### 3-3. 中央固定

`setPosition(layer, item)` で `item.portrait` のときは `--bg-pos` と `--bg-pos-portrait` の両方を `50% 50%` に設定して終わる（`position`／`positionPortrait` は見ない）。CSS（`css/style.css` の `@media (orientation: portrait)` での焦点切替）は変更していない。

### 3-4. 向きの変更：`applyImage` を呼び直す

`init` で `matchMedia("(orientation: portrait)")` の `change` を購読し（古い Safari 向けに `addListener` にも対応）、変化したら現在のシーン・舞台状態で `applyImage(entryFor(currentKey), currentStage)` を呼び直す。候補の先頭 URL が変わるので、既存の仕組み（トークン・`loadingKey`・2 枚のレイヤーのクロスフェード）でそのまま掛け替わる。表示中の絵と同じ URL なら何もしない。`imagePortrait` の無い絵では候補が変わらないので何も起きない。向きの判定の条件は CSS の焦点切替と同じ `(orientation: portrait)` にそろえた（幅の条件は付けていない）。

### 3-5. 先読み

`preload` は従来から `namedBgCandidates(name)` の URL 列を `loadFirst` で読む作りなので、`namedBgCandidates` が縦専用絵を返すようになったことで、縦向きでは縦専用絵が先読みされる（読めなければ横版を先読み）。先読みの流れ自体は変えていない。

## 4. 検証ツール（validate-story）について

`tools/validate-story.js` は manifest の `backgrounds` について「論理名が登録されているか」だけを見ており、項目名の検査（知らない項目の拒否）も参照先ファイルの存在確認もしていない。そのため受理対応の変更は不要で、変更していない。ファイルの存在確認に当たる処理は build-work の `manifestFiles`（無い素材の報告）にあったので、そちらに `imagePortrait` を加えた（§2）。

## 5. 検証結果

### 5-1. 一覧

| 検証 | 結果 |
|---|---|
| `node tools/validate-story.js --work works/ano-hi-no-koe` | **OK：誤り 0・注意 0** |
| 同 `--strict` | **OK：誤り 0・注意 0** |
| `node tools/test-stage.js` | **OK：1,757,181 件の検査に合格** |
| `node tools/verify-text.js` | **OK：表示テキスト列・選択肢・シーン属性は基準と完全一致**（基準は更新していない） |
| 本編 e2e（`NODE_PATH=/home/hatch/.pw-node/node_modules` で 1 本ずつ順に） | `e2e.js` 116 件・`e2e-phase2.js` 83 件・`e2e-p3.js` 433 件・`e2e-p4.js` 287 件・`e2e-p5.js` 66 件・`e2e-p7.js` 25 件 **すべて合格**。`e2e-p6.js` は **40 件合格（7 回中 4 回）**、残り 3 回はタイムアウト（§5-2） |
| `build-work.js works/ano-hi-no-koe --out /tmp/ahk-portrait/build` | **OK：誤り 0・注意 0、76 ファイル**（前回 73 → 縦専用絵 3 件増）。**無い素材の報告なし**。残る本作の部分は従来どおり（タイトル画面の紋章、版 3.0-p4） |
| Playwright（下記） | **OK：31 件すべて合格** |

### 5-2. `e2e-p6.js` のタイムアウトについて

- 失敗箇所はいずれも `tools/fixtures/vars`（変数の検証用の作品）を Enter で送る部分の待ち（`toEnd`／`pick` の `waitForFunction` が 30 秒で時間切れ）。送りは 150ms 間隔で最大 6 回という時間依存の作りで、送りきれずに結末へ届かないことがある。
- **変更前の `origin/main`（a3cd51c）を別の作業ツリーに出して 4 回流したところ、3 回同じ箇所でタイムアウトした**（1 回合格）。今回のブランチでは 7 回中 4 回合格。今回の変更前から起きている不安定さであり、今回の変更が原因ではないと判断した。
- 検証用の作品 `fixtures/vars` は一枚絵も `imagePortrait` も使っておらず、変更した経路（縦専用絵の選択）を通らない。
- 合格した回では 40 件すべて合格（前回の報告と同じ件数）。テスト側の修正は依頼の範囲外なので行っていない（§7）。

### 5-3. Playwright（一時スクリプト `/tmp/ahk-portrait/play.js`・リポジトリには置いていない）

公開用の出力 `/tmp/ahk-portrait/build`（＝差し替え後の `ano-hi-no-koe/` と同一。`diff -r` で README 以外の差なしを確認）を `tools/preview-server.js` の `createServer` で配信し、Chromium headless で開いた。オートセーブ（`ano-hi-no-koe-save-v1`）に直前のシーン（`fin_ren`／`fin_yota`／`t_rescue`、グッドの条件のフラグ・好感度つき）を入れて「つづきから」で開き、Enter で一枚絵のページまで送った（到達した場面：「王子様の素顔」「明日の約束」「ありがとう」）。

判定は、有効な背景レイヤー（`.bg-img.is-active`）の `style.backgroundImage` の URL と、計算後の `background-position`。

| 一枚絵 | 横長 1366×768 | 横→縦に変更（表示中） | 縦→横に戻す | 縦長 390×844（2x）で開く | 縦専用絵だけ 404 にした縦長 |
|---|---|---|---|---|---|
| `cg_good_ren` | `cg_good_ren.webp` | `cg_good_ren-portrait.webp`・50% 50% | `cg_good_ren.webp` | `cg_good_ren-portrait.webp`・50% 50% | `cg_good_ren.webp`・**23% 50%** |
| `cg_good_yota` | `cg_good_yota.webp` | `cg_good_yota-portrait.webp`・50% 50% | `cg_good_yota.webp` | `cg_good_yota-portrait.webp`・50% 50% | `cg_good_yota.webp`・**58% 50%** |
| `cg_true` | `cg_true.webp` | `cg_true-portrait.webp`・50% 50% | `cg_true.webp` | `cg_true-portrait.webp`・50% 50% | `cg_true.webp`・**55% 50%** |

あわせて確かめたこと（いずれも合格）：

- 縦長で開いたとき、縦専用絵が実際に読み込まれている（Resource Timing に記録あり）。一枚絵の場面で立ち絵が 0 人。
- ページのエラー・400 番台以上の応答なし（404 にした縦専用絵の確認を除く）。
- 縦専用絵の無い一枚絵 `cg_good_sora` は、縦長でも従来どおり `cg_good_sora.webp`・`positionPortrait` の 57% 50%（従来の挙動のまま）。
- 縦長のスクリーンショットを 3 枚とも目視した：トゥルーは二人の背中が両方入る。陽太は顔と差し出した手が両方入る。蓮は顔から胸元まで入り、手前のヒロインの頭は下の文字枠に重なる。

## 6. 判断に迷った点

1. **公開フォルダの差し替えで、改稿第1〜3便の内容も公開される。** 公開フォルダ `ano-hi-no-koe/` は最初の公開（f007ae0）から一度も再生成されておらず、第3便の報告書でも「再公開は全便完了後」としていた。今回の依頼は「出力一式で差し替える」なので指示どおり差し替えたが、その結果、差し替えのコミット（f6772f0）には縦専用絵だけでなく、改稿後の `story.js`（+2,874 行規模の差分）・一枚絵 11 枚・`work.js`／`work.css`・エンジン一式の更新も含まれる。**この PR をマージした時点で、改稿後の版が GitHub Pages に公開される**。改稿の公開をまだ控えたい場合は、マージ前に f6772f0 を外してください（エンジン・素材のコミットとは分けてあります）。
2. **先読みは今の向きの 1 枚だけにした。** 「先読みの対象に縦専用絵の URL も含める」を、「縦向きのときは縦専用絵を先読みする（読めなければ横版）」と解釈した。横向きの端末で縦専用絵まで先読みすると、使わない画像の通信が増えるため。この結果、表示中に向きを変えた最初の 1 回は、絵の読み込みを待ってからクロスフェードする（今回の 3 枚は 60〜120KB なので待ちは短い）。両方の向きを常に先読みしたい場合は、`preload` で縦専用絵と横版を別々に読むよう 1 か所変えれば済む。
3. **向きの判定に幅の条件を付けなかった。** 依頼どおり `(orientation: portrait)` だけで判定している。CSS の焦点切替（`positionPortrait`）も同じ条件なので、それとそろえた。縦長のタブレット（例：768×1024）や、縦長にしたデスクトップのウィンドウでも縦専用絵になる（専用絵の縦横比 3:4 にはむしろ合う）。

## 7. 未解決の事項

1. **`tools/e2e-p6.js` の不安定さ（既存）**：§5-2。変更前の main でも 4 回中 3 回落ちた。Enter の送りを時間で待つ作りが原因と見られる。今回は依頼範囲外として直していない。直す場合は別の依頼で（送りの回数・待ちを状態で判定する形に変える）。
2. **スマホ縦画面では縦専用絵も左右が少し切れる**：専用絵は 3:4（768×1024）、スマホの画面は 390×844 などもっと縦長なので、背景は `cover` のまま左右が切れる（390×844 で横幅の約 61% が見える）。中央固定の指定どおりで、3 枚とも主役（顔・手・二人の背中）が入ることは 390×844 で目視したが、絵の端にある要素の見え方や他の機種の縦横比での見え方は、実機でマスターに確認していただくのが確実。
3. Playwright の一時スクリプトは `/tmp` にあり、VM の入れ替えで消える（前回と同じ扱い）。
