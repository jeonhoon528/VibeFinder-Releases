**Windows x64** · `VibeFinder-0.10.0-Beta-User-Setup.exe`

## VibeFinder 0.10.0 Beta — Release notes

**What’s new at a glance**

- Restored **SMED support** so manufacturer searches find more samples with missing tags.
- Search and sample selection are faster in large libraries. In a test on my own library of 491,035 files, **the full scan took about 35 minutes less**.
- You can now **transfer tags, Favorites, shortcuts and color presets** between computers.
- **Import multiple samples directly from REAPER** and use REAPER’s own dialog to place them on one track, separate tracks or fixed lanes.

**Download** ≈ 105 MB · **Installed size** ≈ 196 MB, excluding your library database and caches. Download the installer from **Assets** below.

## [🚩Important] Metadata Rescan Notice

In 0.9.9, I asked you to hold off on rescanning because some metadata could be missed. This update improves how VibeFinder reads manufacturer names, library names and descriptions, and brings back support for SMED metadata.

**Update to 0.10.0 first, then right-click each existing library in the Library section and choose `Force Rescan`.** This applies the new metadata reader to samples you’ve already added. Manufacturer names you’ve edited manually are preserved.

### Why SMED support is back

SMED is a form of metadata embedded in some audio files. A file can have no manufacturer name in its standard tags and still contain both the manufacturer and the library name in SMED.

Early development builds of VibeFinder could read SMED. I later removed that support because I was concerned it might give the impression that VibeFinder had been trained on Soundminer data.

When I took a closer look at my own library, I found that **some sound library creators deliberately include SMED metadata in the files they distribute**. I compared the same files with and without SMED support. Reading SMED alongside the standard tags recovered missing information and brought samples back into manufacturer searches. That’s why I’ve restored support in this release.

- VibeFinder reads **Manufacturer, Library and Description** directly from the audio file. **You don’t need to install Soundminer or scan your files with it first.**
- Descriptions retain line breaks from SMED and Broadcast Wave (BWF) metadata. VibeFinder skips damaged SMED blocks and checks other tags. It also filters out technical ID3 comments that could appear as descriptions.

### Manufacturer detection and search

In my library, I often found the Manufacturer field missing from older packs and releases by smaller creators. The samples were in the catalog, but filtering by manufacturer could leave them out of the results.

- **Choose “Also check bundled documents” to fill in missing manufacturer names.** VibeFinder first checks other metadata in the files. For example, if the copyright holder’s name matches the website address recorded in the file, VibeFinder can use that name as the manufacturer.
- VibeFinder can also check for matching production credits on another file from the same pack and edition that explicitly names the manufacturer. If the evidence leaves it unclear who created the sounds and who sold them, VibeFinder leaves the name unresolved.
- **Exact manufacturer searches** match the complete name, including capitalization. A joint credit such as `Studio A & Studio B` is listed under its full name. You can apply the same filter from the search field or the metadata panel on the right.

### Choose how to scan folders

Drag one or more folders into Library and choose a scan method.

- **Scan audio metadata** — Read metadata embedded in each audio file, including SMED. The standard scan leaves missing manufacturer names blank.
- **Also check bundled documents** — If the manufacturer is still unknown, check the library’s PDF or file list for a production credit that identifies the file or edition.

To undo just the credits added from documents, right-click the library and choose **Undo document manufacturer credits**.

### Check and edit manufacturer names

- Hover over the **Manufacturer** cell in the sample list to see whether the name came directly from the file or was inferred from other information.
- Right-click a sample and choose **Edit Manufacturer** to change one name. To fill in missing names across a folder, right-click it in Library and choose **Folder Manufacturer**. If several rules apply, the closest folder takes precedence.
- Choose **Manufacturer references** to preview and fill blank entries from a TSV file or a SQLite database copy. Only matching file paths are eligible. You can turn the reference off or undo the import later.

### Faster library scans

- Previously, VibeFinder saved the results after reading all the files. With large libraries, this could leave the progress indicator at 99% for a long time. **VibeFinder now saves batches of samples while it reads audio metadata.** By the time it reads the last file, most samples are already saved.
- Samples that share the same cover art reuse a single thumbnail. In a separate test on selected BOOM Library packs, this reduced scan times by **84–90%**.

### Sample search and responsiveness

- Reduced delays when searching or applying filters in large libraries.
- **The selected row is highlighted first**, before the details panel refreshes.
- Moving quickly through several samples now triggers fewer unnecessary metadata lookups.
- When results change, VibeFinder locates the samples you selected more efficiently to restore your selection.

