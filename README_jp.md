# Trinity Devices Controller

[English](README.md)

`gn10_can`プロトコルを使用し、CAN通信で電磁弁や周辺デバイスを駆動するSTM32G431搭載コントローラ基板。12V版と24V版の2種類。

![24V基板](docs/trinity-device-controller-24v-picture.jpg)

## 目次

1. [概要](#1-概要)
2. [ハードウェア構成](#2-ハードウェア構成)
3. [LED点灯パターン](#3-led点灯パターン)
4. [システム構成](#4-システム構成)
5. [ビルド・書き込み](#5-ビルド書き込み)
6. [ドキュメント](#6-ドキュメント)
7. [ライセンス](#7-ライセンス)

## 1. 概要

- **MCU**: `STM32G431K8Tx` (SYSCLK 128 MHz)
- **CAN通信**: `FDCAN1` (Classic CAN、1 Mbps) / トランシーバ `MCP2562` / 120 Ω終端抵抗ジャンパ `JP1`
- **プロトコル**: `gn10_can` (`SolenoidDriverServer`、`dev_id = 0`)
- **現在のファームウェア実装状況**:
  - CAN経由での8ch電磁弁出力制御 (`IN1`–`IN8` / `OUT1`–`OUT8`)
  - `LED1`によるハートビート点滅
  - `TIM2` PWM (`CH1`–`CH4`、25 kHz) をデューティ比0%で開始
  - `LED2`、`LED3`、`POWER_SW`、`UART`、サーボ制御、ファン制御は `app/src/app.cpp` にて未実装

## 2. ハードウェア構成

### 12V版 (`trinity-devices-controller/`)

- **電源**: `LM25145RGYR` DC-DCコンバータ (`VCC` → `+12V`)、`NJM7805SDL1` (`VCC` → `+5P`)、`NJM12888F33` (`+5V` → `+3.3V`)
- **電磁弁出力**: 8ch (`OUT1`–`OUT8`、JST-XH 2ピン)、フォトカプラ `TLP293-4`、MOSFET `IRFML8244TRPBFTR`、フライバックダイオード `SS2040FL`
- **サーボ出力**: 4ch (`PWM1`–`PWM4`、JST-XH 3ピン、`+12V`電源)、デジタルアイソレータ `ISO6540FQDBQRQ1` 経由
- **ファン出力**: 1ch (XT30 2ピン、`+12V`電源)、フォトカプラ `TLP293`、MOSFET `TPN1R603PL`
- **備考**: Jetson Orin Nano Superの電源用DC-DCコンバータとしても使用

| PCB | 回路図 |
| :---: | :---: |
| ![12V PCB](docs/trinity-device-controller-12v-pcb.png) | ![12V 回路図](docs/trinity-devices-controller-12v-sch.png) |

### 24V版 (`trinity-devices-controller_24V/`)

- **電源**: `NJW4132U2-B` DC-DCコンバータ×2 + ヒューズ `F1`, `F2` (`24V_1`: `OUT1`–`OUT4`、`24V_2`: `OUT5`–`OUT8`)、`NJM7812SDL1` (`VCC` → `+12V`)、`NJM12888F33` (`+5V` → `+3.3V`)
- **電磁弁出力**: 8ch (`OUT1`–`OUT8`、JST-XH 2ピン)、フォトカプラ `TLP293-4`、MOSFET `SSM6K819R`、フライバックダイオード `SS2040FL`
- **備考**: サーボ出力およびファン出力の回路は省略

| 実機写真 | 回路図 |
| :---: | :---: |
| ![24V 実機写真](docs/trinity-device-controller-24v-picture.jpg) | ![24V 回路図](docs/trinity-devices-controller-24v-sch.png) |

## 3. LED点灯パターン

| LED | ピン / 電源ライン | 点灯パターン | 内容 |
| :--- | :--- | :--- | :--- |
| `LED1` (`D18`) | `PB4` | 1 Hz点滅 (500 ms点灯 / 500 ms消灯) | ハートビート |
| `LED2` (`D19`) | `PA15` | 消灯 | ファームウェア未使用 |
| `LED3` (`D20`) | `PB3` | 消灯 | ファームウェア未使用 |
| `IN1`–`IN8` (`D5`–`D8`, `D21`, `D24`–`D26`) | `PA4`–`PA10`, `PB5` | 出力ON時に点灯 / OFF時に消灯 | 電磁弁出力 `OUT1`–`OUT8` の状態に連動 |
| 電源LED | `+3.3V`, `+5V`, `+12V`, `VCC` (12V版: `+5P` / 24V版: `VCC_1`, `VCC_2`, `24V_1`, `24V_2`) | 常時点灯 | 各電源ライン通電時に点灯 |

## 4. システム構成

### ソフトウェア・ハードウェア構成

![構成図](docs/architecture.png)

ソース: [docs/architecture.pu](docs/architecture.pu)

### 動作シーケンス

![シーケンス図](docs/sequence.png)

ソース: [docs/sequence.pu](docs/sequence.pu)

## 5. ビルド・書き込み

### 必要環境

- CMake (3.22以上)
- Ninja
- `arm-none-eabi-gcc` ツールチェーン (または STM32CubeCLT)
- ST-Link / OpenOCD / STM32CubeProgrammer

### ビルド

```bash
cmake --preset Debug
cmake --build --preset Debug
```

Releaseビルドの場合:

```bash
cmake --preset Release
cmake --build --preset Release
```

`build/Debug/trinity-devices-controller.elf` または `build/Release/trinity-devices-controller.elf` が生成される。

### 書き込み

ST-Linkを接続し、VSCodeまたはCLIから書き込む。

- **VSCode**: `Tasks: Run Task` -> `Flash Firmware (ST-Link)`
- **CLI**:
  ```bash
  STM32_Programmer_CLI -c port=SWD -w build/Release/trinity-devices-controller.elf -v
  ```

## 6. ドキュメント

| ドキュメント | 説明 |
| :--- | :--- |
| [CONTRIBUTING.md](./CONTRIBUTING.md) | 開発フロー・コミット規約・コーディング規約 |
| [docs/coding-rules.md](./docs/coding-rules.md) | コーディング規約の詳細 |
| [docs/architecture.pu](./docs/architecture.pu) | 構成図 (PlantUML) |
| [docs/sequence.pu](./docs/sequence.pu) | シーケンス図 (PlantUML) |

## 7. ライセンス

本リポジトリは [MITライセンス](./LICENSE) のもとで公開されています。
