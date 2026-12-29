# upstream 追従・キー設定移植の方針

作成日: 2026-12-29

## 目的

- fork 元（upstream: `hitsmaxft/zmk-keyboard-cornix`）の最新状態（Zephyr 4.1 / ZMK main ベース）に追従する。
- 現在ビルド・利用できている環境（ZMK v0.3.0 ベース）は**壊さず残す**。
- 自分のキー設定（keymap 等）だけを新ベースへ移植する。

## 現状の整理

| 項目 | 自分の fork（現行） | upstream/main（2026-08 時点） |
| --- | --- | --- |
| 分岐点 | `d73085f` Pin zmk to v0.3.0 (2025-12-19) | そこから 22 コミット先行 |
| ZMK | `v0.3.0` 固定 | `main` |
| Zephyr | 3.5 系 | 4.1 |
| ボード定義 | `boards/arm/cornix/` | `boards/jzf/cornix/`（HWMv2、`board.yml` 追加） |
| build.yaml のボード名 | `cornix_left` 等 | `cornix_left//zmk` 等 |
| 追加モジュール | rgbled-widget, dongle-display(hitsmaxft), dongle-screen | dongle-display(englmaxi), cormoran 系 DYA Studio モジュール群。rgbled-widget / dongle-screen は無効化 |
| ワークフロー | `build-user-config.yml@v0.3.0` | `@main` 系 |

### 自分の独自変更（分岐点からの差分、全 8 ファイル）

移植対象はほぼ `config/` 配下に限られるため、マージではなく「新ベースに載せ直す」方が楽。

- `config/cornix.keymap` … 本体（レイヤー、HRM、lt、combo、マウス、ノブ、conditional layers 等）
- `config/keycode_japanese.h` … 日本語キーコード定義（新規ファイル）
- `config/cornix.conf` … 空ファイル（必要なら設定を追記）
- `build.yaml` … 左手に Studio 用 snippet / `CONFIG_ZMK_STUDIO=y` を追加
- `config/west.yml` … ビルドエラー回避のためモジュールを SHA 固定
- `.github/workflows/build.yml` … `@v0.3.0` 固定
- `boards/arm/cornix/cornix.conf` … 末尾改行のみ（移植不要）
- `.vscode/settings.json` … エディタ設定（任意）

### 過去の試行ブランチ（参考）

- `origin/feature/20260503_build_latest_try` … main 参照でのビルド確認を試みたもの
- `origin/feature/20260429_v2.7.1_try`

移植時のハマりどころの参考になるので、着手前に差分を見ておく。

## 基本方針

1. **現行環境は凍結して残す**: 現在の `main` / 作業ブランチにタグを打ち、現行ファームウェア（.uf2）も保存しておく。以降、現行ブランチには手を入れない。
2. **upstream/main から新ブランチを切る**: 自分の履歴に upstream をマージするのではなく、upstream の最新を土台にする（ボードディレクトリ移動などで衝突が多いため）。
3. **自分の設定ファイルだけを持ってくる**: 上記の独自変更を新ブランチにコピー・手直しする。
4. **ローカル作業は別ディレクトリで行う**: `git worktree` で別フォルダに展開し、今の作業フォルダはそのまま残す。
5. **CI でビルドが通り、実機で動作確認できてから `main` を切り替える**。

## 手順（ざっくり）

### Step 0. 退避

- 現在の状態にタグを付けて push（例: `legacy/zmk-v0.3.0`）。
- 現行の GitHub Actions 成果物（.uf2 一式）をダウンロードして手元に保存。→ 何かあればこれを焼き戻せばよい。

### Step 1. 新ブランチ作成

- `git fetch upstream`
- `upstream/main` から新ブランチ（例: `migrate/zephyr41`）を作成。
- `git worktree add ../zmk-keyboard-cornix-new migrate/zephyr41` などで別フォルダに展開。

### Step 2. 設定の移植

- `config/cornix.keymap` と `config/keycode_japanese.h` をコピー。
- 新 ZMK（main）との非互換を確認・修正する。主な確認ポイント:
  - マウス系（`&mmv` / `&msc`、`pointing.h`、`zmk,input-listener`、速度・加速度の `#define`）
  - hold-tap / combo / sensor-rotate / conditional-layers のプロパティ名変更の有無
  - `zmk-helpers` のマクロ（`helper.h`）が新しい版で変わっていないか
  - `includes/cornix54.h`（キー位置定義）が upstream 側と一致しているか