### Import VibeFinder samples directly into REAPER

You can now bring your VibeFinder selection into REAPER without switching back to VibeFinder. Select a destination track, place the edit cursor and use the shortcut you assigned in REAPER. You can also send the selection from VibeFinder with **F4** by default.

- **One sample** — Select a waveform range to import just that part. With no range selected, REAPER inserts the entire file.
- **Multiple samples** — Previously, only one of the selected samples was sent. VibeFinder now sends every selected file in list order. For multiple selections, it uses the full files even if a waveform range is highlighted.
- **Choose a layout in REAPER** — In **Insert Multiple Media Items**, place the files end to end on one track, start them together on separate tracks, or start them together in fixed lanes on one track. Cancel to stop the transfer, or undo the whole insertion in one step.
- **Choose how to process the audio** — By default, VibeFinder sends the original files. In Transfer Settings, you can instead render each sample to WAV with the current FX Rack and playback speed.
- **More reliable transfers** — If you press the shortcut while REAPER is connecting or VibeFinder is preparing a waveform preview, VibeFinder briefly waits for both to be ready before sending.

REAPER may use a saved layout without showing the dialog. Keep the destination track and edit cursor in view. If VibeFinder can’t locate the drop position, it asks you to choose a layout in VibeFinder.

**Update the connection once, even if you’ve used it before.** You don’t need to rescan your library for REAPER.

1. Close REAPER. In VibeFinder, open **Send to REAPER ▾ → Transfer Settings / Connection** and choose **Install / Update Automatic REAPER Connection**.
2. Start REAPER. The **VibeFinder: Import selected sample or range** action is registered automatically in the Main section.
3. If the action has no shortcut, choose **REAPER shortcut…** in Transfer Settings or find the action under **Actions → Show action list → Main** and assign **F4** or another key. Updating the connection preserves your REAPER shortcut choices, including an unassigned key.

### Transfer collections between computers

Open **Preferences → Saved Data Manager** to choose what to export to a `.vfcollections` file. You can then import it on another computer or in another workspace.

- Tags and their full hierarchy, including nested tags
- Links between tags and samples
- Manual folders and groups
- Favorites, keyboard shortcuts and color presets

You can also share just the tag structure. The transfer file contains no audio. **VibeFinder automatically reconnects samples when the indexed files have matching content, even if their paths have changed.**

If any links are missing, right-click a tag, choose **Find linked samples** and select the folder containing the audio. If several copies match, you can choose which one to use.

### Stability improvements

- Improved compatibility when reading and playing audio files with long Windows paths.
- VibeFinder now distinguishes a file with no manufacturer information from a file it couldn’t fully read.
- Improved scan cancellation and retries. If you stop an audio metadata scan, **samples already saved stay in your library**. You can scan again to pick up the remaining files.

### Large-scale scan test on my own library

I tested the change to how VibeFinder saves results using a copy of my own library. Both tests covered the same 491,035 files. I measured the wait after the last file was read separately from the total scan time.

| Measurement | Before | After |
| --- | ---: | ---: |
| Files scanned | 491,035 | 491,035 |
| Time to read all files | 2 hr 21 min 30 sec | 2 hr 27 min 17 sec |
| Wait at 99% until saving finished | 41 min 3 sec | **10.5 sec** |
| Total scan time | 3 hr 2 min 33 sec | **2 hr 27 min 28 sec** |
| Samples indexed | 487,794 | 487,794 |
| Files not indexed | 3,241 | 3,241 |

Saving in the background added about 5 min 48 sec to the time it took to read all the files. The **wait at 99% fell by about 99.6%**, so the full scan finished **35 min 5 sec earlier (19.2% less time)**.

*The earlier save was interrupted. The “Before” total combines the time spent reading the files and the time spent saving after the operation resumed. Times are rounded individually. Results will vary with your storage device and library contents.*

---

## VibeFinder 0.10.0 Beta 패치노트

**이번 업데이트 한눈에 보기**

- **SMED 판독을 다시 지원**하고 제조업체 검색에서 누락되는 샘플을 줄였습니다.
- 대규모 라이브러리에서 검색과 샘플 선택이 빨라졌습니다. 제 라이브러리의 파일 약 49만 개를 대상으로 테스트한 결과, **전체 스캔 시간이 약 35분 단축됐습니다.**
- **태그, 즐겨찾기, 단축키, 컬러 프리셋** 등을 다른 컴퓨터로 옮길 수 있습니다.
- **REAPER에서 단축키로 여러 샘플을 한 번에 가져오고**, REAPER 기본 삽입 창에서 한 트랙에 이어 붙이거나 여러 트랙 또는 고정 레인에 나눠 배치할 수 있습니다.

