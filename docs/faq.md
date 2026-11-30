# FAQ

버전 0.1.0 기준. 설치는 [README](../README.md), 사용 흐름은 [사용 예제](tutorial.md), 함수와 명령은 [정의 문서](reference.md)에 있다.

질문마다 **원인**과 **해결**을 적는다.

- [설치](#설치)
- [수집기 (Unity)](#수집기-unity)
- [분석 도구 (ptel)](#분석-도구-ptel)
- [협동 게임](#협동-게임)
- [Metabase](#metabase)
- [알려진 제약](#알려진-제약)

## 설치

### pip 설치가 `requires a different Python` 으로 실패한다
- 원인: 설치된 Python 이 3.9 보다 낮다.
- 해결: [python.org](https://www.python.org/downloads/) 에서 3.9 이상(권장 3.12)을 설치하고,
  `py -3.12 -m pip install git+https://github.com/qssxc/game-telemetry@v0.1.0` 처럼 그 버전으로 설치한다.

### Unity 설치 주소를 터미널에 넣었더니 "명령을 찾을 수 없다" 고 나온다
- 원인: `https://github.com/qssxc/game-telemetry.git?path=unity#v0.1.0` 은 명령이 아니라 Unity 에 넣는 주소다.
- 해결: Unity 에서 **Window → Package Manager → + → Add package from git URL…** 에 붙여 넣는다.

### Unity 가 git 패키지를 받지 못한다
- 원인: PC 에 git 이 없거나 PATH 에 없다.
- 해결: git 을 설치하고 Unity 를 다시 시작한다.

### `ptel` 명령을 찾을 수 없다
- 원인: pip 가 설치한 Python 의 `Scripts`(또는 `bin`) 폴더가 PATH 에 없다.
- 해결: `python -m playtest_telemetry` 로 같은 명령을 쓴다. 예: `python -m playtest_telemetry run logs --game mygame`.

### Unity 에서 같은 이름의 스크립트가 두 개라는 컴파일 오류가 난다
- 원인: 예전에 `Assets/` 에 복사해 둔 SDK 와 패키지가 함께 있다.
- 해결: `Assets/` 쪽 SDK 폴더를 지운다.

## 수집기 (Unity)

### 로그 파일이 생기지 않는다
- 원인 1: `ConsentGiven` 이 `false` 다(기본값). 콘솔에 "수집 동의가 없어 기록하지 않습니다" 가 한 번 뜬다.
- 원인 2: `BeginSession` 을 부르지 않았다.
- 원인 3: 세션을 연 뒤에 동의를 켰다. 동의는 세션을 열기 전에 정해져 있어야 한다.
- 확인: `Telemetry.IsRecording` 이 `true` 인지 본다. `VerboseLog = true` 면 출력 경로와 파일 이름이 콘솔에 나온다.

### 로그 파일이 어디 있는지 모르겠다
- 기본 위치: `Application.persistentDataPath/telemetry`. Windows 는 `%USERPROFILE%\AppData\LocalLow\<회사명>\<게임명>\telemetry\`.
- 코드에서: `Telemetry.OutputPath`(폴더), `Telemetry.GetLogFiles()`(파일 목록), `Telemetry.CurrentLogFile`(기록 중인 파일).

### "같은 세션·플레이어의 로그 파일이 이미 있어 이어 씁니다" 경고가 뜬다
- 원인: 같은 세션 식별자로 다시 시작했다.
- 재접속이면 정상이다. 순번과 경과 시간도 이어진다.
- 새 판인데 뜨면 세션 식별자가 판마다 달라지지 않는 것이다. 방 번호 뒤에 날짜와 시각을 붙인다.

### 파일 끝에 `session_ended` 가 없다
- 원인: 게임이 강제 종료됐거나, 모바일에서 백그라운드 상태로 종료됐거나, WebGL 탭이 닫혔다.
- 영향: 분석은 그대로 된다. `sessions.duration_ms` 만 비어 있다.

### 기록 호출이 게임을 느리게 하지 않는가
- 기록 호출은 사건을 큐에 넣고 바로 돌아온다. 파일에 쓰는 일은 별도 스레드가 한다.
- 매 프레임 기록하는 값은 `EventTier.Sampled` 로 둔다. 큐가 차면 버려져 메모리가 늘지 않는다.

### `Telemetry` 가 네임스페이스로 인식되어 컴파일 오류가 난다
- 원인: 자기 코드가 `Playtest` 로 시작하는 네임스페이스 안에 있다.
- 해결: `Playtest.Telemetry.Telemetry.Record(...)` 처럼 전체 이름으로 부르거나, `using PT = Playtest.Telemetry.Telemetry;` 로 별칭을 둔다.

### WebGL 에서 로그를 어떻게 받는가
- 세션이 끝날 때 받기: `DownloadOnSessionEnd = true`.
- 원하는 때 받기: `Telemetry.ExportLog(Telemetry.CurrentLogFile)`.

### 파라미터 값이 숫자가 아니라 글자로 기록된다
- 원인: 열거형, `Vector3` 같은 형식은 문자열로 바뀐다. 개발 빌드에서는 경고가 한 번 뜬다.
- 해결: 숫자가 필요하면 `(int)myEnum`, `pos.x` 처럼 숫자로 바꿔 넘긴다.

## 분석 도구 (ptel)

### "어느 게임인지 지정하라" 에서 멈춘다
- 원인: `--game <폴더>` 가 빠졌다.
- 해결: `--game` 을 붙인다. 게임 폴더가 없으면 `ptel init <폴더>` 로 만든다.

### 지표에 "※ 해당 이벤트가 로그에 없다" 가 나온다
- 원인: `game.yaml` 의 `event` 이름이 로그의 사건 이름과 다르다. 대소문자와 밑줄까지 같아야 한다.
- 확인: DB 에서 `SELECT DISTINCT name FROM events` 로 실제 이름을 본다.

### "모르는 키" 오류로 멈춘다
- 원인: `game.yaml` 에 오타가 있다.
- 해결: 메시지가 비슷한 키를 알려준다(`'wehre' (혹시 'where'?)`). 그대로 고친다.

### "범위 지표라 … 수식에서 이름만으로 참조할 수 없다" 로 멈춘다
- 원인: 세션 범위 수식에서 파티 지표를 이름만으로 불렀다.
- 해결: `party.<이름>` 으로 부른다. 자세한 규칙은 [정의 문서의 formula](reference.md#formula).

### `[건너뜀] 이벤트 '...' — 뷰 이름으로 쓸 수 없다` 가 나온다
- 원인: 사건 이름에 점(`.`)이나 하이픈(`-`), 한글 같은 글자가 있다.
- 영향: 사건은 적재되고 지표에도 쓸 수 있다. `v_<이름>` 뷰만 만들어지지 않는다.
- 해결: 이름을 영문, 숫자, 밑줄로 바꾼다.

### 적재가 "두 파일에 있다" 또는 "섞여 있다" 로 멈춘다
- 원인: 한 참가자의 로그가 두 파일에 나뉘어 있거나, 한 파일에 여러 세션이 섞여 있다.
- 영향: 적재 전체를 멈추고 기존 데이터를 유지한다. 그대로 넣으면 앞 파일의 기록이 지워지기 때문이다.
- 해결: 나뉜 파일은 하나로 합친다. 파일 이름만 바뀐 것이면 `--reset` 으로 다시 적재한다.

### 지표 정의만 고쳤는데 전부 다시 적재해야 하는가
- 아니다. `ptel run --game mygame --skip-load` 가 병합, 뷰, 지표만 다시 돌린다.

### 로그 폴더에서 뺀 파일의 기록이 DB 에 남아 있다
- 원인: `--reset` 없이 돌리면 기존 기록에 더한다.
- 해결: `ptel run <로그폴더> --game mygame --reset`.

## 협동 게임

### 협동 세션의 합계가 두 배로 나온다
- 원인: 병합 규칙이 없거나, 그 사건이 규칙에서 빠졌다.
- 확인: `ptel run` 출력의 `[경고]`, `ptel check` 의 `? 규칙 없음` 판정.
- 해결: `game.yaml` 의 `merge:` 에 그 사건의 규칙을 적는다([정의 문서 4.3](reference.md#43-merge-협동-세션-병합)).

### 한 플레이어의 값이 통째로 빠진다
- 원인: 개인 자원(경험치 등)이 공유 자원으로 판정됐다.
- 해결: `shared_state` 규칙에 `only` 를 더해 공유 자원만 지정한다. 예: `only: { resource_id: [gold] }`.

### 두 사람의 `t_ms` 가 몇백 ms 씩 어긋난다
- 원인: `clock_pairs` 가 없어 두 PC 의 시계 차이를 재지 못하고 PC 시계를 그대로 믿었다.
- 확인: `clock_alignment` 테이블의 `method` 가 `PC 시계` 면 재지 못한 것이다.
- 해결: 서로를 관측하는 사건 쌍을 `clock_pairs` 에 적는다([정의 문서 4.3](reference.md#43-merge-협동-세션-병합)).

## Metabase

### `ptel push` 가 "Metabase 에 등록돼 있지 않다" 고 한다
- 원인: Metabase 에 DB 를 등록하지 않았거나, 등록한 파일 이름이 `--db` 와 다르다.
- 해결: 관리자 설정 → 데이터베이스에서 `playtest.sqlite` 를 SQLite 로 추가한다. 파일 이름이 같아야 한다.

### Metabase 가 옛 데이터를 보여준다
- 원인: DB 파일을 지우고 새로 만들었다. Metabase 는 열어 둔 옛 파일을 계속 본다.
- 해결: 파일을 지우지 말고 `ptel run --reset` 을 쓴다(파일은 두고 내용만 바꾼다).
- 새 테이블이나 뷰가 안 보이면 Metabase 에서 데이터베이스 동기화를 돌린다.

### PowerShell 에서 환경변수를 어떻게 설정하는가
- `$env:METABASE_URL = "http://localhost:3000"` 처럼 쓴다.
- 그 창에서만 유효하다. 창을 새로 열면 다시 설정한다.

## 알려진 제약

- **로그 전송 기능이 없다.** 파일을 직접 모은다.
- **모바일 공유 화면이 없다.** 파일 경로(`GetLogFiles()`)만 준다. 공유는 게임의 기능을 쓴다.
- **플레이어 추적은 세션 안에서만.** 여러 세션에 걸쳐 같은 사람을 추적하려면 게임이 고정된 값을 `playerId` 로 넘긴다.
- **시계 차이.** `clock_pairs` 가 없으면 두 PC 의 시계 차이만큼 `t_ms` 가 어긋난 채로 남는다.
- **행 단위 계산.** 같은 사건의 두 파라미터를 나누는 지표(`hp / max_hp`)는 정의할 수 없다. 게임에서 계산해 넘기거나 `views.sql` 에 쓴다.
- **메인 스레드.** 기록 함수는 메인 스레드에서만 지원한다.
- **WebGL 탭 닫기.** 탭을 닫을 때 마지막 주기의 기록과 `session_ended` 가 빠질 수 있다.
