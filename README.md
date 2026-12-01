# NukedEngine

[FmEngineApi 仕様](https://github.com/madscient/FMEngineTest/blob/main/docs/FmEngineApi.md)に準拠した C API を持つ  
FM サウンドチップエミュレーションエンジン DLL です。  
[YMEngine](https://github.com/madscient/YMEngine) のバックエンドを ymfm から **Nuked シリーズエミュレーター**に差し替えたものにあたります。  
DLL は波形生成・リサンプリングまでを担い、オーディオ出力はアプリケーション側が担当します。

**License: [GNU General Public License v2.0](LICENSE)**  
Nuked-OPLL および Nuked-PSG が GPL-2.0 であるため、本プロジェクト全体も GPL-2.0 で配布します。

## FmEngineApi 仕様との互換性

`NukedEngineApi.dll` は [FmEngineApi 仕様](https://github.com/madscient/FMEngineTest/blob/main/docs/FmEngineApi.md)の  
必須シンボルと、部位ごとのゲインの任意シンボルをエクスポートします。  
外部メモリの任意シンボルはエクスポートしません ([外部メモリ](#外部メモリ)を参照)。  
[FMEngineTest](https://github.com/madscient/FMEngineTest) の `-e` オプションで差し替えるだけで、パッチ JSON を変更せずに  
Nuked コアで再生できます。

```
FMEngineTest.exe -e NukedEngineApi.dll patches/opm.json
```

静的リンク時は `NukedEngineApi.h` の include を `FmEngineApi.h` の代わりに使用してください。

| 項目 | FmEngineApi (仕様) | NukedEngineApi |
|---|---|---|
| ヘッダー | `FmEngineApi.h` | `NukedEngineApi.h` |
| 必須の関数 (12) | `FmEngine_Create` ～ `FmEngine_Generate` | **完全一致** |
| 部位ごとのゲインの関数 (任意、4) | `FmEngine_GetPartCount` / `FmEngine_GetPartName` / `FmEngine_SetPartGain` / `FmEngine_GetPartGain` | **完全一致** |
| 外部メモリの関数 (任意、4) | `FmEngine_GetMemoryCount` / `FmEngine_GetMemoryName` / `FmEngine_SetMemory` / `FmEngine_SetMemoryEx` | 持たない |
| ハンドル型 | `FmEngineHandle` | **完全一致** |
| エラーコード | `FM_OK` / `FM_ERR_*` | **完全一致** |
| チップ・部位の指定方法 | 文字列 (`"OPM"`, `"MELODY"` 等) | **完全一致** |
| エクスポートシンボル数 | 必須 12 + 任意 8 | 16 (必須 12 + 部位ごとのゲイン 4) |

### 外部メモリ

NukedEngine のチップはどれも外部メモリ (ADPCM の ROM や RAM など) を持ちません。  
そのため、仕様の外部メモリの関数 (`FmEngine_GetMemoryCount` / `FmEngine_GetMemoryName` /  
`FmEngine_SetMemory` / `FmEngine_SetMemoryEx`) はエクスポートせず、`NukedEngineApi.h` にも宣言していません。

仕様では、`FmEngine_GetMemoryCount` をエクスポートしない DLL は、どのチップも外部メモリを持たないエンジンとして扱われます。  
静的リンクで `NukedEngineApi.h` を使う場合、外部メモリの関数を呼ぶコードはビルドできません。

## 対応チップ

チップは文字列名で指定します。`FmEngine_Inquiry()` で一覧取得、`FmEngine_AddChip()` で追加します。  
`FmEngine_AddChip()` にはマスタークロック (Hz) を必ず指定します。既定のクロックは無く、0 を渡すと `FM_ERR_INVALID_ARG` を返します。

| 名前 | チップ | バックエンド | コアライセンス |
|---|---|---|---|
| `"OPL2"` | YM3812 | Nuked-OPL2-Lite | LGPL-2.1 |
| `"OPL3"` | YMF262 | Nuked-OPL3 | LGPL-2.1 |
| `"OPN2"` | YM2612 | Nuked-OPN2 | LGPL-2.1 |
| `"OPN2C"` | YM3438 | Nuked-OPN2 (YM3438 mode) | LGPL-2.1 |
| `"OPM"` | YM2151 | Nuked-OPM | LGPL-2.1 |
| `"OPP"` | YM2164 | Nuked-OPM (OPP flag) | LGPL-2.1 |
| `"OPLL"` | YM2413 | Nuked-OPLL | **GPL-2.0** |
| `"OPLL-B"` | YM2413B | Nuked-OPLL | **GPL-2.0** |
| `"OPLLP"` | YMF281 | Nuked-OPLL | **GPL-2.0** |
| `"OPLLP-B"` | YMF281B | Nuked-OPLL | **GPL-2.0** |
| `"OPLL2"` | YM2420 | Nuked-OPLL | **GPL-2.0** |
| `"OPLLX"` | YM2423 | Nuked-OPLL | **GPL-2.0** |
| `"VRC7"` | DS1001 | Nuked-OPLL | **GPL-2.0** |
| `"DCSG"` | YM7101 (SN76489 系 DCSG) | Nuked-PSG | **GPL-2.0** |

未知の名前を渡すと `FM_ERR_UNKNOWN_CHIP` を返します。

`"DCSG"` への書き込みは `reg` と `port` を使わず、`value` をチップに送るバイトとして扱います。

## 部位ごとのゲイン

チップが別々の端子から出す出力 (部位) ごとに、L/R のゲインを設定できます。  
部位は名前の文字列で指定します (大文字小文字を区別します)。  
`FmEngine_SetPartGain` / `FmEngine_GetPartGain` に部位の名前を渡して設定・取得します。  
実際に掛かるゲインは `FmEngine_SetGain` のゲイン × 部位のゲインです。  
チップが持つ部位は `FmEngine_GetPartCount` / `FmEngine_GetPartName` で列挙できます。

| 部位の名前 | 対象チップ | 内容 | 既定値 |
|---|---|---|---|
| `MELODY` | OPLL, OPLL-B, OPLLP, OPLLP-B, OPLL2, OPLLX, VRC7 | メロディ (MO 端子) | 1.0 |
| `RHYTHM` | OPLL, OPLL-B, OPLLP, OPLLP-B, OPLL2, OPLLX, VRC7 | リズム (RO 端子) | 1.0 |
| `AB` | OPL3 | 出力 A (L) / B (R) | 1.0 |
| `CD` | OPL3 | 出力 C (L) / D (R) | 0 |

```c
// OPLL のリズムを -6 dB にする
FmEngine_SetPartGain(eng, opll_id, "RHYTHM", 0.5f, 0.5f);

// チップが持つ部位と、そのゲインをすべて表示する
uint32_t parts = FmEngine_GetPartCount(eng, opll_id);
for (uint32_t i = 0; i < parts; ++i) {
    const char* name = FmEngine_GetPartName(eng, opll_id, i);
    float l, r;
    FmEngine_GetPartGain(eng, opll_id, name, &l, &r);
    printf("%s: L=%.2f R=%.2f\n", name, l, r);
}
```

- OPL2 / OPN2 / OPN2C / OPM / OPP / DCSG は部位を持ちません (`FmEngine_GetPartCount` は 0 を返します)。ゲインは `FmEngine_SetGain` で設定します。
- チップが持たない部位の名前を指定すると `FM_ERR_INVALID_ARG` を返します。
- 設定ファイルなどに部位を書き残すときは、列挙の順番ではなく名前を使ってください。
- `CD` の既定値が 0 なのは、FM の出力先を A/B/C/D 全部にしたチャンネルが A/B と C/D に  
  同じ音を出し、混ぜると二重に足されるためです。
- OPLL 系の端子は、音を出していないときも最下位ビット数個分の無音レベルを出します。  
  片方の部位を 0 にしても、もう片方の端子の無音レベル (フルスケールの 1% 未満の、ほぼ直流の成分) が残ります。
- VRC7 はリズム部を持たないため、`RHYTHM` には無音レベルの直流成分だけが出ます。

> **ライセンスについて**: 各 Nuked コアの著作権は [Nuke.YKT](https://github.com/nukeykt) 氏にあります。  
> Nuked-OPLL と Nuked-PSG が GPL-2.0 であるため、それらを組み込む本プロジェクト全体を  
> **GNU General Public License v2.0** で配布します。  
> GPL-2.0 非対応の LGPL-2.1 コア (OPL2/OPL3/OPN2/OPM) のみを使用する場合でも、  
> DLL 全体としては GPL-2.0 が適用されます。

## ディレクトリ構成

```
NukedEngine/
├── src/
│   ├── NukedEngineApi.h       ← 公開ヘッダー (FmEngineApi.h 互換)
│   ├── NukedEngineApi.cpp     ← 実装
│   └── NukedEngineApi.def     ← MSVC エクスポート定義 (FmEngineApi 仕様の必須シンボルと部位ごとのゲインのシンボル)
├── CMakeLists.txt
└── cores/                     ← Nuked コア (git submodule)
    ├── opl3/  (Nuked-OPL3)
    ├── opl2/  (Nuked-OPL2-Lite)
    ├── opn2/  (Nuked-OPN2)
    ├── opm/   (Nuked-OPM)
    ├── opll/  (Nuked-OPLL)
    └── psg/   (Nuked-PSG)
```

## セットアップ

Nuked コアは Git サブモジュールとして管理されています。

```bash
# 新規クローン時 (サブモジュールを一括取得)
git clone --recurse-submodules https://github.com/madscient/NukedEngine.git

# 既存クローンにサブモジュールを後から追加する場合
git submodule update --init --recursive
```

CMake 設定時にサブモジュールが未取得であれば自動的に初期化します。

```bash
# ビルド (Visual Studio 2022)
cmake -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release

# 成果物
#   build/bin/NukedEngineApi.dll
#   build/lib/NukedEngineApi.lib

# ビルド (Linux / macOS)
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build

# 成果物
#   build/bin/libNukedEngineApi.so
#   build/lib/libNukedEngineApi_s.a
```

## FMEngineTest での使い方

[FMEngineTest](https://github.com/madscient/FMEngineTest) は `FmEngineApi` 準拠エンジンを  
DLL として動的ロードしてテスト再生するツールです。  
`NukedEngineApi.dll` を `-e` で指定するだけで使用できます。

```bash
# FMEngineTest.exe と NukedEngineApi.dll を同じディレクトリに配置して:
FMEngineTest.exe -e NukedEngineApi.dll
FMEngineTest.exe -e NukedEngineApi.dll patches/opm.json
FMEngineTest.exe -e NukedEngineApi.dll patches/opm.json patches/opll.json
```

起動すると NukedEngine が対応するチップ一覧を表示し、JSON で指定されたチップを順番に発音します。

```
FMEngineTest
Loading engine: NukedEngineApi.dll
Engine loaded.
  FmEngine_GetMemoryCount is not exported: ROM files will not be loaded.

Sample rate: 48000 Hz

Supported chips (14): OPL2 OPL3 OPN2 OPN2C OPM OPP OPLL OPLL-B OPLLP OPLLP-B OPLL2 OPLLX VRC7 DCSG

...
```

`FmEngine_GetMemoryCount is not exported` の行は、NukedEngine が外部メモリの関数を持たないことを  
知らせるもので、エラーではありません。

JSON の `"chips"` オブジェクトのキーがチップ名です。上記の対応チップ一覧にない名前  
(`"OPNA"`, `"OPL4"` 等) は `FM_ERR_UNKNOWN_CHIP` でスキップされます。

## アプリケーションへの組み込み

公開ヘッダー `NukedEngineApi.h` のみを include してください。  
DLL はオーディオ出力機能を持ちません。アプリケーションが任意のオーディオ API  
(RtAudio / WASAPI / ALSA / CoreAudio 等) を使って `FmEngine_Generate()` を呼び出し、  
得られた float32 の波形データをデバイスに送出します。

```c
#include "NukedEngineApi.h"

// エンジン作成 (デバイスのサンプルレートに合わせる)
FmEngineHandle eng = FmEngine_Create(48000);

// 対応チップを列挙
uint32_t n = FmEngine_Inquiry(eng);
for (uint32_t i = 0; i < n; ++i)
    printf("%s\n", FmEngine_GetSupportedChip(eng, i));

// チップを追加 (オーディオストリーム開始前に全て追加すること)
uint32_t opl3_id;
FmEngine_AddChip(eng, "OPL3", 14318180, &opl3_id);   // 文字列とマスタークロック (Hz) で指定
FmEngine_SetGain(eng, opl3_id, 1.0f, 1.0f);

// 複数チップの同時追加も可能
uint32_t opm_id;
FmEngine_AddChip(eng, "OPM", 3579545, &opm_id);

// レジスタ書き込み (任意スレッドからスレッドセーフ)
FmEngine_Write(eng, opl3_id, 0x05, 0x01, 1); // OPL3 enable
FmEngine_Write(eng, opl3_id, 0xB0, 0x32, 0); // Key-On

// --- アプリのオーディオコールバック内で呼ぶ ---
// 全チップの波形を合算して out_l / out_r に書き込む (float32, [-1.0, 1.0])
float out_l[512], out_r[512];
FmEngine_Generate(eng, out_l, out_r, 512);

// 解放
FmEngine_Destroy(eng);
```

### 注意

`FmEngine_AddChip` はオーディオストリーム開始前に全て完了させてください  
（オーディオコールバックスレッドとの競合防止）。

## YMEngine との実装上の差異

| 機能 | YMEngine | NukedEngine |
|---|---|---|
| FM コア | ymfm (cycle-approximate) | Nuked (cycle-accurate) |
| リサンプリング | LinearResampler (線形補間) | 同等の LinearResampler を内蔵。DCSG は区間平均 |
| マルチチップ | 複数 AddChip → Generate で合算 | **同一** |
| スレッド安全性 | SPSC ライトキュー | **同一** |
| オーディオ出力 | DLL 自体は出力しない（アプリが担当） | **同一** |
| ソフトクリップ | `FmEngine::generate()` 内で適用 | `FmEngine_Generate()` では**非適用** |
| 部位ごとのゲイン | OPN 系 / OPLL 系 / OPL3 / OPL4 | OPLL 系 / OPL3 |
| 外部メモリ (ADPCM/PCM) | ✅ | ❌ (外部メモリの関数を持たない) |
| 対応チップ数 | 多数 (ymfm 対応チップ全て) | 14 種 (Nuked コアが対応するもののみ) |

## OPM / OPLL のサンプリング方式について

Nuked-OPM と Nuked-OPLL は、ymfm のような「1サンプル単位の数学的モデル」ではなく、  
実チップのクロック単位の内部パイプラインをそのままシミュレートする cycle-accurate 実装です。  
そのため、ymfm と同一のレジスタ値を書き込んでも、素朴に 1 クロックずつ進めて出力を取り出すだけでは  
**実際の音程の整数倍（2倍 / 4倍）の周波数になる**という、両コア共通の問題があります。  
NukedEngine では以下の方式でこれを補正し、ymfm (YMEngine) と同じ音程・出力レートを再現しています。

### OPM (YM2151)

- OPM の DAC はシリアル出力で、L チャンネルは **sh2 信号の立ち下がり**（32 クロック間隔）ごとに  
  1 サンプル更新される。
- 1 サンプルあたり 64 クロックだけ進めて出力を読むと、その間に sh2 の立ち下がりが 2 回発生し、  
  2 回目の値は 1 回目に対して半周期分進んだ値になる。これをそのままサンプル列として使うと、  
  実効的な音程が **1 オクターブ高く** なる。
- 対策として、sh2 の立ち下がりを **2 回検出するたびに 1 サンプル**を生成する（`opm_prev_sh2` で  
  立ち下がり状態をサンプル境界をまたいで保持）。結果として `nativeRate = clock / 128` となる。
- レジスタ書き込み (`write_direct_full`) は OPM の全 32 スロットを 1 周させるため 64 クロック×2 フェーズ  
  (アドレス・データ) 必要で、消費したクロック分はリサンプラー手前で無音 (`skip_samples`) として  
  扱うことでノイズの発生を防いでいる。

### OPLL (YM2413)

- Nuked-OPLL の内部位相生成器は 19bit 位相カウンタで駆動されており、ymfm 等が前提とする  
  「フルレート (`clock/72`) を基準にした fnum/block 計算式」に対して **4 倍速**で位相が進む。  
  そのため素朴に 72 クロック (=1 ymfm サンプル相当) ごとにキャリア出力を読むと、音程が 4 倍 (2 オクターブ)  
  高くなる。
- 対策として、1 サンプルあたり実際には **18 クロックだけ**チップを進める (`nativeRate` の分母としては  
  従来通り `clock/72` を使うが、実クロック消費は 1/4 にする)。これにより ymfm と同じ音程が得られる。
- `OPLL_Clock` は 1 クロックごとに、MO 端子の DAC の値を `buffer[0]` (output_m) に、RO 端子の値を  
  `buffer[1]` (output_r) に返す。1 サンプルの 18 クロックぶんを、端子ごとにすべて合算する。
- DAC の値は、符号と絶対値の形として読む。Nuked-OPLL は鳴っている演算子の周期に ±(m+1)、  
  黙らせる周期 (モジュレータの周期など) に符号だけの ±1 を出す。これを ±m と 0 に読み替えるので、  
  合算には鳴っている演算子の周期だけが残る。B 版 (YM2413B / YMF281B) は m と -(m+1)、黙らせる周期は 0 を  
  出すので、同じく ±m と 0 に読み替える。この読み方では、`"OPLL"` と `"OPLL-B"` の出力は同じになる。
- 値をそのまま合算すると、黙らせる周期の ±1 と鳴っている周期の +1 が、演算子の符号に沿った振幅 1 の  
  矩形波として乗る。小さい音ほど基本波が大きく出てひずむ。上の読み方は、YM2413B の実チップの録音と  
  照らして、小さい音の基本波の下がり方と、持続する音色の倍音の振幅が合うことを確かめている。  
  YM2413B 以外の型番は、実チップと照らしていない。
- MO 端子の合算をメロディ部位、RO 端子の合算をリズム部位とし、それぞれに部位のゲインを掛けてから  
  L/R に混ぜる。リズム部位は、メロディ部位から引いて混ぜる。YM2413 のデータシートは MO と RO を逆位相で  
  混ぜるよう求めており、YM2413B の実チップでは 2 つの端子が同じ極性で出ていることを、録音と照らして  
  確かめている。部位のゲインが既定値 (1.0) のときの出力は、MO から RO を引いてから正規化した場合と同じになる。
- YM2413 は 9bit DAC (出力振幅 ±256 程度) のため、16bit フルスケールに正規化するには  
  128 倍 (`32768/256`) のゲインが必要。最大 9 チャンネル分を合算するため、チャンネル数で除算して  
  クリッピングを防いでいる。
- レジスタ書き込み (`write_direct_full`) は 72 クロック×2 フェーズ消費する。gen_native 側の実消費が  
  18 クロック/サンプルであるため、`144 / 18 = 8` サンプル分を `skip_samples` として無音化している。

> これらの実装はいずれも madscient と Claude による実機波形比較・FFT 解析を通じて  
> 経験的に導出したものであり、Nuked-OPM/Nuked-OPLL のソースコードの挙動を忠実に再現する一方で、  
> パッチデータ (FMEngineTest の patches/*.json) は YMEngine (ymfm) 用のものをそのまま流用できる。

## ライセンス

Copyright (C) 2026 MadScient  
本プロジェクトは **GNU General Public License v2.0** の下で配布します。  
詳細は [LICENSE](LICENSE) を参照してください。

### 依存コアのライセンス

| コア | 著作権 | ライセンス |
|---|---|---|
| [Nuked-OPL2-Lite](https://github.com/nukeykt/Nuked-OPL2-Lite) | Copyright (C) Nuke.YKT | LGPL-2.1 |
| [Nuked-OPL3](https://github.com/nukeykt/Nuked-OPL3) | Copyright (C) Nuke.YKT | LGPL-2.1 |
| [Nuked-OPN2](https://github.com/nukeykt/Nuked-OPN2) | Copyright (C) Nuke.YKT | LGPL-2.1 |
| [Nuked-OPM](https://github.com/nukeykt/Nuked-OPM) | Copyright (C) Nuke.YKT | LGPL-2.1 |
| [Nuked-OPLL](https://github.com/nukeykt/Nuked-OPLL) | Copyright (C) Nuke.YKT | **GPL-2.0** |
| [Nuked-PSG](https://github.com/nukeykt/Nuked-PSG) | Copyright (C) Nuke.YKT | **GPL-2.0** |
