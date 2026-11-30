# 사용 예제

버전 0.1.0 기준. 설치는 [README](../README.md#시작하기)에, 함수와 설정의 자세한 정의는
[함수·명령 정의](reference.md)에, 막혔을 때는 [FAQ](faq.md)에 있다.

이 문서는 게임에 기록을 넣는 것부터 지표를 조회하는 것까지 한 번 따라 해 본다.

- [1. 솔로 게임 — 퍼즐 게임의 레벨별 난이도](#1-솔로-게임--퍼즐-게임의-레벨별-난이도)
- [2. 협동 게임 — 파티가 공유하는 골드](#2-협동-게임--파티가-공유하는-골드)

## 1. 솔로 게임 — 퍼즐 게임의 레벨별 난이도

레벨마다 클리어율과 평균 클리어 시간을 본다. 이벤트 이름은 예시이고 자기 게임에 맞게 바꾼다.

### 1.1 게임에서 기록하기

게임이 시작될 때 한 번 초기화하고 세션을 연다. 수집 동의(`ConsentGiven`)가 `true` 일 때만 기록된다.

```csharp
using Playtest.Telemetry;

void Start()
{
    Telemetry.Init(new TelemetryConfig
    {
        BuildVersion = Application.version,
        ConsentGiven = true,   // 플레이어에게 수집 동의를 받은 뒤 true
    });
    Telemetry.BeginSession(SessionMode.Solo);
}
```

사건이 일어나는 곳에 한 줄씩 넣는다.

```csharp
void OnLevelEnd(int levelId, bool success, long elapsedMs)
{
    Telemetry.Record("level_completed",
        ("level_id", levelId), ("is_success", success), ("elapsed_ms", elapsedMs));
}
```

게임을 끝내면 세션이 자동으로 닫힌다. 로그 파일은 `Application.persistentDataPath/telemetry`
폴더에 `session_<세션>_<플레이어>.ndjson` 이름으로 생긴다. Windows 라면
`%USERPROFILE%\AppData\LocalLow\<회사명>\<게임명>\telemetry\` 다.

### 1.2 지표 정의하기

게임 폴더를 만든다.

```bash
ptel init puzzle
```

`puzzle/game.yaml`, `puzzle/views.sql`, `puzzle/cards.py` 가 생긴다. 필요한 것은 `game.yaml` 하나다.
`game.yaml` 을 열어 내용을 이렇게 바꾼다.

```yaml
metrics:
  - name: level_count          # 레벨을 끝낸 횟수
    type: count
    event: level_completed

  - name: level_cleared        # 그중 성공한 횟수
    type: count
    event: level_completed
    where: { is_success: true }

  - name: clear_rate           # 클리어율
    type: formula
    formula: level_cleared / level_count

  - name: avg_clear_time_ms    # 레벨별 평균 클리어 시간
    type: avg
    event: level_completed
    param: elapsed_ms
    where: { is_success: true }
    by: level_id
```

키마다 뜻은 [정의 문서의 game.yaml](reference.md#4-정의-파일-gameyaml) 에 있다.

### 1.3 돌리기

테스터들의 로그 파일을 `logs` 폴더에 모으고 돌린다.

```bash
ptel run logs --game puzzle
```

```
[1/4] 적재 — logs → playtest.sqlite
      0.0초 — 파일 3개, 이벤트 27건
[2/4] 협동 세션 병합
      0.0초 — 중복 없음 (1인 세션만 있거나 merge: 규칙이 없다)
[3/4] 이벤트 뷰 생성
      0.0초 — 뷰 4개
[4/4] 지표 계산 — game.yaml
      0.0초 — metric_results 24행
```

`[경고]` 가 붙은 줄이 나오면 결과에 영향을 줄 수 있으니 읽어 본다.

### 1.4 결과 보기

현재 폴더에 `playtest.sqlite` 가 생긴다. [DB Browser for SQLite](https://sqlitebrowser.org/) 같은 도구로 열고 조회한다.

```sql
-- 세션별 클리어율
SELECT session_id, player_id, value FROM v_metrics_session WHERE metric_name = 'clear_rate';

-- 레벨별 평균 클리어 시간 (전체)
SELECT dimension_value AS level_id, value FROM v_metrics_global_dimension
WHERE metric_name = 'avg_clear_time_ms';

-- 사건을 직접 보기: 이벤트마다 v_<이벤트이름> 뷰가 자동으로 생긴다
SELECT level_id, is_success, elapsed_ms FROM v_level_completed;
```

나중에 다른 지표가 궁금해지면 `game.yaml` 에 더하고 지표만 다시 계산한다. 게임은 건드리지 않는다.

```bash
ptel run --game puzzle --skip-load
```

## 2. 협동 게임 — 파티가 공유하는 골드

여러 명이 한 판을 하면 참가자마다 로그 파일이 생기고, 파티가 공유하는 골드 같은 값은
**모든 참가자의 파일에 한 번씩 기록된다.** 그대로 합치면 참가자 수만큼 부풀려진다.
오류는 나지 않고 숫자만 틀린다.

1. 참가자 전원이 **같은 세션 식별자**를 쓰게 한다. 호스트가 `BeginSession` 으로 받은 값을 다른 참가자에게 보내고,
   참가자는 `JoinSession` 으로 참가한다. 판마다 달라야 하므로 방 번호만 쓰지 말고 시각을 붙인다.

   ```csharp
   // 호스트
   var sessionId = $"{roomCode}_{DateTime.UtcNow:yyyyMMddHHmmss}";
   Telemetry.BeginSession(SessionMode.Coop, sessionId, "p1");
   // 참가자
   Telemetry.JoinSession(receivedSessionId, "p2", hostOffsetMs: 0);
   ```

2. 두 사람의 로그를 한 폴더에 모아 돌린 뒤, 어떤 사건이 겹쳐 기록되는지 본다.

   ```bash
   ptel run logs --game coop --reset
   ptel check --game coop
   ```

   `? 규칙 없음 — 같은 내용 N건` 으로 나오는 사건이 겹쳐 기록된 후보다.

3. `game.yaml` 에 `merge:` 섹션으로 그 사건을 하나로 세는 규칙을 적고 다시 돌린다.

   ```yaml
   merge:
     shared_state:
       resource_changed:
         key: [resource_id, delta, balance]
         only: { resource_id: [gold] }
   ```

   `ptel run` 의 2단계에 "중복 N행 제외" 가 나오고, `ptel check` 에서 그 사건이
   `★ 공유 상태 — 규칙 있음` 으로 바뀌면 된다.

규칙의 키와 시간 정렬은 [정의 문서의 merge 섹션](reference.md#43-merge-협동-세션-병합) 에 있다.
