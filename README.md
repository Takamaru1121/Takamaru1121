# 👋 Hi, I'm Takamaru1121

**Cloud Infrastructure / SRE** を目指して個人開発・インフラ検証に取り組んでいます。
「止まらない仕組み」「限られた計算資源でのキャパシティ最適化」「IaCによる再現性」をテーマに、個人開発と実測検証を行っています。

## 🚀 主要プロジェクト（アーキテクチャの使い分け）

| プロジェクト | 役割・コンセプト | 主な技術スタック |
| :--- | :--- | :--- |
| **[hybrid-voice-partner](https://github.com/Takamaru1121/hybrid-voice-partner)** | **品質・クラウドDR重視のハイブリッドAI基盤**<br>STTホスト分離でDRAM 71%削減・Firestore自動復旧・Terraform管理 | Python / Ollama (14B) / Gemini API / Docker / Terraform / Firestore |
| **[discord-voice-partner-cloud](https://github.com/Takamaru1121/discord-voice-partner-cloud)** | **24時間本番稼働・コストゼロ運用Bot**<br>GCP無料枠 (`e2-micro`) ＋ 予算アラートで複数人通話を常時稼働 | Node.js 22 (DAVE) / Gemini API / Docker / Terraform / GCP |
| **[duplex-ego-partner](https://github.com/Takamaru1121/duplex-ego-partner)** | **完全ローカル全二重・自我自律型対話基盤**<br>WebSocket双方向通信・0.08秒即時割り込み・単一GPU限界検証 | Python / FastAPI / WebSocket / Ollama (8B) / ffmpeg / Docker |

## 📄 技術検証レポート（自主研究まとめ）
- **[コンシューマー向けGPU環境におけるハイブリッド型および全二重型音声対話AI基盤の設計とキャパシティプランニング](https://github.com/Takamaru1121/duplex-ego-partner/blob/main/docs/voice-ai-architecture-report.pdf)**
  - 単一GPU（VRAM 16GB）での実測チューニング結果と、役割分離型マルチGPU構成への拡張指針をまとめています。

## 🛠 技術スタック・関心領域
- **Cloud / IaC**: Google Cloud (Compute Engine, Firestore, IAM, Billing Alert) / Terraform
- **Container / OS**: Docker / Docker Compose / Linux (Ubuntu / WSL2) / Bash / PowerShell
- **Backend / AI**: Python (FastAPI, Asyncio) / Node.js / Ollama / Whisper / VOICEVOX
