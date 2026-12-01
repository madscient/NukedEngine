# CHANGELOG

開発経緯の記録。現在の仕様は `README.md` を参照。

## OPLL の出力の写し方を直す（小さい音で基本波が詰まり、ひずむ）

別の作業（非公開）で YM2413 の実チップの録音と模型を比べた結果とともに、不具合の報告と修正案を
受け取った（2026-12-01、`18540d7` が対象）。利用者は、その作業で実チップと照らす模型に、写し方を
直した Nuked-OPLL を使うと決めている。

起きていたこと：キャリアだけの正弦波を音量（30h の下位 4 ビット）12 で鳴らすと、基本波が設定の
−36dB に対して −33.1dB までしか下がらず、倍音のひずみが −15dBc になる。実チップは −38.7dB。

原因：`gen_native` が、メロディはキャリアの周期の `buf[0] - 1` を、リズムは全周期の `buf[1] - 1` を
足していた。Nuked-OPLL の `OPLL_Channel` は、鳴っている周期に ±(m+1)、黙らせる周期に符号だけの ±1 を
出す。そのまま足すと、演算子の符号に沿った振幅 1 の矩形波が乗る。リズムを切っていても、RO の側は
全周期で鳴っている演算子の符号を出すので、同じ矩形波がもう一つ乗っていた。

### 変えたこと

- `gen_native` の OPLL 系：MO・RO の値を 18 周期すべて、`opll_dac_level` で読み替えて足す。
  キャリアの周期の表と `- 1` を無くした
- README の「OPLL (YM2413)」の節を、この写し方に書き直した

### 決めたこと

- DAC の値を符号と絶対値の形として読む。±(m+1) を ±m に、黙らせる周期の ±1 を 0 にする。
  報告にあった 2 つの案と、こちらで足した 1 つの案より、実チップに合った（下の「確認」と「見送った案」）
- 全周期を足し、周期の表を持たない。黙らせる周期は 0 になるので、キャリアの周期だけを足した場合と
  出力がビット単位で同じになる（確認済み）
- B 版（YM2413B / YMF281B）は値を m と -(m+1)、黙らせる周期を 0 で出すので、負の側だけ 1 を足して ±m に
  する。DS1001（VRC7）は黙らせる周期が 0 で、ほかは YM2413 と同じ形。この 3 型番と YMF281 / YM2420 /
  YM2423 は、YM2413 と同じ読み方を当てた**推測**（実チップと照らしていない）
- 正規化（`OPLL_SCALE`）は変えない。最大の振幅が 256 から 255 になるだけ

前提：Nuked-OPLL の `OPLL_Channel` の出し方（鳴っている周期の ±(m+1)、黙らせる周期の ±1 または 0）が
変わらないこと。コアを更新したら見直す。

やり直しの値段：読み方を変えるのは `opll_dac_level` の 1 関数と README の節。`gen_native` の形は
読み方に依らない。

### 見送った案

測り方は「確認」と同じ。

- 案 a（報告の案）：メロディはキャリアの周期の値をそのまま（±(m+1)）足し、リズムはリズムモードの
  ときだけ足す。理由：音量 12 で −35.2dB、乱数の音色 12 個の倍音の差が RMS 2.32dB で、1 個は
  −12.4dB 外れる。±(m+1) の +1 が、振幅 1 の矩形波として残る
- 案 b（報告の案）：MO・RO の値を全周期そのまま足し、直流を落とす。理由：変更前と直流しか違わず、
  正弦波の測り方で変更前と同じ数が出た
- 案 h（こちらで足した）：±(m+1) を ±(m+0.5) と読む（DAC を中点で量子化する形と見る）。理由：
  音量 12 で −36.5dB、倍音の差が RMS 1.16dB

### 確認

**確認済み**（MSVC 19.44 x64 Release、Visual Studio 17 2022 の生成器。変更前は `18540d7`）。
測り方：報告を出した作業の道具で、VGM を FmEngineApi の DLL に書き込みながら描き、YM2413 の
実チップの録音と比べた。描画はネイティブの 49715Hz（変換を通さない）。録音は、正弦波が 1 回、
乱数の音色が 2 回。乱数の音色は、アナログ段の周波数特性で割り戻してから比べた。

