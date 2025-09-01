# 秋田オンライン塾（公開準備）

このリポジトリは静的サイト（`index.html`）です。GitHub Pages / Netlify / Vercel のいずれでも即デプロイ可能です。

## 1. 事前に置換（本番URL）
以下の `example.com` を本番URLに置換してください。

- `index.html` の `link[rel=canonical]`, `og:url`, `twitter:image`, `og:image`
- `robots.txt` の `Sitemap:`
- `sitemap.xml` の `<loc>`
- JSON-LD の `url`, `logo`

（GitHub Pages の場合）
- 本番URLの例: `https://<username>.github.io/<repo>/`
- カスタムドメインを設定する場合は `CNAME` をルートに追加

## 2. デプロイ手順（GitHub Pages）

```bash
# 初回のみ
git init
git add .
git commit -m "feat: initial site with UI/SEO/CTA"
git branch -M main

# 新規に作成した GitHub リポジトリURLを設定
git remote add origin https://github.com/<username>/<repo>.git

# 反映
git push -u origin main
```

- GitHub の Settings → Pages → Branch を `main` / `/root` に設定
- 数分で公開URLが有効になります

## 3. Netlify / Vercel
- リポジトリを連携 → フレームワークなし（静的） → ビルド不要設定でOK

## 4. 追加の改善案（任意）
- LINE公式URLとQR画像の差し替え（`#cta`）
- `og:image` を自前の静的画像に固定（SNSの見え方を統一）
- ヒーロー背景画像の最終選定
- 404ページ（必要なら）

---

変更概要:
- ヒーロー価値チップ、料金内訳、モバイル固定CTA
- SEO/OG/Twitterメタ、JSON-LD、robots.txt、sitemap.xml
- `.nojekyll` 追加
