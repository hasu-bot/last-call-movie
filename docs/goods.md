# ラストコール / STORESへの共通導線

既存PR21を継続。日常使い3,000円（トート＋缶バッジ）、タオル3,500円（タオル＋缶バッジ）、応援5,500円（タオル＋トート＋缶バッジ）に更新。
商品写真は未設定で「商品写真準備中」。ポスターなし。

注文・決済・在庫・送料はSTORESに任せる。映画サイトには独自カート・決済API・注文フォームを作らない。
現在はSTORESアカウント・店舗URL・商品登録・決済が未確認で、3商品とも販売準備中。実受注不可。

## YOLO SHOPとの役割

- 商品情報・正規URLの正本：[yolo-official PR19 / shop/catalog.js](https://github.com/hasu-bot/yolo-official/blob/feat/yolo-shop-shopify/shop/catalog.js)
- 移行・在庫案・公開条件：[STORES移行記録](https://github.com/hasu-bot/yolo-official/blob/feat/yolo-shop-shopify/docs/stores-migration.md)
- 登録用説明文：[商品原稿](https://github.com/hasu-bot/yolo-official/blob/feat/yolo-shop-shopify/docs/stores-products.md)

`index.html` はローカル `assets/goods-data.js` → 公式公開 `https://yolo-official.vercel.app/shop/catalog.js` → `assets/catalog-policy.js` → `assets/goods.js` の順に読む。
公式データ取得に失敗した場合は、実URLなし・販売準備中のローカルデータを使用。ローカル側だけに購入URLを入れて販売開始しない。
両サイトは同じ3商品の登録を使い、映画用の重複商品を作らない。初回公開は公式カタログを先に公開し、取得を確認してから映画サイトを公開する。
JS無効時もセット名・価格と準備中表示が残る。

## 在庫と公開条件

構成品はタオル・トート・缶バッジ各20個。STORESフリーで自動共有減算を確認できないため、取り分け案7/7/6（合計20組、タオル13・トート13・缶バッジ20消費）を用意した。未承認・未適用。各セット20組を独立登録しない。
サイトの検証は在庫サーバーの代わりにはならない。所有者が取り分け方式を確認後、STORESの有限在庫を設定する。

日本国内のみ、1注文送料・梱包料500円、無料条件・速達なし、注文から7日以内発送は承認済みで表示へ反映した。STORES設定は未実施。
販売者住所・電話・返品条件・税表示と本番決済、注文送信前までの送料・在庫・総額の検証が残る。
公式カタログで全releaseフラグ・確定した在庫計画・販売中状態・同一の正規店HTTPS商品URLが揃って初めてリンクを有効化する。URLだけでは販売開始しない。

## 写真と検証

実物写真が届いたら、両リポジトリの `img/goods/` に同じファイル名で保存し、正本カタログのphotoを設定する。許可するのはローカルWebP・AVIF・PNG・JPEGのみ。読込失敗は「商品写真準備中」に戻る。
未確認の寸法・素材やモックアップを転用しない。

```bash
node --test tests/commerce.test.cjs
node --check assets/goods-data.js
node --check assets/catalog-policy.js
node --check assets/goods.js
git diff --check
```

`tests/goods.browser.cjs` は既存Playwright回帰テストを新しいセットと公開条件へ更新したもの。今回の画面確認はin-app browserで行い、Playwrightスクリプトは実行していない。fixture内の架空URLは外部通信を遮断した検証専用で、公開カタログに含めない。
既存の上映・ニュース・キャスト・ギャラリーには内容変更を加えていない。
