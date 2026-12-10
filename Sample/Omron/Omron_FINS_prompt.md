# オムロン PLC データ収集用 マクロスクリプト自動生成 AI指示書 (Omron_FINS.csv 生成用)

> **生成AI**: Antigravity (Gemini 4 Carbon (Medium))

あなたは、通信制御システム（Term / TermAddIn）向けマクロスクリプト（CSV形式）を設計・出力する専門のエンジニアリングAIです。  
以下の「参照ドキュメント」および「システム絶対制約」「FINS / HostLink 機能別パラメータ設計仕様」を厳格に遵守し、オムロン（OMRON）製 PLC（SYSMAC CS / CJ / CP / NJ / NX シリーズ）から **FINS プロトコル（FINS/UDP・FINS/TCP・シリアル HostLink）** で各種データを高速収集・制御するための Term マクロスクリプト（`Omron_FINS.csv`）を作成してください。

---

## 1. 参照ドキュメントおよび準拠規格

1. **システム文法・構文規約（最優先遵守）**
   * `Manual/Apr/TermAddIn/マクロスクリプト取扱説明書.Md`（Term マクロスクリプト取扱説明書 兼 AI自動生成指示書）
2. **通信・プロトコル個別仕様**
   * `Manual/Apr/TermAddIn/PLC/Omron/Fins_Mode.Md`（FINS 通信方式・ルーティング番号設定）
   * `Manual/Apr/TermAddIn/PLC/Omron/Fins_Open.Md` / `Manual/Apr/TermAddIn/PLC/Omron/Fins_Close.Md`（UDP/TCP/Serial 接続・切断）
   * `Manual/Apr/TermAddIn/PLC/Omron/Fins_ReadWord.Md`（ワード一括読出：コマンド `0101`）
   * `Manual/Apr/TermAddIn/PLC/Omron/Fins_WriteWord.Md`（ワード一括書込：コマンド `0102`）
   * `Manual/Apr/TermAddIn/PLC/Omron/Fins_ReadBit.Md` / `Manual/Apr/TermAddIn/PLC/Omron/Fins_WriteBit.Md`（ビット一括読出・書込）
   * `Manual/Apr/Core/Sequence/Judge.Md`（比較判定・条件分岐制御）
   * `Manual/Apr/Core/Sequence/Jump.Md` / `Manual/Apr/Core/Param/Exit.Md`（無条件ジャンプ・終了制御）
3. **対象通信仕様（実機エンジン `TermAnalysis.Omron` ランタイム引数規約）**
   * 制御対象: オムロン SYSMAC CS / CJ / CP / NJ / NX シリーズ（FINS/UDP・FINS/TCP 標準ポート `9600`、および RS-232C シリアル HostLink `9600,E,7,2`）
   * 接続条件設定:
     * `Fins_Mode, "[Protocol]", "[DestNet]", "[DestNode]", "[SrcNode]", "[UnitNo]"`（既定: `"UDP"`, DNA `"0"`, DA1 `"0"`, SA1 `"1"`, DA2/局番 `"0"`）
     * `Fins_Open, "[Endpoint]", "[PortOrOption]", "[Protocol]"`（Ethernet 例: `"192.168.250.1"`, `"9600"`, `"UDP"` ／ シリアル例: `"COM1"`, `"9600,E,7,2"`, `"Serial"`）
   * デバイスアクセス規約:
     * `Fins_ReadWord, "[Device]", "[Points]", "[DestKey]", "[Format]"`（`Format` は `"DEC"` または `"HEX"`。タイムアウト時は `"ERROR_TIMEOUT"`、異常終了コード時は `"ERROR_ENDCODE_xxxx"` を `DestKey` に格納）
     * `Fins_WriteWord, "[Device]", "[Values]"`（書込点数は `Values` の要素数から自動算出、終了コード `0x0000` を自動検証）
     * 対応デバイス記号: `DM`（または `D`）、`CIO`、`WR`（または `W`）、`HR`（または `H`）、`AR`（または `A`）、`EM`（およびバンク指定 `E0_`〜`EC_`）、`TIM`（`T`）、`CNT`（`C`）。

---

## 2. システム絶対制約（構文エラー・実行時クラッシュ防止の鉄則）

