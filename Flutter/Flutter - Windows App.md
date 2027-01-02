Flutter で **Windows デスクトップアプリ**を開発・ビルドするには、Flutter SDK に加えて Visual Studio（C++ ツールチェーン）が必要です。Android 向けだけの環境とは別枠でワークロードを入れる点がポイントです。
  

## 1. 事前準備（Windows 向け）

- **Flutter SDK と Git for Windows**：SDK を配置し、`bin` を環境変数 `PATH` に追加します。
    
- **Visual Studio（IDE）**：インストーラーで **「Desktop development with C++」** ワークロードを選択します。
    
    - CLI で入れる場合のワークロード ID：`Microsoft.VisualStudio.Workload.NativeDesktop`
        
- **エディタ（任意）**：コード編集やデバッグは VS Code や Android Studio で行えます。
    

## 2. 環境確認とセットアップ手順

**1.ツールチェーンを確認する:**PowerShell / コマンドプロンプト。
`flutter doctor -v` を実行し、Windows 関連や Visual Studio の項目に未解決のエラーがないか確認します。
_Verification:_ Visual Studio と Windows 開発環境が検出され、致命的なエラーが出ないこと。

**2.Windows ターゲットを認識させる:**
`flutter devices` を実行します。
_Verification:_ 一覧に `windows` が表示されること。

**3.プロジェクト作成・起動:**
`flutter create my_win_app` のあと、`cd my_win_app` して `flutter run -d windows` を実行します。

## 3. よく使うコマンド一覧

|**目的**|**コマンド**|
|---|---|
|開発実行（ホットリロード可）|`flutter run -d windows`|
|リリース用ビルド（EXE / 依存一式）|`flutter build windows --release`|
|既存プロジェクトに Windows 追加|`flutter create --platforms=windows .`|

ビルド成果物は通常 `build\windows\x64\runner\Release\` 配下に出力されます（配布時はインストーラー化や Microsoft Store 提出などを検討します）。
  

## 4. よくあるつまずきポイント

- **Visual Studio 側で C++ ワークロードが抜けている**：`flutter doctor -v` の指摘どおりインストーラーから追加して再確認します。
    
- **Windows 固有のプラグイン非対応**：`pub.dev` のパッケージが Windows に対応しているか確認が必要です（ファイル操作・ウィンドウ制御・DB などは FFI や Windows 対応プラグインを使います）。
    
- **Docker との違い**：Windows GUI アプリのビルド／実行は基本ホスト Windows 上で行います（コンテナ内からの GUI 実行や MSVC ビルドは制約が大きいため）。
    

もし今「ビルドが通らない」「特定エラーが出ている」といった状態であれば、エラーメッセージや `flutter doctor -v` の出力を貼ってもらえれば切り分けできます。