- 正弦波（モジュレータを AR=0 にしたキャリアだけ、F-Num 290・ブロック 4）の基本波と、2〜20 次の
  倍音の和：

  | | 基本波（音量 0 / 3 / 6 / 9 / 12）[dB] | 倍音のひずみ [dBc] |
  |---|---|---|
  | 変更前 | 0 / −8.9 / −17.6 / −25.8 / −33.1 | −49.0 / −40.8 / −31.3 / −23.7 / −15.3 |
  | 変更後 | 0 / −9.1 / −18.2 / −27.5 / −38.1 | −59.6 / −48.6 / −40.8 / −30.1 / −19.5 |
  | YM2413 の実チップ | 0 / −9.0 / −18.2 / −27.6 / −38.7 | −32.5 / −44.3 / −37.9 / −26.9 / −18.9 |

  変更前の行は、報告にあった数と同じ数が手元の組み上がりから出た（物差しの確認）
- 乱数のユーザー音色 12 個（両方の演算子を EGT=1・DR=0、AM・PM なし。MULT・TL・FB・DC・DM・KSL・KSR を
  振る）の持続の区間の倍音の差（模型で最も強い倍音から 40dB 以内）。実チップの 1 回目 / 2 回目と比べて、
  変更前は RMS 4.94 / 5.00dB・90% で 7.66 / 6.75dB、変更後は RMS 0.27 / 0.26dB・中央値 0.22 / 0.20dB・
  90% で 0.38 / 0.40dB・最大 0.78dB。変更前に大きく外れていたのは、キャリアを KSL で大きく絞った音
- 上の 2 つは案を見分ける：案 a と案 h は、上の「見送った案」の数で外れる
- 試作（案を環境変数で切り替える一時の版）の符号と絶対値の案と、この変更の DLL は、2 つの曲の出力が
  バイト単位で一致する
- OPLL 系 7 型番で、ユーザー音色の 6 音とリズムの 5 音を鳴らし、変更前と比べた。メロディは相関
  0.9998 以上、レベルの差 −0.04〜−0.14dB。無音の区間は 0（変更前は B 版 2 つで −0.0117、VRC7 で −0.0091 の
  直流）。リズムは変更前より 0.9〜2.5dB 小さく、相関 0.986〜0.997（消えた矩形波の分）。VRC7 はリズムを
  持たず、変更前も変更後も 0
- 警告は変更前と同じ（`NukedEngineApi.cpp` は C4005 だけ）

**未検証**：

- リズム（RO 端子）を実チップと照らすこと。台の上の MO と RO の混ぜ方も確かめていない
- YM2413 以外の型番を実チップと照らすこと
- 実チップの音量 0 のひずみ（−32.5dBc）は再現しない（変更後は −59.6dBc）。チップのものか台の出力段の
  ものかは、報告を出した作業でも分けていない
- 実チップの 1 回目と 2 回目の差（中央値 0.02dB・90% で 0.11dB）は報告から引いた数で、こちらでは
  測っていない

### 未解決（この変更の前からある。直していない）

報告に、同じ調べの途中で見つかった 2 つが添えてあった。利用者は以前、別の作業で同じものを
聞かれて「記録だけにする」と答えている。

- OPLL の書き込み 1 回ごとに、チップを 144 クロック回してその間の出力を捨て、`gen_native` が 0 を
  8 標本出す（`write_direct_full` の `skip_samples += 8`）。同じ値を書き直すだけで出力が変わる
  （報告では**確認済み**。実チップは同じ書き直しで乱れない）。OPM も同じ形で 0 を 2 標本出す。OPN2 は
  48 クロック回して標本を出さないので、書き込みのたびにチップの時刻が出力より 2 標本進む（OPM と
  OPN2 は**未検証**：コードを読んだだけ）
- `LinearResampler` は、呼び出しごとに作った標本の使い残しを持ち越さずに捨てる。ネイティブ以外の
  出力レートで、`FmEngine_Generate` の区切りが細かいほど音程が高い（報告では**確認済み**：OPLL を
  44.1kHz で 512 標本ずつ描くと +0.31%）。YMEngine の `src/FmChip.h` は持ち越す形になっている

## FmEngineApi の改訂に追従する（部位と外部メモリを名前で指定する）

