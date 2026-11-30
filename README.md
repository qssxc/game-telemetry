# Playtest Telemetry

<div align="center">
  <h3>플레이테스트 지표 수집·분석 도구</h3>
  <p>게임은 일어난 일만 기록하고, 무엇을 지표로 볼지는 나중에 정합니다</p>
  <br>

  ![Unity](https://img.shields.io/badge/Unity-2021.3%2B-black?logo=unity)
  ![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python&logoColor=white)
  ![Version](https://img.shields.io/badge/version-0.1.0-green)
  ![License](https://img.shields.io/badge/license-MIT-lightgrey)
</div>

---

## 프로젝트 소개

Playtest Telemetry는 플레이테스트에서 일어난 일을 숫자로 보기 위한 도구입니다.
게임 안에서 사건을 기록하는 **수집기**(Unity 패키지)와, 모은 기록으로 지표를 계산하는
**분석 도구**(Python, `ptel` 명령)로 되어 있습니다.

게임에는 "레벨을 끝냈다", "골드를 썼다" 같은 사건만 한 줄씩 남깁니다.
클리어율, 레벨별 평균 시간, 파티가 쓴 골드처럼 **무엇을 지표로 볼지는 수집한 뒤에
정의 파일(`game.yaml`)에서 정합니다.** 보고 싶은 지표가 바뀌어도 게임을 다시 빌드하지 않습니다.

서버 부하나 네트워크 지연을 재는 도구는 아닙니다. 플레이어가 게임 안에서 겪은 일을 보는 도구입니다.

---

## 핵심 기능

### 한 줄 기록 (Unity)

- 사건이 일어난 곳에 `Telemetry.Record(...)` 한 줄
- 재화 변동은 `Telemetry.Resource(...)`로 변동량과 사유를 함께 기록
- 참가자 한 명의 한 판이 로그 파일(NDJSON) 하나
- 수집 동의(`ConsentGiven`)가 있을 때만 기록

### 게임을 느리게 하지 않는 수집기

- 기록 호출은 대기열에 넣고 바로 돌아오며, 파일 쓰기는 별도 스레드가 처리
- 매 프레임 남기는 값은 `Sampled` 등급으로 두면 넘칠 때 버려져 메모리가 늘지 않음
- 앱이 종료되거나 백그라운드로 갈 때 남은 기록을 자동으로 파일에 씀

### 나중에 정하는 지표

- `game.yaml`에 지표 이름, 종류, 조건, 축만 적으면 계산
- `count` `sum` `avg` `min` `max`와, 다른 지표로 계산하는 `formula` 지원
- 레벨별·아이템별처럼 파라미터로 쪼개 보기(`by`)
- 정의만 고쳤다면 적재 없이 지표만 다시 계산(`--skip-load`)

### 협동 게임 중복 제거

- 여러 참가자의 파일에 겹쳐 기록된 같은 사건을 하나로 셈
- 원본 행은 지우지 않고 대표 기록만 표시(`canonical`)
- `ptel check`가 겹친 사건 후보를 찾아 규칙 작성을 도움

### 참가자 간 시간 정렬

- 참가자마다 다른 경과 시간(`t_ms`)을 호스트 기준으로 맞춤
- 재접속으로 시간이 끊겨도 구간을 나눠 이어 붙임
- 기본으로 켜져 있음

### 바로 조회하는 결과

- 결과는 `playtest.sqlite` 파일 하나
- 이벤트마다 `v_<이벤트이름>` 조회용 뷰를 자동 생성
- 원하면 Metabase 카드(차트)까지 자동 생성(`--push`)

---

## 동작 방식

```mermaid
flowchart LR
    subgraph game["게임 (테스터 PC)"]
        A["Telemetry.Record(...)"] --> B["로그 파일<br/>참가자 한 명의 한 판"]
    end
    subgraph analysis["분석 도구 (개발자 PC)"]
        D["game.yaml<br/>지표 정의"] --> C["ptel run"]
        C --> E["playtest.sqlite"]
    end
    B -->|한 폴더에 모은다| C
    E --> F["SQLite 도구"]
    E --> G["Metabase (선택)"]
```

1. 테스터가 게임을 하면 참가자마다 로그 파일이 생깁니다.
2. 로그 파일을 한 폴더에 모읍니다.
3. `ptel run`이 기록을 적재하고, 협동 세션의 중복을 제거하고, `game.yaml`의 지표를 계산합니다.
4. 결과 `playtest.sqlite`를 SQLite 도구나 Metabase로 봅니다.

### 예시: 몬스터별 필요 타수 확인하기

"슬라임은 3대면 잡히게 만들었는데, 실제로도 그럴까?"를 확인해 봅니다.

**① 게임 코드** — 몬스터가 죽을 때 맞은 횟수를 한 줄로 기록합니다.

```csharp
Telemetry.Record("enemy_killed",
    ("enemy_id", enemy.Id),           // 예: "slime"
    ("weapon_id", player.WeaponId),   // 예: "sword"
    ("hits_taken", enemy.HitCount));
```

**② game.yaml** — 몬스터별 평균 타수를 지표로 정의합니다.

```yaml
metrics:
  - name: avg_hits_to_kill
    type: avg
    event: enemy_killed
    param: hits_taken
    by: enemy_id
```

**③ 실행과 조회** — 로그를 모아 `ptel run`을 돌리고, 결과 DB에서 몬스터별 값을 봅니다.

```bash
ptel run logs --game mygame
```

```sql
SELECT dimension_value AS enemy_id, value
FROM v_metrics_global_dimension
WHERE metric_name = 'avg_hits_to_kill';
```

| enemy_id | value |
|---|---|
| slime | 3.2 |
| golem | 11.8 |

슬라임은 의도대로지만, 골렘은 의도한 8타보다 훨씬 단단하다는 것을 알 수 있습니다.

무기별로 보고 싶으면 `by: weapon_id`로 바꾸고 지표만 다시 계산합니다.
**게임 코드는 그대로 두고 YAML만 고칩니다.**

```bash
ptel run --game mygame --skip-load
```

> 변수 이름(`enemy.Id`, `enemy.HitCount`)과 결과 숫자는 설명을 위해 지어낸 값입니다.

---

## 시작하기

### 분석 도구 설치

Python 3.9 이상이 필요합니다. 명령 프롬프트나 PowerShell에서 실행합니다.

```bash
pip install git+https://github.com/qssxc/game-telemetry@v0.1.0
ptel --version
```

### 수집기 설치 (Unity)

터미널 명령이 아니라 Unity 에디터에서 설치합니다. PC에 git이 있어야 합니다.

1. **Window → Package Manager**
2. 왼쪽 위 **+** → **Add package from git URL…**
3. 아래 주소를 넣고 **Add**

```
https://github.com/qssxc/game-telemetry.git?path=unity#v0.1.0
```

### 게임에서 기록하기

```csharp
using Playtest.Telemetry;

Telemetry.Init(new TelemetryConfig { BuildVersion = Application.version, ConsentGiven = true });
Telemetry.BeginSession(SessionMode.Solo);

Telemetry.Record("level_completed", ("level_id", 3), ("is_success", true), ("elapsed_ms", 42100));
```

### 지표 계산하기

```bash
ptel init mygame                  # 게임 폴더와 game.yaml 만들기
ptel run logs --game mygame       # logs 폴더의 로그로 지표 계산
```

처음부터 끝까지 따라 하는 예제는 [사용 예제](docs/tutorial.md)에 있습니다.

---

## 문서

| 문서 | 내용 |
|---|---|
| [사용 예제](docs/tutorial.md) | 솔로 게임과 협동 게임으로 기록부터 조회까지 한 번 따라 하기 |
| [함수·명령 정의](docs/reference.md) | C# 함수, `ptel` 명령, `game.yaml` 설정, 결과 DB, Metabase |
| [FAQ](docs/faq.md) | 설치나 실행이 막혔을 때 |
| [설계 노트](docs/design.md) | 도구를 고치는 사람을 위한 내부 구조와 설계 이유 |

---

## 프로젝트 구조

- `unity/`
  수집기 Unity 패키지 (`com.qssxc.playtest-telemetry`)
- `unity/Samples~/SmokeTest/`
  동작 확인용 샘플. Package Manager의 Samples에서 가져옴
- `playtest_telemetry/`
  분석 도구 Python 패키지와 `ptel` 명령
- `playtest_telemetry/templates/`
  `ptel init`이 만드는 `game.yaml`, `views.sql`, `cards.py`의 원본
- `docs/`
  사용 예제, 함수·명령 정의, FAQ, 설계 노트

---

## 현재 상태 (0.1.0)

첫 공개 버전입니다.

- 로그를 서버로 보내는 기능은 없습니다. 로그 파일을 직접 모읍니다
- 기록 함수는 메인 스레드에서만 지원합니다
- 그 밖의 제약은 [FAQ의 알려진 제약](docs/faq.md#알려진-제약)에 있습니다
- 변경 내역은 [CHANGELOG.md](CHANGELOG.md)에, 문제와 제안은 [Issues](https://github.com/qssxc/game-telemetry/issues)에 남겨 주세요

---

## 개인정보와 라이선스

- 수집기는 게임이 넘긴 값과 세션·플레이어 식별자, 시각, 빌드 버전, 플랫폼 이름만 기록합니다
- 로그는 기기에 파일로만 남고 어디로도 전송되지 않습니다
- 수집기와 분석 도구는 MIT 라이선스입니다([LICENSE](LICENSE))
- Metabase는 포함되어 있지 않으며 Metabase의 라이선스를 따릅니다([THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md))