**다운로드 약 105MB** · **설치 후 약 196MB**이며 라이브러리 DB와 캐시 용량은 별도입니다. 아래 **Assets**에서 설치 파일을 내려받으세요.

## [🚩중요] 메타데이터 리스캔 안내

0.9.9 버전에서는 일부 메타데이터가 누락될 수 있어 리스캔을 잠시 보류해 달라고 안내드렸습니다. 이번 업데이트에서는 제조업체, 라이브러리 이름, 설명을 읽는 방식을 개선하고 SMED 판독 기능을 다시 추가했습니다.

**먼저 0.10.0으로 업데이트한 후, Library 섹션에서 기존 라이브러리를 각각 우클릭해 `Force Rescan`을 실행해 주세요.** 이미 등록한 샘플에도 새 판독 기준을 적용할 수 있습니다. 직접 수정한 제조업체 정보는 유지됩니다.

### SMED 메타데이터 판독을 다시 지원합니다

SMED는 일부 음원 파일에 들어 있는 메타데이터입니다. 같은 파일이라도 일반 태그에는 제조업체 이름이 빠져 있고, SMED에만 제작사와 라이브러리 이름이 기록된 경우가 있습니다.

VibeFinder 개발 초기에도 SMED를 읽는 기능이 있었습니다. 당시에는 이 기능이 Soundminer의 데이터를 학습해 결과를 보여주는 것처럼 비칠 수 있다는 점이 마음에 걸려, 이후 업데이트에서 한동안 제외했습니다.

그런데 제 라이브러리를 다시 살펴보면서 **일부 라이브러리 제작사가 음원을 배포할 때 SMED에도 메타데이터를 직접 담아 제공한다는 점**을 확인했습니다. 같은 음원을 일반 태그만 읽었을 때와 SMED까지 함께 읽었을 때로 나눠 비교해 보니, 일반 태그에서 찾지 못한 정보를 복원할 수 있었고 제조업체 검색에서 빠졌던 샘플도 찾을 수 있었습니다. 이 결과를 바탕으로 이번 버전에서 SMED 판독을 다시 지원하게 됐습니다.

- VibeFinder는 음원에 이미 기록된 **제조업체(Manufacturer), 라이브러리 이름(Library), 설명(Description)**을 직접 읽습니다. **Soundminer를 설치하거나 미리 스캔할 필요가 없습니다.**
- SMED와 BWF에 기록된 설명의 줄바꿈을 유지합니다. 손상된 SMED는 건너뛰고 다른 태그를 확인합니다. 일부 ID3 코멘트의 기술 정보가 설명으로 표시되던 문제도 개선했습니다.

### 제조업체(Manufacturer) 판독 및 검색 개선

제 라이브러리에서는 오래된 팩이나 소규모 제작사의 음원 중 제조업체 항목이 빠진 경우가 많았습니다. 파일은 정상적으로 등록됐지만, 제조업체 필터를 선택하면 해당 샘플을 찾기 어려웠습니다.

- **제조업체가 누락된 샘플을 보완하려면 ‘동봉 문서까지 확인’을 선택해 주세요.** 먼저 음원에 기록된 다른 메타데이터를 대조합니다. 예를 들어 파일에 적힌 저작권자 이름과 제작사 홈페이지 주소가 같은 업체를 가리키면 해당 제작사로 분류할 수 있습니다.
- 같은 팩의 동일한 에디션에 속한 다른 음원에 제작사가 명시돼 있다면 제작 크레딧이 일치하는지도 확인합니다. 판매처와 실제 제작사를 구분하기 어려운 경우에는 제조업체를 임의로 지정하지 않습니다.
- **제조업체 완전 일치 검색**은 대소문자를 포함한 전체 이름을 기준으로 합니다. 예를 들어 `Studio A & Studio B`로 등록된 공동 제작 음원은 두 회사가 함께 표기된 이름으로 검색할 수 있습니다. 검색창과 오른쪽 메타데이터 패널에서 같은 제조업체 필터를 적용할 수 있습니다.

### 신규 기능 · 폴더 스캔 방식 선택