従った仕様：FMEngineTest `20c4923` の `docs/FmEngineApi.md` と `include/FmEngineApi.h`
（ヘッダの正本が YMEngine からここに移った）。同じコミットの `docs/CHANGELOG.md` が
エンジンごとの対応を挙げており、NukedEngine に当たるのは次の 4 つ。

- 名前を変えた派生ヘッダは、正本と同じ宣言に直す
- `FmEngine_GetPartMask` をやめ、`FmEngine_GetPartCount` / `FmEngine_GetPartName` を足す
- `FmEngine_SetPartGain` / `FmEngine_GetPartGain` は部位の名前を受け取る
- スタブの 5 本（NukedEngine を含む）は、外部メモリの関数のエクスポートをやめる

YMEngine（`7d8ed2d`）はまだ番号で指定する形で、今回は参照していない。

### 変えたこと

- `FmPart` と `FmEngine_GetPartMask` を無くし、`FmEngine_GetPartCount` /
  `FmEngine_GetPartName` を足した。`FmEngine_SetPartGain` / `FmEngine_GetPartGain` の
  第 3 引数は部位の名前
- `FmMemoryType`、`FmMemoryAccess`、`FmEngine_SetMemory`、`FmEngine_GetMemorySize`、
  `FmEngine_SetMemoryEx` を無くした。仕様に足された `FmEngine_GetMemoryCount` /
  `FmEngine_GetMemoryName` は持たない
- エクスポートは 18 から 16（必須 12 + 部位ごとのゲイン 4）になった
- `src/NukedEngineApi.h` の include を `<cstdint>` から `<stdint.h>` にした（正本と同じ。
  C から使える）

### 決めたこと

利用者からは「追従する」とだけ指示を受けた。以下はこちらで決め、利用者と個別には
決めていない。

- 外部メモリの関数は、0 や NULL を返すスタブも置かない。FMEngineTest の CHANGELOG の
  とおり。「FmEngineApi の改訂に追従する（部位ゲイン、FmEngine_SetMemoryEx）」の項の
  「`.def` は仕様の必須・任意シンボルをすべて載せる」は、これで置き換わる
- `src/NukedEngineApi.h` には、外部メモリの関数と `FmMemoryAccess` を宣言しない。
  ライブラリに無い関数を宣言しないため。「正本と同じ宣言」は、宣言する 16 関数と
  `FmResult` について満たす
- 部位の名前：仕様書の表にある OPLL / OPLLP / OPLLX / VRC7 は表のとおり `MELODY` /
  `RHYTHM`、OPL3 は `AB` / `CD`。表に無い OPLL-B / OPLLP-B / OPLL2 も `MELODY` /
  `RHYTHM` にした。仕様は、表に無いチップの名前をエンジンが決めるとしている。
  この 3 型番に部位を持たせた理由は、上に挙げた項と同じ
- 部位の並び（`index`）：OPLL 系は `MELODY`、`RHYTHM` の順、OPL3 は `AB`、`CD` の順。
  仕様は順序を定めていない
- 部位ゲインの持ち方：部位の番号をチップごとに 0 から振り、チップあたり最大 2 個
  （`kMaxParts`）。部位を持つコアを足すときは、名前と既定値の表を 1 つ足す
- README の冒頭と互換性の節は、YMEngine の API と同じだとは書かず、仕様への準拠
  として書いた。YMEngine が今の仕様に追従するまでは、部位ゲインの引数が違う

前提：

- 番号で指定する形でビルドした呼び出し側を、この DLL と組み合わせないこと。
  組み合わせて `FmEngine_SetPartGain` を呼ぶと、DLL は番号をポインタとして読む。
  FMEngineTest の CHANGELOG は、部位ゲインを呼ぶアプリケーションは無いとしている
  （2026-10-03 に、そこに挙げたリポジトリを検索した結果。こちらでは確かめていない）
- NukedEngine のチップが外部メモリを持たないこと。OPNA / Y8950 / OPL4 などのコアを
  足すときは、外部メモリの 3 関数（要れば `FmEngine_SetMemoryEx` も）を足す

やり直しの値段：

- 外部メモリのスタブを置く（`FmEngine_GetMemoryCount` が 0、`FmEngine_GetMemoryName` が
  NULL、`FmEngine_SetMemory` が `FM_ERR_INVALID_ARG`）：実装 3 関数、ヘッダ、`.def`、
  README の互換性の表と「外部メモリ」の節
