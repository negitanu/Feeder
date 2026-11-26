# 設計

`frontend/index.html` の既存SVGファビコンに加え、180 × 180のPNGを `apple-touch-icon` として指定する。PNGは `frontend/src/brand-mark.svg` のマークを背景付きで描画し、Viteの `public` ディレクトリから配信する。Dockerのフロントエンドビルドにも `public` を含める。配信には既存の静的ファイル経路を使う。
