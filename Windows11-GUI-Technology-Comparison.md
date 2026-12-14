# Linux上のAIで開発するWindows 11業務ツールの技術比較

2026年12月15日  ｜  選定用メモ  ｜  8言語・12構成

## 選定の要点

複数の業務ツールで最初に比べるのは、**C# ＋ Avalonia** と **Go ＋ Wails v3 ＋ TypeScript**。どちらもWindowsの専用ウィンドウを持ち、利用者にIPアドレスやポートを入力させず、LinuxからWindows向けの実行ファイルを作れる。違いが出るのは、AIが画面のどこを動かして、失敗の原因をどんな記録から調べるか。

- デスクトップの入力フォーム、複数画面、複雑な選択状態をC#中心で保守するなら、Avaloniaを先に試す。
- Webの画面部品を共有し、画面から実際の業務処理までの操作履歴を残すなら、Wailsを先に試す。
- 利用者の選んだファイルで処理が完結する場合は、単一HTMLも候補。ブラウザでの起動を許容できれば配布工程が少ない。
- C#中心の開発とブラウザ自動化を両立する候補として、ローカルで起動するBlazorも比較する。

この評価は各製品の公式資料などに基づく設計上の見通し。特定のサンドボックスや管理対象PCでの実測値は含まない。AIからスペース外のCI、社内LAN、Windows実機を操作できない前提とする。

## 1　条件の読み方

「ワンクリック」は配置済みのショートカットなどからGUIが直接開くこととする。配布先が複数ファイルでも利用者の操作は一つにできる。署名や社内の実行許可、ランタイムの有無は別に確認する。

「Linuxで配布物を作れる」はWindows向けのファイルを生成できるという意味で、Windows 11で起動・操作できたことまでは示さない。各行のリンクは技術上の根拠を示す。導入負担と優先順位は今回の条件に対する判断。

## 2　まず比較する4構成

| 構成 | 利用者の操作 | LinuxでAIが確認できること | 弱点と採用条件 |
|---|---|---|---|
| **C# ＋ Avalonia** | EXEから専用画面。アプリ用HTTPポートは不要 | xUnitで業務処理を検証。Avalonia.Headlessで画面部品、データ連携、マウス、キーを検査。SkiaでPNGを生成 | 操作ログ、失敗画像、比較レポートを共通化する工数がかかる。XAMLと画面状態の設計が必要。Windows固有の入力や描画は実機に残る |
| **Go ＋ Wails v3 ＋ TypeScript** | EXEから専用画面。WebView2を利用。利用者側のサーバー設定は不要 | Linux専用のサーバービルドとPlaywrightで、フロントエンドから実物のGo処理まで確認。画像比較、操作トレース、動画を取得 | GoとTypeScriptの両方を保守。Linux内でローカル通信とChromium起動が必要。WindowsのWebView2やOSダイアログは別試験 |
| **C# ＋ ASP.NET Core Blazor** | EXEがPC内でサービスを起動して既定ブラウザを開くよう実装 | xUnit、bUnit、Playwright。ブラウザ操作で実際の業務処理まで確認しやすい | PC内で待受が生じる。起動、認証、ポートの自動割当、二重起動、タブを閉じた後の終了処理が必要。社内規定を確認 |
| **TypeScript ＋ 単一HTML** | HTMLを既定ブラウザで開く。アプリ用HTTPポートは不要 | 配布するHTMLそのものをLinux Chromiumで開き、入力、集計、エラー、ダウンロード内容を検査 | ブラウザの権限に依存。任意フォルダの常時監視、既存アプリの直接制御には不向き。社内のローカルHTML実行制限を確認 |

### A　C# ＋ Avalonia

C#で業務ロジックと画面状態を管理し、XAMLで配置を定義する。一般的な .NET の自己完結型発行を使えば、ランタイムを同梱できる。配布フォルダごと配置し、ショートカットを用意する案が簡単。単一ファイル化を選ぶ場合はネイティブライブラリの同梱・展開先を確認する。

画面試験で注意したいのは、Headlessの初期設定では画像が描かれない点。画像比較用にはSkiaを有効にし、UseHeadlessDrawingをfalseにする。ボタンのイベントを直接発火させるだけでは、コマンドやフォーカスの問題を見落とし得る。マウス・キー入力から結果まで検証する。