- OPLL-B / OPLLP-B / OPLL2 の部位の名前を変える：`NukedEngineApi.cpp` の表 1 つと
  README の表。アプリケーションが名前を設定ファイルに書き始めた後は、そちらにも及ぶ

未決：FMEngineTest の仕様書の表に OPLL-B / OPLLP-B / OPLL2 を足すか。仕様は、同じ
チップを複数のエンジンが実装するときに表へ足して名前を揃えるとしている。

### 見送った案

- 外部メモリの 3 関数を、0 / NULL / `FM_ERR_INVALID_ARG` を返すスタブとして
  エクスポートする。理由：FMEngineTest の CHANGELOG が、スタブのエンジンには
  エクスポートをやめるよう求めている。見送った結果、静的リンクで `FmEngine_SetMemory`
  などを直接呼ぶコードはビルドできなくなる（これまでは `FM_ERR_UNAVAILABLE` が
  返っていた）
- ヘッダには 20 関数すべてを宣言し、外部メモリの 4 つは実体を持たない。理由：呼んだ
  ことがリンクまで分からない。宣言しなければコンパイルで分かる
- 正本の `FmEngineApi.h` を写しのまま置き、`NukedEngineApi.h` から include する。
  理由：正本は Windows で dllexport か dllimport のどちらかになり、静的リンク
  （`NUKEDENGINE_STATIC`）を表せない

### 確認

**確認済み**（MSVC 2019 x64 Release、Ninja。変更前は `5a74341`。`FmEngine_*` を DLL から
動的に引くハーネスで、48 kHz・1 秒の出力をファイルに書いて比べた）：

- ビルドは DLL・静的ライブラリとも通る。警告は変更前と同じ 3 種（`ympsg.c` の C4305、
  `opl2.c` の C4244、`NukedEngineApi.cpp` の C4005）
- DLL のエクスポートは 16（`dumpbin /exports`）。変更前は 18。`FmEngine_GetPartMask`、
  `FmEngine_GetMemorySize`、`FmEngine_SetMemory`、`FmEngine_SetMemoryEx`、
  `FmEngine_GetMemoryCount`、`FmEngine_GetMemoryName` は `GetProcAddress` で引けない
- `src/NukedEngineApi.h` が宣言する 16 関数は、コメントと空白を除いて正本の宣言と
  一致し、`FmResult` も一致する（スクリプトで突き合わせた）。正本だけにあるのは
  外部メモリの 4 関数。変更前のヘッダで同じ突き合わせをすると、4 関数の不一致と
  正本に無い 2 関数で落ちる（対照）
- ヘッダは C（`/TC`）と C++（`/TP`）の両方で `/W4 /WX` で通る。16 関数を呼ぶ
  プログラムが、静的ライブラリとインポートライブラリのどちらでもリンクでき、動く。
  README の部位ゲインのコード例もビルドして動かした
- `FmPart`、`FmMemoryType`、`FmEngine_GetPartMask`、`FmEngine_SetMemory` を使うコードは
  ビルドできない。C++ ではどれもコンパイルエラー。C では、型はコンパイルエラー、
  関数は未宣言の警告（C4013）のあと、静的ライブラリとのリンクで未解決になる。
  同じプログラムからその行を外すとビルドできる（対照）
- 部位の列挙：14 チップすべてで上の決定どおり（OPL3 が `AB` `CD`、OPLL 系 7 型番が
  `MELODY` `RHYTHM`、ほかは 0 個）。既定値は `CD` だけ 0
- 拒否と独立性（計 1145 項目）：チップが持たない部位の名前（仕様書の表の 9 個を
  14 チップすべてに渡した）、大文字小文字の違い、前後の空白、前方一致、空文字列、
  NULL、未知の chip_id、NULL のハンドル、NULL の出力ポインタで `FM_ERR_INVALID_ARG`。
  拒否された `FmEngine_SetPartGain` はゲインを変えない。チップが持たない名前で拒否
  された `FmEngine_GetPartGain` は、出力先の変数を書き換えない。`FmEngine_GetPartName` は範囲外の
  `index` と未知の chip_id で NULL、`FmEngine_GetPartCount` は未知の chip_id で 0。
  ある部位やあるチップのゲインを変えても、ほかの部位やチップのゲインは変わらない。
  名前は、呼び出し側が別のバッファに写したものを渡しても通る