- `config/cornix.conf` に必要な設定があれば追記（マウス・combo 上限など）。

### Step 3. ビルド設定の調整

- `build.yaml` は upstream 版をベースにし、必要なら左手の Studio 設定を再適用（upstream で既に Studio / DYA Studio が有効化されているので、不要になっている可能性あり）。
- `config/west.yml` は upstream 版をベースにする。ビルドが通ったら、再現性のため **zmk や各モジュールを commit SHA で固定**しておく（前回 main 追従で壊れた経験があるため）。
- `.github/workflows/build.yml` は upstream 版に従う。トリガーが `config/` `boards/` の変更のみなので、手動実行（workflow_dispatch）でビルドする。

### Step 4. CI ビルド

- 新ブランチを origin に push し、GitHub Actions でビルド。
- エラーが出たら Step 2〜3 に戻って修正。

### Step 5. 実機確認

- Zephyr 4.1 化で設定領域の互換性が変わるため、**最初に `settings_reset` を焼いてから**左右（＋ドングル使用時はドングル）を書き込む。
- 確認チェックリスト:
  - [x] 全レイヤーの切り替え（default layer 切替含む）
  - [x] HRM（G/H の Ctrl+Shift 含む）、親指 layer-tap
  - [x] combo（マウスボタン、MENU など）
  - [x] マウス移動・スクロール速度、ノブでのホイール
  - [x] 日本語キーコード
  - [x] BT ペアリング・左右の接続
  - [x] ZMK Studio（または DYA Studio）からの接続
- 問題があれば Step 0 で保存した .uf2 に焼き戻して元の状態で使い続けられる。

### Step 6. 切り替え

- 問題なければ `main` を新ブランチの内容に置き換える（新ブランチを `main` にマージ or `main` を付け替え）。
- 旧環境はタグ `legacy/zmk-v0.3.0` から いつでも復元可能。

## 進捗メモ

- 2026-12-29 Step 0 完了
  - タグ `legacy/zmk-v0.3.0`（= `3caa978`, `feature/20260429_keymap` 最新）を作成し origin に push。
  - タグ push で CI が起動しビルド成功（run 52401022796）。成果物 `firmware` を手元に保存済み。
  - 注意: `build.yml` の `paths` フィルタはタグ push には効かないため、タグを push するとビルドが走る。
- 2026-12-29 Step 1 完了
  - `upstream/main`（`b2d5712`）からブランチ `migrate/zephyr41` を作成。
  - worktree: `../zmk-keyboard-cornix-new`（元フォルダは `feature/20260429_keymap` のまま）。
  - 誤って upstream に push しないよう、追跡ブランチ設定は解除済み。初回 push は `git push -u origin migrate/zephyr41`。
  - 注意: upstream の `pages.yml` は main への `docs/**` 変更で GitHub Pages をデプロイする。
  - 決定: GitHub Pages は使わない。
    - upstream の `docs/`（Pages サイト）は名前を変えずに残す（今後 upstream を取り込むときに衝突させないため）。
    - 自分のドキュメントは `notes/` に置く。
    - Step 6 で main を切り替えたら、GitHub の Actions 画面で「Deploy GitHub Pages」ワークフローを無効化する（ファイルは消さない）。

- 2026-12-29 Step 2 完了（ビルド未確認）
  - `config/cornix.keymap` と `config/keycode_japanese.h` を旧環境からコピー。upstream 側の `config/` は分岐後 `west.yml` 以外変わっていないため、そのまま上書きで問題なし（`includes/cornix54.h` も同一）。
  - 変更点: hold-tap の `label` プロパティ（非推奨、動作に影響なし）を 7 か所削除。
  - keymap が依存する Kconfig（`ZMK_POINTING`、`EC11`、`ZMK_STUDIO`）は新ボードの左手 defconfig に設定済み。
  - `config/cornix.conf` は旧環境でも空なので移植しない。
  - 既存の気になる点（今回は未修正）: combo の key-positions に重複がある（`<1 2>`: cb_qw/cb_sftz、`<4 5>`: cb_rt/cb_cv/cb_vb、右手 `<6 7>`〜`<10 11>`: マウス系 combo と `&none` の combo）。下段用の combo が上段の位置を指している。→ 2026-12-29 修正済み（下段 combo を 24〜29 / 32〜37 に直し、`&none` の予約枠は `#if 0` で無効化。`feature/20261229_combo` → main。実機で上段 combo 全種の動作を確認）。

