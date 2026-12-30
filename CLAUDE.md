# line-on-map

構成・データの作り方・デプロイは README.md にある。

## 他の repo から使われているもの

- `public/data/`(公開先は `https://gosyujin.com/line-on-map/data/`)は、fog-tycoon-viewer(`../fog-tycoon-viewer`)の路線図も読んでいる。viewer は `index.json` の `areas`(`id` / `cats`)と `lines`(`cat` / `gid`)、`<エリア>/<種別>.geojson`、`<エリア>/<種別>-stops.geojson` を使い、端末には ETag で確かめながら保存する。
- ファイル名・`index.json` の形・エリアや種別の構成を変えるときは、viewer の `app.js` の `loadLineData` / `lineMeta` が壊れないか確かめ、変えたことをユーザーに伝える。
