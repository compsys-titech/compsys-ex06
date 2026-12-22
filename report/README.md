# 第6回 レポート記入ガイド

第5回のALUに続き，今回は値を保持する部品を扱います．呼出し前に何を覚えていて，何を出力し，呼出し後に何が残ったかを，自分の図・コード・実行記録で説明してください．[空欄Word雛形](ex06-report-template.docx) ／ [教材の仕様とコマンド](../README.md#commands)

## 記録を始める前に

[Word雛形](ex06-report-template.docx)を教材フォルダーの外へコピーし，例えば `学籍番号_ex06_report.docx` と名前を付けてから開きます．作業用の名前は自由です．タイトル直下の学籍番号と氏名の「（記入）」をそれぞれ置き換えます．記入済みの旧雛形も，同じ内容が分かればそのまま使えます．

[必要なツール](../README.md#tools)を確認し，[取得と実行](../README.md#checkout)に従って `Makefile` がある第6回の教材フォルダーで `make check` を実行します．Windowsでは `& $makeExe check` のように呼び出します．実施日，OSとバージョン，CPU，GNU Makeのバージョン（`make --version`，Windowsでは `& $makeExe --version`），`git rev-parse HEAD` のコミットIDを記入します．コンパイラのパスとバージョンはそのときの `LOGDIR` にある `config.txt` の `CC=` と `compiler.txt` から読みます．[ログの見方](../README.md#logs)も参照してください．

**図表の作り方**　Officeの図形，作図ソフト，自分でプログラムを使って作った図，手描きの図の写真などを使えます．作図用のソフトやスクリプトを提出する必要はありません．本文から図表番号と該当する入力やIDで参照します．PDFを通常の倍率で読めるよう，行やページを必要に応じて増やしてください．空欄の行数は必要件数を表しません．

実行前に期待値を求め，保存してから実行します．自分の出力と比べ，未実行なら合否や実値を推測せず，原因を確認します．必要なログは `make clean` の前に教材の外に保存します．

課題A・Bは `tasks/register_task.c`，`tasks/memory_task.c` の指定TODO内を編集します．補助関数はHELPERS内へ置きます．`tests/student_cases.c` は全体を編集できます．境界コメント，関数宣言，配布部品と公式テストを維持してください．

`Word` は32本の信号を持つ構造体で，添字0が最下位です．モデルの1語は4バイトですが，`sizeof(Word)` が4とは限りません．if，for，配列，添字計算，整数とWordの変換を使えます．状態は呼出し元から渡された構造体に保持します．

## A-1　部品の動作

`register_run`の書き込み有効時と無効時を，呼出し前の値・読み出し出力・呼出し後の値で説明します．`decoder5`の5入力と全32出力，`mux32`の5制御と選ばれたWordを，自分の入力と実測結果で対応付けます．番号は添字0が最下位ビット（LSB）です．呼出しごとに出力全ビットを定義できていることを，異なる入力や前回の出力から確かめてください．

## A-2　内部接続（図1）

RegisterFile（RF）の内部接続図を描きます．書き込み番号→Decoder5→32個のRegisterの書き込み制御，書き込みデータ，各Registerの旧値→2個のMUX32，2つの読み出し番号と出力を示します．x0の読み出し・書き込みをどこで扱うかも示してください．図1を本文から参照し，配線名と自分の関数・変数・配列・コード位置を対応付けます．自分の入力を1つたどり，選択された経路を説明します．数値テストは出力と状態，SOURCEは編集境界を検査します．指定部品の接続はソースと図から確認します．

## A-3　状態推移（表1）

表1aは単体のレジスタ，表1bはRFです．Wは書き込み許可，r1・r2は読み出し元の番号，wは書き込み先の番号です．`make test-a`，`make example-register`，`make example-register-file`と自分のケースを使います．観察ドライバーは`examples/observe_register.c`と`examples/observe_register_file.c`です．表1をRegisterとRegisterFileに分け，以下を同じ行または同じIDで対応付けます．

| 記録 | 書く内容 |
|---|---|
| 入力と順序 | ケースID，呼出し順，初期化，書き込み許可・データ，RFの両読み出し番号と書き込み番号 |
| 状態と出力 | 呼出し前の値，仕様から求めた期待出力，実出力（RFは各ポート），呼出し後の値，非選択状態 |
| 判定と説明 | 合否，選定理由，不一致なら最初に違った値と時点・修正または残る疑問 |

`example-register` の `EX_R` と `example-register-file` の `EX_RF_P1`・`EX_RF_P2` は0から始めます．同じ `step` の2行を組にし，`actual` は出力，`after` は呼出し後の値として読みます．10進の100は16進で `00000064` です．公式の `R_SEQUENCE`・`RF_SEQUENCE` は前のテストの状態から始まります．

同じ番号への読み書きでも両ポートは更新前の値を読みます．書き込み無効の場合，異なる2本を読む場合，x0を読み書きする場合も説明します．x0の規則はRegisterFileに適用されます．

## B-1　アドレス対応（図2）

InstMemoryとDataMemoryはそれぞれ1024語，1語32ビットでモデル容量4096バイトです．基点は命令`0x00400000`，データ`0x10010000`．図2に両基点，4バイト刻み，バイト差分，語添字，最後の有効語（基点＋4092，添字1023）を示します．観察した具体的なアドレスを図と本文に記し，自分の検査・変換・配列のコードに結び付けます．有効アクセスでは配布関数が下限→整列→上限を検査してから配列を参照します．非整列を拒否するのはこの教材の規則です．

<a id="memory"></a>
## B-2　メモリの観察（表2）

`make test-b`と`make example-memory`を実行します．`examples/observe_memory.c`と独自ケースの実測結果から，InstMemoryの読み出しと全状態保持，DataMemoryの複数語の更新・読戻しを別々に記録します．

| W,R（mem_write, mem_read） | 読み出し出力 | 観察する状態・検査順 |
|---|---|---|
| 0,0 | 0 | アドレス未使用・無検査．全語を保持 |
| 0,1 | 指定したアドレスにある語の更新前の値 | アドレス検査後に読み，全語を保持 |
| 1,0 | 0 | 検査後，指定1語だけ更新 |
| 1,1 | 通常復帰しない | アドレス検査より先にCONTROL（子プログラムの終了値11） |

表2aは命令メモリ，表2bはデータメモリです．IDと呼出し順，対象，入力アドレス，添字，前状態，期待値，実値，後状態，判定と理由を記録し，表2bではWとR，書き込みデータ，非選択語の保持も示します．使わない項目は「未使用」とします．

- `example-memory` の `actual` は関数の出力です．`EX_IM` では前後両欄に呼出し後の同じ値を渡し，データメモリの例では `before` に既知の値を渡しています．初期値や予想と，実際に読み取った値を区別してください．
- 更新の前後を確かめるには，`tests/student_cases.c` の `student_b` で呼出し前に構造体を別変数へコピーします．例えば有効な操作で `DataMemory before = dm;` と保存し，呼出し後に同じ添字 `i` の `before.mem[i]` と `dm.mem[i]` を表示します．変数名は自分の実装に合わせます．`#include <stdio.h>` を追加すれば `printf("i=%u before=%u after=%u\n", (unsigned)i, (unsigned)before.mem[i], (unsigned)dm.mem[i]);` と書けます．
- [test_state](../tests/test_support.c) は配列の期待値と実値を比較します．表示するのは最初に不一致となった要素，なければ最初に変わった要素，どちらもなければ添字0です．選択した語とは限りません．例えば `IM_ALL` では `address` と `index` を見て `actual` を読みます．保持の確認には，どのIDで全状態を比較したかを書けばよく，全語の転記は不要です．
- `make test-b` で対応する通常検査に合格すると，別プロセスで異常時の動作を調べます．`actual_exit` と診断を確認します．アドレス異常は `ADDRESS`（10），両信号が1なら `CONTROL`（11）です．一致すればその検査はPASSです．表にはID，診断と子プログラムの終了値を書き，返らない値や復帰後の状態は「通常復帰なし」とします．終了時の状態が変わらないことだけから，途中のアクセスの有無は分かりません．検査の順はコードでも確認します．

## C-1　独自ケース・提出前確認

`tests/student_cases.c`に自分のケースID，選定理由，初期状態，操作，期待値を追加し，`make test-student`で照合します．配布例を出発点に，自分が確かめたい条件を選んでください．公式テストの全出力の転記は不要です．図番号・ケースID・関数名を本文から参照し，不一致があれば入力・状態・コードから原因を考察します．図1・図2・表1・表2をPDFに含めます．スクリーンショットは補足として任意です．

PDFを開き直し，図表，改ページ，文字の欠けを確認してください．

<a id="zip"></a>
## 提出物とZIPの作成

`学籍番号` を自分の番号に置き換え，`学籍番号_ex06_code.zip` と `学籍番号_ex06_report.pdf` をScience Tokyo LMSへ別々に提出します．第6回課題の締切はScience Tokyo LMSで通知します．締切後も提出を受け付けますが，減点対象です．重大な不備がある場合は，再提出を求めることがあります．

各回の締切にかかわらず，全課題を2027年2月5日（金）までに提出してください．それ以降の提出は採点を保証しません．これはLMSで提出できなくなる日時の案内ではありません．

**ZIPに入れるのは次の3ファイルだけです．** 直下を `tasks/` と `tests/` にします．親フォルダー，Word，PDF，公式テスト，ログ，実行ファイルを含めません．

```text
tasks/register_task.c
tasks/memory_task.c
tests/student_cases.c
```

`Makefile` のある第6回の教材フォルダーで，以下のうち自分のOSに合う方法を使います．`学籍番号` は実際の番号に置き換えます．毎回，新しいフォルダーに作成し，別の空フォルダーに展開して全3件を照合します．一覧に余分なファイルや不足がなく，3件とも一致したときに，最後に表示されたパスのZIPを使ってください．

**macOS・GNU/Linux**　`zip`，`unzip` が使える場合の例です．

```sh
(
  set -e
  id=学籍番号
  work=$(mktemp -d "$HOME/ex06-XXXXXXXX")
  archive="$work/${id}_ex06_code.zip"
  set -- tasks/register_task.c tasks/memory_task.c tests/student_cases.c
  zip -X "$archive" "$@"
  unzip -Z1 "$archive"
  mkdir "$work/readback"
  unzip -q "$archive" -d "$work/readback"
  for f do
    cmp "$f" "$work/readback/$f"
    echo "OK $f"
  done
  echo "$archive"
)
```

**Windows PowerShell**　Windows付属の `tar.exe` がZIPに対応している場合の例です．

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $id = '学籍番号'
    $work = New-Item -ItemType Directory -Path (Join-Path $HOME ([guid]::NewGuid().ToString()))
    $archive = Join-Path $work.FullName "${id}_ex06_code.zip"
    $files = 'tasks/register_task.c','tasks/memory_task.c','tests/student_cases.c'
    tar.exe -a -cf $archive @files
    if ($LASTEXITCODE -ne 0) { throw 'ZIP creation failed' }
    tar.exe -tf $archive
    if ($LASTEXITCODE -ne 0) { throw 'Cannot list ZIP' }
    $check = New-Item -ItemType Directory -Path (Join-Path $work.FullName 'readback')
    tar.exe -xf $archive -C $check.FullName
    if ($LASTEXITCODE -ne 0) { throw 'Cannot extract ZIP' }
    foreach ($f in $files) {
        $copy = Join-Path $check.FullName $f
        if ((Get-FileHash -LiteralPath $f).Hash -ne (Get-FileHash -LiteralPath $copy).Hash) { throw $f }
        "OK $f"
    }
    $archive
}
```

質問・連絡は Slack #dp-compsys-mcs-t233-2026 へ．
