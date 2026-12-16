# 👋 Hi, I'm Takamaru1121

[![Zenn](https://img.shields.io/badge/Zenn-3EA8FF?style=flat-square&logo=zenn&logoColor=white)](https://zenn.dev/takamaru1121)


**Cloud Infrastructure / SRE** を目指して個人開発・インフラ検証に取り組んでいます。
「止まらない仕組み」「限られた計算資源でのキャパシティ最適化」「IaCによる再現性」をテーマに、個人開発と実測検証を行っています。

## 🚀 主要プロジェクト（アーキテクチャの使い分け）

| プロジェクト | 役割・コンセプト | 主な技術スタック |
| :--- | :--- | :--- |
| **[hybrid-voice-partner](https://github.com/Takamaru1121/hybrid-voice-partner)** | **品質・クラウドDR重視のハイブリッドAI基盤**<br>STTホスト分離でDRAM 71%削減・Firestore自動復旧・Terraform管理 | Python / Ollama (14B) / Gemini API / Docker / Terraform / Firestore |
| **[discord-voice-partner-cloud](https://github.com/Takamaru1121/discord-voice-partner-cloud)** | **24時間本番稼働・コストゼロ運用Bot**<br>GCP無料枠 (`e2-micro`) ＋ 予算アラートで複数人通話を常時稼働 | Node.js 22 (DAVE) / Gemini API / Docker / Terraform / GCP |
| **[duplex-ego-partner](https://github.com/Takamaru1121/duplex-ego-partner)** | **完全ローカル全二重・自我自律型対話基盤**<br>WebSocket双方向通信・0.08秒即時割り込み・単一GPU限界検証 | Python / FastAPI / WebSocket / Ollama (14B) / ffmpeg / Docker |

## 🚧 現在進行中の設計・実装（Next Architecture）

### **asymmetric-ai-streaming-agent**（要件定義・設計完了 / Phase 1 プロトタイプ実装中）
* **コンセプト**：重い 3D ゲームプレイや AI 開発環境と並行し、100ms 以内の即時割り込み対話・リアルタイム画面認識・自動操作を同時実行する**非対称デュアル・マルチエージェント基盤**
* **アーキテクチャの核**：
  * **反射系（小脳）と対話系（前頭前野）のコンテナ分離**：軽量 VLM/OCR による超低遅延操作コンテナと、32B クラス LLM による戦略・雑談コンテナを Redis Pub/Sub で疎結合化し、マルチタスク処理を実現。
  * **異種マルチ GPU ＆ 2ノード分散設計**：ゲーム描画ノード（Windows）と推論ノード（Ubuntu / CUDA + ROCm）を物理分離し、QoS 優先度制御と負荷限界時の自動一時停止（フェイルセーフ）で OOM を防止。
  * **エッジ・クラウド拡張 ＆ セキュリティ隔離**：Kubernetes / サーバーレス GPU へのスケールや BYOK（APIキー持ち込み）配布に加え、ホスト OS 破壊を防ぐ最小権限サンドボックス隔離を設計。
* **技術スタック**：`Python` / `FastAPI` / `Docker Compose` / `Redis` / `ROCm & CUDA` / `WebSocket / WebRTC` / `Kubernetes (設計)`

## 📄 技術検証レポート・アウトプット（Zenn）

技術検証の過程や設計のトレードオフは [Zenn (@takamaru1121)](https://zenn.dev/takamaru1121) にて発信しています。

- **コンシューマー向けGPU環境におけるハイブリッド型および全二重型音声対話AI基盤の設計とキャパシティプランニング**（[Zenn記事一覧](https://zenn.dev/takamaru1121)）
  - 単一GPU（VRAM 16GB）での実測チューニング結果と、役割分離型マルチGPU構成への拡張指針をまとめています。

## 🛠 技術スタック・関心領域
- **Cloud / IaC**: Google Cloud (Compute Engine, Firestore, IAM, Billing Alert) / Terraform
- **Container / OS**: Docker / Docker Compose / Linux (Ubuntu / WSL2) / Bash / PowerShell
- **Backend / AI**: Python (FastAPI, Asyncio) / Node.js / Ollama / Whisper / VOICEVOX
