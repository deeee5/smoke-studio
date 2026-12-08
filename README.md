# Smoke Studio

Smoke Studioは、煙の動きと見た目をブラウザーで調整し、ゲーム用のテクスチャシートを作るツールです。処理は端末内で完結します。

[日本語で開く](https://deeee5.github.io/smoke-studio/?lang=ja) · [Open in English](https://deeee5.github.io/smoke-studio/?lang=en) · [Quick start](#quick-start-in-english) · [使い方を動画で見る（字幕付き・MP4）](https://deeee5.github.io/smoke-studio/docs/guide.mp4?v=13)

## 操作動画

[![煙の動きと色を調整し、テクスチャシートに書き出す](docs/guide-preview.gif)](https://deeee5.github.io/smoke-studio/docs/watch.html?v=13)

[見たい場面から再生](https://deeee5.github.io/smoke-studio/docs/watch.html?v=13) · [MP4（48秒・日本語字幕と音楽）](https://deeee5.github.io/smoke-studio/docs/guide.mp4?v=13)

エミッターと風で動きを作り、ライティングとグラデーションマップでルックを仕上げる。フェードのタイミングまで調整して、テクスチャシートに書き出せます。 [仕上がりの比較](docs/gradient-map.png)

| 時間 | 見どころ |
|---|---|
| 0:05 | エミッター・風と煙の動き（[作例の設定](docs/emitter-fan.json)） |
| 0:16 | 白煙のライティング |
| 0:20 | グラデーションマップ |
| 0:26 | 光のにじみ・残煙・フェード |
| 0:35 | 書き出し |
| 0:40 | 作例 |

動画と同じ煙を試すには、[透過PNG用の設定](docs/guide-settings.json) または [RGBA PNG用の設定](docs/guide-channels.json) を保存し、**設定を開く** から読み込みます。RGBA PNGは4つのマスクを1枚に格納します。

[12作例の設定をダウンロード（ZIP）](docs/examples.zip) · [作例一覧](docs/gallery.png)

ZIPを展開し、Smoke Studioの **設定を開く** から好きなJSONを選びます。すべて1コマ512 × 512 px、8 × 8の64コマです。煙の形や色を変えてから書き出せます。

![中央から広がる煙をSmoke Studioでプレビュー](docs/overview.png)

**ルック → 画質** の「光のにじみ」は明部だけを広げます。グラデーションマップを使用中は「消光フレーム」で色が暗い煙に戻る時点も設定できます。初期値の0はどちらも無効です。

## 64コマの煙を作る

### 1. 煙のタイプと発生源を決める

**設定 → 基本** の **煙のスタイル** で、タイプを **下から立ちのぼる煙** にします。ルックもここで選べます。`配置` を開くと、緑の点で発生源、オレンジ色の点で膨らむ位置を動かせます。同じ画面の `発生源` で形と放出時間、`膨張位置` で塊の数を調整できます。

![配置を開いた状態。プレビュー上で発生源と膨らむ位置を調整できる](docs/emitter.png)

### 2. 使う区間とコマ数を決める

タイムライン右下の数値に **16〜192** を入力するか、矢印で **64・72・96** を選んで計算する長さを決めます。緑の両端か **出力範囲** の **開始・終了** の数値で切り出す範囲を決め、白いつまみで煙の動きを確認します。終了の右の **リセット** は出力範囲だけを全区間に戻します。**出力フレーム数** は2〜64コマで、2×2・3×3・4×4・8×8のボタンも使えます。

**160フレームのうち先頭64コマを使う例**　総フレームを160、開始を1、終了を64、出力を8×8にします。終了を160にすると、全区間から64コマを等間隔に取り出します。

`設定 → 膨張・フェード` では、初期サイズと、薄れ始め・完全に消えるフレームを指定できます。初期設定では72フレーム中64フレーム目で透明になります。ゲーム側で消す場合は **フェードアウト** をオフにします。区間末フェードも止まり、煙の密度や動きに応じた透明度が残ります。**密度フェード** を上げると、終盤は密度の低い煙から薄くなり、縦横の筋も目立ちにくくなります。下の再生ボタンとタイムラインで結果を確認します。

![下のタイムラインで160フレームから先頭64コマを選び、右の「膨張・フェード」でフェードを調整](docs/range.png)

### 3. プレビューと書き出し

右下で **透過PNG** と **512 × 512 px** を選び、左上の **シート** で並びを確認します。上部の **合成** はルックを反映した煙の色と透明度、**RGBA** は編集したマスクの合成です。タブや発生源を変えても選択中のビューを維持します。**分割** では4チャンネルのシートを同時に確認できます。保存する内容は右下の形式で決まります。**書き出し** で保存します。64コマなら **8列 × 8行、4096 × 4096 px** です。コマは左上から右へ並び、行末で次の行に進みます。調整を続けたいときは **設定を保存** でJSONを残せます。

![8列×8行のシートと、右下の書き出し設定](docs/sheet.png)

## 噴出角度と色の変化

**設定 → 基本** で放出方式を選びます。**バースト（1回）** は中央から一度だけ、**インフロー（連続）** は指定した時間だけ煙を出します。**噴出角度** をオンにすると、風とは独立に噴き出す向きを指定できます。上が0°、右が90°、左が−90°です。

**設定 → 膨張・フェード** では、1.00×が標準です。初期サイズ100%は最初から最大サイズ、不透明度100%は元の煙の濃さです。フェードの開始と終了には、計算元のフレーム番号を使います。

**ルック → ライティング** で光と影を調整できます。**色の変化** では、グラデーションマップで陰影を色に置き換え、Color over Lifetimeで時間に沿って色と不透明度を掛けます。各グラデーションに2〜8色を置けます。

![ルックの色の変化とグラデーションマップ](docs/ramps.png)

## チャンネルと出力形式

**RGBA** タブでR・G・B・Aの入力、黒点、白点、コントラストを個別に設定し、**分割** で確認します。初期値はRとAが不透明度、Gが陰影×不透明度、Bがハイライト×不透明度です。書き出し形式の **チャンネル** から **RGBA** を選ぶと4チャンネルを保存します。**RGBA PNG** ではAが画像の不透明度になります。**RGB** と **EXR** はAを含みません。Aの編集内容は設定に残ります。**合成** には元の煙の色と透明度を保存します。

![R・G・B・Aを並べた画面](docs/channels.png)

| 形式 | 内容 |
| --- | --- |
| PNG | 8ビットの透過カラーまたはRGB・RGBAマスク |
| TIFF・TGA | 非圧縮、8ビットの透過カラーまたはRGB・RGBAマスク |
| OpenEXR | HDR倍率を適用した16ビット浮動小数点のRGBマスク |

透過カラーはストレートαです。RGB・RGBAマスクはsRGBをオフにして読み込みます。PNG・TIFF・TGAのマスクでHDRの強さを使う場合は、ゲーム側のシェーダーで倍率を掛けます。

## Aをハイライト用のマスクに使う

**RGBA** タブでAに **ハイライト × α** を割り当て、**RGBA PNG** で書き出します。ここでのαは元の煙の不透明度です。書き出すAを変更しても、R・G・Bの値は変わりません。Rに不透明度を割り当てておけば、シェーダーでRを不透明度、Aを発光色に掛けるマスクとして使えます。画像ビューアーではAが0の場所が透明になるため、各値の確認には **分割** を使います。

- **Unity** では `Alpha Source` を `Input Texture Alpha` にし、`Alpha Is Transparency` と `sRGB` をオフにします。[Unityの説明](https://docs.unity3d.com/kr/current/ScriptReference/TextureImporterSettings-alphaIsTransparency.html)
- **Unreal Engine** では `Masks (no sRGB)` を選び、`Compress Without Alpha` をオフにします。透明画素のRGBの補完を防ぐには、インポート前にPNGの補完設定を `Never` にします。[PNG Infillの設定](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/TextureUtilitiesCommon/ETextureImportPNGInfill)

![ハイライトが0の画素をPNG・Unity・Unreal Engineで比較](docs/import-test.png)

公開版 `79b014f` で全10形式を書き出し、描画データと全画素を比較しました。Aの8種類の割り当てと、512 px × 64コマのPNGも確認しています。Unity 6000.3.25f1は非圧縮・原寸・ミップマップなし、Unreal Engine 5.4.4は既定のPNG補完で取り込んだTexture Sourceを比較しました。GPU圧縮後やゲーム実行時の値は検証対象外です。

[4チャンネルの操作画面](docs/mask-view.png) · [全10形式の結果](docs/export-test.png) · [検証条件と数値](docs/verification.md)

## 動作環境

タイトル横に **GPU検出済み** と表示されると、GPUを使用できます。**GPU未検出** や **GPU利用不可** が出たときは、プレビュー中央の案内を確認してください。GPUを搭載したPCでも、ブラウザーの設定などでWebGPUを使えない場合があります。

煙のシミュレーションと画像の生成には、お使いの端末のGPUをWebGPU経由で使います。NVIDIA製GPUは必須ではありません。CPUに切り替えて煙を計算する機能はありません。

| GPU | 動作条件 |
| --- | --- |
| NVIDIA GeForce | RTX 3060 Tiで確認済み（Windows版Edge） |
| AMD Radeon | ブラウザーとドライバーがWebGPUに対応している構成で利用可能。本ツールでの実機確認は未実施 |
| Intel Arc・Intel内蔵GPU | ブラウザーとドライバーがWebGPUに対応している構成で利用可能。本ツールでの実機確認は未実施 |
| Apple GPU | Appleシリコン搭載Macで、ブラウザーとOSがWebGPUに対応している構成で利用可能。本ツールでの実機確認は未実施 |

同じGPUでも、OS・ドライバー・ブラウザーの組み合わせによって利用できない場合があります。PC版EdgeまたはChromeでハードウェアアクセラレーションを有効にしてください。総フレームが長いほどGPUメモリを使います。高精細で長い区間を再計算すると5 GB以上使う場合があります。内蔵GPUや計算が重い環境では「軽量 96³」から試してください。GPUが使えない環境では煙を計算できません。

## Quick start in English

1. Open [Smoke Studio in English](https://deeee5.github.io/smoke-studio/?lang=en). Use the language menu in the top right to switch at any time.
2. Choose a smoke type and look under **Settings → Basics**. For a rising plume, use **Place** to move the emitter and puff center.
3. Use the timeline below the viewer. To export the first 64 frames of a 160-frame simulation, set the number at the bottom right to 160, **Start** to 1, **End** to 64 and **Output frame count** to 8×8. Drag the white playhead to inspect the smoke. Type 16–192 frames or choose 64, 72, or 96 from the dropdown. Under **Settings → Expansion & fade**, set the fade end frame or disable **Fade out** to let your game handle the fade. Longer simulations use more GPU memory.
4. Select **Sheet** above the viewer to preview the texture, then choose **Export**. **Composite** shows smoke color and opacity. **RGBA** composites the assigned masks. Tabs and emitters keep your selected view. **Split** shows all four channel sheets. The export format determines what is saved. At 64 frames of 512 × 512 px, the sheet is 4096 × 4096 px. Choose PNG, TIFF, TGA, or OpenEXR.

Under **Look**, Highlight bloom spreads bright highlights. With a gradient map enabled, Ember fade end controls when the mapped colors cool to dark smoke. Both controls default to zero (off).

Use **Burst (once)** or **Inflow (continuous)** in Settings. Enable **Jet angle** to steer the smoke independently of wind. Adjust **Lighting** or **Color ramps** under Look. Gradient map colors shadows and highlights. Color over Lifetime multiplies color and opacity over the selected range or full simulation. In **RGBA**, assign all four masks. Under Channels, RGBA PNG, TIFF and TGA store all four. In RGBA PNG, A is the image opacity. Select Transparent PNG under Composite to save the smoke color and opacity. RGB masks and EXR omit A without changing the saved settings.

Smoke Studio requires a WebGPU-capable browser and GPU. The smoke is simulated on your device. CPU simulation is unavailable.


For packed RGBA PNG masks, sample A independently from RGB. Disable sRGB and Unity’s Alpha Is Transparency, and retain input alpha. [Import test results](docs/verification.md) · [Video guide with Japanese captions](https://deeee5.github.io/smoke-studio/docs/guide.mp4?v=13)


[Download the 12 example settings](docs/examples.zip). Unzip and open any JSON in Smoke Studio. **GPU detected** means WebGPU initialized successfully. If you see an error, the viewer shows what to try next. There is no CPU fallback.


[Watch by chapter](https://deeee5.github.io/smoke-studio/docs/watch.html?v=13) · [Composite settings](docs/guide-settings.json) · [Packed RGBA settings](docs/guide-channels.json)