- 出力：32 シナリオが、変更前の DLL に番号で同じゲインを指定した出力とバイト単位で
  一致する。内訳は、部位を持たない 6 チップ、OPL3 の 8 通り（互換モード、A/B のみ、
  C/D のみ、A/B/C/D、`CD` を 1 にした 2 通り、3 チャンネルを別々の出力先に振って
  部位ゲインを既定値と非対称にした 2 通り）、OPLL の 4 通り（メロディのみ、リズムのみ、
  片方の部位を 0 にした 2 通り）、OPLL 系 7 型番のメロディ + リズムを既定値と非対称の
  ゲインで 2 通りずつ。無音なのは、`CD` が既定値のままの「C/D のみ」1 つだけ
- 上の比較は、名前と出力の取り違えで落ちる：非対称のゲインを 2 つの部位の間で
  入れ替えて鳴らすと、部位ゲインを 2 つ指定した 8 シナリオがすべて不一致になり、
  残りの 24 は一致する（対照）
- FMEngineTest（`20c4923` のソースをビルド）：DLL をロードでき、
  `FmEngine_GetMemoryCount is not exported: ROM files will not be loaded.` を出す
  （変更前の DLL でも同じ行が出る）。`opl2` `opl3` `opll` `opllp` `opllx` `vrc7` `opm`
  `opn2` `dcsg` `all` の WAV は変更前の DLL とバイト単位で一致し、どれも無音ではない。
  `opna` は変更前も変更後も `[SKIP] OPNA : unknown chip type` で、WAV は空

**未検証**：

- 名前で指定する部位ゲインを、ハーネス以外の呼び出し側から使うこと。FMEngineTest は
  部位ゲインを呼ばないので、上の WAV の一致は部位ゲインの確認になっていない
- GCC / Clang でのビルド（手元に無い）
- オーディオコールバックと並行した `FmEngine_SetPartGain`。ゲインを
  `std::atomic<float>` で持つ作りは変えていないが、並行に動かして確かめてはいない

README から「`patches/opna.json` 等 ADPCM を使うパッチは ADPCM 部分が無音になります」を
消した。NukedEngine は OPNA を持たず、チップごとスキップされる（上の確認）。

## OPL2 / OPL3 / DCSG で clock を反映する。DCSG を直し、チップ名を PSG から DCSG に変える

前の項の「未解決」をすべて直した。

### 決めたこと

利用者と決めた：

- OPL2 / OPL3 / PSG の clock 対応と PSG の修正を行う
- チップ名 `PSG` を `DCSG` に変える（FMEngineTest のパッチと同じ名前）。旧名 `PSG` は
  残さず、渡すと `FM_ERR_UNKNOWN_CHIP`。`FmEngine_GetChipName` は `DCSG (YM7101)`

こちらで決めた（利用者と個別には決めていない）：

- OPL2 / OPL3：`OPL2_Reset` / `OPL3_Reset` に「サンプルレート × 49,716 × (OPL2 は 72、
  OPL3 は 288) ÷ clock」を四捨五入して渡す。コアの内蔵リサンプラーはそのまま使う。
  上限は `samplerate << 10` が uint32_t に収まる値、下限はコアの `rateratio` が 0 に
  ならない値（0 だと生成ループが終わらない）で切る
- `FmEngine_GetNativeRate` は OPL2 で clock / 72、OPL3 で clock / 288、DCSG で
  clock / 16 を返す。以前は 3 つとも出力サンプルレートを返していた。仕様の
  「ネイティブサンプルレート」に合わせた。外から見える値が変わる
- DCSG：ネイティブレートを clock / 16（`YMPSG_Generate` 1 回分）とし、出力レートへは
  区間平均（`AreaResampler`）で変換する。出力 1 サンプルあたりのネイティブサンプル数は
  clock / 16 / サンプルレートを整数に丸めずに使う
- DCSG の書き込み：`YMPSG_Write` のあと 8 クロック回す。8 は Nuked-PSG の
  `YMPSG_WriteBuffered` が書き込み同士の間に空けるクロック数。回したクロックの分は
  出力に無音を挟まない（OPN2 / OPM / OPLL と違う）。1 書き込みあたり約 2.2 µs 先に進む