参考　[AvaloniaのWindows対応](https://docs.avaloniaui.net/docs/platform-specific-guides/windows/) ／ [Headlessの入力と画像試験](https://docs.avaloniaui.net/docs/testing/setting-up-the-headless-platform) ／ [.NETの単一ファイル発行](https://learn.microsoft.com/en-us/dotnet/core/deploying/single-file/overview)

### B　Go ＋ Wails v3 ＋ TypeScript

Windowsには画面資産を埋め込んだデスクトップ版を渡す。Linuxでは同じソースのサーバービルドをループバック限定で起動し、PlaywrightのヘッドレスChromiumから操作する。画面だけを開くViteのプレビューではGo処理を通せないため、実際のサービスを呼んで出力内容まで確認する。

Windows向けの標準ビルドはLinuxから実行可能。Cライブラリ呼び出しが必要な依存を追加すると、クロスビルド環境の負担が増える。最初の試作ではCGO不要の依存を選ぶ。WebView2 RuntimeはWindows 11に通常含まれるが、配布先の管理環境で存在を確認する。

参考　[クロスビルド](https://wails.io/guides/build/cross-platform/) ／ [Wailsの操作試験](https://wails.io/ja/guides/e2e-testing/) ／ [サーバー版の制約](https://wails.io/guides/server-build/) ／ [WebView2配布](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/distribution)

### C　C# ＋ ASP.NET Core Blazor

専用ウィンドウが必須でなく、端末内での待受が許される場合に有力。Kestrelをループバックアドレスのポート0にバインドし、割り当て済みのURLを取得して既定ブラウザを開く。利用者の設定操作は不要。ローカルAPIにはアクセス制御と別サイトからの意図しない操作への対策を設ける。

参考　[Blazorの試験](https://learn.microsoft.com/en-us/aspnet/core/blazor/test) ／ [Kestrelの動的ポート割当](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/servers/kestrel/endpoints)

### D　TypeScript ＋ 単一HTML

CSVの突合、計算、選択式チェックリスト、ログの絞り込みなどに向く。スクリプト、スタイル、画像をまとめ、配布先から外部サイトへ接続する前提を置かない。開発サーバーでの試験に加え、ファイルとして開いた状態での入出力を検証する。保存結果はファイルを読み直して期待値と比べる。

参考　[単一HTMLの生成例](https://bun.com/docs/bundler/standalone-html) ／ [ローカルファイルの権限](https://developer.chrome.com/docs/capabilities/web-apis/file-system-access) ／ [ローカルファイルの制約](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS/Errors/CORSRequestNotHttp)

## 3　条件が合えば有力な8構成

| 構成 | メリット・Linuxでの試験 | デメリット・Windows配布の注意 |
|---|---|---|
| **TypeScript ＋ Bun ＋ 既定ブラウザ** | UIと処理をTypeScriptで統一。Playwrightで一連の操作を検査。[Windows向けEXE](https://bun.com/docs/compiler/executables)を生成できる | ブラウザの自動起動とローカルサービスの終了管理が必要。Windows用ネイティブ依存とコンソール表示を確認 |
| **TypeScript ＋ Electron** | Chromiumを同梱し、描画エンジンの版を揃えやすい。[Linux仮想画面](https://www.electronjs.org/docs/latest/tutorial/testing-on-headless-ci)でアプリを操作できる | 配布容量と更新の負担が大きめ。[PlaywrightのElectron対応](https://playwright.dev/docs/api/class-electron)は実験的。[Windowsパッケージ作成](https://www.electron.build/docs/features/multi-platform-build/)は形式やネイティブ依存によりWine等が必要 |
| **Python ＋ PySide6** | 集計・データ分析の既存ライブラリを活用しやすい。pytestと[pytest-qt](https://pytest-qt.readthedocs.io/en/latest/intro.html)で入力・結果を検査 | [PyInstaller](https://pyinstaller.org/en/stable/)はWindows向けをLinuxから直接生成できない。[組み込みPython](https://docs.python.org/3/using/windows.html#the-embeddable-package)とWindows用パッケージを同梱する案では、DLLやプラグインの動作確認が増える |
| **Rust ＋ Tauri ＋ TypeScript** | Rustに処理をまとめ、Web UIを使用。[Linux上のWebDriver試験](https://v2.tauri.app/develop/tests/webdriver/)が可能 | [Windows向けNSISのクロス生成](https://tauri.app/distribute/windows-installer/)には制約があり、標準のMSI生成はWindowsが必要。LinuxとWindowsでWebViewが異なる |
| **Rust ＋ egui** | Rust中心で高速な解析処理と操作画面を一体化。[egui_kittest](https://docs.rs/egui_kittest/latest/egui_kittest/)で入力と画像の比較が可能 | [Windows GNUターゲット](https://doc.rust-lang.org/rustc/platform-support/windows-gnu.html)には対応ツールチェーンが必要。画像生成用の描画環境、日本語フォント、IME、表編集の使い勝手を先に検証 |
| **C++ ＋ Qt** | 移植性の高い既存C/C++資産を直接使いやすい。[Qt Test](https://doc.qt.io/qt-6/qtest.html)でマウスやキーを検査 | [MXEなど](https://mxe.cc/)でWindows向け環境を準備し、[Qt本体やプラグイン](https://doc.qt.io/qt-6/windows-deployment.html)を揃える負担がある。MSVC専用ライブラリやMFCへの依存は切り分けが必要 |
| **Java ＋ JavaFX** | JVM資産がある場合に有力。JUnitと[TestFX](https://github.com/TestFX/TestFX)で画面操作を検証 | [jpackage](https://docs.oracle.com/en/java/javase/26/jpackage/packaging-overview.html)によるWindows向けパッケージ化はWindowsが必要。JAR配布ではJVMと対象OS用JavaFXの用意が必要 |
| **Dart ＋ Flutter** | [ウィジェット試験](https://docs.flutter.dev/testing/overview)と[画像比較](https://api.flutter.dev/flutter/flutter_test/matchesGoldenFile.html)を組み合わせやすい | [標準のWindowsデスクトップビルド](https://docs.flutter.dev/platform-integration/windows/setup)にWindowsとVisual Studioが必要。Web版を選ぶ場合はブラウザ権限の条件で再評価 |

既存のWPF・WinForms・MFC資産がある場合、共通の計算処理やファイル変換だけをLinuxで検証可能なライブラリに分離する選択肢もある。Windows固有の画面を維持するとLinux上でその画面自体を動かす検査は難しい。[WPFの対応OS](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/overview)

## 4　比較試作で見る項目

### 同じ小さな業務を実装する

候補ごとに「明細CSVを読み、合計とエラーを表示して、結果を保存する」処理を試す。入力と期待値を先に固定し、実装結果から正解を自動生成しない。以下は比較用の架空仕様。

| ID | 入力・操作 | 合格条件 |
|---|---|---|
| T01 | 明細が A＝120、B＝80 | 2件、合計200。出力を読み直して2件と合計を確認 |
| T02 | A＝120、B＝空欄 | Bの金額欄に原因を表示。保存不可で既存ファイルを維持 |
| T03 | T02の空欄を80に直し、保存を連打 | エラー解除。保存処理が1回だけ確定 |
| T04 | 日本語の長い名称、狭い画面、キーボードだけで操作 | 実行ボタンに到達でき、重要な文言やエラーが読める |
| T05 | 保存キャンセル、書き込み失敗 | 元データを維持し、再試行できる。Linuxではダイアログの戻り値や失敗を模擬 |
| T06 | 一時的に合計を誤らせ、別にボタンを重ねる | 数値試験と表示・操作試験がそれぞれ異常を検知。変更を戻して全件が成功 |

### AIが実行できる条件を最初に測る

1. 開発ツール、依存パッケージ、日本語フォントをサンドボックス内で利用できるか。外部からの取得が制限される場合は、承認済みの事前配置物やキャッシュだけで再現できるか。
2. 画面を表示できない環境でPNGを作れるか。Web方式ではChromiumの実起動と必要に応じたループバック通信、AvaloniaではSkiaの実描画を試す。
3. 一度のコマンドで単体・回帰・表示・操作試験、結果保存、Windows向け成果物の生成まで進められるか。途中で失敗してもログと判定が残るか。
4. 新しいサンドボックスで再現できるか。終了後にもレポートを取り出せるか。Windows用EXEやZIPの持ち出しが許可されるか。
5. 生成物の配置後、通常権限のWindows 11で起動、終了、IME、拡大表示、保存ダイアログを確認する。必要に応じて共有フォルダ、ファイルロック、Excel本体やCOM、コード署名、社内実行制限も確認する。

### 比較表に残す実測値

| 指標 | 候補A | 候補B |
|---|---|---|
| 初回準備で人が行った作業と所要時間 | 未測定 | 未測定 |
| 実装変更から回帰完了までの時間 | 未測定 | 未測定 |
| T01～T06の結果と自動化できない操作 | 未測定 | 未測定 |
| 証跡だけで意図的な不具合の原因を特定できたか | 未測定 | 未測定 |
| 再実行で結果が変わった試験と原因 | 未測定 | 未測定 |
| 配布容量、必要ランタイム、起動時の警告 | 未測定 | 未測定 |
| 2本目のツールに流用できた設定と人手の作業 | 未測定 | 未測定 |

## 5　言語を問わず共通化する証跡

- **常時保存**　実行ID、ソースの版、依存バージョン、試験ID別の期待値と実測値、判定、所要時間、カバレッジ、主要画面のPNG、ビルドログ、生成物のSHA-256。
- **失敗時に追加**　期待画像・実画像・差分、直前の操作、例外、入出力の差分。Playwrightでは操作トレースを優先し、必要に応じ動画も保存する。
- **判定**　Linuxでの試験結果、Windows用ファイル生成、Windows実機確認を分ける。失敗・未実施・環境制約による実行不能・再試行での成功を区別する。
- **回帰試験**　不具合を再現する試験を追加して失敗を確認し、修正後に全件を再実行する。画像差分を消すために基準画像を自動更新しない。画像比較ではOS、描画エンジン、フォント、表示領域、時刻を揃える。
- **保管**　架空データで実行し、画像・ログ・トレースに機密情報や認証情報を含めない。実行ごとに分けて、スペース内の永続領域または受け渡し可能なZIPに保存する。

参考　[Playwrightの画像比較](https://playwright.dev/docs/test-snapshots) ／ [動画・トレース](https://playwright.dev/docs/test-use-options) ／ [Avaloniaの試験区分](https://docs.avaloniaui.net/docs/testing/)
