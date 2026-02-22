# Cursor Skills

Cursor AI Agent 用の自作スキル集です。

## スキル一覧

### 汎用スキル (`skills/`)

| スキル | 説明 |
|--------|------|
| [brainstorming](skills/brainstorming/) | 創造的作業前に要件・設計を探索 |
| [catchy-copy](skills/catchy-copy/) | 刺さるキャッチコピー・タイトル作成 |
| [deep-research](skills/deep-research/) | Gemini Deep Research による自律的な調査 |
| [female-copywriting](skills/female-copywriting/) | 女性向けコピーライティング |
| [human-writing](skills/human-writing/) | AIっぽさを消した人間らしい文章 |
| [invoice-organizer](skills/invoice-organizer/) | 請求書・領収書の自動整理 |
| [revealjs](skills/revealjs/) | プレゼンテーション作成 |
| [ship-learn-next](skills/ship-learn-next/) | 学習コンテンツを実装計画に変換 |
| [short-video-creation](skills/short-video-creation/) | バズるショート動画の構成・脚本設計 |
| [test-driven-development](skills/test-driven-development/) | TDD による実装 |
| [title-design](skills/title-design/) | タイトル・サムネイル設計 |
| [video-downloader](skills/video-downloader/) | YouTube 動画ダウンロード |

### Cursor 向けスキル (`skills-cursor/`)

| スキル | 説明 |
|--------|------|
| [create-rule](skills-cursor/create-rule/) | Cursor ルール作成 |
| [create-skill](skills-cursor/create-skill/) | Agent Skill 作成ガイド |
| [create-subagent](skills-cursor/create-subagent/) | サブエージェント作成 |
| [migrate-to-skills](skills-cursor/migrate-to-skills/) | スキルへの移行 |
| [update-cursor-settings](skills-cursor/update-cursor-settings/) | Cursor 設定の変更 |

## 使い方

各スキルフォルダ内の `SKILL.md` を `.cursor/skills/` または `.cursor/skills-cursor/` に配置して使用します。

```bash
# 例: brainstorming スキルをインストール
cp -r skills/brainstorming ~/.cursor/skills/
```

## ライセンス

MIT
