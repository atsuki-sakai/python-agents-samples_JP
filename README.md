# サンプルエージェント

このフォルダには[Python Agent Development Kit](https://github.com/google/adk-python) (Python ADK)のサンプルエージェントが含まれています。

このディレクトリの各フォルダには、異なるエージェントサンプルが含まれています。

## はじめに

1.  **前提条件:**

    *   Python Agent Development Kit. [ADK クイックスタートガイド](https://google.github.io/adk-docs/get-started/quickstart/)を参照してください。
    *   Python 3.9+ および [Poetry](https://python-poetry.org/docs/#installation)。
    *   Google Cloud (Vertex AI) へのアクセスおよび/またはGemini API Key（エージェントによって異なります - 各エージェントのREADMEを参照）。

2.  **サンプルエージェントの実行:**

    *   特定のエージェントのディレクトリに移動します（例: `cd agents/llm-auditor`）。
    *    `.env.example` ファイルを `.env` にコピーし、必要な環境変数（API キー、プロジェクト ID など）を入力します。必要な変数の詳細については、エージェントの特定のREADMEを参照してください。
    *   Poetryを使用して依存関係をインストールします: `poetry install`
    *   エージェントの `README.md` の指示に従って実行します（例: `adk run .` または `adk web` を使用）。


## エージェントカテゴリ

以下のエージェントサンプルをカテゴリ別に確認してください:

| エージェント名                                  | 使用ケース                                                                                                                              | タグ | インタラクション種別 | 複雑度 | エージェント種別   | 業界                      |
| :------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------- | :-: | :--------------- | :--------- | :----------- | :---------------------------- |
| [Academic Research](academic-research) | 研究者が最新の出版物を特定し、新興研究分野を発見することを支援 |   Multi-agent, Custom tool, Evaluation | Workflow | Easy | Multi Agent | Academia                        |
| [Brand Search Optimization](brand-search-optimization) | 上位検索結果を分析・比較してeコマース商品データを充実化。「Null & low recovery」/ 「Zero Results」検索問題への対処や商品データのギャップ特定に有用 |   Multi-agent, Custom tool, BigQuery connection, Evaluation, Computer use   | Workflow | Easy | Multi Agent | Retail                        |
| [Cymbal Home & Garden Customer Service Agent](customer-service) | ホームセンター、ガーデニング関連用品のカスタマーサービス、商品選択、注文管理 |  Custom tool, Async tool, External system calls, Live streaming, Multimodal   | Conversational         | Advanced     | Single Agent       | Retail                        |
| [Data Engineering Agent](data-engineering) | 高度なBigQueryおよびDataformパイプライン構築用に設計されたデータエンジニアリングエージェント |  BigQuery, Dataform, ELT Pipelines, Data Curation, Data Modelling, Data Preperation, Data Ingestion, Analytics Engineering, Data Engineering   | Conversational | Advanced | Single Agent | Horizontal                    |
| [Data Science Agent](data-science) | 高度なデータ分析用に設計されたマルチエージェントシステム |  Function tool (Python), Agent tool, NL2SQL, Structured data, Database   | Conversational | Advanced | Multi Agent | Horizontal                    |
| [Financial Advisor](financial-advisor) |  金融投資アドバイザーに金融・投資関連トピックの教育コンテンツを提供して支援 |   Risk Analysis, Strategy Generation, Summarization, Report generation  | Workflow | Easy | Multi Agent | Financial Services            |
| [FOMC Research Agent](fomc-research) | 市場イベント分析 |   Summarization, Report generation  | Workflow | Advanced | Multi Agent | Financial Services            |
| [Gemini Fullstack](gemini-fullstack) | Geminiを使用した高度でフルスタックの研究エージェント構築の設計図。複雑なエージェンティックワークフロー、モジュラーエージェント、Human-in-the-Loop (HITL) ステップを実証 | Multi-agent, Function calling, Web search, React frontend, FastAPI backend, Human-in-the-Loop | Workflow | Advanced | Multi Agent | Horizontal |
| [LLM Auditor](llm-auditor)                   | チャットボット応答検証、コンテンツ監査 |   Gemini with Google Search, Multi-agent  | Workflow         | Easy       | Multi Agent  | Horizontal                    |
| [Marketing Agency](marketing-agency)                   | 新しいウェブサイトや製品の立ち上げを効率化。最適なDNSドメインの特定、完全なウェブサイト生成、マーケティング戦略開発、ブランド資産設計 | Content generation, Website creation, Code generation, Strategy development  | Workflow         | Easy       | Multi Agent  | Horizontal                    |
| [Medical Pre-Authorization](medical-pre-authorization)                   | 医療記録と健康保険を分析して保険適用と受給資格を即座に判定し、事前承認プロセスを自動化 | Custom tool, Document Analysis, Report Generation  | Conversational         | Intermediate       | Multi Agent  | Healthcare                    |
| [Personalized Shopping](personalized-shopping) | 商品推奨 | E-commerce, Personalized agent, Shopping assistant, Single-agent, Product recommendation, Product discovery, Chatbot    | Conversational         | Easy        | Single Agent     | E-commerce                    |
| [Vertex AI Retrieval Agent](RAG) | RAG搭載エージェント / Vertex AI RAGエンジンにアップロードされた文書に関する質問に答え、ソース材料の引用を含む有益な回答を提供 |  RAG engine   | Workflow              | Intermediate        | Single Agent       | Horizontal                    |
| [Safety Guardrail Plugins](safety-plugins) | 安全フィルタープラグイン: 判定者としてのGemini、フィルターとしてのModel Armor |  Plugin, Security, Guardrail, Jailbreak, Multiagent   | Conversational/Workflow              | Intermediate        | Plugin       | Safety &Security                    |
| [Short Movie Agents](short-movie-agents) | ユーザーの意図に基づいてエンドツーエンドの動画を構築 |   Multi-agent, Custom tool | Workflow | Intermediate | Multi Agent | Media
| [Software Bug Assistant](software-bug-assistant)         | 内部チケットシステムと外部知識ソース（GitHub、StackOverflow、Google検索）にクエリを送信して類似問題と診断を見つけ、ソフトウェアバグ解決を支援 | RAG, MCP, Bug Tracking, Google Search, IT Support, Database Integration, API  | Workflow/Conversational | Intermediate | Single Agent | Horizontal / IT Support            |
| [Travel Concierge](travel-concierge) | トラベルコンシェルジュ、デジタルタスクアシスタント |   Function tool (Python), Custom tool, Agent tool, Input and output schema, Updatable context, Dynamic instructions  | Conversational | Advanced | Multi Agent | Travel                        |
| [Auto Insurance Agent](auto-insurance-agent) | メンバー、請求、報酬、ロードサイドアシスタンスを管理する自動車保険エージェント |   [Apigee](https://cloud.google.com/apigee/docs/api-platform/get-started/what-apigee), [Apigee API hub](https://cloud.google.com/apigee/docs/apihub/what-is-api-hub), Agent Tool  | Conversational | Easy | Multi Agent | Financial Services
| [Image Scoring](image-scoring) | ポリシーに基づいて画像を生成し、生成された画像にスコアを付けてポリシー遵守を測定する画像スコアリングエージェント | Function tool (Python), Agent tool, Imagen, Loop Agent | Conversational | Easy       | Multi Agent  | Horizontal
| [Incident Management](incident-management) | ServiceNowと[Application Integration Connectors](https://cloud.google.com/application-integration/docs/using-integration-connectors)による動的アイデンティティ伝播の活用を実演するエージェントサンプル |   [Application Integration](https://cloud.google.com/application-integration/docs/overview), [Integration Connectors](https://cloud.google.com/integration-connectors/docs/overview), Agent Tool  | Conversational | Easy | Single Agent | Customer Support
| [Order Processing](order-processing) | [Application Integration Connectors](https://cloud.google.com/application-integration/docs/using-integration-connectors)を活用して注文を自動化し、ワークフローにhuman in the loopを含める方法を実演するエージェントサンプル |   [Application Integration](https://cloud.google.com/application-integration/docs/overview), [Integration Connectors](https://cloud.google.com/integration-connectors/docs/overview), Agent Tool  | Conversational | Easy | Single Agent | Order Management
| [Google Trends Agent](google-trends-agent) | BigQueryデータセットを使用してGoogle Trendsから人気検索用語を表示。地域と期間別のトレンドトピックを表示 | BigQuery, Trend analysis, Sequential agent | Conversational | Medium | Sequential Agent | Marketing & Analytics |



## このリポジトリでのエージェントの使用

このセクションでは、このリポジトリにあるエージェントサンプルの実行、テスト、評価、および潜在的なデプロイ方法についての一般的なガイダンスを提供します。基本的な手順は似ていますが、**各エージェントには独自の特定の要件と、専用の`README.md`ファイル内に詳細な指示があります。**

**最も正確で詳細な手順については、常に特定のエージェントのディレクトリ内の`README.md`（例：`agents/fomc-research/README.md`）を参照してください。**

期待できる一般的なワークフローは以下の通りです：

1.  **エージェントを選択:** 上記の表から、あなたの興味や使用ケースに合うエージェントを選択します。
2.  **エージェントディレクトリに移動:** ターミナルを開き、メインリポジトリディレクトリからエージェントのメインディレクトリに移動します：
    ```bash
    cd python/agents/<agent-name>
    # 例: cd python/agents/fomc-research
    ```
3.  **エージェントのREADMEを確認:** **これが最も重要なステップです。** このディレクトリ内の`README.md`ファイルを開きます。以下が含まれています：
    *   エージェントの目的とアーキテクチャの詳細な概要
    *   特定の前提条件（例：APIキー、クラウドサービス、データベースセットアップ）
    *   ステップバイステップのセットアップとインストール指示
    *   エージェントをローカルで実行するためのコマンド
    *   評価実行の指示（該当する場合）
    *   テスト実行の指示（該当する場合）
    *   デプロイメントの手順（該当する場合）

4.  **セットアップと設定:**
    *   **前提条件:** メインの「はじめに」セクションに記載された一般的な前提条件*および*エージェントのREADMEで言及された特定の前提条件を満たしていることを確認します。
    *   **依存関係:** エージェント固有のPython依存関係をPoetryを使用してインストールします（このコマンドは通常、エージェントのメインディレクトリから実行されます）：
        ```bash
        poetry install
        ```
    *   **環境変数:** ほとんどのエージェントは環境変数による設定が必要です。エージェントのディレクトリ内で`.env.example`ファイルを`.env`にコピーし、特定の値（APIキー、プロジェクトIDなど）を入力します。必要な変数の詳細については、エージェントのREADMEを参照してください。これらの変数をシェル環境に読み込む必要がある場合があります（例：bashで`source .env`または`set -o allexport; . .env; set +o allexport`を使用）。

5.  **エージェントをローカルで実行:**
    *   エージェントは通常、ADK CLIまたはADK Dev UIを使用してテストと対話のためにローカルで実行できます。特定のコマンドは少し異なる場合があります（例：実行する正確なディレクトリ）ので、エージェントのREADMEを確認してください。
        **CLI:** エージェントの*コアコード*ディレクトリ（例：`agents/fomc-research/fomc_research/`）内から`adk run .`を実行することが多いです。
        ```bash
        # 例（正確なパスについてはエージェントのREADMEを確認）
        cd agents/fomc-research/fomc_research/
        adk run .
        ```
    *   **ADK Dev UI:** エージェントの*メイン*ディレクトリ（例：`agents/fomc-research/`）から`adk web .`を実行することが多いです。
        ```bash
        # 例（正確なパスについてはエージェントのREADMEを確認）
        cd agents/fomc-research/
        adk web
        ```
        その後、提供されたURLをブラウザで開き、ドロップダウンメニューからエージェントを選択します。

6.  **エージェントの評価:**
    *   多くのエージェントには、パフォーマンスを評価するためのスクリプトとデータを含む`eval/`ディレクトリが含まれています。
    *   エージェントのREADMEは、これらの評価を実行する方法（例：`python eval/test_eval.py`）を説明します。これにより、特定のタスクでのエージェントの有効性を検証できます。

7.  **エージェントコンポーネントのテスト:**
    *   `tests/`ディレクトリには、ユニットテストや統合テスト（例：カスタムツール用）が含まれることが多いです。
    *   これらは個々のコードコンポーネントが正しく機能することを保証します。
    *   エージェントのREADMEは、これらのテストの実行方法について指示を提供する場合があり、多くの場合`pytest`などのフレームワークを使用します。

8.  **エージェントのデプロイ:**
    *   一部のエージェントは、通常[Vertex AI Agent Engine](https://cloud.google.com/vertex-ai/generative-ai/docs/agent-engine/overview)へのデプロイ用に設計されています。
    *   `deployment/`ディレクトリには、必要なスクリプト（`deploy.py`など）と設定ファイルが含まれています。
    *   デプロイメントは通常、特定のGoogle Cloudセットアップ（プロジェクトID、有効化されたAPI、権限）が必要です。エージェントのREADMEと`deployment/`フォルダ内のスクリプトは、`fomc-research`エージェントのドキュメントで示された例と同様の詳細な指示を提供します。

各エージェントの`README.md`内の特定の指示に従うことで、これらの多様な例を効果的にセットアップ、実行、評価、テスト、および潜在的にデプロイできます。

## エージェントのディレクトリ構造
ここに表示されている各エージェントは以下のように整理されています:

```bash
├── agent-name
│   ├── agent_name/
│   │   ├── shared_libraries/               # ツール用のヘルパー関数を含むフォルダ
│   │   ├── sub_agents/                     # 各サブエージェント用のフォルダ
│   │   │   │   ├── tools/                  # サブエージェント用のツールフォルダ
│   │   │   │   ├── agent.py                # サブエージェントのコアロジック
│   │   │   │   └── prompt.py               # サブエージェントのプロンプト
│   │   │   └── ...                         # その他のサブエージェント
│   │   ├── __init__.py                     # エージェントを初期化
│   │   ├── tools/                          # ルーターエージェントで使用されるツールのコードを含む
│   │   ├── agent.py                        # エージェントのコアロジックを含む
│   │   ├── prompt.py                       # エージェントのプロンプトを含む
│   ├── deployment/                         # Agent Engineへのデプロイメント
│   ├── eval/                               # 評価方法を含むフォルダ
│   ├── tests/                              # ツール用のユニットテストを含むフォルダ
│   ├── agent_pattern.png                   # エージェントパターンの図表
│   ├── .env.example                        # エージェント固有の環境変数を保存
│   ├── pyproject.toml                      # プロジェクト設定
│   └── README.md                           # エージェントの概要を提供
```
### 一般的な構造

各エージェントのルートは`agents/`の下にある独自のディレクトリに存在します。例えば、`llm-auditor`エージェントは`agents/llm-auditor/`に配置されています。


#### ディレクトリの詳細

1.  **`agent_name/`（コアエージェントコード）**:
    *   このディレクトリにはエージェントのコアロジックが含まれています。
    *   **`shared_libraries/`**: （オプション）複数のサブエージェント間で共有されるコードを含みます。
    *   **`sub_agents/`**: サブエージェントの定義とロジックを含みます。
        *   各サブエージェントには独自のディレクトリがあります（例：`llm-auditor`の`critic/`、`reviser/`）。
        *   **`tools/`**: サブエージェント固有のカスタムツールを含みます。
        *   **`agent.py`**: モデル、ツール、指示を含むサブエージェントの動作を定義します。
        *   **`prompt.py`**: サブエージェントの動作をガイドするために使用されるプロンプトを含みます。
    *   **`__init__.py`**: フォルダから`agent.py`をインポートして`agent_name`ディレクトリをPythonパッケージとしてマークする初期化ファイル。
    *   **`tools/`**: メインエージェントで使用されるカスタムツールを含みます。
    *   **`agent.py`**: サブエージェント、モデル、ツール、指示を含むメインエージェントの動作を定義します。
    *   **`prompt.py`**: メインエージェントの動作をガイドするために使用されるプロンプトを含みます。

    最初のフォルダ名は単語間に「-」がありますが、コアロジックは同じエージェント名で単語間に「_」があるフォルダに保存されています（例：`llm_auditor`）。これはPoetryによって課されるプロジェクト構造によるものです。

2.  **`deployment/`**

    *   Vertex AI Agent Engineなどのプラットフォームにエージェントをデプロイするために必要なスクリプトとファイルを含みます。
    *   `deploy.py`スクリプトがここにあることが多く、デプロイメントプロセスを処理します。

3.  **`eval/`**

    *   エージェントのパフォーマンスを評価するためのデータとスクリプトを含みます。
    *   テストデータ（例：`.test.json`ファイル）と評価スクリプト（例：`test_eval.py`）が通常ここに配置されます。

4.  **`tests/`**

    *   エージェント用のユニットテストと統合テストを含みます。
    *   テストファイル（例：`test_agents.py`）はエージェントの機能を検証するために使用されます。

5.  **`agent_pattern.png`**

    *   サブエージェントとその相互作用を含む、エージェントのアーキテクチャを示すビジュアル図表。

6.  **`.env.example`**

    *   エージェントの実行に必要な環境変数を示すサンプルファイル。
    *   ユーザーはこのファイルを`.env`にコピーして、固有の値を入力する必要があります。

7.  **`pyproject.toml`**

    *   プロジェクトメタデータ、依存関係、ビルドシステム設定を含みます。
    *   依存関係管理のためにPoetryによって管理されます。

8.  **`README.md`**

    *   目的、セットアップ指示、使用例、カスタマイゼーションオプションを含む、エージェント固有の詳細なドキュメントを提供します。

## 例: `llm-auditor`

`llm-auditor`エージェントはこの構造を効果的に実証しています。以下を含みます：

*   コア`llm_auditor/`ディレクトリ。
*   `llm_auditor/sub_agents/`のサブエージェント（`critic/`や`reviser/`など）。
*   `deployment/`のデプロイメントスクリプト。
*   `eval/`の評価データとスクリプト。
*   `tests/`のテスト。
*   `.env.example`ファイル。
*   `pyproject.toml`ファイル。
*   `README.md`ファイル。
