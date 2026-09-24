# ステージ2フォグの確認（Issue #137）

## 目的

`FX-S2-FOG-01` の距離・高さによる霞み、足場の視認性、品質別の負荷を確認する専用環境。F12パネルとは別にInspectorから操作する。

## 起動方法と操作

1. Issue #137対応ブランチでUnityを開く。
2. `Assets/Scenes/TestScene/Stage2FogTestScene.unity` を開いてPlayする。
3. Hierarchyの `FX-S2-FOG-01` を選ぶ。
4. Inspectorの `Stage2FogEffect` のチェックを外すとフォグOFF、戻すとONになる。
5. `Quality` をLow / Medium / Highへ変更し、ProfilerとGame画面を比較する。
6. `Density`、`Fog Color`、`Start Distance`、`End Distance`、`Noise Speed`で表現を調整する。再生中の変更は停止すると元に戻る。

## 対象データと確認項目

- 専用シーンのカメラ・簡易森林・フォグだけが対象。保存データや進行度は変更しない。
- 白いボール、手前と奥のトゲ、橋の欠け、シアンのジャンプ台を判別できること。
- 遠景の幹が柔らかく霞み、近くの足場が白く潰れないこと。
- Main Cameraの向きや位置を変えても板の輪郭が見えないこと。
- コンポーネント無効化・GameObject無効化・シーン切り替えで霧が残らないこと。
- UIはScreen Space OverlayまたはUI用Overlay Cameraで描画し、フォグと分離すること。
- モバイル用カメラもDepth TextureをOnにすること。深度を使えない場合はフォグを無効化する。

目印には移動やダメージの機能はない。実ゲームの接触判定テストとは別。

## Editor / Development Build / 本番

シーンはBuild Settingsに自動追加しない。Editorで比較するか、端末計測用Build Profileにだけ追加する。Development BuildではProfilerを接続してCPU/GPU時間を測る。本番用Build Profileから検証シーンを除外する。フォグPrefab本体にはEditor専用APIやデバッグUIを含まず、本番でも使用できる。

導入・調整値・負荷の測定記録は `Assets/Effect/Environment/Stage/FX-S2-FOG-01/README.md` を参照。