- DCSG の初期化：`YMPSG_Init` のあと 32 クロック回す。直後はリセットがチップ内部に
  残っており、その間の書き込みは値が化ける。以前の `YMPSG_SetIC(1)` /
  `YMPSG_SetIC(0)` はクロックを回さないので何もしていなかった

見送った案：

- OPL2 / OPL3 でコアの内蔵リサンプラーを使わず、`OPL3_Generate4Ch` を clock / 288 で
  回して `LinearResampler` に通す。理由：標準クロックでも出力が変わる。上の案なら
  標準クロックで出力が変わらない
- DCSG を `LinearResampler` に通す。理由：折り返しが区間平均より大きい（下の確認）
- 旧名 `PSG` を別名として残す。理由：利用者が「DCSG にする」を選んだ

### 確認

**確認済み**（MSVC 2019 x64 Release）：

- clock を 2 倍にすると、OPL2 / OPL3 / DCSG の音程がちょうど 2 倍になる。DCSG の
  トーン周期 254 は 440.40 Hz（理論値 3,579,545 ÷ 32 ÷ 254 = 440.40）。3 バイトを
  続けて書いても反映される
- `GetNativeRate` は OPL2（3,579,545）と OPL3（14,318,180）で 49,715、DCSG
  （3,579,545）で 223,721
- 標準クロックでは OPL2 / OPL3 / OPLL の出力が変更前とビット単位で一致する
  （部位ゲインの確認と同じ 10 ケース）。部位ゲインと clock=0 の確認 51 項目も通る
- FMEngineTest（`866f4a3` のソースをビルド）で WAV を書き出した。`dcsg.json` は
  CH0〜2 が 440.40 / 494.96 / 522.72 Hz（パッチのトーン周期からの理論値と一致）、
  ノイズも鳴る。変更前の DLL では `DCSG` が未知のチップとしてスキップされる。
  `opl2` `opl3` `opll` `opllp` `opllx` `vrc7` `opm` `opn2` の WAV は変更前の DLL と
  バイト単位で一致する
- 初期化直後のリセットは、`YMPSG_Init` から 26 クロックで抜ける（コア単体で数えた）。
  対策前は `dcsg.json` の CH0 だけ 466.09 Hz（トーン周期 240）で鳴っていた。
  リセット中に書いた音量バイト `0x90` の下位 4 ビットで、周期の下位 4 ビットが
  上書きされていた
- 区間平均の効果：ネイティブレートで作った理想的な矩形波（437 Hz）を 48 kHz に
  変換し、高調波以外の成分を高調波と比べた。線形補間で −22.8 dB、区間平均で
  −31.2 dB（Python で計算した。Nuked-PSG の出力そのものではない）

DCSG の出力は正の値だけで、直流を含む（Nuked-PSG の出力のまま）。手を入れていない。

## FmEngine_AddChip の clock=0（標準クロック）廃止に追従する

従った仕様：FMEngineTest `866f4a3` の `docs/FmEngineApi.md`。`FmEngine_AddChip` は
clock=0 を `FM_ERR_INVALID_ARG` で拒否し、エンジンは既定のクロックを持たない。

- 既定クロックの定数表と `defaultClock()` を削除した
- 判定の順序は、ポインタ → clock → チップ名。未知の名前で clock=0 なら
  `FM_ERR_INVALID_ARG` を返す。仕様は順序を定めておらず、こちらで決めた

FMEngineTest `c0589c1`（外部メモリの規則の明確化）も読んだ。変更は要らない。
`FmEngine_SetMemory` は `data` に触れない。`FmEngine_SetMemoryEx` のエクスポートは
「外部メモリのバスが外に出ているチップを扱うエンジンにお勧め」とされ、NukedEngine は
該当しないが、常に `FM_ERR_INVALID_ARG` を返すスタブのエクスポートは続ける
（仕様上どちらでも準拠する）。

### 確認

**確認済み**（MSVC 2019 x64 Release、`FmEngine_*` を呼ぶハーネス、48 kHz）：

- clock=0 で `FM_ERR_INVALID_ARG`、チップは追加されず `out_id` も書き換わらない。
  未知の名前は clock=0 なら `FM_ERR_INVALID_ARG`、clock を渡せば
  `FM_ERR_UNKNOWN_CHIP`
