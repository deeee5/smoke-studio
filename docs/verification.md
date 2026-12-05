# Smoke Studio 書き出し検証

2026年12月5日、[公開版 79b014f](https://github.com/deeee5/smoke-studio/commit/79b014f519509412d557178c9435a15aff73107e)をEdgeで操作。ダウンロードしたファイルをFFmpegで読み、WebGPUが生成した書き出し直前の値と比較しました。

## 書き出し

- 4〜59フレームの範囲から7コマを等間隔に抽出。1コマ128 × 128 px、3列 × 3行。未使用の2コマを含む147,456画素で位置と値を比較しました。
- 合成、RGB、RGBAの各PNG・TIFF・TGA、RGB HDR EXRの全10形式で不一致は0画素でした。EXRは半精度浮動小数点のまま読み戻し、最大値5.9921875も一致しました。
- RGBA PNGでAを不透明度、陰影、ハイライト、影、輝度、赤、緑、青に変えて比較。RGBの不一致は0画素でした。赤・緑・青は青紫のルックでも確認しました。
- Rに不透明度、Gに陰影、Bに影、Aにハイライトを割り当て、Aの黒点を12%に設定。Aが0でもRGBの少なくとも1成分が0より大きい画素は1,507個ありました。
- 同条件で512 × 512 pxの64コマを8 × 8に並べた4096 × 4096 pxのシートでは、そのような画素が229,586個ありました。RGB PNGとRGBA PNGのRGBは全16,777,216画素で一致しました。

![全形式の結果](export-test.png)

## エンジンへの読み込み

[テスト用のRGBA PNG](mask-sample.png)をダウンロードして、左上を原点とする座標 (195, 62) を確認できます。画像ビューアーではこの画素は透明です。元のRGBを残すには、再保存せずにファイルを直接読み込んでください。

![4つの円は同一画素を示す](mask-view.png)

Unity 6000.3.25f1ではDefault、Input Texture Alpha、sRGBオフ、原寸、非圧縮、ミップマップなしで読み込み、GetPixels32で取得しました。Unreal Engine 5.4.4では既定のPNG補完設定でインポートし、Masks、sRGBオフ、Compress Without Alphaオフに設定。Texture SourceからTGAを書き戻して比較しました。

| 対象 | 座標 (195, 62) のRGBA | 元のPNGからRGBが変わった画素数 |
|---|---|---:|
| RGBA PNG | 255, 36, 255, 0 | — |
| Unity、Alpha Is Transparency オフ | 255, 36, 255, 0 | 0 |
| Unity、Alpha Is Transparency オン | 255, 39, 255, 0 | 55,489 |
| Unreal Engine、Texture Source | 255, 36, 255, 0 | 0 |

Unityの補完でRGBが変わった55,489画素はすべてAが0でした。4096 pxのRGBA PNGでも、Unityの補完オフとUnreal EngineのTexture SourceはRGBA全成分が元のファイルと一致しました。

[集計値（JSON）](verification.json)の `engine` は順にRGB不一致、A不一致、Aが0でRGBが不一致の画素数です。`bleed` はUnityの補完オン、`high-threshold.png` はAの黒点99%のテストです。全10形式の比較は書き出しファイルに対する検証です。エンジンでの比較対象はJSONに列挙したファイルに限ります。GPU圧縮、ミップマップ、実行時のサンプリング、他のバージョンによる変化は含みません。
