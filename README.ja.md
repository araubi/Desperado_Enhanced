[Español](README.md) · [English](README.en.md) · **日本語**

# Desperado Enhanced

**Desperado**（Topo Soft、1987年）の MSX 用改良版です。128 KB の ROM カートリッジ形式です。

<img src="docs/portada.jpg" alt="Desperado Enhanced パッケージ" width="400">

元になったのはスペイン版のカセットテープです。この版は動作が速くなり、バグが修正されています。スプライト、色、文字フォントを新しくし、操作を簡単にし、MSX2 では専用のパレットを使います。

| | |
|---|---|
| ![タイトル](docs/capturas/02_titulo.png) | ![ステージ1](docs/capturas/03_fase1.png) |
| ![ステージ4](docs/capturas/06_fase4.png) | ![エンディング](docs/capturas/08_final.png) |

## ダウンロード

[`releases/Desperado_Enhanced_v1.0.zip`](releases/Desperado_Enhanced_v1.0.zip) に ROM と ZX0 のライセンスが入っています。

| ファイル | サイズ | SHA-1 |
|---|---|---|
| `Desperado Enhanced v1.0 (2026)(Amigos del Livro Fruto del MSX).rom` | 131072 | `807c43d08acd07636c63e9dde0199fca42a37f91` |

## 動作環境

- RAM 64 KB の MSX1、または MSX2、MSX2+、turbo R。
- メガロムのマッパーは Konami（SCC なし、8 KB × 16 バンク）。openMSX と blueMSX は自動で認識します。
- openMSX で Sony HB-20P（MSX1）、Sony HB-F900（MSX2）、Panasonic FS-A1GT（turbo R）、C-BIOS で動作を確認しました。
- turbo R では Z80 モードで動き、速度は MSX1 と同じです。

## 操作

| 動作 | キーボード | ジョイスティック |
|---|---|---|
| 移動 | カーソルキー | ポート1 |
| 発射 | スペース、SHIFT、CTRL、GRAPH、CODE | ボタン1または2 |
| スタート | 発射キー | ボタン1または2 |
| ポーズ | RETURN、STOP、ESC | — |
| ポーズ解除 | 発射キー | ボタン1または2 |

キーボードとジョイスティックは同時に使えます。メニューとキー設定はありません。

## オリジナルからの変更点

### 速度

MSX1（HB-20P）で、同じ自動プレイを使い、メインループ最初の300回にかかった時間：

| ステージ | オリジナル | Enhanced | 1秒あたりのループ数 |
|---|---|---|---|
| 1 | 49.1 秒 | 35.1 秒 | 6.1 → 8.6（+40 %） |
| 2 | 43.4 秒 | 30.7 秒 | 6.9 → 9.8（+41 %） |
| 3 | 40.7 秒 | 28.4 秒 | 7.4 → 10.6（+43 %） |
| 4 | 53.5 秒 | 39.1 秒 | 5.6 → 7.7（+37 %） |
| 5 | 37.5 秒 | 25.9 秒 | 8.0 → 11.6（+45 %） |

- スクロールの VRAM 転送を書き直しました。いちばん効果の大きい変更です（30 % 高速）。
- スプライト転送：32 個ではなく 20 個を送り、パターンを中間バッファなしで読みます。
- 文字（スコア）の転送とその他の VRAM ルーチンを短くしました。
- 自機の弾と敵の当たり判定を書き直しました。
- いかだ、発射、掛け算、敵の弾、敵の制御、乱数、ソフトウェアスプライト、当たり判定のルーチンを短くしました。

オリジナルと同じく、ビデオ割り込みを待ちません。画面上の物体の数によって速度が変わります。

### バグ修正

- 画面外に出た敵のスプライトが半分残らなくなりました。
- 敵を倒した弾が消えるようになりました。
- 自機がやられるアニメの最初の2コマに、やられ用のスプライトを使います。
- ステージ2以降で全滅したとき、画面が正しく消去されます。
- 弾痕の AND と OR のマスクが逆になっていたのを直しました。
- タイトル曲で欠けていたチャンネルが戻りました。
- MSX の PSG クロックに合わせて音階表を計算し直しました。作曲者の希望どおり、音楽が低い音で鳴ります。効果音も新しい表に合わせました。
- オリジナルでは使われていなかったエンディング曲が鳴ります。
- ステージ1、2、3、5：すべての敵がやられると点滅します。
- ステージ1：ボスの横位置を直しました。
- ステージ2と3：取れなかった星の位置を変えました。
- ステージ4：ある敵が歩く方向を向くようになりました。敵の種類ごとに専用のやられパターンがあります。
- ステージ5：バッファローが誤ったグラフィックのアドレスを使っていました。走るアニメが4コマになり、撃たれたときの専用アニメが付きました。