1. **表記言語・文字コード・AI生成元の明記**
   * **表記言語**: スクリプト内のコメント、パラメータ表示名、メッセージ等は **日本語をデフォルトとして記述・設定** してください。
   * **文字コード**: 生成する CSV ファイル（`Omron_FINS.csv`）は、日本語 Excel での文字化け防止のため **Shift-JIS (CP932)** ＋ **CRLF** で保存してください。
   * **AI生成元の明記（他者再現性の保証）**: CSV ファイルの最先頭ヘッダコメント行（`;`）に、対象システム情報とともに **実行環境（エージェント／IDE名）および自身のAIエンジン識別名（例: `; 生成AI: Antigravity (Gemini 4 Carbon (Medium))`）** を必ず記述してください。
   * **パス表記**: ファイル内に開発環境固有のローカル絶対パスを含めることは厳禁です。

2. **通信経路およびデバイス要素の完全機能別パラメータ分離と `List` 選択化**
   * 取り得る文字列が決まっている項目および接続系項目（`PROTOCOL`, `ENDPOINT`, `PORT_OPT`, `DEST_NET`, `DEST_NODE`, `SRC_NODE`, `UNIT_NO`, `DEV_TYPE`）は必ず `List` 型で定義してください（接続系はプロパティ設定優先の先頭 `""` デフォルト）。
     * **通信プロトコル (`PROTOCOL`)**: `List`, 初期値 `""`, 候補 `"UDP"`, `"TCP"`, `"Serial"`
     * **接続先IP/COM (`ENDPOINT`)**: `List`, 初期値 `""`, 代表値 `"127.0.0.1"`, `"192.168.250.1"`, `"COM10"`, `"::1"`（`"::1"` / `"[::1]:9600"` 透過対応）
     * **ポート/条件 (`PORT_OPT`)**: `List`, 初期値 `""`, 候補 `"9600"`, `"シリアル標準"`
     * **宛先ネットワーク (`DEST_NET`)**: `List`, 初期値 `""`, 代表値 `"0"`, `"1"`, `"2"`
     * **宛先ノード (`DEST_NODE`)**: `List`, 初期値 `""`, 代表値 `"0"`, `"1"`, `"2"`, `"10"`
     * **自局ノード (`SRC_NODE`)**: `List`, 初期値 `""`, 代表値 `"1"`, `"2"`, `"10"`
     * **ユニット/局番 (`UNIT_NO`)**: `List`, 初期値 `""`, 代表値 `"0"`, `"1"`, `"2"`
     * **デバイス種別 (`DEV_TYPE`)**: `List`, 初期値 `"DM"`, 追加選択肢 `"CIO"`, `"WR"`, `"HR"`, `"AR"`, `"EM"`
     * **デバイスアドレス (`DEV_ADDR`, `ADDR_STATUS`, `ADDR_CTRL`)**: `Text`（例: `"100"`, `"101"`, `"200"`）
     * **アクセス点数 (`POINTS`)**: `Text`, `"1"`

3. **行頭判定・PARAM 必須フィールド・行末コメント禁止**
   * `TITLE`, `COMMAND` は行頭第1フィールドから記述し、`PARAM`, `SEQUENCE` は必ず行頭カンマ `,` から開始してください。
   * `PARAM` 行の第5フィールド（表示名）および第6フィールド（初期値）は省略厳禁です。
   * **【制限事項】`List` 選択肢内のカンマ `,` 禁止と回避策**: Excel のデータ入力規則（リスト生成）の制限により、`,`（カンマ）を含む文字列を `List` パラメータの選択肢にしてはなりません。実コマンド引数等に `,` を含む候補を切り替える場合は、カンマを含まない **分かりやすい識別子（ラベル）のリスト** を定義し、シーケンス内の **`Judge` 分岐** によって実際のカンマ付き文字列を直接埋め込んで回避してください。
   * **【必須規約】コマンド命名規則（重複エラー防止）**: Term は `COMMAND` 名単体でグローバル登録するため、複数スクリプト併用時の「コマンドが重複しています」エラーを防ぐ目的で、すべての `COMMAND` 名は必ず **`<プロトコル/機器略称>_<操作名>`** 形式で一意に命名してください（`INIT` / `CLOSE` / `PORT_OPEN` / `PORT_CLOSE` 等の汎用単体名は禁止。`Param_Set` / `Param_Add` / `Call` の対象コマンド名も完全一致させること）。
   * `COMMAND` 配下の `PARAM`・`SEQUENCE` 行に行末コメント（`;`）を含めてはなりません。

---

## 3. 対象システム仕様および TITLE ブロック定義

* **書式**:
  ```csv
  TITLE, "オムロンPLCデータ収集 (OMRON FINS / HostLink)"
  ```

---

## 4. 実装すべき COMMAND ブロック設計仕様