- 2026-12-29 Step 3 完了
  - `build.yaml`: upstream 版に、左手の `snippet: studio-rpc-usb-uart` のみ追加（`CONFIG_ZMK_STUDIO=y` は新ボードの defconfig で有効済みのため不要）。
  - 新ブランチの初回 push では paths フィルタのためビルドが自動起動しなかった。手動実行（workflow_dispatch）で対応。
- 2026-12-29 Step 4 完了
  - run 52403536501（`095b02a`、main 参照）で全 7 ターゲットのビルド成功。
  - ビルド成功時点の SHA で `west.yml` の zmk / 各モジュールと、`build.yml` の `build-user-config.yml` を固定。
    - zmk: `603bc3c`（2026-12-06）
    - 更新するときは SHA を書き換えてビルド確認する。

  - SHA 固定後のビルド（`3151ce6`、手動実行）も成功。
- 2026-12-29 Step 5 実機書き込み
  - 最初は右手だけ書き込んだところ、右手のキーが一切効かなかった。原因は、左手が旧ファーム・旧ボンドのままで左右がつながらなかったこと。
  - 左右とも書き込み直して右手も動作した。
  - 書き込み手順（ドングルなし）:
    1. 右手: `cornix_reset.uf2` → `cornix_right_nosd.uf2`
    2. 左手: `cornix_reset.uf2` → `cornix_left_default_nosd.uf2`
    3. 左右とも電源を入れ直して 1 分ほど待つ（左右の接続は常に無線）
    4. 左手を USB で PC に接続する（BT で使う場合は、PC 側で Cornix を削除してペアリングし直す）
  - `reset_nicenano_nosd.uf2` はドングル（nice!nano）用。Cornix 本体には使わない。

- 2026-12-29 Step 6 完了（ブランチ運用: 案A）
  - `main` を自分の設定の本線にする。試すときは `feature/日付_内容` を切って `main` に戻す。upstream の取り込みは `upstream/main` から直接マージする。
  - 旧 `main`（`87c51b3`、build.yml を v0.3.0 固定にしただけ）は `-s ours` で統合し、`main` を `d9b7253` に fast-forward。`migrate/zephyr41` はローカル・origin とも削除。
  - worktree `../zmk-keyboard-cornix-new` は `main` を、元フォルダは `feature/20260429_keymap` を checkout している。
  - （後日）作業完了後に worktree `../zmk-keyboard-cornix-new` を削除し、元フォルダ `zmk-keyboard-cornix` を `main` に切り替えた。以後はこのフォルダ 1 つで作業する。
  - main への push で「Deploy GitHub Pages」が起動し、Configure Pages で失敗（Pages 未有効のため公開はされない）。このワークフローは Actions 画面で無効化済み（`actions/workflows/pages.yml` のページ → 検索欄右の「…」→ Disable workflow）。
  - 残り: Step 5 の動作確認チェックリスト。
- 2026-12-29 LED インジケータ有効化（`feature/20261229_led` → main）
  - `west.yml` で `zmk-rgbled-widget`（hitsmaxft、`a2b2933`）を有効化、`build.yaml` の左右に `shield: cornix_indicator` を追加。
  - ビルド・実機とも OK（起動時に電池残量の緑、右手は左手と接続で青→消灯）。
  - 書き込みは reset 不要（同じ世代での機能追加なので、左右に通常の firmware を書くだけ）。reset は ZMK の世代をまたぐときや接続トラブル時のみ。
  - 表示の意味: LED0=電池（緑>80%/黄/赤点滅<20%、充電中は緑の明滅）、LED1=接続（左: BT プロファイル色、右: 青=左手と接続、赤点滅=切断）。Caps Lock で水色。
  - 調整したい場合は `config/cornix.conf` に `CONFIG_RGBLED_WIDGET_*` を書く（例: USB 接続を水色で示す `CONFIG_RGBLED_WIDGET_CONN_SHOW_USB=y`）。

## 今後の追従を楽にするために

- 独自変更は極力 `config/` 配下に閉じ込め、`boards/` など upstream 管理のファイルはいじらない。
- `west.yml` のバージョン固定は「ビルドが通った SHA」を記録して上げていく運用にする。
- 次回以降は `upstream/main` を新ブランチにマージ → ビルド確認 → 実機確認、の流れで小刻みに追従する。
