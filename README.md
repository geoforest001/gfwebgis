# ジオフォレストWebGIS

標高データから SHC（曲率標準偏差）と CS立体図をブラウザの中で計算して表示する Web 地図です。地理院の道路や林道などの外部データを重ねて表示できます。

**公開ページ**：https://geoforest001.github.io/gfwebgis/

## 主な機能

- **SHC（曲率標準偏差）**：地形の凹凸のばらつきを3色区分またはグラデーションで表示します。表示 ZL13.1 以上で描画します。GeoTIFF でも出力できます。
- **CS立体図**：曲率と傾斜を色の組み合わせで表した地図を表示します。平滑化 σ を変えられます。
- **背景地図**：地理院タイル（淡色地図・標準地図・写真・陰影起伏図）
- **地理院道路情報**：国土地理院 最適化ベクトルタイルの道路中心線
- **外部データ**：`external_data.json` に登録した PMTiles を重ねて表示します。
  - 色、太さ、縁取り、不透明度、バッファ（線）、面の塗り（塗りつぶし・斜線）を設定できます。
  - 一覧の ≡ をドラッグすると、重ね順を変えられます。並び順はブラウザに保存されます。
  - 線データでは、重なる地理院の道路を隠せます（`roadMask` を設定したデータのみ）。
- **ファイル読み込み**：GeoJSON・KML/KMZ・GPX・シェープファイル・GeoPackage・CSV・GeoTIFF・位置情報入りの写真を、地図にドラッグ＆ドロップして表示します。読み込んだファイルはサーバーに送られません。
- **説明（ⓘ）**：各メニューと外部データの説明・出典を表示します。

## ファイル構成

```
index.html            本体（地図と計算のプログラム）
info.json             メニューの ⓘ に表示する説明文
external_data.json    外部データの一覧と表示の設定
data/*.pmtiles        外部データ（PMTiles）
start_local.bat       ローカルで確認するためのサーバー起動（Windows）
```

## 外部データの追加

1. データを PMTiles（ベクタ）に変換し、`data` フォルダに置きます。
   - GitHub に置けるのは 1ファイル 100MB までです。大きい場合は、最大ズームを下げる（例：16）か、不要な属性を削ってください。
   - 25MB を超えるファイルは、ブラウザからは上げられないため、GitHub Desktop で登録します。
2. `external_data.json` に1件追加します。

```json
{
  "file": "xxxx.pmtiles",
  "name": "一覧に表示する名前",
  "description": "ⓘ に表示する説明",
  "attribution": "地図右下に表示する出典（HTML のリンクも可）",
  "roadMask": true,
  "style": { "color": "#0063d1", "width": 4 }
}
```

`file` と `name` 以外は省略できます。

### style に書ける項目

| 項目 | 内容 | 初期値 |
|---|---|---|
| `color` | 色（#rrggbb） | 自動で割り当て |
| `width` | 線の太さ [px] | 4 |
| `opacity` | 不透明度 [%] | 100 |
| `casing` / `casingColor` / `casingWidth` | 縁取りの表示・色・太さ（左右それぞれ [px]） | true / #ffffff / 1 |
| `fill` | 面の塗り（`solid` 塗りつぶし・`hatch` 斜線・`none` なし） | solid |
| `fillOpacity` | 面の塗りの濃さ [%] | 15 |
| `hatchSpacing` / `hatchWidth` | 斜線の間隔・太さ [mm] | 2 / 0.3 |
| `buffer` / `bufferDist` / `bufferOpa` | 線のバッファの表示・片側の幅 [m]・不透明度 [%] | false / 20 / 50 |
| `graduated` | 属性の値による段階区分（下記） | なし |

段階区分の例（属性 `strahler` の値で色と太さを分ける）：

```json
"graduated": {
  "field": "strahler",
  "classes": [
    { "min": 0.5, "max": 1.5, "label": "1", "color": "#9ecae1", "widthMm": 0.26 },
    { "min": 1.5, "max": 2.5, "label": "2", "color": "#6baed6", "widthMm": 0.46 }
  ]
}
```

太さは `widthMm`（mm）または `width`（px）で指定します。

## 説明文の変更

`info.json` を書き換えます。キー（`map`、`shc`、`cs`、`road`）ごとに、`title`（題名）、`text`（文）、`sections`（`heading` 小見出し・`text` 文・`items` 箇条書き）を書きます。

- 文の中では `**太字**` と `[文字](URL)` のリンクが使えます。
- `{{標高データの出典}}` と書いた位置には、選んでいる標高データの出典が入ります。

## ローカルでの確認

PMTiles を読むため、ファイルを直接開く（file://）のではなく、Web サーバーを通して開く必要があります。

- **Windows**：`start_local.bat` をダブルクリックします（Node.js が必要）。ブラウザで http://localhost:8000/ が開きます。
- **手動で起動する場合**：このフォルダで `npx http-server -p 8000 -c-1` を実行します。

## 出典

- 背景地図・標高データ：[地理院タイル](https://maps.gsi.go.jp/development/ichiran.html)
- 標高データ：[全国Q地図](https://maps.qchizu.xyz/)（Q地図タイル（測量法に基づく国土地理院長承認（使用）R8JHs274））
- 道路：[国土地理院最適化ベクトルタイル](https://github.com/gsi-cyberjapan/optimal_bvmap)
- 長野県林道路網：「長野県の林道路網（2022〜2026年度）」（[長野県](https://www.geospatial.jp/ckan/organization/nagano-rinsei)、[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja)）を改変して作成
- SHC・CS立体図・伊那市のデータ：Geo･Forest Co., Ltd.

## 参考文献

- 戸田堅一郎（2012）航空レーザ測量データを用いた微地形図の作成、砂防学会誌 65巻2号 51–55
- 戸田堅一郎（2022）山地災害リスクを低減する技術の開発
