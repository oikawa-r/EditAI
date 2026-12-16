# EditAI

AI で動画編集を自動化するデスクトップアプリ。無音カット、テロップの自動生成、重要度による絞り込み、3パターンの文言提案、テロップのスタイル保存に対応。

* **全体設計**: [docs/00_architecture.md](docs/00_architecture.md)
* **API仕様**: [docs/01_api_schema.md](docs/01_api_schema.md)

---

## 1. 主な機能と使い方

### ① ホーム画面（プロジェクト管理）
* **新規作成**: 「新しいプロジェクト」から編集画面を開始
* **続きから編集**: 過去に保存したプロジェクト（`.editai`）を読み込み、作業を再開

<img width="2554" height="1389" alt="初期画面" src="https://github.com/user-attachments/assets/d97403b9-f978-4a67-b433-42c371b20851" />

---

### ② 基本編集機能（一般的な動画編集アプリと同等の操作性）
* **素材の読み込み**: 左上の「追加する」エリアから動画・写真・音声ファイルを追加
* **タイムライン配置**: ドラッグ＆ドロップ、または「＋」ボタンでタイムラインへ素材を配置
* **プレビュー再生**: タイムライン上の映像・音声をプレビュー画面でリアルタイム再生・確認

<img width="2557" height="1390" alt="プロジェクト画面" src="https://github.com/user-attachments/assets/16c551ea-9693-4db1-aa44-57a0286892d0" />

---

### ③ 特有機能1：AI 無音カット（ツール ＞ カット）
発話動画の無音区間を自動検出し、カット編集を効率化。

1. **無音部分の自動分割**: タイムライン上の動画を選択し、「無音部分に切り込みを入れる」を実行。発話区間と無音区間を自動判別して分割
   * **切り込み実行前**
     <img width="2559" height="1391" alt="無音カット前" src="https://github.com/user-attachments/assets/b82e02f5-e8b8-4d75-abf5-9824961b2cd9" />
   * **切り込み実行後**
     <img width="2557" height="1390" alt="無音カット後" src="https://github.com/user-attachments/assets/f4a91fd1-8d6d-4a2b-bf25-8d9e369cf59b" />
2. **一括削除・範囲選択**: 「カット一括削除選択」から、検出された無音区間をすべて自動削除、または削除する範囲を任意に選択して削除
   * **カット一括削除選択画面**
     <img width="2557" height="1391" alt="一括カット前" src="https://github.com/user-attachments/assets/c3e2caac-3fdd-4dd9-8dc3-ec7a33ba6b4a" />
   * **一括削除適用後**
     <img width="2556" height="1390" alt="テロップ生成前-一括カット選択後" src="https://github.com/user-attachments/assets/9561bb83-72cd-4b16-a10c-bf3bc326a9a2" />

---

### ④ 特有機能2：AI テロップ自動生成・一括カスタム（ツール ＞ テロップ）
音声認識とローカルLLMを組み合わせ、テロップ作成からデザイン調整までを自動化。

1. **3パターンの文言提案**: タイムライン上の動画を選択し、「テロップ生成」を実行。「そのまま」「要約」「インパクト」の3パターンから最適なテロップ文言を自動生成・選択
   <img width="2555" height="1393" alt="テロップ生成" src="https://github.com/user-attachments/assets/f571b747-da63-4120-83b2-530f99577d98" />
2. **一括カスタム・プリセット保存**: 「テロップ編集」から全テロップのフォント・文字色・装飾をまとめて編集可能。よく使うデザインをプリセットとして保存・呼び出しすることで編集効率を大幅に向上
   <img width="2559" height="1390" alt="テロップ編集" src="https://github.com/user-attachments/assets/bc5a5f16-aa8f-4725-8f27-be3ed630d310" />

---

## 2. 推奨動作環境（開発実績バージョン）

* **OS**: Windows 10 / 11 (64-bit)
* **Python**: `3.13.15` (64-bit)
* **FFmpeg**: `9.0.2`
* **Ollama**: `0.40.20`（使用モデル：`qwen2.5:7b`）

---

## 3. ダウンロード・インストール手順

### 3-1. 前提ソフトウェアの導入

#### 手順1：Python `3.13.15` のインストール（いずれかを選択）
* **コマンドプロンプトで導入する場合**
  ```cmd
  winget install -e --id Python.Python.3.13 -v 3.13.15
  ```
