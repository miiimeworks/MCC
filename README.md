# MIIIME Contactsheet Creator (MCC™)

MIIIMEContactsheetCreator · 미메콘택트시트크리에이터 · ミメコンタクトシート

![OS](https://img.shields.io/badge/Platform-Windows-0078D4?logo=windows&style=flat-square)
[![Language](https://img.shields.io/badge/Language-AutoIt-orange?logo=autoit&style=flat-square)](https://www.autoitscript.com/site/)
![License](https://img.shields.io/badge/License-Freeware-lightgrey?style=flat-square)

<br>
<img width="559" height="136" alt="001" src="https://github.com/miiimeworks/M4T/blob/main/4bit_Enhanced/Id/Neon/4b_136_1_G.png?raw=true" style="margin-top: 20px; margin-bottom: 20px;">
<br>

A tool that creates a snapshot contact sheet (JPG / PNG) from movie files.  
It splits the movie length evenly into a Columns x Rows grid and captures each cell with ffmpeg.  
Suitable for short video clips of 10 seconds or less.  

동영상으로 스냅샷 시트(JPG / PNG)를 만드는 도구입니다.  
영상 길이를 가로 x 세로 칸으로 균등 분할하여 ffmpeg로 각 칸을 추출합니다.  
10초 이하의 짧은 영상 클립에 적합합니다 (ComfyUI AI 영상 테스트 등).  

<br>
<img width="325" height="205" alt="002" src="https://github.com/miiimeworks/MCC/blob/main/Preview/002.png?raw=true" style="margin-top: 20px; margin-bottom: 20px;">  
<br>

---

## Features

### Snapshot Sheet

- Splits the movie length evenly by Columns x Rows and builds one sheet.  
- Saves as JPG, PNG, or both from a single run.  
- Sets the sheet width, background color, and whether the first snapshot is the first frame.  
- Optional timestamp on each cell (00:00:01.25; font, size, color, alignment, shadow / outline).  
- Optionally saves each snapshot at the original video size (`name_01.jpg` ...).  
- Header and info text are not supported.  

**[스냅샷 시트]**

- 영상 길이를 가로 x 세로 칸으로 균등 분할하여 시트 1장을 생성함.
- JPG, PNG, 또는 한 번의 실행으로 둘 다 저장 가능함.
- 시트 너비, 배경색, 첫 그림을 첫 프레임으로 할지 설정 가능함.
- 칸마다 타임스탬프(00:00:01.25) 표시를 선택 가능함 (글꼴, 크기, 색상, 정렬, 그림자 / 테두리).
- 각 장면을 영상 원본 크기의 개별 파일(`이름_01.jpg` ...)로도 저장할 수 있음.
- 헤더, 정보 글자는 지원하지 않음.

### Batch Processing

- Drop multiple movies anywhere on the window, or use **[Add Files]**, to process them in order.  
- Files that are not movies are ignored on drop and command line.  

**[일괄 처리]**

- 여러 동영상을 창 아무 곳에나 드롭하거나 **[Add Files]**로 추가하면 차례로 처리함.
- 드롭 / 명령줄로 들어온 동영상이 아닌 파일은 무시함.

### Dir Watch

- **[Watch]** makes sheets for movies in the watch Dir that have no sheet yet, then keeps watching for new ones.  
- A new movie is processed after its file is completely saved.  
- Watch mode never overwrites sheets and shows no result message.  

**[Dir 감시]**

- **[Watch]** 를 누르면 감시 Dir 에서 시트가 없는 영상을 처리하고, 이후 새 영상을 계속 감시함.
- 새 영상은 파일 저장이 끝난 뒤에 처리함.
- 감시 중에는 시트를 덮어쓰지 않고 결과 메시지 창을 띄우지 않음.

---

## Usage

1. Drop movie files anywhere on the window, or click **[Add Files]**.  
2. Click **[Settings]** to change options. (Disabled while processing) The circle at the top right keeps the window always on top.  
3. The sheet is saved next to the movie as `name + OutputSuffix`, or in `SavePath` if set.  
4. To watch a Dir, drop it on the window (or **[Add Dir]**) and click **[Watch]**. Click **[Stop]** to end.  

**[사용법]**

1. 동영상 파일을 창 아무 곳에나 드롭하거나 **[Add Files]**를 클릭함.  
2. 옵션 변경은 **[Settings]**를 클릭함. (처리 중에는 비활성) 오른쪽 위 동그라미를 누르면 창을 항상 위에 둠.  
3. 시트는 동영상과 같은 위치에 `이름 + OutputSuffix`로 저장함. `SavePath`가 있으면 그 Dir 에 저장함.  
4. Dir 감시는 Dir 을 창에 드롭(또는 **[Add Dir]**)한 뒤 **[Watch]** 를 누름. **[Stop]** 으로 중지함.

### Command-line arguments

| Argument  | Description                                                      |
| --------- | ---------------------------------------------------------------- |
| `<files>` | Movie files to process right after launch                        |
| `--debug` | Force LogLevel 1 (record everything) regardless of the INI value |
| `--watch` | Start watching the watch Dir right after launch |

> `<files>` : 실행 직후 동영상 파일을 바로 처리함.  
> `--debug` : INI 의 LogLevel 과 상관없이 로그를 전체 기록함 (1단계).
> `--watch` : 실행 직후 감시를 시작함.

---

## Processing Modes

Snapshot times (length D, N cells): `FirstFrame=0` → `(k + 0.5) x D / N`, `FirstFrame=1` → `k x D / N`.  
**Seek mode:** jumps to each snapshot time and reads one frame only, so it is fast on long movies. Used when D >= `SeekMinDuration` and cells <= 36.  
**Full decode mode:** decodes the whole movie. Used for short movies, more than 36 cells, or when seek mode fails (automatic retry).

**[처리 방식]**

촬영 시각 (영상 길이 D, 칸 수 N): `FirstFrame=0` → `(k + 0.5) x D / N`, `FirstFrame=1` → `k x D / N`.  
**빠른 방식 (seek):** 각 시각으로 이동해 1프레임만 읽으므로 긴 영상에서 빠름. 영상 길이 D >= `SeekMinDuration` 이고 칸 수 36 이하일 때 사용함.  
**전체 디코딩 방식:** 영상 전체를 디코딩함. 짧은 영상, 칸 수 36 초과, 빠른 방식 실패 시(자동 재시도) 사용함.

---

## Configuration (`MIIIMEContactsheetCreator.ini`)

The `.ini` is used from the same directory as the executable.  
If it is missing, `Set/MIIIMEContactsheetCreator.ini` is copied and used. If that is also missing, a new one is created with default values.  

`.ini` 는 실행 파일과 같은 폴더의 것을 사용함.  
`.ini` 가 없으면 `Set/MIIIMEContactsheetCreator.ini` 를 복사해서 사용함. 원본도 없으면 기본값으로 새로 만듦.

---

## Setup

- Download **[ffmpeg]** and place `ffmpeg.exe` in `_MIIIMEBin/ffmpeg/bin/` (shared) or `Bin/ffmpeg/bin/` (inside the tool). (`ffprobe` is not needed)  
- [ffmpeg]를 다운받아 `ffmpeg.exe`를 `_MIIIMEBin/ffmpeg/bin/`(공용) 또는 `Bin/ffmpeg/bin/`(도구 내부)에 배치함. (`ffprobe` 불필요)

### [Options]

| Key        | Type | Default | Description                                           |
| ---------- | ---- | ------- | ----------------------------------------------------- |
| `LogLevel` | Int  | `0`     | 0=Off, 1=DEBUG+ (All), 2=INFO+, 3=WARN+, 4=ERROR only |

> `LogLevel` : 0=끄기, 1=DEBUG 이상(전체), 2=INFO 이상, 3=WARN 이상, 4=ERROR 만.

### [General]

| Key              | Type   | Default | Description                                                                |
| ---------------- | ------ | ------- | -------------------------------------------------------------------------- |
| `SavePath`       | String | ``      | Save Dir. Empty = same Dir as the movie                              |
| `OutputFormat`   | String | `jpg`   | `jpg`, `png`, or `all` (both)                                              |
| `OutputSuffix`   | String | ``      | Suffix after the movie name, without extension. Empty = same name as movie |
| `JpgQuality`     | Int    | `90`    | 1–100 (higher = better quality)                                            |
| `PngCompression` | Int    | `6`     | 0–9 (higher = smaller file, slower)                                        |
| `SaveSnapshot`   | Int    | `0`     | `1` = also save each snapshot at original size                             |
| `Overwrite`      | Int    | `1`     | `1` = overwrite, `0` = skip existing output                                |
| `ShowMessage`    | Int    | `1`     | `1` = show result message after processing                                 |
| `AlwaysOnTop`    | Int    | `0`     | `1` = keep the main window on top                                          |

> `AlwaysOnTop` : 1 이면 메인 창을 항상 위에 둠.  
> `SaveSnapshot` : 1 이면 각 장면을 원본 크기로도 저장함 (시트 옆, 타임스탬프 없음).  
> `SavePath` : 저장 폴더. 비우면 동영상과 같은 위치에 저장함.  
> `OutputSuffix` : 비우면 동영상과 같은 이름으로 저장함. 이름이 겹쳐 생기는 문제는 사용자 책임임.  
> `OutputFormat` : `all` 이면 jpg 와 png 를 함께 생성함.

### [Layout]

| Key          | Type   | Default | Description                                     |
| ------------ | ------ | ------- | ----------------------------------------------- |
| `Columns`    | Int    | `4`     | Number of columns (1–20)                        |
| `Rows`       | Int    | `1`     | Number of rows (1–100)                          |
| `Width`      | Int    | `3000`  | Total sheet width in pixels                     |
| `FirstFrame` | Int    | `0`     | `1` = first snapshot is the first frame (0 sec) |
| `BgColor`    | String | ``      | Background color `RRGGBB`. Empty = `000000`     |
| `TimeStamp`  | String | ``      | `font\|size\|color\|l/c/r\|s/o`. Empty = off    |

> `Columns` x `Rows` = 스냅샷 개수. `BgColor` 는 영상 끝에서 프레임이 모자라 비는 칸에만 보임.  
> `TimeStamp` : `글꼴파일|크기|색상|정렬|효과`. 비우면 끔. 정렬 l/c/r, 효과 s=그림자 / o=테두리. 예) `consola.ttf|28|FFFFFF|r|s`

### [Watch]

| Key      | Type   | Default  | Description                        |
| -------- | ------ | -------- | ---------------------------------- |
| `Dir`    | String | ``       | Dir to watch                       |
| `Ext`    | String | `mp4`    | Movie extensions, comma separated  |
| `SubDir` | Int    | `1`      | `1` = include sub Dirs             |
| `Suffix` | String | ``       | Watch sheet suffix. Empty = movie name |

> `Dir` : 감시할 Dir. `Ext` : 감시할 확장자 (쉼표 구분). `SubDir` : 하위 Dir 포함. `Suffix` : 감시 시트 접미사 (비우면 동영상과 같은 이름).

### [Directories]

| Key             | Description |
| --------------- | ----------- |
| `_MIIIMEEnvDir` | Candidate folders for `{_MIIIMEEnv}` |
| `_MIIIMEBinDir` | Candidate folders for `{_MIIIMEBin}` |
| `FfmpegPath`    | Folder of `ffmpeg.exe`. Default `{_MIIIMEBin}\ffmpeg\bin`. Falls back to `Bin\ffmpeg\bin`. INI only |

```ini
_MIIIMEEnvDir=..\_MIIIME\_MIIIMEEnv|_MIIIME\_MIIIMEEnv|..\_MIIIMEEnv|..\..\_MIIIMEEnv
_MIIIMEBinDir=..\_MIIIME\_MIIIMEBin|_MIIIME\_MIIIMEBin|..\_MIIIMEBin|..\..\_MIIIMEBin
FfmpegPath={_MIIIMEBin}\ffmpeg\bin
```

> 후보는 `|` 로 구분하며 앞에서부터 처음 존재하는 폴더를 사용함 (실행 파일 폴더 기준).  
> `FfmpegPath` 가 비어 있거나 그곳에 `ffmpeg.exe` 가 없으면 `Bin\ffmpeg\bin` 을 사용함.

### [Advanced]

| Key               | Type | Default   | Description                                                            |
| ----------------- | ---- | --------- | ---------------------------------------------------------------------- |
| `LogRotationSize` | Int  | `5242880` | Maximum log size in bytes. Rotates to `.log.old` when exceeded         |
| `RetryLimit`      | Int  | `10`      | Retry count for file delete / move                                     |
| `RetryDelay`      | Int  | `50`      | Retry interval in ms                                                   |
| `SeekMinDuration` | Int  | `120`     | Movies shorter than this (sec) use full decode. `0` = always seek mode |

> `SeekMinDuration` : 이 값(초)보다 짧은 영상은 전체 디코딩 방식을 사용함. 0 이면 항상 빠른 방식을 사용함.

---

## Directory Structure

```text
MIIIMEContactsheetCreator/
  ├─ MIIIMEContactsheetCreator.exe      # Executable / 실행 파일
  ├─ MIIIMEContactsheetCreator.ini      # Configuration file / 설정 파일
  ├─ MIIIMEContactsheetCreator.log      # Runtime log / 로그 파일 (LogLevel 1~4 일 때 생성)
  ├─ Bin/
  │   └─ ffmpeg/bin/                    # ffmpeg.exe / 프로그램 폴더
  └─ Set/                               # Original.ini (optional) / 원본 설정 파일 (선택)
```

---

## 🛡️ Security & Anti-virus Info

### [✅ VirusTotal Analysis Report](https://www.virustotal.com/gui/file/e1ff95ea3b2b9f280b5b06810bc15adc956191ab4724e02dbe2305cca76abc4a?nocache=1)

| Status             | Details                                                                        |
|:------------------ |:------------------------------------------------------------------------------ |
| **Major Vendors**  | **Clean** (Passed by AhnLab V3, Kaspersky, Microsoft, Avast, ESET, etc.)       |
| **Detection Rate** | **8 / 70** (Mostly Heuristic/Generic/Trojan-type flags)                        |
| **Integrity**      | Private project; verified via hashes and VT results. 						  |

> This Program was created with AutoIt. Some antivirus programs may incorrectly detect it as a virus.  
> 본 프로그램은 AutoIt으로 제작되었습니다. 일부 백신이 바이러스로 오진 할 수 있습니다. 

**File Checksum (SHA-256) :** `e1ff95ea3b2b9f280b5b06810bc15adc956191ab4724e02dbe2305cca76abc4a`  
**Archive Password (False-positive prevention) :** `miiime.com`  

---

## Disclaimer

Provided **“AS IS”**, without warranty.  
This is a **private project**. No technical support is provided.

본 프로그램은 **“있는 그대로”** 제공되며, 사용 중 발생하는 문제에 대해 제작자는 책임을 지지 않습니다.  
기술 지원은 제공되지 않습니다.

---

## Project Information

**Developer** : MIIIME  
**Website** : https://www.miiime.com  
**GitHub** : [@miiimeworks](https://github.com/miiimeworks)  
**Last Update** : 2026-12-31   

<br>
<img width="64" height="64" alt="002" src="https://github.com/miiimeworks/M4T/blob/main/4bit_Brutal/Logo/Neon/4b_Mium_64_0_G.png?raw=true">  
<br>
<br>
<br>
