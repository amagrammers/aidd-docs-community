# aidd-docs

AI 駆動開発（AI-Driven Development）の設計方法論を定義する仕様書。

## core/（基本方針・各層の正本）

設計を層構造の JSON として扱うための各層の仕様（要素・検証ルール・層間参照）を、層ごとに 1 ファイルで定義する。

| ファイル | 層 |
| -- | -- |
| `core/10.flow.md` | 層の境界・層間結合の総論 |
| `core/11.requirement.md` | 要求（何を作り、何を作らないか） |
| `core/12.domain.md` | ドメイン（何を扱うか） |
| `core/13.business-workflow.md` | 業務の流れ（どう流れるか） |
| `core/14.c4-model.md` | C4 モデル（どこで動くか） |
| `core/15.verification-workflow.md` | 検証（動いたと何で分かるか） |
| `core/16.techstack.md` | 技術選定（何で作るか） |
| `core/17.architecture.md` | インフラ構成（何の上で動くか） |
| `core/18.frontend.md` | 画面（下流・層 8） |
| `core/19.api.md` | API（下流・層 9） |
| `core/20.db-schema.md` | 保存モデル（下流・層 10） |

## 位置づけ

この仕様を実際のプロジェクトへ適用する際の雛形は `aidd-template`、仕様の層間整合を機械的に強制する
実装は `ai-harness-main`。
