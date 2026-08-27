# 🎨 Antigravity LP作成Skill (LP Builder)

このフォルダは、**Antigravity** を使って高品質なランディングページ（LP）を自動生成するためのスキルパッケージです。

Claude Codeでの `CLAUDE.md` を用いた手法をベースに、Antigravity固有の強みである**AI画像自動生成 (`generate_image`)** や **モダンデザインルール**、**レスポンシブ最適化** を統合しています。

---

## 📁 フォルダ構成

```
LP作成Skill/
├── SKILL.md                    ← Antigravityが読み込むスキル定義ファイル
├── README.md                   ← 本マニュアル
├── templates/
│   └── LP_SPEC_template.md     ← ユーザー記入用テンプレート
└── examples/
    └── seminar_lp_example.md   ← セミナー集客LPの要件記入例
```

---

## 🚀 使い方ステップ

### パターンA: このワークスペースでそのまま使う場合（おすすめ）

1. `templates/LP_SPEC_template.md` をコピーして、作業プロジェクトフォルダに **`LP_SPEC.md`** という名前で保存します。
2. `LP_SPEC.md` の空欄【 】を埋めます。
3. Antigravityに以下のように指示を出します：

> 💬 **指示プロンプト例：**
> 「`LP_SPEC.md` の要件に基づいて、レスポンシブなLP（`index.html`）を作成してください。必要な画像は `generate_image` を使って生成してください。」

---

### パターンB: 全プロジェクトで常時使える「グローバルSkill」として登録する場合

どのプロジェクトからでも `LP作成` や `LPを作って` と言うだけでこのスキルを自動適用したい場合は、以下のいずれかの場所にこのフォルダ（または `SKILL.md`）を配置してください。

1. **グローバル設定ルートへの配置**:
   `C:\Users\win\.gemini\config\skills\lp-builder\` フォルダを作成し、その中に `SKILL.md` を配置します。
2. **`skills.json` による登録**:
   `C:\Users\win\.gemini\config\skills.json` に以下のエントリを追加します：
   ```json
   {
     "entries": [
       { "path": "D:/NCloud/AI-workroom/Antigravity/Skills/LP作成Skill" }
     ]
   }
   ```

---

## 🌟 主な機能と特徴

- **画像素材の自動作成**: プレースホルダーではなく、AI画像生成機能（`generate_image`）でヘッダーや図解を自動生成。
- **心理フローに基づいた標準構成**: 認知（FV）→ 共感（課題）→ 解決 → 信頼（実績）→ 行動（CTA）の順序を自動維持。
- **モダンデザイン標準搭載**: Google Fonts、グラデーション、カードエフェクト、スクロールフェードインアニメーションが自動適用されます。