Library에 폴더를 하나 이상 드래그하면 다음 두 가지 방식 중 하나를 선택할 수 있습니다.

- **오디오 메타데이터로 스캔** — SMED를 포함해 음원 파일에 내장된 메타데이터를 읽습니다. 제조업체가 기록되지 않은 음원의 해당 항목은 기본적으로 공란으로 둡니다.
- **동봉 문서까지 확인** — 음원을 읽은 뒤에도 제조업체를 확인할 수 없는 경우, 라이브러리에 포함된 PDF나 파일 목록에서 해당 음원 또는 에디션의 제작사 표기를 추가로 확인합니다.

문서로 보완한 제조업체 정보는 라이브러리를 우클릭해 별도로 되돌릴 수 있습니다.

### 신규 기능 · 제조업체 정보 확인 및 수정

- 샘플 목록의 **제조업체** 칸에 마우스를 올리면 파일에 직접 기록된 이름인지, 다른 정보로 판단한 이름인지 확인할 수 있습니다.
- 샘플 하나를 우클릭해 **제조업체 수정**을 선택하거나, Library에서 **폴더 제조업체 설정**으로 제조업체가 빠진 샘플을 한 번에 분류할 수 있습니다. 여러 폴더 규칙이 겹치면 샘플과 가장 가까운 폴더의 설정이 우선합니다.
- **제조업체 참조 자료**에서 TSV 파일이나 SQLite 사본을 불러와 파일 경로가 일치하는 공란만 채울 수 있습니다. 적용 전에 변경 내용을 미리 보고, 나중에 참조를 끄거나 가져오기를 취소할 수 있습니다.

### 라이브러리 스캔 속도 개선

- 기존에는 파일을 모두 읽은 후에 저장 작업이 몰려 대규모 라이브러리에서 진행률이 99%에 오래 머물렀습니다. 이제 **오디오 메타데이터를 읽는 동안 앞서 읽은 샘플을 묶어서 저장**합니다. 마지막 파일을 읽을 때쯤에는 대부분의 저장 작업도 끝납니다.
- 같은 커버 이미지를 사용하는 샘플은 한 번 만든 썸네일을 재사용합니다. BOOM Library 일부 팩을 대상으로 별도 테스트한 결과, **스캔 시간이 약 84~90% 단축**됐습니다.

### 샘플 검색 및 반응 속도 개선

- 대규모 라이브러리에서 검색어를 입력하거나 필터를 적용할 때 발생하던 지연을 줄였습니다.
- **샘플을 선택하면 선택한 행을 먼저 강조 표시**하고 상세 정보를 갱신합니다.
- 여러 샘플을 연속으로 선택할 때 불필요한 메타데이터 조회를 줄였습니다.
- 검색 결과가 바뀌면 기존에 선택한 샘플의 위치를 더 효율적으로 찾아 선택 상태를 복원합니다.

### 신규 기능 · REAPER에서 VibeFinder 샘플 가져오기

이제 REAPER에서 작업하다가 VibeFinder로 창을 전환하지 않고도 선택해 둔 샘플을 가져올 수 있습니다. REAPER에서 대상 트랙을 선택하고 원하는 위치에 편집 커서를 놓은 뒤, 지정한 단축키를 누르세요. VibeFinder에서도 기존처럼 **F4**로 전송할 수 있습니다.

- **샘플 한 개** — 파형에서 구간을 선택했다면 해당 구간만, 선택한 구간이 없다면 파일 전체를 가져옵니다.
- **샘플 여러 개** — 기존에는 여러 샘플을 선택해도 한 개만 전송됐습니다. 이제 선택한 샘플을 목록 순서대로 모두 가져옵니다. 여러 개를 선택한 경우에는 파형에 선택 구간이 남아 있어도 각 파일 전체를 사용합니다.
- **REAPER 기본 창에서 배치 선택** — **Insert Multiple Media Items** 창에서 한 트랙에 순서대로 이어 붙이거나, 여러 트랙 또는 한 트랙의 고정 레인에 같은 시점부터 배치할 수 있습니다. 취소하면 전송이 종료되며, 삽입 후에는 실행 취소 한 번으로 전체를 되돌릴 수 있습니다.
- **여러 샘플 음원 처리** — 기본값은 원본 파일 전송입니다. 전송 설정에서 현재 FX 랙과 재생 속도를 적용해 각 샘플을 WAV로 렌더링한 뒤 전송할 수도 있습니다.
- **전송 대기 처리 개선** — REAPER를 켠 직후나 파형 미리듣기를 준비하는 동안 전송 키를 누르면 연결과 미리듣기 준비가 끝날 때까지 잠시 기다렸다가 전송합니다.

