# Smoke Studio

ブラウザーで立体の煙を調整し、ゲーム用のテクスチャシートを作るツールです。PNG・TIFF・TGA・OpenEXRで書き出せます。

[Smoke Studioを開く](https://deeee5.github.io/smoke-studio/)

## 動作環境

煙のシミュレーションと画像の生成には、お使いの端末のGPUをWebGPU経由で使います。NVIDIA製GPUは必須ではありません。CPUに切り替えて煙を計算する機能はありません。

| GPU | 動作条件 |
| --- | --- |
| NVIDIA GeForce | RTX 3060 Tiで確認済み（Windows版Edge） |
| AMD Radeon | ブラウザーとドライバーがWebGPUに対応している構成で利用可能。本ツールでの実機確認は未実施 |
| Intel Arc・Intel内蔵GPU | ブラウザーとドライバーがWebGPUに対応している構成で利用可能。本ツールでの実機確認は未実施 |
| Apple GPU | Appleシリコン搭載Macで、ブラウザーとOSがWebGPUに対応している構成で利用可能。本ツールでの実機確認は未実施 |

同じGPUでも、OS・ドライバー・ブラウザーの組み合わせによって利用できない場合があります。PC版EdgeまたはChromeでハードウェアアクセラレーションを有効にしてください。内蔵GPUや計算が重い環境では「軽量 96³」から試してください。GPUが使えない環境では煙を計算できません。
