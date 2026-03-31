# テンプレート集（Web制作特化）

---

## TODO テンプレート

`todos/YYYY-MM-DD.md`

```markdown
# {{DATE}} のTODO

## 案件タスク
- [ ] 

## その他
- [ ] 

## 完了
- [x] 

## メモ

```

---

## 案件 README テンプレート

`projects/{slug}/README.md`

```markdown
# {{PROJECT_NAME}}

## 概要
- **クライアント**: {{CLIENT}}
- **種別**: {{TYPE}}（コーポレート / LP / EC / リニューアル / その他）
- **作成日**: {{DATE}}

## 要件・デザイン
- **要件の状況**: {{REQUIREMENTS_STATUS}}（仕様書あり / ざっくり / 白紙）
- **デザインカンプ**: {{DESIGN_STATUS}}（完成済み / 一部あり / 自分で作る / なし）
- **現在のフェーズ**: {{CURRENT_PHASE}}

## ページ構成
- トップページ
- （ページを追記）

## スケジュール・予算
- **納期**: {{DEADLINE}}
- **予算**: {{BUDGET}}

## 実装
- **技術スタック**: {{STACK}}

## 参考サイト
- （URLを追記）

## 備考

```

---

## 案件ステータス テンプレート

`projects/{slug}/status.md`

```markdown
# {{PROJECT_NAME}} ステータス

**現在のステータス**: ヒアリング
**最終更新**: {{DATE}}

## 進捗

| フェーズ | ステータス | 備考 |
|---------|-----------|------|
| ヒアリング | ⬜ 未着手 | |
| 見積もり | ⬜ 未着手 | |
| デザイン | ⬜ 未着手 | |
| 実装 | ⬜ 未着手 | |
| チェック | ⬜ 未着手 | |
| 納品 | ⬜ 未着手 | |
| 完了 | ⬜ 未着手 | |

ステータス記号: ⬜ 未着手 / 🔄 進行中 / ✅ 完了 / ⏸ 保留

## クライアント確認待ち
- （確認事項を追記）

## 更新履歴
- {{DATE}} 案件作成
```

---

## インボックスメモ テンプレート

`inbox/YYYY-MM-DD-HHMMSS.md`

```markdown
---
captured: {{DATETIME}}
processed: false
---

{{CONTENT}}
```

---

## ノート テンプレート

`notes/YYYY-MM-DD-{{SLUG}}.md`

```markdown
# {{TITLE}}

**日付**: {{DATE}}
**カテゴリ**: {{CATEGORY}}

## 内容

{{CONTENT}}

## アクションアイテム
- [ ] 
```

カテゴリ候補: 壁打ち / アイデア / 議事録 / リサーチ / 振り返り / その他

---

## 振り返りログ テンプレート

`logs/YYYY-MM-DD.md`

```markdown
# {{DATE}} の活動ログ

## 今日やったこと
- 

## 進んだ案件
- 

## 明日やること
- 
```

---

## プロフィール テンプレート

`profile.md`

```markdown
# プロフィール

## 働き方
- **スタイル**: {{WORK_STYLE}}
- **案件の受け方**: {{HOW_GET_PROJECTS}}
- **セットアップ日**: {{DATE}}

## 上流工程
- **要件の決まり方**: {{REQUIREMENTS_PATTERN}}
- **デザインカンプ**: {{DESIGN_PATTERN}}

## 案件・課題
- **よく手がける案件**: {{WORK_TYPE}}
- **ワークフローの課題**: {{PAIN_POINTS}}

## 技術スタック
- **よく使う技術**: {{STACK}}

## 部署
- （作成した部署を随時追記）

## 更新履歴
- {{DATE}} 初回セットアップ
```

---

## 部署タスク テンプレート

`departments/{id}/tasks/YYYY-MM-DD-{{SLUG}}.md`

```markdown
# {{TITLE}}

**日付**: {{DATE}}
**関連案件**: {{PROJECT}} （なければ「なし」）
**ステータス**: 未着手 / 進行中 / 完了

## 依頼内容

{{CONTENT}}

## 成果

（完了後に記入）
```
