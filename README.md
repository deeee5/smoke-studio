# Smoke Studio

Smoke Studioは、煙の動きと見た目をブラウザーで調整し、ゲーム用のテクスチャシートを作るツールです。処理は端末内で完結します。

[日本語で開く](https://deeee5.github.io/smoke-studio/?lang=ja) · [Open in English](https://deeee5.github.io/smoke-studio/?lang=en) · [Quick start](#quick-start-in-english) · [使い方を動画で見る（字幕付き・MP4）](https://deeee5.github.io/smoke-studio/docs/tutorial.mp4)

## 操作動画

https://github.com/user-attachments/assets/72f965b8-d135-4376-bc08-f40e4e8a4154

立ちのぼる煙の配置から64コマのPNGを書き出すまで。約29秒、日本語字幕付きです。切り出し画面は撮影時の表示です。

![中央から広がる煙をSmoke Studioでプレビュー](docs/overview.png)

## 64コマの煙を作る

### 1. 煙のタイプと発生源を決める

**設定・出力 → 基本** の **煙のスタイル** で、タイプを **下から立ちのぼる煙** にします。ルックもここで選べます。`配置` を開くと、緑の点で発生源、オレンジ色の点で膨らむ位置を動かせます。`煙 → 発生源` で形と放出時間、`煙 → 膨らみ` で塊の数を調整できます。

![配置を開いた状態。プレビュー上で発生源と膨らむ位置を調整できる](docs/emitter.png)

### 2. 使う区間とコマ数を決める

**再生フレーム** のバーまたは開始・終了欄で範囲を選びます。初期範囲は1〜72で、元の64フレーム目から透明です。範囲バーの **白いつまみ** をドラッグすると範囲を変えずに1フレームずつ確認できます。バー横の **リセット** で開始・終了が元に戻ります。**出力フレーム** では **2×2・3×3・4×4・8×8** を選ぶか、2〜64を手入力できます。中央から広がる煙では **スタートスケール** で元の1フレーム目のサイズを指定できます。

`設定・出力 → 時間` では、消え始めや薄れる速さを調整できます。**薄い煙から消す** を上げると、終盤は密度の低い煙から薄くなり、縦横の筋も目立ちにくくなります。下の再生ボタンとタイムラインで結果を確認します。

![切り出し画面。左に煙、右に開始・終了コマと出力コマ数](docs/range.png)

### 3. プレビューと書き出し

**シートをプレビュー** を押すと、今の出力設定で仮シートがボタンの下に表示されます。右下で **カラー＋α PNG** と **512 × 512 px** を選んで書き出します。64コマなら **8列 × 8行、4096 × 4096 px** です。コマは左上から右へ並び、行末で次の行に進みます。調整を続けたいときは **設定を保存** でJSONを残せます。

![8列×8行のシートと、右下の書き出し設定](docs/sheet.png)

## RGBマスクと出力形式

**分割** を押すと煙とR・G・Bを並べて確認できます。標準設定では **R＝不透明度、G＝陰影×不透明度、B＝ハイライト×不透明度** です。`RGB` タブで素材の用途に合わせて割り当てやコントラストを変えられます。

![煙とRの不透明度、Gの陰影、Bのハイライトを並べた画面](docs/channels.png)

| 形式 | 内容 |
| --- | --- |
| PNG | 8ビットの透過カラーまたはRGBマスク |
| TIFF・TGA | 非圧縮、8ビットの透過カラーまたはRGBマスク |
| OpenEXR | HDR倍率を適用した16ビット浮動小数点のRGBマスク |

透過カラーはストレートαです。RGBマスクはsRGBをオフにして読み込みます。PNG・TIFF・TGAのマスクでHDRの強さを使う場合は、ゲーム側のシェーダーで倍率を掛けます。

## 動作環境

煙のシミュレーションと画像の生成には、お使いの端末のGPUをWebGPU経由で使います。NVIDIA製GPUは必須ではありません。CPUに切り替えて煙を計算する機能はありません。

| GPU | 動作条件 |
| --- | --- |
| NVIDIA GeForce | RTX 3060 Tiで確認済み（Windows版Edge） |
| AMD Radeon | ブラウザーとドライバーがWebGPUに対応している構成で利用可能。本ツールでの実機確認は未実施 |
| Intel Arc・Intel内蔵GPU | ブラウザーとドライバーがWebGPUに対応している構成で利用可能。本ツールでの実機確認は未実施 |
| Apple GPU | Appleシリコン搭載Macで、ブラウザーとOSがWebGPUに対応している構成で利用可能。本ツールでの実機確認は未実施 |

同じGPUでも、OS・ドライバー・ブラウザーの組み合わせによって利用できない場合があります。PC版EdgeまたはChromeでハードウェアアクセラレーションを有効にしてください。内蔵GPUや計算が重い環境では「軽量 96³」から試してください。GPUが使えない環境では煙を計算できません。

## Quick start in English

1. Open [Smoke Studio in English](https://deeee5.github.io/smoke-studio/?lang=en). Use the language menu in the top right to switch at any time.
2. Choose a smoke type and look under **Setup & export → Basics**. For a rising plume, use **Place** to move the emitter and puff center.
3. In **Basics**, set the playback range and choose a 2×2, 3×3, 4×4, or 8×8 sheet, or enter the output frame count. The default range is 1–72, with source frames 64–72 transparent. Drag the **white playhead** on the range bar to inspect individual source frames. For a burst, **Start scale** sets its size on the first source frame. Use the orange controls under **Setup & export → Fade** to adjust dissipation.
4. Select **Preview sheet** to check the current export in the panel, then export. At 64 frames of 512 × 512 px, the sheet is 4096 × 4096 px. Choose PNG, TIFF, TGA, or OpenEXR.

Smoke Studio requires a WebGPU-capable browser and GPU. The smoke is simulated on your device. CPU simulation is unavailable.
