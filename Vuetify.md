## 前提
Vue.jsでいけているSPAを作成したい。
Vue.js用コンポーネントライブラリーVuetifyを活用するための手順をここに記載する。

## vuetifyのインストール
```bash
npm install --save vuetify
```

## vuetifyのインストール
```bash
npm install --save material-design-icons-iconfont
```

## `main.js`へ以下をimportする。
```bash
import 'vuetify/dist/vuetify.min.css'
import 'material-design-icons-iconfont/dist/material-design-icons.css'
```

## `yarn`で反映する。
```
yarn
yarn serve
```