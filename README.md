# NowLoading
svelte5個人開発アプリ

# 基本構成
テンプレート
・SvelteKit minimal
・TypeScript 使用
# 開発ツール系
コード品質
・Prettier → コード整形
・ESLint → 静的解析
# テスト
・Vitest
　・unit testing
　・component testing
・Playwright
　・E2Eテスト（ブラウザテスト）
 # TailwindCSS
・追加プラグイン：
　@tailwindcss/typography
　@tailwindcss/forms

# デプロイ構成
・Adapter
　@sveltejs/adapter-cloudflare
　デプロイ先：Cloudflare Pages

# データベース構成
・Drizzle ORM
　・DB：PostgreSQL
　・クライアント：Postgres.JS
　・Docker：使わない（ローカル既存DBを使用）

 # パッケージマネージャー
 ・pnpm