### グラフィック

- カラースプライト：自機と敵がほぼ同じ色でした。今はキャラクターごとに違う色を使います。
- Nenefranz によるスプライトの描き直し。
- Nenefranz による文字フォント。
- 見やすい大きな弾。
- オリジナルで未使用だったパターンを使い、敵の種類ごとにやられアニメを付けました。
- スプライトの点滅表示：同じ横ラインに多く並んでも消えません。
- MSX2 以降では専用パレット。

### 操作と画面

- 新しい入力ルーチン：カーソルキーとジョイスティックを同時に使え、発射キーは5つ。
- RETURN、STOP、ESC による新しいポーズ。
- メニュー（キーボード、ジョイスティック、キー設定）を「PULL TRIGGER TO START」画面に置き換えました。葉巻の煙、保安官のバッジ、回転する文字は残っています。アニメの終わりを待たずに発射で始められます。
- クレジットは最初から最終の色で書かれ、塗り直しが要りません。
- 英語版（GunSmoke）と同じく、英語のテキストと「© CAPCOM & TOPO SOFT 1987」の表示。
- タイトル画面とエンディングのクレジットを追加。

### カートリッジ

- Konami マッパーの 128 KB ROM。データはすべて ZX0 で圧縮。
- テープ版と同じく Topo のロゴで始まります。
- 各ステージは ROM から展開されます。テープの読み込み待ちや B 面への入れ替えはありません。
- ROM には Konami マッパーだけに有効なバイトを入れてあります。エミュレーターやフラッシュカートリッジが ASCII16 と誤認しません。

## 比較

左：オリジナル（1987年）。右：Desperado Enhanced。

![クレジットとタイトル](docs/comparativa/01_creditos_titulo.png)
![ステージ1](docs/comparativa/02_fase1.png)
![ステージ2](docs/comparativa/03_fase2.png)
![ステージ3](docs/comparativa/04_fase3.png)
![ステージ4](docs/comparativa/05_fase4.png)
![ステージ5](docs/comparativa/06_fase5.png)
![エンディング](docs/comparativa/07_final.png)

## スクリーンショット

| | |
|---|---|
| ![クレジット](docs/capturas/01_creditos.png) | ![タイトル](docs/capturas/02_titulo.png) |
| ![ステージ2](docs/capturas/04_fase2.png) | ![ステージ3](docs/capturas/05_fase3.png) |
| ![ステージ5](docs/capturas/07_fase5.png) | ![The End](docs/capturas/09_the_end.png) |
| ![エンドクレジット](docs/capturas/10_creditos_finales.png) | ![MSX2](docs/capturas/11_msx2_paleta.png) |

## クレジット

**Desperado**（Topo Soft、1987年）

- プログラム：Carlos Arias
- グラフィック：Miguel Blanco、Julio Martín
- 音楽：Gominolas

**Desperado Enhanced**（2026年）

- プログラムとテスト：Amigos del Livro Fruto del MSX
- グラフィック：Nenefranz
- ZX0 展開ルーチン：Einar Saukas（BSD-3 ライセンス、[`licenses/ZX0-LICENSE.txt`](licenses/ZX0-LICENSE.txt)）

## ライセンスと注意事項

- このリポジトリの文書とスクリーンショットは [CC BY-NC-SA 4.0](LICENSE) ライセンスです。
- Desperado とそのグラフィック、音楽、テキストの権利は権利者（Topo Soft と各作者）に帰属します。GunSmoke と Capcom は各権利者の商標です。
- このリポジトリにオリジナルのゲームは含まれていません。`releases/` の ROM は改良版で、非営利で配布しています。
- ROM 内の ZX0 展開ルーチンは BSD-3 ライセンスです（Einar Saukas）。
- 権利者から要請があれば、この内容を削除します。
