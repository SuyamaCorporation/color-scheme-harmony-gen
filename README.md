# 809 配色スキーム ハーモニー生成

カテゴリ: I-utility  
ファイル: `index.html`（単一静的 SPA）

## 概要
ベース色（カラーピッカー）から色相環計算で調和する配色スキームを自動生成するツール。
WCAG コントラスト比表示と UI モックアッププレビュー付き。

## 主な機能
- 5種の配色スキーム自動生成
  - 補色（Complementary）: 色相180°対角
  - 分割補色（Split Complementary）: 色相150°/210°
  - 類似色（Analogous）: 隣接±30°/±60°
  - 三角形（Triadic）: 色相120°間隔
  - 四角形（Tetradic）: 色相90°間隔
- HEX / HSL / RGB ワンクリックコピー
- WCAG コントラスト比表示（白・黒背景、AA/AAA 判定）
- UI モックアッププレビュー（ナビ・ボタン・本文）
- 配色を最大30件 localStorage に保存・読込
- 東京/大阪/札幌/那覇/福岡プリセット（色相環計算のみ）

## 使い方
1. カラーピッカーでベース色を選択
2. 左パネルでスキームタイプを選択
3. 生成された色の HEX/HSL/RGB をクリックしてコピー
4. WCAG コントラスト比で可読性を確認
5. 「保存」ボタンで最大30配色を記録

## 技術仕様
- 外部 API ゼロ・外部フォント CDN ゼロ
- HSL 色相環計算を純 JavaScript で実装
- WCAG 2.1 相対輝度計算を内蔵
- Tailwind CSS CDN のみ
- localStorage キー: `app-factory-color-scheme-harmony-gen-v1`
