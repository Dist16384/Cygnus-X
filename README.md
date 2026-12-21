# Cygnus-X JIS配置版 (ZMK)

Cygnus X-17 の正式ファーム(12/15版、col2row)をもとに、レイヤー0を JIS 配置にした版です。
配置図: `keymap-layer0.png`(灰=確定した割り当て、橙=仮の割り当てで変更予定あり、青=長押しやレイヤーを付けたキー)。
レイヤー2の記号は JIS 入力で同じ文字が出るように直し、J+K の " コンボは外しています。ほかは正式版と同じです。


Cygnus-X(17mm ピッチ・Choc、左 39 キー+横エンコーダ / 右 36 キー+25mm トラックボール PMW3610)用の zmk-config。
キー座標とマトリクスは、2026-12-06 に JLCPCB へ発注したガーバー(17l_left / 17r_right)のネット情報から作成。

- ボード: seeeduino_xiao_ble(XIAO nRF52840)、ZMK v0.3
- 右手がセントラル(ZMK Studio 対応 / USB)
- マトリクス 6 行 × 14 列、col2row。左 = 列 0〜7、右 = 列 8〜13(右基板に Col4 はない)

## 手配線(AUX パッド)

| 基板 | AUX パッド | ネット | ピン |
|---|---|---|---|
| 左 | AUX2(左側) | Col7(最外列) | P1.00 |
| 左 | AUX1(右側) | Row0(最上段) | P1.10 |
| 右 | AUX1 | Col5 | P0.16 |
| 右 | AUX2 | Row0(最上段) | P1.00 |
| 右 | AUX3 | Col6(最外列) | P1.10 |

違っていたら `config/boards/shields/cygnus_x/Cygnus_X_L.overlay` / `Cygnus_X_R.overlay` 冒頭の `#define` だけ書き換える。

## キーマップ

`config/Cygnus_X.keymap`。Cygnus-M のキーマップ(レイヤー 0〜6、マウス 4・スクロール 5)をそのまま移し、
増えた数字段・外側列・右内側上を追加。エンコーダは回転でスクロール、押し込みでミュート。

## ビルド

GitHub に置けば Actions(`.github/workflows/build.yml`)で `Cygnus_X_L` / `Cygnus_X_R` / `settings_reset` の UF2 ができる。
