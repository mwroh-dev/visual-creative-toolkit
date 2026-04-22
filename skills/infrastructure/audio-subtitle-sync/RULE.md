# audio-subtitle-sync — 설계 규칙 (RULE)

## R1. task_language는 반드시 명시할 것

Aeneas는 eSpeak TTS로 스크립트를 내부 합성한 뒤, 실제 MP3와 DTW 정렬을 수행한다. `task_language`가 실제 언어와 다르면 eSpeak가 다른 발음 체계로 합성하기 때문에 정렬 품질이 크게 저하된다. 기본값은 `'eng'`이지만, 대상 콘텐츠 언어에 맞는 코드(예: `'kor'`)를 명시해야 한다. 언어 코드는 ISO 639-3 형식을 따른다.

## R2. SRT 병합 시 누적 시간 오프셋을 반드시 적용할 것

Phase 3에서 여러 MP3를 하나로 합칠 때, 각 파일의 자막 타임스탬프는 해당 파일만 재생했을 때 기준으로 `00:00:00,000`부터 시작한다. 병합 SRT를 만들 때 앞선 파일들의 `duration` 합계를 오프셋으로 누적 더해야 한다. 이 단계를 빠뜨리면 병합 오디오의 뒷부분 자막이 잘못된 시각에 표시된다.

**누적 방식**: 정렬된 순서로 파일을 순회하며, 현재 파일 처리 후 `cumulativeTime += mp3.duration`으로 갱신. 인덱스는 전체를 합친 뒤 `subtitleCounter` 하나로 1부터 재부여.

## R3. 파일 정렬 순서는 일관되게 파일명 알파벳 오름차순

파일 목록 추가, SRT 생성 순서, MP3 병합 순서, SRT 병합 순서 모두 파일명 기준 알파벳 오름차순(`localeCompare`)으로 처리한다. 어느 한 단계에서 순서가 달라지면 오디오와 자막이 어긋난다.

## R4. 다이얼로그 취소 반환값 타입 일관성

- `selectFolder()`: 취소 시 `null` 반환 (파일 하나를 기대하는 경우)
- `selectFiles()`: 취소 시 빈 배열 `[]` 반환 (다중 파일을 기대하는 경우)

호출하는 쪽에서 `null` 체크와 길이 체크를 각각 다르게 처리해야 하므로, 두 핸들러의 반환 타입을 혼동하지 않을 것.

## R5. ffprobe 파싱 실패 시 0을 반환하고 throw하지 않는다

`getAudioDuration`은 MP3 파일 접근 불가, ffprobe 미설치, stdout 파싱 실패 등의 상황에서 예외를 throw하지 않고 `0`을 반환한다. 호출하는 쪽에서 `0`을 "길이 미확인"으로 처리하면 되고, 이 상태에서도 앱이 crash하지 않아야 한다.

## R6. Aeneas/FFmpeg 실패는 `{ success: false, error }` 패턴으로 반환

`generateSRT`와 `mergeMP3`는 프로세스 실패 시 throw하지 않고 `{ success: false, error: String(error) }` 객체를 반환한다. 이를 통해 렌더러 쪽에서 에러 메시지를 UI에 표시할 수 있다. 반면, FS 핸들러(`copyFile`, `writeFile`, `createProjectStructure` 등)는 실패 시 throw하여 호출 스택 위에서 catch 처리한다.

## R7. 오디오 파일은 base64 경유로 렌더러에 전달

Electron의 `contextIsolation: true` + `nodeIntegration: false` 보안 설정 때문에 렌더러는 `file://` 프로토콜로 로컬 파일에 직접 접근하기 어렵다. 그 대신 main 프로세스에서 파일을 Buffer로 읽어 base64 문자열로 변환, IPC로 전달하면 렌더러가 이를 Blob URL로 변환해 Howler.js에 공급한다. 파일이 교체될 때마다 이전 Blob URL을 `URL.revokeObjectURL`로 해제해 메모리 누수를 방지한다.

## R8. 오디오 seek는 0~duration 범위로 clamp

`seek(time)` 호출 시 `Math.max(0, Math.min(time, duration))`으로 강제 범위 제한. 범위를 벗어난 seek 요청은 Howler.js가 예상치 못한 동작을 할 수 있으므로 항상 clamp 후 전달한다.

## R9. 자막 저장 전 반드시 reindex

Phase 2(reviewed_srts 저장)와 Phase 4(final.srt 저장) 모두 `reindexSubtitles`를 거쳐 인덱스를 1부터 재부여한 뒤 직렬화한다. 사용자가 자막 항목을 추가/삭제/재정렬하면 인덱스가 불연속해지는 경우가 생기므로 저장 시점에서 반드시 정리한다.

## R10. 프로젝트 상태는 phase 전환마다 project.json에 저장

`saveProjectData`는 `mp3Files`, `currentPhase`, `currentReviewIndex`를 포함한 전체 상태를 JSON으로 `projectPath/project.json`에 기록한다. Phase 전환 직후, 리뷰 단계 진행 후 등 상태 변경이 있을 때마다 호출한다. 앱 재시작 시 이 파일을 읽어 이어서 작업하는 복구 흐름을 구현할 수 있다. (현재 버전은 자동 복구 미구현 — 추후 Phase 1에서 "기존 프로젝트 열기" 기능 추가 가능)

## R11. SRT 블록 파싱 시 불완전한 블록은 조용히 스킵

SRT 파서는 블록이 3줄 미만이거나, 첫 줄이 숫자가 아니거나, 두 번째 줄의 타임코드 형식이 맞지 않으면 해당 블록을 에러 없이 건너뛴다. Aeneas나 사용자가 생성한 SRT에 빈 줄이 섞이거나 BOM이 포함된 경우를 허용하기 위함이다.

## R12. concat_list.txt는 임시 파일로 처리

FFmpeg concat 실행을 위해 생성하는 `concat_list.txt`는 병합 완료 후 반드시 삭제한다. 실패 케이스(FFmpeg 에러)에서는 삭제가 보장되지 않을 수 있으므로, 재시도 시 덮어쓰기(`-y` 플래그)로 처리한다.
