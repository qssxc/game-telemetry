# 함수·명령 정의

버전 0.1.0 기준. 설치는 [README](../README.md)에, 사용 흐름은 [사용 예제](tutorial.md)에, 문제 해결은 [FAQ](faq.md)에 있다.

이 문서는 항목마다 **선언 → 하는 일 → 인자 → 반환 → 동작 규칙** 순서로 적는다.

- [1. 수집기 API (C#)](#1-수집기-api-c)
  - [1.1 Telemetry 멤버 목록](#11-telemetry-멤버-목록) · [1.2 세션](#12-세션) · [1.3 기록](#13-기록) ·
    [1.4 파일 쓰기와 로그 꺼내기](#14-파일-쓰기와-로그-꺼내기) · [1.5 상태 속성](#15-상태-속성) ·
    [1.6 플랫폼별 차이](#16-플랫폼별-차이) · [1.7 TelemetryConfig](#17-telemetryconfig) · [1.8 열거형](#18-열거형)
- [2. 로그 파일 형식](#2-로그-파일-형식)
- [3. ptel 명령](#3-ptel-명령)
- [4. 정의 파일 (game.yaml)](#4-정의-파일-gameyaml)
- [5. 결과 DB](#5-결과-db)
- [6. Metabase](#6-metabase)

---

## 1. 수집기 API (C#)

네임스페이스 `Playtest.Telemetry`, 어셈블리 `Playtest.Telemetry`. 모든 기능은 정적 클래스
`Telemetry` 로 쓴다.

공통 규칙:

- 기록 함수는 사건을 메모리의 **큐**에 넣고 바로 돌아온다. 파일에 쓰는 일은 별도의 쓰기
  스레드가 `FlushIntervalSec` 마다 한꺼번에 한다. 그래서 기록 호출이 게임 프레임을 막지 않는다.
- 어떤 함수도 예외를 던지지 않는다. 실패하면 콘솔에 `[Telemetry]` 로 시작하는 경고를 남긴다.
- 기록 함수는 메인 스레드에서 부른다. 다른 스레드에서 부르면 개발 빌드에서 경고한다.
- `Init` 전이거나, 세션이 없거나, `Enabled` · `ConsentGiven` 이 `false` 면 기록 함수는 아무 일도 하지 않는다.

### 1.1 Telemetry 멤버 목록

| 멤버 | 종류 | 하는 일 |
|---|---|---|
| [`Init`](#telemetryinit) | 함수 | 설정을 적용한다. 게임 시작 시 한 번 |
| [`BeginSession`](#telemetrybeginsession) | 함수 | 세션을 연다(혼자 하는 게임, 협동 세션의 호스트) |
| [`JoinSession`](#telemetryjoinsession) | 함수 | 다른 사람이 연 협동 세션에 참가한다 |
| [`EndSession`](#telemetryendsession) | 함수 | 세션을 끝내고 로그 파일을 닫는다 |
| [`Shutdown`](#telemetryshutdown) | 함수 | 세션을 끝내고 초기화 상태를 푼다. 앱 종료 시 자동 |
| [`Record`](#telemetryrecord) | 함수 (오버로드 4개) | 사건 하나를 기록한다 |
| [`Resource`](#telemetryresource) | 함수 | 재화 같은 값의 변동을 기록한다 |
| [`Flush`](#telemetryflush) | 함수 | 큐를 지금 파일에 쓰도록 깨운다. 기다리지 않는다 |
| [`FlushNow`](#telemetryflushnow) | 함수 | 큐가 파일에 들어갈 때까지 기다린다 |
| [`Tick`](#telemetrytick) | 함수 | 스레드 없는 방식에서 파일 쓰기를 진행한다. Unity 에서는 자동 |
| [`GetLogFiles`](#telemetrygetlogfiles) | 함수 | 출력 폴더의 로그 파일 목록을 돌려준다 |
| [`ExportLog`](#telemetryexportlog) | 함수 | WebGL 에서 로그 파일을 브라우저 다운로드로 내보낸다 |
| [`IsRecording`](#15-상태-속성) 외 4개 | 속성 | 현재 상태를 읽는다 |

### 1.2 세션

#### `Telemetry.Init`

```csharp
public static void Init(TelemetryConfig config)
```

설정을 적용하고 기록할 준비를 한다. 파일은 만들지 않는다.

| 인자 | 형식 | 설명 |
|---|---|---|
| `config` | [`TelemetryConfig`](#17-telemetryconfig) | 설정. `null` 이면 기본값 |

**반환** 없음.

**동작 규칙**
- 두 번째 호출부터는 무시하고 경고한다.
- `config.OutputPath` 가 비어 있으면 `Application.persistentDataPath/telemetry` 를 쓴다.

#### `Telemetry.BeginSession`

```csharp
public static string BeginSession(SessionMode mode, string sessionId = null, string playerId = null)
```

새 세션을 열고 그 세션의 로그 파일에 기록을 시작한다. 혼자 하는 게임이나 협동 세션의 호스트가 부른다.

| 인자 | 형식 | 설명 |
|---|---|---|
| `mode` | [`SessionMode`](#sessionmode) | `Solo` 또는 `Coop` |
| `sessionId` | `string` | 세션 식별자. 생략하면 새 GUID 를 만든다. 판마다 달라야 한다 |
| `playerId` | `string` | 이 기기의 플레이어 식별자. 생략하면 아래 규칙으로 정한다 |

**반환** 세션 식별자. 협동 세션이면 이 값을 네트워크로 참가자에게 보낸다. `Init` 전이면 `null`.

**동작 규칙**
- 이미 열린 세션이 있으면 그 세션을 끝낸 뒤 시작한다.
- `session_started` 사건을 자동으로 기록한다([2.3](#23-세션-사건)).
- `Enabled` 나 `ConsentGiven` 이 `false` 여도 세션 식별자는 돌려준다. 동의한 참가자에게 보낼 값이
  필요하기 때문이다. 이때 파일은 만들지 않는다.
- `playerId` 를 생략하면 `TelemetryConfig.PlayerId` → 기기에 저장된 값 → 새로 만든 12자리 값 순서로 정한다.
  새 값을 기기에 저장하는 것은 수집 동의가 있을 때만이다.
- 같은 세션·플레이어의 로그 파일이 이미 있으면 그 뒤에 이어 쓰고 경고한다(재접속). 순번 `seq` 와
  경과 시간 `t_ms` 도 앞 기록에서 이어진다.

#### `Telemetry.JoinSession`

```csharp
public static void JoinSession(string sessionId, string playerId, long hostOffsetMs)
```

다른 참가자가 연 협동 세션에 참가해 기록을 시작한다.

| 인자 | 형식 | 설명 |
|---|---|---|
| `sessionId` | `string` | 호스트에게 받은 세션 식별자. 비어 있으면 참가하지 않는다 |
| `playerId` | `string` | 이 기기의 플레이어 식별자. `null` 이면 `BeginSession` 과 같은 규칙 |
| `hostOffsetMs` | `long` | 호스트와의 시계 차이(ms). 모르면 `0` |

**반환** 없음.

**동작 규칙**
- 모드는 `Coop`, `is_host` 는 `false` 로 기록된다.
- `hostOffsetMs` 는 `session_started` 의 `clock_offset_ms` 로 기록만 된다. 시간 정렬은 분석 도구가
  로그로 따로 한다([4.3](#43-merge-협동-세션-병합)).
- 나머지는 `BeginSession` 과 같다.

#### `Telemetry.EndSession`

```csharp
public static void EndSession()
```

세션을 끝낸다. 큐에 남은 사건을 파일에 쓰고 파일을 닫는다.

**반환** 없음.

**동작 규칙**
- `session_ended` 사건(`duration_ms`, `dropped_count`)을 자동으로 기록한다.
- 쓰기가 끝날 때까지 최대 3초 기다린다. 넘기면 기다리기를 그만두고, 남은 쓰기는 뒤에서 마저 한다.
- WebGL 에서 `DownloadOnSessionEnd` 가 `true` 면 파일을 브라우저 다운로드로 내보낸다.
- 열린 세션이 없으면 아무 일도 하지 않는다.

#### `Telemetry.Shutdown`

```csharp
public static void Shutdown()
```

`EndSession` 을 부르고 초기화 상태를 푼다. Unity 에서는 앱이 끝날 때(`Application.quitting`) 자동으로 불린다.

**반환** 없음.

### 1.3 기록

#### `Telemetry.Record`

```csharp
public static void Record(string eventName, params (string, object)[] parameters)
public static void Record(string eventName, string tag, params (string, object)[] parameters)
public static void Record(string eventName, EventTier tier, params (string, object)[] parameters)
public static void Record(string eventName, string tag, EventTier tier, params (string, object)[] parameters)
```

사건 하나를 기록한다. 네 오버로드는 태그와 등급을 줄지에 따라 갈린다.

| 인자 | 형식 | 설명 |
|---|---|---|
| `eventName` | `string` | 사건 이름. 비어 있으면 기록하지 않는다 |
| `tag` | `string` | 분류 태그(`"combat"` 등). 생략하거나 비우면 기록에서 빠진다 |
| `tier` | [`EventTier`](#eventtier) | 등급. 생략하면 `Critical` |
| `parameters` | `(string, object)[]` | `("이름", 값)` 쌍들. 없어도 된다 |

**반환** 없음.

**값의 형식**

| C# 형식 | 기록되는 모양 |
|---|---|
| `int` `long` `short` `byte` `sbyte` `ushort` `uint` `ulong` `float` `double` `decimal` | JSON 숫자. `NaN`·무한대는 `null` |
| `bool` | `true` / `false` |
| `string` | 글자 |
| `null` | `null` |
| 그 외(열거형, `Vector3` 등) | 문자열로 바꿔 기록. 개발 빌드에서 이름마다 한 번 경고 |

**동작 규칙**
- 이름이 빈 파라미터는 빠진다.
- 사건 이름과 파라미터 이름은 영문, 숫자, 밑줄(`_`)만 쓰고 숫자로 시작하지 않는다. 다른 글자가
  있어도 기록은 되지만 분석 도구가 그 사건의 이벤트 뷰(`v_<이름>`)나 칼럼을 만들지 못한다.
- `Record("x", "combat")` 의 두 번째 인자는 태그다. 파라미터는 반드시 `("이름", 값)` 모양으로 넘긴다.
  파라미터 없이 문자열 하나만 넘기면 개발 빌드에서 경고한다.

```csharp
Telemetry.Record("item_purchased", ("item_id", 19), ("price", 250));
Telemetry.Record("boss_phase_changed", "combat", ("boss_id", "flame_golem"), ("phase", 2));
Telemetry.Record("player_position", EventTier.Sampled, ("x", pos.x), ("z", pos.z));
```

#### `Telemetry.Resource`

```csharp
public static void Resource(string resourceId, int delta, string reason, int? balance = null)
```

재화처럼 늘고 주는 값의 **변동**을 `resource_changed` 사건으로 기록한다. 보유량이 아니라 변동량과
그 이유를 남긴다. 이유가 있어야 "상점에서 쓴 골드" 와 "전투에서 얻은 골드" 를 나눠 볼 수 있다.

| 인자 | 형식 | 기록되는 파라미터 | 설명 |
|---|---|---|---|
| `resourceId` | `string` | `resource_id` | 어떤 값인지. `"gold"`, `"exp"` 등 |
| `delta` | `int` | `delta` | 변동량. 늘면 양수, 줄면 음수 |
| `reason` | `string` | `reason` | 변동의 이유. `"shop_purchase"`, `"quest_reward"` 등. 비우면 경고한다 |
| `balance` | `int?` | `balance` | 변동 뒤의 보유량. 생략하면 기록하지 않는다 |

**반환** 없음.

**동작 규칙**
- 등급은 `Critical`, 태그는 없다.
- 협동 게임에서 파티가 공유하는 값이면 `balance` 에 서버나 호스트가 알려준 값을 넣는다. 모든 참가자의
  파일에서 같은 값이 되어, 분석 도구가 겹친 기록을 찾는 열쇠로 쓴다([4.3](#43-merge-협동-세션-병합)).
- 변동을 일으킨 참가자가 아니라 이유를 모르는 참가자는 `reason` 에 `"unknown"` 을 넣는다. 병합할 때
  이유를 아는 쪽의 기록이 남는다.

```csharp
Telemetry.Resource("gold", -250, "shop_purchase", balance: 1750);
```

### 1.4 파일 쓰기와 로그 꺼내기

#### `Telemetry.Flush`

```csharp
public static void Flush()
```

큐에 쌓인 사건을 지금 파일에 쓰도록 쓰기 스레드를 깨운다. 쓰기가 끝나기를 기다리지 않는다.

**반환** 없음.

#### `Telemetry.FlushNow`

```csharp
public static bool FlushNow(int timeoutMs = 500)
```

지금까지 기록한 사건이 파일에 들어갈 때까지 기다린다. 게임 스레드를 멈추므로 평소에는 `Flush` 를 쓴다.

| 인자 | 형식 | 설명 |
|---|---|---|
| `timeoutMs` | `int` | 최대로 기다릴 시간(ms). 기본 500 |

**반환** 다 들어갔으면 `true`, 시간 안에 못 끝냈으면 `false`. 기록 중이 아니면 `true`.

**동작 규칙** 앱이 백그라운드로 갈 때 모바일과 WebGL 에서는 자동으로 불린다. PC 에서는 `Flush` 가 불린다.

#### `Telemetry.Tick`

```csharp
public static void Tick()
```

스레드 없이 도는 방식(WebGL, `UseWorkerThread = false`)에서 주기가 찼으면 파일에 쓴다. Unity 에서는
수집기가 프레임마다 자동으로 부르므로 게임이 부를 필요가 없다. 스레드 방식에서는 아무 일도 하지 않는다.

**반환** 없음.

#### `Telemetry.GetLogFiles`

```csharp
public static string[] GetLogFiles()
```

출력 폴더에 있는 로그 파일(`*.ndjson`)의 경로. 최근에 쓴 파일이 앞에 온다. 게임이 "로그 보내기" 화면을
만들 때 쓴다.

**반환** 경로 배열. 폴더가 없거나 읽지 못하면 빈 배열.

#### `Telemetry.ExportLog`

```csharp
public static bool ExportLog(string path)
```

로그 파일을 기기 밖으로 내보낸다. WebGL 은 로그가 브라우저 안에만 있어 이것으로만 꺼낼 수 있다.

| 인자 | 형식 | 설명 |
|---|---|---|
| `path` | `string` | 내보낼 파일 경로. 기록 중인 파일이면 그때까지의 내용 |

**반환** WebGL 에서 내보냈으면 `true`. 다른 플랫폼에서는 아무 일도 하지 않고 `false` (파일이 이미 `path` 에 있다).

### 1.5 상태 속성

| 속성 | 형식 | 값 |
|---|---|---|
| `Telemetry.IsRecording` | `bool` | 지금 기록이 실제로 되는 상태인지 |
| `Telemetry.CurrentSessionId` | `string` | 현재 세션 식별자. 세션이 없으면 `null` |
| `Telemetry.DroppedCount` | `int` | 이번 세션에서 큐가 가득 차 버려진 `Sampled` 사건 수 |
| `Telemetry.OutputPath` | `string` | 로그 파일이 쌓이는 폴더. `Init` 전에는 `null` |
| `Telemetry.CurrentLogFile` | `string` | 기록 중인 파일의 경로. 기록 중이 아니면 `null` |

### 1.6 플랫폼별 차이

| 플랫폼 | 쓰는 방식 | 로그를 꺼내는 법 | 알아둘 점 |
|---|---|---|---|
| PC (Windows, macOS, Linux) | 쓰기 스레드 | 출력 폴더에서 복사한다 | 강제 종료하면 마지막 주기(기본 2초)의 기록을 잃을 수 있다 |
| Android, iOS | 쓰기 스레드 | USB 로 앱 저장소의 `telemetry` 폴더를 꺼내거나, 게임의 공유 기능에 `GetLogFiles()` 의 경로를 넘긴다 | 백그라운드에서 앱이 종료되면 `session_ended` 가 남지 않는다 |
| WebGL | 스레드 없음 | `ExportLog` 또는 `DownloadOnSessionEnd` | 탭을 닫으면 마지막 주기의 기록과 `session_ended` 가 빠질 수 있다 |

`session_ended` 가 없는 로그도 분석된다. 분석 도구는 그 세션의 길이만 비워 둔다.

### 1.7 TelemetryConfig

`Init` 에 넘기는 설정. 클래스의 필드를 채워 넘긴다.

| 필드 | 형식 | 기본값 | 설명 |
|---|---|---|---|
| `ConsentGiven` | `bool` | `false` | 수집 동의 여부. `false` 면 파일도, 기기에 저장하는 플레이어 식별자도 만들지 않는다. 세션을 열기 전에 정해져 있어야 한다 |
| `Enabled` | `bool` | `true` | `false` 면 모든 기록 함수가 아무 일도 하지 않는다 |
| `OutputPath` | `string` | `persistentDataPath/telemetry` | 로그 파일을 쓸 폴더 |
| `PlayerId` | `string` | 기기별로 자동 생성 | 플레이어 식별자 |
| `BuildVersion` | `string` | `"0.0.0"` | 빌드 식별자. 사건마다 `build_version` 으로 붙는다. `Application.version` 을 넣기를 권한다 |
| `FlushIntervalSec` | `float` | `2` | 큐를 파일에 쓰는 주기(초). 최소 0.1 |
| `QueueCapacity` | `int` | `4096` | 큐 용량(최소 64). `Sampled` 사건은 이 수 이상 쌓여 있으면 버려진다 |
| `VerboseLog` | `bool` | `false` | 출력 경로, 쓴 건수 같은 내부 동작을 콘솔에 출력한다 |
| `UseWorkerThread` | `bool` | `true` | `false` 면 스레드 없이 게임 스레드에서 주기마다 쓴다. WebGL 은 항상 이 방식이다 |
| `DownloadOnSessionEnd` | `bool` | `false` | WebGL 전용. 세션이 끝날 때 로그 파일을 브라우저 다운로드로 내보낸다 |

### 1.8 열거형

#### `EventTier`

사건의 등급. **큐가 가득 찼을 때** 그 사건을 어떻게 할지 정한다. 큐는 기록한 사건이 파일에 쓰이기 전까지
머무는 메모리 공간이다. 보통은 주기마다 비워지지만, 짧은 시간에 기록이 몰리거나 디스크가 느리면 찬다.

| 값 | 큐가 가득 차면 | 맞는 사건 |
|---|---|---|
| `Critical` (기본) | 큐를 늘려서라도 보존한다 | 구매, 전투 결과처럼 한 건 한 건이 의미 있는 사건 |
| `Sampled` | 버리고 `DroppedCount` 를 1 올린다 | 위치처럼 자주 생기고 통계로만 의미 있는 값 |

버려진 수는 세션이 끝날 때 `session_ended` 의 `dropped_count` 로 기록된다.

#### `SessionMode`

| 값 | 로그의 `mode` |
|---|---|
| `Solo` | `"solo"` |
| `Coop` | `"coop"` |

---

## 2. 로그 파일 형식

### 2.1 파일

- 참가자 한 명의 한 세션이 파일 하나다. 이름은 `session_<세션>_<플레이어>.ndjson`.
- 세션·플레이어 식별자에 영문, 숫자, `-`, `_` 가 아닌 글자가 있거나 64자를 넘으면, 파일 이름에서는 그 글자를
  `_` 로 바꾸고 원래 값의 해시 8자리를 붙인다(예: `보스방_1120` → `session_____1120-17b55fd9_p1.ndjson`).
  로그 안의 값은 원래 그대로다.
- 한 줄에 사건 하나가 JSON 으로 들어간다(NDJSON). 형식 버전은 1이다.

### 2.2 한 줄의 필드

```json
{"session_id":"room7_20261115093012","player_id":"p1","seq":12,"t_ms":48211,"t_raw_ms":48211,"wall_clock":"2026-11-15T00:30:48.211Z","name":"level_completed","tier":"critical","build_version":"1.2.0","params":{"level_id":3,"is_success":true,"elapsed_ms":48200}}
```

| 필드 | 형식 | 설명 |
|---|---|---|
| `session_id` | 글자 | 세션 식별자. 협동 세션은 참가자 전원이 같은 값 |
| `player_id` | 글자 | 플레이어 식별자 |
| `seq` | 정수 | 이 파일 안에서의 순번. 1부터 늘어난다 |
| `t_ms` | 정수 | 세션을 시작한 뒤 흐른 시간(ms). 시스템 시계가 아니라 단조 시계로 잰다 |
| `t_raw_ms` | 정수 | 보정 전 경과 시간. 로그 파일에서는 `t_ms` 와 같다 |
| `wall_clock` | 글자 | UTC 시각(`yyyy-MM-ddTHH:mm:ss.fffZ`) |
| `name` | 글자 | 사건 이름 |
| `tag` | 글자 | 분류 태그. 없으면 필드가 빠진다 |
| `tier` | 글자 | `critical` 또는 `sampled` |
| `build_version` | 글자 | 빌드 식별자 |
| `params` | 객체 | 파라미터. 없으면 필드가 빠진다 |

### 2.3 세션 사건

수집기가 자동으로 남긴다. 분석 도구는 여기서 세션 정보를 읽는다.

| 사건 | 파라미터 |
|---|---|
| `session_started` | `mode`(`solo`/`coop`), `is_host`, `clock_offset_ms`, `started_at`, `platform` |
| `session_ended` | `duration_ms`, `dropped_count` |

### 2.4 분석 도구가 받는 조건

수집기를 쓰지 않고 다른 방법으로 로그를 만들어도, 아래를 지키면 분석 도구가 읽는다.

- 줄마다 `session_id`, `player_id`, `seq` 가 있어야 한다. 없는 줄과 JSON 으로 읽히지 않는 줄은 건너뛰고 경고한다.
  비정상 종료로 마지막 줄이 잘려도 나머지는 적재된다.
- 한 파일에는 한 세션의 한 참가자만 있어야 한다. 한 참가자의 로그가 두 파일에 나뉘어 있거나 한 파일에
  여러 세션이 섞여 있으면 적재를 멈추고 기존 데이터를 유지한다.
- 세션 정보는 위 두 세션 사건에서 읽는다. 없으면 `sessions` 의 해당 칼럼이 빈다.

---

## 3. ptel 명령

모든 명령은 성공하면 종료 코드 0, 실패하면 1 을 돌려준다. `ptel <명령> --help` 로 옵션을 볼 수 있다.
`ptel` 이 PATH 에 없으면 `python -m playtest_telemetry <명령>` 으로 같다.

| 명령 | 하는 일 |
|---|---|
| [`ptel init`](#31-ptel-init) | 게임 폴더의 틀을 만든다 |
| [`ptel run`](#32-ptel-run) | 적재 → 병합 → 이벤트 뷰 생성 → 지표 계산 (→ Metabase) |
| [`ptel check`](#33-ptel-check) | 협동 세션이 병합 가능한 상태인지 보여준다 |
| [`ptel push`](#34-ptel-push) | Metabase 카드만 만들거나 갱신한다 |

### 3.1 ptel init

```
ptel init <폴더> [--force]
```

게임 폴더를 만들고 `game.yaml`, `views.sql`, `cards.py` 세 파일을 예시 내용으로 채운다.

| 인자 | 설명 |
|---|---|
| `<폴더>` | 만들 게임 폴더. 없으면 만든다 |
| `--force` | 같은 이름의 파일이 있어도 덮어쓴다. 없으면 하나라도 있을 때 멈춘다 |

| 만드는 파일 | 필수 | 내용 |
|---|---|---|
| `game.yaml` | 예 | 정의 파일([4](#4-정의-파일-gameyaml)). 주석에 `merge:` 섹션 예시가 있다 |
| `views.sql` | 아니오 | 손으로 쓰는 뷰([5.4](#54-손으로-쓰는-뷰-viewssql)). 필요 없으면 지운다 |
| `cards.py` | 아니오 | 손으로 쓰는 Metabase 카드([6.3](#63-손으로-쓰는-카드-cardspy)). 필요 없으면 지운다 |

### 3.2 ptel run

```
ptel run [<로그폴더>] (--game <폴더> | --yaml <파일>) [--db <파일>] [--reset] [--skip-load]
         [--push] [--collection <이름>] [-v]
```

네 단계를 차례로 돌린다. 한 단계가 실패하면 거기서 멈춘다. 각 단계는 그 자체로 원자적이라,
실패해도 그 단계 이전의 데이터가 그대로 남는다.

1. **적재** — `<로그폴더>` 의 `*.ndjson` 을 DB 에 넣고 기본 뷰와 게임 폴더의 `views.sql` 을 적용한다
2. **협동 세션 병합** — `merge:` 규칙으로 겹친 기록을 표시하고, 협동 세션의 시간을 맞춘다
3. **이벤트 뷰 생성** — 사건 이름마다 `v_<이름>` 뷰를 만든다
4. **지표 계산** — `game.yaml` 의 지표를 계산해 `metric_results` 에 쓴다
5. (`--push` 일 때) **Metabase 카드 반영**

| 인자 | 기본값 | 설명 |
|---|---|---|
| `<로그폴더>` | | 로그 파일이 있는 폴더. `--skip-load` 면 생략한다 |
| `--game <폴더>` | (필수) | 게임 폴더. `game.yaml` 과, 있으면 `views.sql` · `cards.py` 를 읽는다 |
| `--yaml <파일>` | | 게임 폴더 없이 정의 파일 하나로 돌릴 때. `--game` 대신 쓴다 |
| `--db <파일>` | `playtest.sqlite` | 결과 DB 파일 |
| `--reset` | | 기존 내용을 비우고 새로 적재한다. DB 파일은 지우지 않는다 |
| `--skip-load` | | 적재를 건너뛰고 뒷단계만 돌린다. 뷰는 다시 적용한다 |
| `--push` | | 끝난 뒤 Metabase 카드를 반영한다([6](#6-metabase)) |
| `--collection <이름>` | `플레이테스트 지표` | 카드를 담을 Metabase 컬렉션 |
| `-v`, `--verbose` | | 단계별 상세 출력을 모두 보여준다. 없으면 경고와 오류만 보인다 |

`--reset` 없이 돌리면 같은 세션·플레이어의 기록은 덮어쓰고 새 것은 더한다. 로그 폴더에서 파일을 뺐다면
`--reset` 으로 돌려야 DB 에서도 사라진다. 같은 참가자가 전과 다른 파일 이름으로 들어오면 멈춘다.

### 3.3 ptel check

```
ptel check (--game <폴더> | --yaml <파일>) [--db <파일>]
```

DB 의 2인 이상 세션을 하나씩 검사해 보여준다. `ptel run` 으로 적재한 뒤 돌린다.

| 인자 | 기본값 | 설명 |
|---|---|---|
| `--game <폴더>` / `--yaml <파일>` | | 게임 폴더 또는 정의 파일. `merge:` 섹션을 읽는다 |
| `--db <파일>` | `playtest.sqlite` | 검사할 DB |

출력은 세션마다 네 부분이다.

| 부분 | 내용 |
|---|---|
| [1] 세션 구성 | 참가자, 호스트가 정확히 한 명인지 |
| [2] 이벤트 분포 | 사건 이름마다 참가자별 건수와 판정 (아래) |
| [3] 파티 공유 상태 | 공유 상태 규칙에 걸린 사건이 합치면 몇 배가 되는지 |
| [4] 시계 차이 | `clock_pairs` 가 있으면 두 PC 의 시계 차이와 전달 지연 |

| 판정 | 뜻 |
|---|---|
| `? 규칙 없음 — 같은 내용 N건` | 두 파일에 파라미터까지 같은 행이 있다. 한 사건을 각자 기록한 것이면 규칙을 적는다 |
| `★ 공유 상태 — 규칙 있음` / `★ 브로드캐스트 — 규칙 있음` | 규칙이 적용되고 있다 |
| `각자 기록 (규칙 없음)` | 겹치는 내용이 없다 |
| `한쪽만` | 한 참가자의 파일에만 있다 |

`session_started` 처럼 원래 각자 남기는 사건도 후보로 나올 수 있다. 그런 것은 그대로 둔다.

### 3.4 ptel push

```
ptel push (--game <폴더> | --yaml <파일>) [--db <파일>] [--collection <이름>] [--dry-run]
```

`ptel run --push` 의 마지막 단계만 돌린다. 지표마다 카드를 만들고, 게임 폴더에 `cards.py` 가 있으면 그 카드도 올린다.

| 인자 | 기본값 | 설명 |
|---|---|---|
| `--game <폴더>` / `--yaml <파일>` | | 게임 폴더 또는 정의 파일 |
| `--db <파일>` | `playtest.sqlite` | Metabase 에 등록한 DB 와 같은 파일 이름이어야 한다 |
| `--collection <이름>` | `플레이테스트 지표` | 카드를 담을 컬렉션 |
| `--dry-run` | | 보내지 않고 무엇을 만들고 갱신할지만 보여준다 |

### 3.5 단계별 모듈

문제를 좁힐 때 `ptel run` 의 단계를 하나씩 돌린다. 이 순서를 지킨다(이벤트 뷰는 병합 뒤여야 겹친 기록을 거른다).

```bash
python -m playtest_telemetry.loader  <로그폴더> --db playtest.sqlite --reset --game-views mygame/views.sql
python -m playtest_telemetry.merge   mygame/game.yaml --db playtest.sqlite --show
python -m playtest_telemetry.viewgen --db playtest.sqlite --skip-existing mygame/views.sql --apply --no-file
python -m playtest_telemetry.metrics mygame/game.yaml --db playtest.sqlite --show
```

| 모듈 | 인자 |
|---|---|
| `loader` | `<로그폴더>`, `--db`, `--reset`, `--game-views <views.sql>`, `--no-views`(뷰 적용 안 함), `--views-only`(적재 없이 뷰만 다시) |
| `merge` | `<game.yaml>`(생략하면 규칙 없이), `--db`, `--show`(이벤트별 병합 전후 행 수) |
| `viewgen` | `--db`, `--skip-existing <views.sql>`(손으로 쓴 뷰가 다루는 사건은 건너뜀), `--apply`(DB 에 반영), `--no-file`, `--out <파일>`(기본 `views_generated.sql`), `--prefix`(기본 `v_`) |
| `metrics` | `<game.yaml>`, `--db`, `--show`(전역 지표와 축별 값 출력) |
| `merge_check` | `ptel check` 와 같다. `<game.yaml>`(생략 가능), `--db` |

---

## 4. 정의 파일 (game.yaml)

### 4.1 구조

```yaml
metrics:        # 필수. 지표의 목록
  - name: ...
merge:          # 선택. 협동 게임의 병합 규칙
  ...
```

- 맨 위는 `metrics:` (와 선택으로 `merge:`)를 가진 모음이어야 한다. 목록만 있거나 비어 있으면 멈춘다.
- 여기 없는 키를 적으면 멈추고 비슷한 키를 알려준다(`'wehre' (혹시 'where'?)`). 오타가 조용히
  무시되어 조건 없이 전부 집계되는 일을 막는다.

### 4.2 metrics

#### 지표 하나의 키

| 키 | 필수 | 설명 |
|---|---|---|
| `name` | 예 | 지표 이름. 영문, 숫자, 밑줄(한글도 된다). 수식에서 이 이름으로 부른다 |
| `type` | 예 | `count`, `sum`, `avg`, `min`, `max`, `formula` 중 하나 |
| `event` | `formula` 외 | 집계할 사건 이름 |
| `param` | `sum` `avg` `min` `max` | 집계할 숫자 파라미터. `count` 에 주면 그 파라미터가 있는 사건만 센다 |
| `where` | | 파라미터 조건. 맞는 사건만 집계한다 |
| `by` | | 이 파라미터의 값별로 쪼개서 계산한다 |
| `scope` | | 묶는 단위. `session`(기본), `party`, `global` |
| `default` | | 해당 사건이 한 건도 없는 세션에 채울 값 |
| `formula` | `formula` 일 때 | 다른 지표로 만드는 수식 |

#### type

| 값 | 계산 |
|---|---|
| `count` | 조건에 맞는 사건 수 |
| `sum` | `param` 의 합 |
| `avg` | `param` 의 평균 |
| `min`, `max` | `param` 의 최소, 최대 |
| `formula` | 위에 선언한 지표들로 계산 |

#### where

```yaml
where:
  reason: shop            # 값을 그대로 쓰면 "같다"
  delta: { lt: 0 }        # 연산자 하나를 쓰면 비교
```

- 연산자: `eq`(같다) `ne`(다르다) `lt`(작다) `lte`(작거나 같다) `gt`(크다) `gte`(크거나 같다).
- 조건 하나에 연산자는 하나다. 조건을 여러 개 적으면 모두 맞는 사건만 집계한다.
- 값의 형식(숫자·글자·참거짓)이 로그에 기록된 형식과 같아야 맞는다.

#### by

```yaml
by: level_id
```

파라미터 값마다 한 행씩 나온다. 그 파라미터가 없는 사건은 빠진다. 전체 값(`global`)도 값마다 원본에서 다시
계산한다. 축을 더해도 DB 구조는 바뀌지 않는다.

#### scope

| 값 | 묶는 단위 | 결과 행의 `session_id` / `player_id` | 예 |
|---|---|---|---|
| `session` (기본) | 세션 × 플레이어 | 있음 / 있음 | "내가 쓴 골드" |
| `party` | 세션 (참가자를 합침) | 있음 / `NULL` | "파티가 쓴 골드" |
| `global` | 모든 세션 | `NULL` / `NULL` | 전체 평균 |

- `scope` 와 상관없이 집계 지표는 전체 값(`global`)도 하나씩 계산된다.
- `party` 와 `global` 은 세션 값을 합치지 않고 **원본 사건에서 다시 계산한다.** 합계는 같지만 평균이
  달라지기 때문이다(세션 평균의 평균은 전체 평균이 아니다).

#### default

해당 사건이 한 번도 없는 세션은 보통 값이 없다. "0건" 이 0을 뜻하는 지표에만 `default: 0` 을 적는다.
쓴 코인의 합은 0이 맞지만, 평균 클리어 시간은 클리어를 안 했으면 0이 아니라 값이 없는 것이다.
`by` 가 있는 지표에는 쓰지 않는다.

#### formula

```yaml
- name: clear_rate
  type: formula
  formula: level_cleared / level_count
```

- 사칙연산(`+ - * /`), 괄호, 숫자, 지표 이름만 쓴다.
- 부르는 지표는 그 수식보다 **위에** 선언되어 있어야 한다.
- 0으로 나누거나 부른 지표에 값이 없으면 결과도 값이 없다("안 했다" 와 "0%" 를 구분한다).
- 같은 범위의 지표는 이름으로 부른다. 세션 범위 수식에서 같은 세션의 파티 지표는 `party.<이름>` 으로 부른다.
  예: `my_gold_spent / party.party_gold_spent`.
- `scope: global` 수식은 모든 지표의 전체 값을 이름으로 부른다.
- 범위가 다른 지표를 이름만으로 부르거나, `by` 가 있는 지표를 부르거나, 없는 이름을 쓰면 멈추고 고칠 방법을 알려준다.

### 4.3 merge (협동 세션 병합)

참가자마다 로그 파일이 따로 생기므로, 파티가 공유하는 사건은 모든 참가자의 파일에 한 번씩 기록된다.
병합은 그중 하나만 남기는 단계다. 원본은 지우지 않고 겹친 행의 `canonical` 값만 0으로 내린다.
지표와 이벤트 뷰는 `canonical = 1` 인 행만 본다. 혼자 하는 게임은 이 섹션을 쓰지 않는다.
2인 이상 세션이 있는데 규칙이 없으면 `ptel run` 이 `[경고]` 를 낸다.

```yaml
merge:
  shared_state:                        # 한 명이 일으킨 변화를 전원이 관측하는 사건
    resource_changed:
      key: [resource_id, delta, balance]
      only: { resource_id: [gold] }
  broadcast:                           # 호스트나 서버가 전원에게 알리는 사건
    boss_defeated: [boss_id, spawn_id] # key 만 있으면 목록으로 줄여 쓴다
  reason_correction: { ... }           # 선택
  clock_pairs: [ ... ]                 # 선택
  align_time: true                     # 선택, 기본 true
```

| 키 | 설명 |
|---|---|
| `shared_state` | `사건 이름: 규칙` 의 모음. 공유 재화, 공유 인벤토리처럼 한 명의 변화를 전원이 기록하는 사건 |
| `broadcast` | `shared_state` 와 같은 모양. 보스 처치처럼 전원에게 알려지는 사건. 판정 방식은 같고 읽는 사람을 위해 나눠 적을 뿐이다 |
| 규칙의 `key` | 같은 사건인지 가르는 파라미터 목록. 모든 참가자의 파일에서 같은 값만 넣는다(서버나 호스트가 준 값). 클라이언트가 직접 잰 값(`elapsed_ms` 등)은 넣지 않는다 |
| 규칙의 `only` | `{파라미터: [값...]}`. 이 값일 때만 판정한다. 한 사건이 공유 자원(골드)과 개인 자원(경험치)을 함께 나를 때 공유 자원만 고른다 |
| `reason_correction` | 변동의 이유를 나중에 알려주는 보정 사건을 게임이 남길 때. 아래 표 |
| `clock_pairs` | 두 PC 의 시계 차이를 재는 데 쓸 사건 쌍의 목록. 아래 표 |
| `align_time` | `true`(기본)면 협동 세션의 `t_ms` 를 호스트 시간축에 맞춘다. 아래 "시간 정렬" |

**`reason_correction` 의 키**

| 키 | 필수 | 설명 |
|---|---|---|
| `event` | 예 | 보정 사건 이름 |
| `target` | 예 | 이유를 고칠 대상 사건 이름 |
| `match` | 예 | 보정 사건과 대상 사건에서 같아야 하는 파라미터 목록 |
| `reason_param` | | 대상 사건의 이유 파라미터 이름. 기본 `reason` |
| `to_param` | | 보정 사건에서 실제 이유가 든 파라미터. 기본 `to_reason` |
| `unknown` | | 이유를 모른다는 값. 기본 `unknown` |

보정 사건이 나오면 그 **앞쪽**에서 `match` 가 같고 이유가 `unknown` 인 가장 가까운 대상 행에 이유를 붙인다.

**`clock_pairs` 의 항목 키**

| 키 | 필수 | 설명 |
|---|---|---|
| `observed` | 예 | 상대가 관측한 사건(예: `player_downed`) |
| `who` | 예 | 그 사건에서 당사자를 가리키는 파라미터(예: `user_id`) |
| `cause` | 예 | 당사자 쪽에 남는 원인 사건(예: `level_failed`) |
| `who_format` | | `who` 값을 `player_id` 로 바꾸는 틀. 기본 `"{}"`. `user_id` 가 2이고 `player_id` 가 `p2` 면 `"p{}"` |

양쪽이 서로를 관측한 쌍이 있어야 시계 차이와 전달 지연을 나눌 수 있다. 사건이 여러 번이면 k 번째끼리 짝짓고 중앙값을 쓴다.

**겹친 기록 중 남기는 행**
1. 이유를 아는 행 — `reason` 이 있고 `unknown` 이 아닌 쪽
2. 호스트의 행
3. `player_id` 순서 (다시 돌려도 같은 결과가 나오도록)

같은 `key` 가 한 세션에 여러 번 나오면 파일 안에서의 등장 순서대로(k 번째끼리) 짝짓는다.

**시간 정렬**

`t_ms` 는 참가자마다 자기 세션을 시작한 순간부터 잰 시간이라 그대로는 비교할 수 없다. 병합 단계가 협동
세션의 `t_ms` 를 호스트의 시간축으로 옮긴다. 1인 세션은 건드리지 않는다.

- 시계 차이는 `clock_pairs` 가 있으면 재서 빼고, 없으면 PC 시계를 그대로 믿는다.
- 원래 값은 `events.t_raw_ms` 에 남고, 내역은 `clock_alignment` 테이블에 남는다.
- `JoinSession` 의 `hostOffsetMs` 는 쓰지 않는다.
- 끄려면 `merge: { align_time: false }` 를 적는다.

---

## 5. 결과 DB

`ptel run` 의 결과는 SQLite 파일 하나(`playtest.sqlite`)다.

### 5.1 지표 뷰

| 뷰 | 한 행 | 칼럼 |
|---|---|---|
| `v_metrics_session` | 세션 × 플레이어 × 지표 | `session_id`, `player_id`, `mode`, `is_host`, `started_at`, `duration_ms`, `metric_name`, `value` |
| `v_metrics_party` | 세션 × 지표 | `session_id`, `metric_name`, `value`, `party_size` |
| `v_metrics_dimension` | 축 값 × 지표 (세션·파티 범위) | `session_id`, `player_id`, `metric_name`, `dimension_key`, `dimension_value`, `value` |
| `v_metrics_global` | 지표 (전체) | `metric_name`, `value`, `computed_at` |
| `v_metrics_global_dimension` | 축 값 × 지표 (전체) | `metric_name`, `dimension_key`, `dimension_value`, `value`, `computed_at` |

축별 평균은 `v_metrics_dimension` 의 값을 더하거나 평균내지 말고 `v_metrics_global_dimension` 에서 본다.

### 5.2 이벤트 뷰

- 사건 이름마다 `v_<이름>` 뷰가 생긴다. 파라미터가 칼럼으로 펼쳐져 있다.
- 모든 이벤트 뷰에 `session_id`, `player_id`, `seq`, `t_ms`, `wall_clock`, `canonical` 칼럼이 있다.
- 칼럼 형식은 실제 값으로 정한다. 소수가 하나라도 있으면 실수, 없으면 정수다.
- 파라미터 이름이 위 공통 칼럼과 겹치면 뒤에 `_param` 이 붙는다.
- 병합으로 겹친 기록이 걸러진 사건은 뷰가 둘이다. `v_<이름>` 은 겹친 것을 뺀 것(집계에 쓴다),
  `v_<이름>_all` 은 원본 전부다.
- 2^53 을 넘는 정수(64비트 식별자)는 정확히 보존하려고 글자로 저장된다.
- `event_flat` — 모든 사건을 한 뷰로. 파라미터가 JSON 한 칸(`params`)에 들어 있다.

### 5.3 테이블

| 테이블 | 한 행 | 주요 칼럼 |
|---|---|---|
| `sessions` | 참가자 한 명의 한 세션 | `session_id`, `player_id`, `mode`, `is_host`, `clock_offset_ms`, `build_version`, `platform`, `started_at`, `duration_ms`(비면 비정상 종료), `dropped_count`, `event_count`, `source_file` |
| `events` | 사건 한 건 | `session_id`, `player_id`, `seq`, `t_ms`, `t_raw_ms`, `wall_clock`, `name`, `tag`, `tier`, `build_version`, `canonical`, `dup_group` |
| `event_params` | 파라미터 한 개 | `session_id`, `player_id`, `seq`, `key`, `num_value`, `text_value`, `bool_value` |
| `metric_results` | 계산된 지표 값 하나 | `metric_name`, `scope`, `session_id`, `player_id`, `dimension_key`, `dimension_value`, `value`, `computed_at` |
| `merge_overrides` | 병합 단계가 고친 파라미터 값 | `session_id`, `player_id`, `seq`, `key`, `text_value`, `num_value`, `source` |
| `clock_alignment` | 협동 세션의 시간 정렬 내역 | `session_id`, `player_id`, `reference_player`, `clock_offset_ms`, `shift_ms`, `method`(`기준`/`왕복 쌍`/`PC 시계`) |
| `load_log` | 적재한 파일 하나 | `source_file`, `loaded_at`, `line_count`, `error_count` |

### 5.4 손으로 쓰는 뷰 (views.sql)

자동 뷰로 안 되는 것(누적 합계, 두 사건을 한 축으로 묶기)은 게임 폴더의 `views.sql` 에 쓴다. `ptel run` 이 매번 다시 적용한다.

```sql
DROP VIEW IF EXISTS v_coin_ledger;
CREATE VIEW v_coin_ledger AS
SELECT e.session_id, e.player_id, e.seq, e.canonical,
       CAST(d.num_value AS INTEGER) AS delta,
       SUM(CAST(d.num_value AS INTEGER)) OVER (
           PARTITION BY e.session_id, e.player_id ORDER BY e.seq
       ) AS cumulative_delta
FROM events e
LEFT JOIN event_params_merged d
       ON d.session_id = e.session_id AND d.player_id = e.player_id
      AND d.seq = e.seq AND d.key = 'delta'
WHERE e.name = 'coins_changed';
```

- 뷰마다 `DROP VIEW IF EXISTS` 를 앞에 둔다.
- 파라미터는 `event_params` 가 아니라 `event_params_merged` 에서 읽는다(병합 단계의 보정이 반영된 뷰).
- `events` 의 별칭을 `e` 로 두고 `WHERE e.name = '이벤트'` 로 쓴다. 이 모양을 읽어 그 사건의 자동 뷰를 만들지 않는다.
- `BEGIN` 과 `COMMIT` 을 쓰지 않는다.

---

## 6. Metabase

Metabase 는 포함되어 있지 않다. 대시보드가 필요할 때 따로 설치하고, 이 도구는 카드(차트)를 만들어 준다.

### 6.1 준비

1. Metabase 의 관리자 설정 → 데이터베이스에서 **SQLite** 를 고르고 `playtest.sqlite` 의 경로를 등록한다.
   Docker 로 돌리면 파일이 있는 폴더를 볼륨으로 붙이고 컨테이너 안의 경로를 넣는다.
2. 관리자 설정 → 인증에서 API 키를 만든다.
3. 환경변수를 설정한다. 키와 비밀번호는 셸 기록에 남지 않도록 명령 인자로 받지 않는다.

| 환경변수 | 설명 |
|---|---|
| `METABASE_URL` | Metabase 주소. 기본 `http://localhost:3000` |
| `METABASE_API_KEY` | API 키 (권장) |
| `METABASE_USER`, `METABASE_PASSWORD` | API 키 대신 아이디와 비밀번호로 로그인할 때 |

```bash
export METABASE_URL=http://localhost:3000          # macOS, Linux
export METABASE_API_KEY=mb_xxxxxxxx
```

```powershell
$env:METABASE_URL     = "http://localhost:3000"    # Windows PowerShell (그 창에서만 유효)
$env:METABASE_API_KEY = "mb_xxxxxxxx"
```

### 6.2 자동으로 만드는 카드

`ptel push`(또는 `ptel run --push`)가 지표마다 카드 한 장을 `플레이테스트 지표` 컬렉션에 만든다.

| 지표의 모양 | 카드 이름 | 내용 | `session_id` 필터 |
|---|---|---|---|
| 기본 (`scope: session`) | `지표 · <이름>` | 세션·플레이어별 막대 | 있음 |
| `scope: party` | `파티 · <이름>` | 세션별 막대와 참가 인원 | 있음 |
| `by` 있음 (`count` `sum` `min` `max`) | `지표 · <이름> (<축>)` | 축 값별 막대 | 있음 |
| `by` 있음 (`avg`), 또는 `scope: global` + `by` | `지표 · <이름> (<축>)` | 축 값별 전체 값 | 없음 |
| `scope: global` | `지표 · <이름>` | 전체 값 하나 | 없음 |

- 다시 올리면 지우지 않고 갱신한다. 대시보드에 올려 둔 카드가 떨어지지 않고, Metabase 에서 바꾼 차트 모양도 덮어쓰지 않는다.
- 보내기 전에 모든 카드의 SQL 을 로컬 DB 에서 돌려 본다. 하나라도 실패하면 아무것도 올리지 않는다.
- `session_id` 필터는 DB 에 있는 세션 목록을 드롭다운으로 보여준다(값이 300개를 넘으면 직접 입력).
- DB 는 파일 이름으로 찾는다. `--db` 에 준 파일 이름과 Metabase 에 등록한 파일 이름이 같아야 한다.

### 6.3 손으로 쓰는 카드 (cards.py)

지표 카드로 안 되는 차트는 게임 폴더의 `cards.py` 에 SQL 로 쓴다. 파일이 있으면 `ptel push` 가 함께 올린다.

| 이름 | 형식 | 필수 | 설명 |
|---|---|---|---|
| `CARDS` | `{카드 이름: SQL}` | 예 | 올릴 카드 |
| `DISPLAY` | `{카드 이름: 차트 종류}` | | `line`, `bar`, `table` 등. 없으면 `table`. 처음 만들 때만 쓴다 |
| `SAMPLE_PARAMS` | `{변수 이름: 값}` | | 로컬 검사 때 필수 변수에 넣을 표본값 |

```python
CARDS = {}
CARDS['코인 잔액 추이'] = """
SELECT t_ms / 1000.0 AS "경과(초)", cumulative_delta AS "누적 변동"
FROM v_coin_ledger
WHERE canonical = 1
  [[AND session_id = {{session_id}}]]
ORDER BY session_id, seq
"""
DISPLAY = {'코인 잔액 추이': 'line'}
SAMPLE_PARAMS = {}
```

`{{변수}}` 는 Metabase 의 필터 변수다. `[[ ... ]]` 로 감싸면 선택 필터가 되어, 비워 두면 그 블록이 통째로 빠진다.
감싸지 않은 변수는 필수다.