REAPER 설정에 따라 창이 뜨지 않고 저장된 방식으로 바로 배치될 수 있습니다. 대상 트랙과 편집 커서가 화면에 보이도록 해 주세요. 삽입 위치를 확인할 수 없을 때는 VibeFinder에서 배치 방법을 묻습니다.

**기존에 연동을 사용하셨던 분도 연결을 한 번 업데이트해 주세요.** REAPER 연동을 위해 라이브러리를 다시 스캔할 필요는 없습니다.

1. REAPER를 종료하고 VibeFinder의 **REAPER로 전송 ▾ → 전송 설정 / 연결**에서 **REAPER 자동 연결 설치 / 업데이트**를 누릅니다.
2. REAPER를 실행하면 Main 액션 목록에 **VibeFinder: Import selected sample or range**가 자동으로 등록됩니다.
3. 단축키가 비어 있다면 전송 설정의 **REAPER 단축키…**를 누르거나, REAPER의 **Actions → Show action list → Main**에서 위 액션을 검색해 **F4** 또는 원하는 키를 지정하세요. 연결을 업데이트해도 기존에 변경하거나 해제한 단축키 설정은 유지됩니다.

### 신규 기능 · 작업 자료 가져오기 및 내보내기

**환경설정 → Saved Data Manager**에서 원하는 항목만 선택해 `.vfcollections` 파일로 저장하고, 다른 컴퓨터나 작업 환경에서 불러올 수 있습니다.

- 태그와 하위 태그를 포함한 전체 계층 구조
- 태그에 연결된 샘플 정보
- 일반 폴더 및 그룹
- 즐겨찾기, 단축키, 컬러 프리셋

태그 구조만 공유할 수도 있습니다. 음원 파일 자체는 이전 파일에 포함되지 않습니다. **다른 컴퓨터에서 음원의 경로가 달라져도 등록된 파일의 내용이 일치하면 자동으로 다시 연결합니다.**

일부 샘플이 연결되지 않았다면 태그를 우클릭해 **연결된 샘플 찾기**를 선택하고 음원이 있는 폴더를 지정해 주세요. 같은 파일이 여러 개라면 사용할 복사본을 직접 선택할 수 있습니다.

### 안정성 개선

- Windows에서 경로가 긴 음원 파일의 판독 및 재생 호환성을 개선했습니다.
- 메타데이터를 정상적으로 읽었지만 제조업체 정보가 비어 있는 경우와 파일을 끝까지 읽지 못한 경우를 구분해 표시합니다.
- 스캔 중단 및 재시도 처리를 개선했습니다. 오디오 메타데이터 스캔을 중지해도 **이미 저장된 샘플은 유지**되며, 남은 항목은 다시 스캔할 수 있습니다.

### 개인 라이브러리로 진행한 대규모 스캔 테스트

제가 사용 중인 라이브러리 사본으로 저장 방식 변경 전후를 비교했습니다. 같은 491,035개 파일을 대상으로, 마지막 파일을 읽은 뒤 얼마나 더 기다려야 하는지와 전체 스캔 시간을 따로 측정했습니다.

| 측정 항목 | 개선 전 | 개선 후 |
| --- | ---: | ---: |
| 스캔 대상 | 491,035개 | 491,035개 |
| 파일을 모두 읽기까지 | 2시간 21분 30초 | 2시간 27분 17초 |
| 99%에서 저장 완료까지 | 41분 3초 | **10.5초** |
| 전체 스캔 시간 | 3시간 2분 33초 | **2시간 27분 28초** |
| 정상 등록된 샘플 | 487,794개 | 487,794개 |
| 등록되지 않은 파일 | 3,241개 | 3,241개 |

저장을 병행하면서 마지막 파일까지 읽는 데 약 5분 48초가 더 걸렸습니다. 대신 **99%에서 기다리는 시간이 약 99.6% 줄어** 전체 스캔은 **약 35분 5초(19.2%)** 빨리 끝났습니다.

*개선 전에는 저장 작업이 한 번 중단돼, 파일을 읽은 시간과 재개한 저장 작업의 소요 시간을 합산했습니다. 각 시간은 개별 반올림한 값입니다. 실제 소요 시간은 저장 장치와 라이브러리 구성에 따라 달라질 수 있습니다.*
