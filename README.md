# zmk-config-mona2

[moNa2用ファームウェア](https://github.com/sayu-hub/zmk-config-moNa2-v2)をベースに、
[reoring/zmk-config-roBa](https://github.com/reoring/zmk-config-roBa)の操作設定を移植したZMK設定です。
対象は右手トラックボール・押し込みなしの左手ロータリーエンコーダを持つmoNa2です。

## roBaからの変更

- 通常キー42個の割り当てと11レイヤーの順序を維持。
- roBaのエンコーダ押し込み位置 `RC(1,5)` を除き、全レイヤーと既存コンボのキー番号を補正。
- 押し込みに割り当てていた `Shift+Super+S` は、通常／MACレイヤーの **G+B同時押し**へ移動。
- エンコーダ回転は通常レイヤーでスクロール、ARROWレイヤーで `Ctrl+PageUp/PageDown`。
- moNa2の基板定義、PMW3610ドライバー、RGB LED、右手側のUSB接続ZMK Studioを使用。

## 主な操作

| キー | タップ | 長押し |
|---|---|---|
| Q | Q | Tab |
| A | A | 左Ctrl |
| D | D | SLOW：ポインターを半速にする |
| F | F | FCLICK：トラックボールをスクロールにする |
| Space | Space | NUMレイヤー |
| 変換 | 変換 | レイヤー6 |
| 無変換 | 無変換 | 左Shift |
| Backspace | Backspace | 右Shift |
| Enter | Enter | 右Super（Macでは右Command） |
| Delete | Delete | Hyper（Ctrl+Alt+Super、MacではCtrl+Option+Command） |

FCLICK中はJが左クリック、Kが中クリック、Lが右クリックです。
変換を押しながらJでCtrl+J（SKKでかなモードへ）を送ります。A+'の同時押しでも同じです。
変換を押しながら左手上段の5キー(Q〜T)で接続先0〜4を選び、出力先をBluetoothに切り替えます。
USBで接続中でも、選んだBluetooth接続先へ入力されます。
USB接続先に戻すときは、変換を押しながらYを押します。出力先の選択は電源を切っても保持されます。
ゲームモード中は変換がGAME_NUMを開くため、接続先を選ぶときはゲームモードを切ります。
右手（PCとつながる側）はBluetoothを1M PHYに固定しています（`CONFIG_BT_CTLR_PHY_2M=n`）。
2M PHYでは、Intel製Bluetoothを積んだPC（linux-firmware 20260916）が2Mへ切り替えた直後にキーボードの電波を受け取れなくなり、
約4秒で切断と再接続を繰り返しました。

| 同時押し | 動作 |
|---|---|
| S+D | Tab |
| D+F | Shift+Tab |
| A+S | 無変換 |
| L+' | ダブルクォート |
| A+' | Ctrl+J（SKKでかなモードへ） |
| C+V | `=` |
| D+K | MACレイヤー切り替え |
| G+J | ゲームモード切り替え |
| G+B | Shift+Super+S（通常／MACレイヤー） |

## ゲームモード

**G+J同時押し**でON/OFFします。ON中は右手のLEDがマゼンタに点灯します。
長押しで別の動作になるキーを通常キーにして、押し続けても入力が遅れたり消えたりしないようにします。

| キー | 通常 | ゲームモード |
|---|---|---|
| Q | 長押しTab | Q |
| A | 長押し左Ctrl | A |
| D | 長押しSLOW | D |
| F | 長押しFCLICK | F |
| Space | 長押しNUM（タップは離した時に入力） | Space（押した瞬間に入力） |
| 無変換 | タップ無変換／長押し左Shift | 左Shift |
| 変換 | 長押しレイヤー6 | 長押しGAME_NUM |

GAME_NUMでは上段が1〜0、FがEscです。
G+J・D+K以外の同時押し（S+D=Tabなど）はゲームモード中は無効で、WASDの斜め入力などで暴発しません。
FCLICKを使わないため、トラックボールのクリック（F長押し+J/K/L）とスクロールはゲームモード中は使えません。
MACレイヤーとは併用できます。

## トラックボール

通常時は800 CPI、SLOW中は入力を1/2にスケーリングします。
FCLICK中はX/Y入力を横／縦ホイールへ変換し、1/16にスケーリングします。
複数レイヤーが有効な場合の優先順位は、SLOW > FCLICKです。
センサーは `force-awake` と `force-awake-4ms-mode` で省電力モードに入らず、4ms周期で読み取ります。
透明ボールなど読み取りにくいボールでも、速い動きや動き出しを取りこぼしにくくするためです。
その分、右手側の電池消費は増えます。

センサー設定は `boards/shields/mona2/mona2_r.overlay`、
レイヤー別の処理は `config/mona2.keymap` の `trackball_central_listener` で変更します。
roBaとはドライバーとスクロールの処理方式が異なるため、操作感は完全同一ではありません。
実機への書き込み後に方向・速度・左右接続を確認してください。

### COROPIT版

上流の案内では、COROPIT版はセンサーのX/Y両方向を反転します。
標準版の右手用UF2で上下左右が逆になる個体には、右手用に
`mona2_r_invert_xy rgbled_adapter-seeeduino_xiao_ble-zmk.uf2` を書き込みます。
`CONFIG_PMW3610_INVERT_X=y` と `CONFIG_PMW3610_INVERT_Y=y` でセンサー側の両軸を反転するため、
FCLICK中のスクロール方向も同じく反転します。
左手用UF2は共通です。個体ごとに標準版／XY反転版の右手用UF2を使い分けてください。

## ビルドと書き込み

`main`へのpushで [GitHub Actions](https://github.com/reoring/zmk-config-mona2/actions) が動作します。
成功したビルドの `firmware` artifactに以下のファイルが含まれます。

- `mona2_l rgbled_adapter-seeeduino_xiao_ble-zmk.uf2`：左手用
- `mona2_r rgbled_adapter-seeeduino_xiao_ble-zmk.uf2`：右手用（標準）
- `mona2_r_invert_xy rgbled_adapter-seeeduino_xiao_ble-zmk.uf2`：右手用（上下左右反転／COROPIT版）
- `settings_reset-seeeduino_xiao_ble-zmk.uf2`：保存設定のリセット用

moNa2の各側をUSB接続し、リセットボタンを素早く2回押してブートローダーに入り、
表示されたストレージへ対応する側のUF2をコピーします。初回移植時は左右とも更新してください。
roBa用UF2は使用しないでください。
設定リセット用UF2は保存済み設定・ペアリング情報を消すため、通常の更新では使用しません。

## キーマップ

`config/mona2.keymap` が設定の本体です。図はキーマップ変更時にActionsで自動生成します。

![moNa2 keymap](keymap-drawer/mona2.svg)