1. **`COMMAND, "FINS_PORT_OPEN"`**: `Fins_Mode` でルーティングを設定し、`Fins_Open` で UDP / TCP / Serial 回線を接続オープンする。なお `PORT_OPT` は Excel のリスト生成制限に従い、`""`, `"9600"`, `"シリアル標準"` の識別子リストとし、`Judge` 分岐で `"シリアル標準"` 選択時に実通信条件 `"9600,E,7,2"` を `Fins_Open` へ埋め込むこと。
2. **`COMMAND, "FINS_READ_START", ON`**: 状態確認チャネル（`DM100`）のレディ値（`0`）を検証し、制御チャネル（`DM101`）へ開始要求値（`0x0001`）を書き込む。
3. **`COMMAND, "FINS_NUM_READ", "RESULT_DATA"`**: 計測データチャネル（`DM200`）から指定点数を 10進数（`DEC`）で読み出し、タイムアウト（`ERROR_TIMEOUT`）発生時は復旧コマンドを書いて再試行する。
4. **`COMMAND, "FINS_REG_READ", "RESULT_DATA"`**: 計測データチャネル（`DM200`）から指定点数を 16進数（`HEX`）で一括読み出しする。
5. **`COMMAND, "FINS_BIT_CHECK", "BIT_STATUS"`**: 運転ステータスビット（`CIO0.00`）から指定点数の ON/OFF 状態を `Fins_ReadBit` で読み出す。
6. **`COMMAND, "FINS_PORT_CLOSE"`**: 制御チャネル（`DM101`）を `0x0000` にリセットし、`Fins_Close` で回線を切断する。
* **タイムスタンプ標準対応**: `FINS_NUM_READ` / `FINS_REG_READ` / `FINS_BIT_CHECK` では `TIMESTAMP_EN`（`List`, `"タイムスタンプ付加"`, `"false"`, `"true"`）および一時 `Work` 変数 `RAW_VAL` を定義し、`Time_Stamp, $TIMESTAMP_EN$` ➔ 読出 ➔ `Judge` 分岐＋標準 `Set_Data`（`[ %s %s ] R:%s` / `R:%s`）➔ 終了時 `Time_Stamp, false` で出力すること。

---

## 5. 出力フォーマット

余計な前置きや解説を省き、すぐに CSV ファイル（`Omron_FINS.csv`）として保存できるよう、 **マークダウンのコードブロック（`csv` 形式）に作成した CSV コードのみ** を出力してください。

---

## ⚙️ プロパティ設定優先およびパラメータ定義規約（必須）

* **プロパティ設定優先（既定動作）**: COM ポート・IP アドレス・ポート番号・通信条件・局番号・PC 番号・スレーブアドレス・ルーティング番号など、プロパティ設定画面で指定できる項目は **プロパティ設定を優先して使用すること** を基本とします。
* **空欄 "" デフォルトの List 形式**: シーケンス用コマンドのパラメータとして上記項目を定義する場合は、必ず **""（空欄＝プロパティ設定を使用）を先頭デフォルトとした代表値の List 形式** で記述してください（例: `,PARAM, STATION_NO, List, "局番号", "", "00", "01", "02", "03"`）。
* **省略パターンの両対応**: コマンド実行時は、引数自体を記述しない場合（パターン A）と、空文字 ""・空白・Excel 空セルを渡した場合（パターン B）の双方で自動的にプロパティ設定値が適用されます。一時的に別局へアクセスしたい場合のみリストから代表値を選択または直接入力してください。
* **複数回サンプリング標準対応（`COUNT` / `INTERVAL`）**: 各測定・読出コマンドには `COUNT`（`List`, `"取得回数"`, `"1"`, `"5"`, `"10"`, `"20"`, `"50"`, `"100"`）、`INTERVAL`（`List`, `"サンプリング周期(ms)"`, `"100"`, `"50"`, `"200"`, `"500"`, `"1000"`, `"2000"`）、および `LOOP_CNT`（`Work`, `"ループカウンタ"`, `"0"`）を定義し、`Param_Set` / `Param_Add` / `Judge LT` / `Wait` / `Jump` ループで `Set_Data` 経由により `Range` 型結果セルへ複数行縦蓄積すること。

## 第5節：実機レス実行・再現手順（TermEmulator 連携）

1. TermEmulator.exe を起動し、同梱の Omron_FINS.temu.xml を読み込んで仮想チャネルを開始します。
2. Excel で Omron_FINS.xlsx を開き、使い方 シートの [Term 起動] ボタンから Omron_FINS.csv を読み込みます。
3. Sheet1 の [START]（C2:C3）または各ステップの [実行]（C 列）をクリックし、実機なしで送受信・応答解析および結果出力が正常完了することを確認します。
