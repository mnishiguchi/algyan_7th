# Set A（お手軽）購入リスト

2026-11-29 更新。ESP32-DevKitC を使用して ALGYAN 7th 基板を1台製作するための購入リストです。番号①〜⑰は[公式パーツリスト](../Howto_Soldering/ALGYAN-7th_board_parts_list_setA.pdf)のはんだ付け順に対応します。

- マルツ・秋月電子：発注済み（製作者による確認）。到着・現物照合は未実施。
- カメラ・LCD：元の Amazon 商品は在庫切れ。購入先未定・未発注。
- 注文数は1台分の購入目安であり、注文履歴の実数ではありません。在庫・販売単位は変動します。

## マルツ（発注済み）

| No. | 部品・型番 | 実装箇所 | 必要数 | 注文目安 | 商品コード |
|---|---|---|---:|---|---|
| ①-1 | FRAM MB85RS2MTAPNF-G-BDERE1 | U5、U6 | 2 | 2個 (CT) | [27075969](https://www.marutsu.co.jp/pc/i/27075969/) |
| ② | TC74VHC125F | U8 | 1 | 1個 | [14698](https://www.marutsu.co.jp/pc/i/14698/) |
| ③ | TC74VHC126F | U9 | 1 | 1個 | [14699](https://www.marutsu.co.jp/pc/i/14699/) |
| ④ | チップ抵抗 10kΩ 2012 RMC1/10-103FTP | R8、R9、R11〜R20 | 12 | 20個 | [2720378](https://www.marutsu.co.jp/pc/i/2720378/) |
| ⑤ | チップ抵抗 1kΩ 2012 | R10、R21 | 2 | 10個 | [857943](https://www.marutsu.co.jp/pc/i/857943/) |
| ⑥ | チップ抵抗 100Ω 2012 | R22、R23 | 2 | 10個 | [857942](https://www.marutsu.co.jp/pc/i/857942/) |
| ⑦ | チップコンデンサ 0.1µF 50V X7R 2012 CL21B104KBCNNNC | C8〜C11、C13、C14 | 6 | 10個 (CT) | [16893920](https://www.marutsu.co.jp/pc/i/16893920/) |
| ⑩ | PCF8574N (DIP16) | U7 | 1 | 1個 | [13624851](https://www.marutsu.co.jp/pc/i/13624851/) |

## 秋月電子通商（発注済み）

| No. | 部品・型番 | 実装箇所 | 必要数 | 注文目安 | 商品コード |
|---|---|---|---:|---|---|
| ①-2 | SOP-8 DIP変換基板 | U5、U6 | 2枚 | 1袋 | [105154](https://akizukidenshi.com/catalog/g/g105154/) |
| ①-3 | 丸ピンICソケット 8P | U5、U6 | 2 | 2個 | [100035](https://akizukidenshi.com/catalog/g/g100035/) |
| ①-4 | 丸ピンIC用連結ソケット 40P（両端オス） | U5、U6 | 16ピン | 1本 | [101382](https://akizukidenshi.com/catalog/g/g101382/) |
| ⑧ | 赤色チップLED OSR50805C1C | LED1 | 1 | 1袋 | [106419](https://akizukidenshi.com/catalog/g/g106419/) |
| ⑨ | タクトスイッチ TVAF06-A020B-R | SW | 1 | 1袋 | [114888](https://akizukidenshi.com/catalog/g/g114888/) |
| ⑪ | L型ピンヘッダ 3P 2.54mm | CN1 | 1 | 1個 | [115510](https://akizukidenshi.com/catalog/g/g115510/) |
| ⑫ | 3.5mmステレオミニジャック ST-005-G | CN2 | 1 | 1個 | [102460](https://akizukidenshi.com/catalog/g/g102460/) |
| ⑬ | コンデンサーマイク C9767 | U11 | 1 | 1個 | [126444](https://akizukidenshi.com/catalog/g/g126444/) |
| ⑭ | Groveコネクタ L型 4P 2mm | CN5〜CN7 | 3 | 1袋 (10個) | [112634](https://akizukidenshi.com/catalog/g/g112634/) |
| ⑮-2 | ダブルピンソケット（低メス）2×13 | CAM1 | 1 | 1個 | [103139](https://akizukidenshi.com/catalog/g/g103139/) |
| ⑮・⑰ | ナット＋スペーサー 10mm | CAM1、U10 | 8組 | 1セット (8組) | [101864](https://akizukidenshi.com/catalog/g/g101864/) |
| ⑮・⑰ | M3プラネジ 5mm | CAM1、U10 | 8以上 | 1袋 | [110358](https://akizukidenshi.com/catalog/g/g110358/) |
| ⑯-1 | ESP32-DevKitC-32E (4MB) | U4 | 1 | 1個 | [115673](https://akizukidenshi.com/catalog/g/g115673/) |
| ⑯・⑰ | シングルピンソケット（低メス）20P | U4、U10 | 52ピン | 4本 | [103138](https://akizukidenshi.com/catalog/g/g103138/) |
| ⑰-2 | ピンヘッダ 1×6 | U10 | 5ピン | 1本 | [101669](https://akizukidenshi.com/catalog/g/g101669/) |

## カメラ・LCD（購入先未定・未発注）

| No. | 必要な部品 | 実装箇所 | 必要数 | 購入先 |
|---|---|---|---:|---|
| ⑮-1 | OV7670 カメラモジュール（640×480、2×9ピン） | CAM1 | 1 | 未定 |
| ⑰-1 | 2.2インチ ILI9341 SPI LCD（240×320、SDカードI/F付き） | U10 | 1 | 未定 |

元の Amazon 商品は在庫切れ。購入先の信頼性と基板への適合性を確認できる商品を探す。

## 組み立て前の確認

- ① FRAM の端子配置、SOP-8 の幅、変換基板のランドと丸ピンの穴径、ICソケットの取り付け位置を現物で確認する。
- ⑮ カメラは2×9ピン、2.54mmピッチ。全端子の配列と固定穴の位置が一致することを確認し、ピンソケットを2×9に加工する。固定穴にずれがあるため、ソケットのはんだ付け前に仮組みする。
- ⑯ ESP32 は U4（旧印刷用パーツリストの U5 は誤記）。19ピン×2列のソケットを用意する。
- ⑰ LCD は9ピンと5ピンのソケットを用意し、5ピン側のピンヘッダを加工する。3.3V給電時の電源設定（J1等）、SD側ピン配置、コネクタ間隔、固定穴を確認する。
- 極性・向きのある部品、電源-GND間の短絡を確認してから通電する。未検証のモジュールは挿したまま通電しない。

合計25種類（23種類はマルツ・秋月電子で発注済み、残り2種類は購入先未定）。基板本体、ケース、SDカード、USBデータケーブル、はんだ付け工具・消耗品は別途用意する。Set B専用部品は対象外。

変更理由・調査記録：[2026-11-29 作業ログ](worklog/2026-11-29-set-a-parts-procurement.md)。
