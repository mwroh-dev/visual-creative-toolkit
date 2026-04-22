# audio-sync-splitter — 설계 규칙 (RULE)

## R1. 교차상관 계산은 반드시 Worker Thread에서 실행

FFT 크기는 `nextPowerOf2(needle + haystack - 1)`로 결정되는데, 30초 haystack + 5초 needle at 16kHz면 FFT 크기가 수백만 샘플에 달해 메인 스레드에서 실행 시 렌더러가 수 초간 블로킹된다. `correlationWorker.ts`를 별도 Worker Thread로 분리해 메인 스레드 블로킹 없이 계산한다.

## R2. 파형 추출과 교차상관 추출의 샘플레이트를 구분

- 파형 시각화 (`extract-waveform`): 8kHz 사용 — 파형 렌더링은 정밀도보다 속도가 중요
- 교차상관 계산 (`extract-pcm-snippet`, `sync:find-offset` 내부): 16kHz 사용 — 오프셋 정밀도는 sub-100ms 수준 유지 필요

두 값을 혼용하면 파형 표시는 빠르지만 오프셋 정확도가 떨어지거나, 반대로 시각화 로딩이 느려진다.

## R3. FFT 크기는 반드시 2의 거듭제곱

fft.js 라이브러리는 2의 거듭제곱 크기만 지원한다. `nextPowerOf2(needle.length + haystack.length - 1)`로 계산된 크기를 사용한다. 계산 전 두 배열을 해당 크기로 zero-padding해야 circular correlation이 아닌 linear correlation을 얻는다.

## R4. 교차상관 피크 탐색 범위는 haystack.length로 제한

IFFT 결과 배열의 길이는 `fftSize`이지만, 유효한 correlation 값은 `haystack.length` 범위까지만 의미 있다. 그 이후 인덱스의 값은 circular artifact이므로 탐색 시 반드시 `i < haystack.length`로 제한한다.

## R5. 파일 분할은 순차 실행 (병렬 금지)

`splitFile`에서 구간별 FFmpeg 프로세스를 병렬 실행하면 동일 입력 파일에 여러 spawn이 동시에 생겨 I/O 경쟁이 발생하고, 낮은 사양 환경에서 프로세스가 죽는 경우가 있다. 구간 수가 적은 특성상 순차 실행의 총 시간 차이는 크지 않다.

## R6. 파일 B의 마커 타임스탬프는 오프셋을 더한 값으로 계산

사용자가 파형 위에 배치한 마커는 File A 타임라인 기준이다. File B 분할 명령을 생성할 때는 각 마커의 `timeSec`에 `offsetSec`를 더한 값을 사용한다. 오프셋을 빠뜨리면 File A와 File B의 분할 지점이 어긋난다.

```
fileB_splitPoint = markerTimeSec + offsetSec
```

## R7. trim은 -c copy로 무손실 처리

`trimFile`과 `splitFile` 모두 `-c copy` 옵션을 사용해 스트림을 재인코딩 없이 복사한다. 이 때문에 분할 지점이 정확한 프레임이 아닌 키프레임 경계에서 잘릴 수 있다. 프레임 단위 정밀도가 필요한 경우에는 `-c copy`를 제거하고 인코딩 옵션을 지정해야 한다.

## R8. FFmpeg 경로 우선순위 — 번들 > 시스템

`@ffmpeg-installer/ffmpeg` 패키지의 번들 바이너리를 우선 사용하고, 패키지 로드 실패 시 시스템 PATH의 `ffmpeg`로 fallback한다. ffprobe는 `@ffmpeg-installer` 경로의 같은 디렉토리를 먼저 탐색하고, 없으면 시스템 `ffprobe`로 fallback한다. 두 단계 fallback을 모두 유지해야 개발 환경(시스템 ffmpeg)과 배포 환경(번들) 모두 동작한다.

## R9. 진행 상황은 IPC push 이벤트로 전달

trim/split은 동기 블로킹이 아니라 FFmpeg stderr에서 `time=` 패턴을 파싱해 퍼센트를 계산하고 `progress:update` 이벤트를 push한다. 렌더러는 이 이벤트를 `on`으로 구독하며, 구독 해제 타이밍(컴포넌트 unmount)을 반드시 관리해야 메모리 누수를 방지할 수 있다.

## R10. confidence 0.3 미만은 사용자에게 경고

교차상관 신뢰도가 낮은 경우(경험치 기준 0.3 미만) 오프셋 결과가 잘못됐을 가능성이 높다. UI에서 신뢰도 값을 색으로 구분해 표시하고, 낮은 신뢰도일 때는 수동 마커 배치를 권장하는 메시지를 노출한다. 오프셋 자동 적용을 강제하지 않는다.

## R11. FFprobe 파싱 실패 시 전체를 reject

`ffprobe` 서비스는 파싱 실패 시 `null`이나 부분 결과를 반환하지 않고 reject한다. 파일 메타데이터가 불완전한 상태로 진행하면 잘못된 분할이 발생할 수 있기 때문이다. 호출하는 쪽에서 try/catch로 처리해 UI에 에러를 표시한다.
