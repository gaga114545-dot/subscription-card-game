# Muse・Claude・Gemini 連携の進め方

## 基本の流れ

1. ユーザーがやりたい改良を決める。
2. 担当AIが `develop` の最新版を読み、作業ブランチで変更する。
3. `develop` へのプルリクエストを作り、変更内容を日本語で説明する。
4. Muse（ポン吉）が動作確認し、問題なければ `develop` に取り込む。
5. 区切りがついたら、ユーザーの確認後に `main`（公開版）へ反映し、バージョンを付ける。

## 各AIへの頼み方（例）

### Claude

> GitHubリポジトリ gaga114545-dot/subscription-card-game の develop ブランチにある index.html を読んでください。AGENTS.md のルールに従い、スマホで遊びやすく、カードの演出を派手にしてください。ゲームのルールとバランスは変えず、claude/effects ブランチで変更して develop へのプルリクエストを作ってください。

### Gemini

> GitHubリポジトリ gaga114545-dot/subscription-card-game の AGENTS.md と README.md を読んでください。敵や契約カードの新しいアイデアと、イラストの方向性を提案してください。コードは直接変えず、提案をまとめてください。

## 注意

- 同じファイルを複数のAIが同時に編集すると競合するので、担当を分けてから始める。
- 公開版 `main` は安定版。実験は必ず `develop` 側で行う。