- 変更前の既定値と同じ clock を明示して鳴らした出力は、変更前に clock=0 で鳴らした
  出力とビット単位で一致する（部位ゲインの確認と同じ 10 ケース）
- clock を 2 倍にすると、OPN2 / OPN2C / OPM / OPP は音程がちょうど 2 倍になる。
  OPLL 系 7 型番も出力が変わる

### 未解決（この変更の前からある。直していない。次の項ですべて直した）

- OPL2 / OPL3 は clock を出力に反映しない。**確認済み**：clock を 2 倍にしても
  出力がビット単位で一致する。`OPL2_Reset` / `OPL3_Reset` にはサンプルレートしか
  渡しておらず、コアは内部レートを 49,716 Hz に固定している（コードを読んだ）。
  直す案：`Reset` に「サンプルレート × 49,716 × (OPL3 は 288、OPL2 は 72) ÷ clock」
  を渡す。標準クロックでは整数に丸めると元のサンプルレートと同じになる
  （**未検証**：計算しただけ）
- PSG は clock を出力に反映せず、出力サンプルレートの 16 倍のクロックで動く。
  **確認済み**：48 kHz でトーン周期 256 の音が 93.75 Hz（= 48,000 × 16 ÷ 32 ÷ 256）。
  clock が 3,579,545 なら 436.96 Hz のはずで、clock を 2 倍にしても 93.75 Hz のまま。
  `nativeRate()` が出力サンプルレートを返し、16 クロック進める `YMPSG_Generate` を
  出力 1 サンプルに 1 回呼んでいるため（コードを読んだ）
- PSG は、1 回の `FmEngine_Generate` の前に書いた値のうち最後の 1 バイトしか
  反映されない。**確認済み**：3 バイトをまとめて書くと無音、書き込みごとに
  1 サンプル生成を挟むと鳴る。`YMPSG_Write` は値を 1 つ保持して次のクロックで
  取り込むだけで、`flush()` がクロックを挟まずに続けて呼ぶため（コードを読んだ）
- チップ名 `PSG`（YM7101、SN76489 系の DCSG）は、FMEngineTest のパッチのチップ名
  （SN76489 系は `DCSG`、YM2149 は `SSG`）のどちらとも一致しない。FMEngineTest からは
  NukedEngine の PSG が鳴らされない

## FmEngineApi の改訂に追従する（部位ゲイン、FmEngine_SetMemoryEx）

従った仕様：FMEngineTest `e002890` の `docs/FmEngineApi.md`。参照実装は
YMEngine `8f81213`（部位ゲインまで）。`8f81213` 時点の YMEngine は
`FmEngine_SetMemoryEx` をまだエクスポートしていない。

### 決めたこと

利用者からは「追従する」とだけ指示を受けた。以下はこちらで決め、利用者と
個別には決めていない。

- 任意シンボル 4 つ（`FmEngine_SetPartGain` / `GetPartGain` / `GetPartMask` /
  `SetMemoryEx`）をすべてエクスポートする。`.def` は仕様の必須・任意シンボルを
  すべて載せる。理由：README が FmEngineApi とシンボルが一致すると謳ってきた。
  任意シンボルが必須に上がっても非準拠にならない
- 部位を持たせるチップ
  - OPL3：`FM_PART_OPL3_AB` / `FM_PART_OPL3_CD`。`OPL3_Generate4ChResampled` の
    A/B/C/D を使う
  - OPLL 系 7 型番すべて：`FM_PART_OPLL_MELODY` / `FM_PART_OPLL_RHYTHM`。
    仕様書の表に無い OPLL-B / OPLLP-B / OPLL2 にも持たせた。仕様書の「表に無い
    チップは部位を持たない」は、括弧書き「出力が1系統のもの」の説明として読んだ
  - 根拠：利用者から、OPLL 系はすべて同じピンアウトで、違いは内蔵音色 ROM だけ。
    Nuked-OPLL も YM2413B / YMF281B / YM2420 で `output_r` を `output_m` と別に出す
    （**確認済み**：`opll.c` の `OPLL_Channel` を読んだ）
  - FMEngineTest の仕様書の表にこの 3 型番を足すかは未決