* **公式サイトから導入する場合**
  1. [Python公式サイト](https://www.python.org/downloads/) から Python `3.13.15`（Windows installer 64-bit）をダウンロード
  2. インストーラー初回画面下部の **「Add python.exe to PATH」** にチェックを入れてインストール実行

#### 手順2：FFmpeg `9.0.2` のインストール（コマンドのみ）
1. コマンドプロンプトで以下を実行（環境変数 `Path` 自動登録）
   ```cmd
   winget install -e --id Gyan.FFmpeg -v 9.0.2
   ```
2. パス反映のため、コマンドプロンプトを一度閉じて再起動
3. 動作確認コマンドを実行（`9.0.2` の表示を確認）
   ```cmd
   ffmpeg -version
   ```

#### 手順3：Ollama `0.40.20` のインストール（いずれかを選択）
* **コマンドプロンプトで導入する場合**
  ```cmd
  winget install -e --id Ollama.Ollama -v 0.40.20
  ```
* **GitHub Releases から導入する場合**
  1. [Ollama v0.40.20 Releases](https://github.com/ollama/ollama/releases/tag/v0.40.20) の Assets から `OllamaSetup.exe` をダウンロード
  2. `OllamaSetup.exe` を実行してインストール（初回起動時に出る `Run Ollama` ウィンドウは閉じて問題なし）

#### 手順4：AIモデル（`qwen2.5:7b`）の取得
1. コマンドプロンプトを新しく開き、モデル取得コマンドを実行（約4.7GB）
   ```cmd
   ollama pull qwen2.5:7b
   ```
2. 一覧に `qwen2.5:7b` が表示されるか確認
   ```cmd
   ollama list
   ```

---

### 3-2. EditAI のダウンロードと環境構築

#### 手順1：デスクトップアプリ本体のインストール
1. [EditAI Releases](https://github.com/oikawa-r/EditAI/releases) からインストーラー（`.msi` または `.exe`）をダウンロード
2. ダウンロードしたファイルを実行してインストール

#### 手順2：ソースコードの取得
コマンドプロンプトで任意の作業フォルダへ移動し、リポジトリを取得（または画面上部の「Code」＞「Download ZIP」から展開）
```cmd
git clone [https://github.com/oikawa-r/EditAI.git](https://github.com/oikawa-r/EditAI.git)
cd EditAI
```

#### 手順3：Python仮想環境の作成と依存ライブラリ導入
1. 仮想環境の作成
   ```cmd
   python -m venv venv
   ```
2. 仮想環境の有効化（先頭に `(venv)` の表示を確認）
   ```cmd
   venv\Scripts\activate
   ```
3. 依存ライブラリのインストール
   ```cmd
   python -m pip install -r backend/requirements.txt
   ```

---

### 3-3. EditAI の起動手順

#### 手順1：バックエンドサーバーの起動
コマンドプロンプトで `EditAI` フォルダを開き、以下を順に実行（アプリ使用中はウィンドウを閉じないこと）
```cmd
venv\Scripts\activate
cd backend
python main.py
```
※ `Uvicorn running on http://127.0.0.1:8765` の表示を確認

#### 手順2：デスクトップアプリの起動
1. スタートメニューまたはデスクトップから **EditAI** を起動
2. 画面上部のステータスが **「接続済み」** になれば利用可能

---

## 4. 技術選定・開発プロセス（制作の進め方）

### 4-1. 使用技術と選定理由

* **Tauri (Rust / HTML5 / CSS3 / JavaScript)**: デスクトップアプリ化に使用。Electron と比較してメモリ消費量が少なく軽量に動作し、Web技術で柔軟なタイムラインUIを構築しつつ Windows 向けインストーラー（`.msi` / `.exe`）を生成できるため選定
* **Python / FastAPI / Uvicorn**: バックエンドAPIに使用。音声処理・AIライブラリのエコシステムが最も充実している Python を採用し、非同期処理と高速なAPI通信が可能な FastAPI でフロントエンドと疎結合に分離設計
* **FFmpeg / VAD（音声区間検出）**: 動画の音声抽出、無音区間の高精度な検出、高速なカット結合処理を安定して実行するため採用
* **faster-whisper**: 文字起こし処理に使用。従来の Whisper モデルより高速かつ省メモリで、ローカル環境でも実用的な速度で音声認識が行えるため選定
* **Ollama (`qwen2.5:7b`)**: テロップの重要度判定・3パターンの文言生成に使用。クラウドAPIの従量課金コストや動画データの外部送信リスクを排除し、完全ローカル環境で日本語の文脈理解・要約処理を完結させるため採用

---

### 4-2. 開発の流れとデバッグ手法

1. **設計ドキュメントの先行策定（仕様駆動開発）**
   * いきなり実装を始めるのではなく、最初に全体設計書（`docs/00_architecture.md`）、API仕様書（`docs/01_api_schema.md`）、機能別仕様書（`docs/02_silence_cut.md` 等）および AI 開発ルール（`AGENTS.md`）を定義
2. **UIモック検証からバックエンド段階実装へ**
   * ダミーデータで動作する UI モックを先に構築して画面操作感を固めた後、無音カット・文字起こし・LLM文言提案と機能単位で順次バックエンドを実装・結合
3. **デバッグ・動作検証プロセス**
   * ヘルスチェック用エンドポイント（`GET /health`）やサーバーログ出力によりフロントエンド・バックエンド間の通信状態とジョブ進行を可視化
   * 単体モジュール実行（`python -m core.silence_cutter` 等）で実動画の切り出し精度を検証したうえで、未導入環境を想定した Python 仮想環境（`venv`）にて初回セットアップから起動までの再現テストを実施

---

### 4-3. 自分で行った部分と AI（Cursor）の活用

#### 自分で行った部分
* **課題設定・要件定義**: 自身の動画編集作業における「無音カット」と「テロップ作成・装飾」の手間を解消するための機能設計・UIレイアウト考案
* **技術選定・設計書作成**: 各フレームワーク・ローカルAIモデルの選定、全体設計書および API 仕様書の策定
* **UI/UX 調整・実機検証**: タイムライン操作やモーダル導線の改善、実動画を用いた無音判定のしきい値・テロップ出力品質のチューニング
* **ビルド・リリース管理**: Tauri による `.msi` / `.exe` パッケージ化、クリーン環境でのインストール・起動検証

#### AI・Cursor（AI搭載IDE）を活用した部分
* **設計書に基づくコード実装**: 策定した設計ドキュメント・API仕様書・`AGENTS.md` を Cursor に参照させ、UI（フロントエンド）と FastAPI（バックエンド）の実装を高速化
* **音声・AIパイプライン構築**: FFmpeg と VAD を組み合わせた無音区間抽出ロジック、`faster-whisper` による文字起こし、Ollama API との非同期連携処理の実装補助
* **エラー原因の特定とリファクタリング**: ビルドエラーや通信不整合のデバッグ、機能単位でのファイル分割・コード整理

---

### 4-4. 今後の改善予定（Roadmap）

* **ワンクリック起動への対応**: 現在は Python バックエンド（`main.py`）と外部ツールを個別にセットアップ・起動する構成としているが、今後は **PyInstaller** と Tauri の **Sidecar 機能** を用いてバックエンドと FFmpeg をアプリ本体へ同梱し、コマンド操作なしで起動できる配布形式への改善を予定
* **プロジェクト保存・書き出し機能の拡張**: タイムライン編集状態の保存形式（`.editai`）の互換性強化と、書き出しプリセットの拡充

---

## 5. アンインストール手順（容量削減・削除コマンドまとめ）

不要になった大容量データ・ソフトの削除コマンド一覧（コマンドプロンプトで実行）

* **AIモデル（`qwen2.5:7b` / 約4.7GB）の削除**
  ```cmd
  ollama rm qwen2.5:7b
  ```
* **Ollama 本体のアンインストール**（事前に画面右下タスクトレイのアイコンから `Quit Ollama` で終了）
  ```cmd
  winget uninstall --id Ollama.Ollama
  ```
* **Ollama 残存モデルフォルダの完全削除**
  ```cmd
  rmdir /s /q "%USERPROFILE%\.ollama"
  ```
* **FFmpeg のアンインストール**（約250MB）
  ```cmd
  winget uninstall --id Gyan.FFmpeg
  ```
* **Python 仮想環境（AIライブラリ一式）の削除**（`EditAI` フォルダ内で実行）
  ```cmd
  rmdir /s /q venv
  ```
* **EditAI アプリ本体の削除**
  * Windows「設定」＞「アプリ」＞「インストールされているアプリ」から `EditAI` を選択してアンインストール
