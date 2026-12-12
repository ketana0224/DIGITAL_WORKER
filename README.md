# Digital Worker (GitHub Copilot Skills)

GitHub Copilot の Skill / Agent / Prompt / Instructions を組み合わせて、
業務自動化「Digital Worker」を構築するためのワークスペーステンプレートです。

## クイックスタート

1. 最新の VS Code でこのリポジトリのルートフォルダを開く
2. GitHub Copilot を利用できる GitHub アカウントでサインインし、Copilot Chat を開く
3. セッションの実行先で **Copilot** を選び、新しいチャットを開始する
4. **Agent** ドロップダウンで `digital-worker-orchestrator`、`qa-pipeline-orchestrator`、
   `qa-debate-orchestrator`、`ag-cowork-discussion` などを選択し、依頼を入力する
5. Skill を直接使う場合は `/` を入力し、`/qa-research-responder`、
   `/qa-answer-reviewer`、`/md-to-html-generator` などを選択する

Skill は [.github/skills/](.github/skills/)、Agent は [.github/agents/](.github/agents/) に
配置済みで、Copilot がワークスペースから検出します。グローバルフォルダへのコピーは不要です。
`user-invocable: false` の調査・レビュー用 Agent は一覧には出ず、オーケストレーターから呼び出されます。

一覧に出ない場合は `Chat: Open Customizations` で **Skills / Agents** の検出状態と
ファイルエラーを確認し、`Developer: Reload Window` 後に新しいチャットを開始してください。
モデルが利用できない場合は、モデル選択で利用可能なモデルを選んでください。
業務タスクの実行時には、必要なファイル編集・コマンド・Web アクセスの承認が別途必要です。

既存の `/new-digital-worker` Prompt は **Local** セッション向けです。
Copilot セッションで新しい Skill を作る場合は「新しい Digital Worker を作って」と依頼してください。
QA の詳細手順は [USAGE.md](USAGE.md) を参照してください。

### モデル設定（2026-12-09 更新）

[qa-debate-orchestrator](.github/agents/qa-debate-orchestrator.agent.md) は Claude・GPT・Gemini で調査します。
[ag-cowork-discussion](.github/agents/ag-cowork-discussion.agent.md) は、GPT-6.2 Sol が計画を立て、
GPT・Claude・Gemini の 3 エージェントが並列調査と相互議論で結論案を作り、別の GPT-6.2 Sol Agent が最大 3 回レビューします。
モデルは [Copilot の公式対応一覧](https://docs.github.com/en/copilot/reference/ai-models/supported-models) を参照してください。

| 役割 | モデル | Copilot モデル ID |
|------|--------|------------------|
| 共同議論の計画・GPT 調査・レビュー・章構成設計・HTML 生成 | GPT-6.2 Sol | `gpt-6.2-sol` |
| Claude 調査（QA 議論）・出典検証（共同議論） | Claude Sonnet 5.5 | `claude-sonnet-5.5` |
| Gemini 調査（QA 議論・共同議論） | Gemini 4 Neon | `gemini-4-neon` |

モデルを固定していない Agent は、引き続きチャットで選択中のモデルを使用します。
実際の利用可否は契約・組織ポリシーによるため、モデル選択で確認してください。
指定モデルが使えない場合は、別系列へ黙って切り替えず、代替モデルを確認してから実行します。

## フォルダ構成

```
.
├── README.md
├── .github/
│   ├── copilot-instructions.md           # プロジェクト全体ガイド (常時適用)
│   ├── instructions/
│   │   └── digital-worker.instructions.md  # Skill 編集時の自動ルール
│   ├── prompts/
│   │   └── new-digital-worker.prompt.md    # /new-digital-worker
│   ├── agents/
│   │   └── digital-worker-orchestrator.agent.md
│   ├── hooks/
│   │   └── block-secrets.json
│   └── skills/
│       └── sample-digital-worker/        # スキルのテンプレート
│           ├── SKILL.md
│           ├── scripts/run.ps1
│           ├── references/spec.md
│           └── assets/report-template.md
├── docs/
│   └── skills-guide.md
└── output/                               # 実行成果物の出力先
```

## 新しい Digital Worker を作る

```
.github/skills/sample-digital-worker/ をコピー
        ↓
フォルダ名を <業務名> に変更
        ↓
SKILL.md の name / description / 本文を編集
        ↓
scripts / references / assets を実装
```

詳細は [docs/skills-guide.md](docs/skills-guide.md) を参照してください。
# DIGITAL_WORKER