- `FmEngine_SetMemoryEx` は常に `FM_ERR_INVALID_ARG`。仕様は「チップが持たない
  `mem_type`」を `FM_ERR_INVALID_ARG` とし、`FM_ERR_UNAVAILABLE` は RAM をその場で
  読み書きできない場合に限っている。`FmEngine_SetMemory` は従来どおり
  `FM_ERR_UNAVAILABLE`
- 部位ゲインが既定値のときの出力は変えない。OPLL の復号（`buffer[0]` をキャリア
  サイクルだけ、`buffer[1]` を全サイクル、それぞれ `-1` して合算）はそのままにし、
  2 つの和を部位に分けただけ

前提：NukedEngine のチップが外部メモリを持たないこと。OPNA / Y8950 / OPL4 などの
Nuked コアを足すときは `SetMemory` / `SetMemoryEx` を実装し直す。

### 見送った案

- `FmEngine_SetMemoryEx` をエクスポートしない。仕様上はどちらでも準拠する。理由：
  `.def` を仕様のシンボル一覧にそろえる方を取った
- OPLL の端子が無音時に出す ±1 の符号レベルを 0 として復号し、部位を 0 にしたときに
  完全な無音にする。理由：既定ゲインでの出力も変わる。今の復号は実機波形との比較で
  決めたもので、変えるなら比較し直しが要る

### 確認

**確認済み**（MSVC 2019 x64 Release、Ninja でビルドし、`FmEngine_*` を呼ぶハーネスで
48 kHz の出力を比べた）：

- ビルドは DLL・静的ライブラリとも通る。警告は変更前と同じ 3 件
- DLL のエクスポートは 18（`dumpbin /exports`）
- 部位ゲインが既定値のとき、変更前のビルドと出力がビット単位で一致する
  （OPL2、OPL3 の A/B のみ・C/D のみ・A/B/C/D・互換モード、OPLL のメロディのみ・
  リズムのみ・両方、VRC7、OPLL2 の 10 ケース）
- `GetPartMask` は 14 チップすべてで上の決定どおり。既定値（OPL3_CD だけ 0）、
  持たない部位・範囲外の部位・未知の chip_id・NULL ポインタで `FM_ERR_INVALID_ARG`、
  `SetMemoryEx` は `FM_ERR_INVALID_ARG`
- OPL3：C/D にだけ出すチャンネルは既定で無音、CD=1 で A/B のみのときと同じ波形。
  A/B/C/D に出すチャンネルは CD=1 で振幅が 2 倍
- OPLL：既定の出力 = メロディ部位 + リズム部位、L/R 別の部位ゲインが線形に効く、
  全部位 0.5 = チップのゲイン 0.5（いずれも差 1e-6 未満）
- OPLL の部位を 0 にしたときに残る、もう一方の端子の無音レベル：メロディのみの
  場面でリズム端子が 0〜−2 LSB、リズムのみの場面でメロディ端子が 0〜−6 LSB
  （1 LSB = 128/9/32768）。音の成分は漏れていない（実効値の比は 20 倍以上）
- VRC7 のリズム部位は −18 LSB の一定値だけ（Nuked-OPLL が DS1001 で `output_r` を
  常に 0 にし、復号が 18 サイクル分 `-1` するため）

**未検証**：FMEngineTest からの読み込み（FMEngineTest は部位ゲインも `SetMemoryEx` も
まだ使っていない）。

### 旧公開ヘッダの削除

`include/NukedEngineApi.h` は旧 API（`FmChipType` 列挙、`FmEngine_AddNukedChip`
など）のまま、CMake の `PUBLIC_HEADER` としてインストールされていた。DLL の実装が
使うのは `src/NukedEngineApi.h`。利用者の指示（誰も使っていないなら削除）で削除し、
`PUBLIC_HEADER` とインクルードパスを `src/NukedEngineApi.h` に向けた。

**確認済み**（検索した）：参照していたのはこのリポジトリの CMakeLists と README
だけ。手元の他のリポジトリでは、FMEngineTest の `engines/` に置かれたこの
リポジトリの複製だけで、FMEngineTest のスクリプトと `src/` は参照していない。
GitHub のコード検索ではこのリポジトリだけが当たり、フォークは無い。

**未確認**：インストール済みのヘッダを非公開の場所で使っている利用者がいるか。
