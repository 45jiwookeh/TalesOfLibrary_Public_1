# Tales of Library · 커밋 기록

**2인 협동 로그라이크 액션 슈팅** · Unity · C# · Photon PUN · 김지우 (게임플레이 프로그래밍)

팀 저장소는 비공개라서, 그중 **제 커밋 327개**를 이 문서로 옮겨 정리했습니다. 원본 소스와 팀원 작업은 넣지 않았습니다.

[▶ 게임 트레일러](https://www.youtube.com/watch?v=zgtTDQdzfHA)

| 기간 | 커밋 (병합 제외) | C# 코드 변경 커밋 |
|---|---:|---:|
| 2026.02.06 ~ 2026.12.17 | 327 | 254 |

[주요 커밋](#주요-커밋) · [월별 커밋](#월별-커밋) · [분야별 커밋](#분야별-커밋) · [전체 커밋 기록](#전체-커밋-기록)

---

## 주요 커밋

실제 변경 코드(Diff) 일부입니다. 이해에 필요한 줄만 남겼습니다.

### 1. 보스가 무작위가 아니라 상황을 보고 공격을 고르도록 · `6b5dd2dd`

`2026.04.11` · `TigerBossSkills_JW.cs`

섞은 후보 목록에서 공격을 꺼내고, 사거리가 안 맞으면 그 공격을 붙잡고 기다리던 구조였습니다. 플레이어가 바로 앞에 있어도 원거리 공격 차례면 쫓아다니기만 했습니다. 목록을 지우고 **거리와 직전 공격**으로 바로 고르게 바꿨습니다.

```diff
     void DecideNextSkill(float dist)
     {
         currentPhase = GetCurrentPhase();
+        int skillIndex = -1;
 
-        // 1. 현재 대기 중인 스킬이 없다면 새로 뽑기
-        if (_currentPendingSkill < 0)
-        {
-            if (currentPool.Count == 0) RefillAndShufflePool(currentPhase);
-            _currentPendingSkill = currentPool[0];
-            currentPool.RemoveAt(0);
-        }
-        // 2. 대기 중인 스킬의 시전 사거리 확인
-        bool canCast = IsSkillInRange(_currentPendingSkill, dist);
+        if (currentPhase == BossPhase.Phase1)
+        {
+            if (dist <= 할퀴기범위) skillIndex = 0;
+            else if (!usedBlade) skillIndex = 1;
+            else skillIndex = 2;
+        }
+        else
+        {
+            if (dist <= 포효_인지사거리) skillIndex = 3;
+            else if (!usedViolentBlade) skillIndex = 4;
+            else skillIndex = 5;
+        }
```

이후 `8ea420ff` · `e35447a7`에서 근거리·2페이즈 조건을 다듬고, `5882e26f`에서 근접·원거리 기준을 포효 범위 하나로 통일했습니다.

### 2. 원거리 몬스터가 모션에 맞춰 쏘도록 · `be129566`

`2026.04.11` · `MonsterRangedAttack_JW.cs`

발사 시점을 0.2초로 고정하면 애니메이션 속도가 바뀔 때마다 숫자를 다시 맞춰야 했습니다. 아트에서 받은 **발사 프레임 번호와 FPS**를 그대로 넣으면 시간이 계산되게 했습니다.

```diff
-    public float 공격선딜레이 = 0.2f;
+    [Tooltip("투사체가 발사될 정확한 프레임 (예: 5프레임째 발사라면 5 입력)")]
+    public int 공격선딜레이_프레임 = 5;
+    public float 애니메이션_FPS = 12f;
 
+        float 실제기다릴시간_초 = (float)공격선딜레이_프레임 / 애니메이션_FPS;
-        StartCoroutine(공격시퀀스_진행(방향, isOnlineReady));
+        StartCoroutine(공격시퀀스_진행(방향, isOnlineReady, 실제기다릴시간_초));
 
-        float 남은모션시간 = 공격모션시간 - 공격선딜레이;
+        float 남은모션시간 = 공격모션시간 - 실제기다릴시간_초;
```

### 3. 탄환이 적의 발밑이 아니라 몸통을 향하도록 · `6607d4c2`

`2026.04.11` · `Weapon.cs`

적의 기준점이 발밑에 있어서 탄환이 발 쪽으로 날아갔습니다. 적을 고르는 로직은 그대로 두고, 넘기는 좌표만 콜라이더 중심으로 바꿨습니다.

```diff
             if (scanner != null && scanner.nearestTarget != null)
             {
+                Vector3 targetPos = scanner.nearestTarget.position;
+                Collider2D targetCol = scanner.nearestTarget.GetComponent<Collider2D>();
+                if (targetCol != null)
+                {
+                    targetPos = targetCol.bounds.center;
+                }
-                photonView.RPC("RPC_FirePattern", RpcTarget.All, scanner.nearestTarget.position, levelIdx);
+                photonView.RPC("RPC_FirePattern", RpcTarget.All, targetPos, levelIdx);
             }
```

### 4. 호랑이 4단 기본 공격에서 탄환이 안 보이던 문제 · `9953722a`

`2026.10.02` · `Weapon.cs`

원인이 두 개였습니다. 궁극기 단계가 바뀔 때 무기의 `isActive`가 꺼졌고, 내 화면의 발사도 자식 PhotonView의 RPC에 의존하고 있었습니다. 호랑이 기본 공격은 예외로 두고, **내 화면은 항상 직접 발사**한 뒤 다른 플레이어에게만 RPC를 보내게 했습니다.

```diff
-        if (!isActive) return;
+        // 호랑이 기본 공격은 시크릿 오봉인으로 isActive가 꺼져 있어도 발사
+        if (!isActive && !IsTigerMainWeapon()) return;
 
-                if (photonView != null && photonView.ViewID > 0)
-                    photonView.RPC("RPC_FirePattern", RpcTarget.All, targetPos, levelIdx);
-                else
-                    RPC_FirePattern(targetPos, levelIdx);
+                // 로컬은 항상 직접 발사. 자식 PhotonView RPC가 로컬에서 안 먹으면 4단만 안 나가는 것처럼 보임.
+                RPC_FirePattern(targetPos, levelIdx);
+                if (photonView != null && photonView.ViewID > 0
+                    && PhotonNetwork.InRoom && PhotonNetwork.CurrentRoom.PlayerCount > 1)
+                    photonView.RPC("RPC_FirePattern", RpcTarget.Others, targetPos, levelIdx);
```

### 5. 빌드에서만 특성 선택창에 빈칸이 생기던 문제 · `81f5cee2`

`2026.10.10` · `AbilityCommonPoolBuilder.cs` (새 파일)

특성 후보를 `AssetDatabase.FindAssets`로 찾고 있었는데, 이 API는 에디터에서만 동작합니다. 빌드 전에 목록을 에셋으로 저장해 두고, 런타임에는 그 에셋을 읽게 했습니다.

```csharp
/// Assets/Data/Abilities/Common 의 AbilityData를
/// Assets/Resources/AbilityCommonPool.asset 참조 목록으로 맞춘다.
/// 빌드는 AssetDatabase를 쓸 수 없어서 이 목록으로 같은 풀을 읽는다.
public static class AbilityCommonPoolBuilder
{
    public static void Rebuild()
    {
        string[] guids = AssetDatabase.FindAssets("t:AbilityData", new[] { CommonFolder });
        // ... 찾은 AbilityData를 AbilityCommonPool.asset에 저장
    }
}
```

### 6. 시트 열을 옮겨도 같은 값을 읽도록 · `3a1d67eb` → `30314d9e` → `435ffbe5`

`2026.09.19 ~ 10.27` · `AbilityCsvImporter.cs` · `PlayerCombatCsvImporter.cs` · `BossCsvImporter.cs`

기존 도구는 열 번호로 값을 읽어서, 기획자가 열을 옮기면 다른 수치가 들어갔습니다. 1행의 **헤더 이름으로 열을, ID와 Level로 행을** 찾게 바꿨습니다. 특성 → 플레이어 전투 → 보스 순서로 넓혔습니다.

```csharp
public int Col(string name)
{
    if (string.IsNullOrEmpty(name)) return -1;
    return headerMap.TryGetValue(name.Trim(), out int idx) ? idx : -1;
}

public Row Find(string id, int level)
{
    foreach (Row r in RowsOf(id))
        if (r.level == level) return r;
    return null;
}
```

필드 쪽에서는 어떤 공격의 어떤 값인지 선언에서 바로 보이게 했습니다.

```csharp
[CsvAttack("att_009", 2, "Damage")]
```

### 7. 멀티에서 기본 공격이 인원수만큼 중복으로 맞던 문제 · `eb77fddd`

`2026.12.16` · `Projectile.cs` · `Weapon.cs`

투사체는 두 화면에 모두 생기고, 각 화면의 투사체가 `TakeDamage` RPC를 **모든 화면에** 보내고 있었습니다. 2명이면 2번 맞았습니다. 다른 플레이어 화면의 투사체는 표시용 복사본으로 두고, **쏜 사람 화면의 투사체만** 피해를 보내게 했습니다.

```diff
-    public void Init(float dmg, Vector3 targetPos, ... , Vector2 hitboxSize = default)
+    /// <param name="dealsDamage">false면 다른 플레이어가 쏜 투사체의 표시용 복사본.</param>
+    public void Init(float dmg, Vector3 targetPos, ... , Vector2 hitboxSize = default, bool dealsDamage = true)
 
-                    enemyPV.RPC("TakeDamage", RpcTarget.All, finalDamage);
+                    // RPC가 모든 화면에 전달되므로 쏜 사람만 보낸다 (복사본까지 보내면 인원수만큼 중복 피해)
+                    if (_dealsDamage)
+                        enemyPV.RPC("TakeDamage", RpcTarget.All, finalDamage);
```

---

## 월별 커밋

| 월 | 커밋 | |
|---|---:|---|
| [2026.02](#202602) | 6 | `██` |
| [2026.03](#202603) | 86 | `██████████████████████████████` |
| [2026.04](#202604) | 65 | `███████████████████████` |
| [2026.05](#202605) | 49 | `█████████████████` |
| [2026.06](#202606) | 25 | `█████████` |
| [2026.07](#202607) | 16 | `██████` |
| [2026.08](#202608) | 28 | `██████████` |
| [2026.09](#202609) | 9 | `███` |
| [2026.10](#202610) | 15 | `█████` |
| [2026.11](#202611) | 16 | `██████` |
| [2026.12](#202612) | 12 | `████` |

## 분야별 커밋

| 분야 | 커밋 | 기간 |
|---|---:|---|
| 보스 | 85 | 2026.02.06 ~ 2026.12.10 |
| 몬스터 | 33 | 2026.03.03 ~ 2026.10.10 |
| 플레이어 | 57 | 2026.03.05 ~ 2026.12.17 |
| 데이터 | 9 | 2026.09.19 ~ 2026.11.25 |
| 멀티 | 9 | 2026.04.07 ~ 2026.12.16 |
| 풀링 | 11 | 2026.03.10 ~ 2026.05.30 |
| UI | 43 | 2026.03.04 ~ 2026.11.06 |
| 연출 | 57 | 2026.03.17 ~ 2026.08.12 |
| 환경 | 23 | 2026.03.04 ~ 2026.12.10 |

> **분야**는 커밋의 주된 작업 하나로 분류했습니다. **연출**은 애니메이션·이펙트·사운드, **환경**은 빌드·씬·설정입니다.

## 전체 커밋 기록

날짜순입니다. 월을 누르면 펼쳐집니다. 작업 내용 앞의 굵은 글씨는 분야입니다. **파일**은 변경량이 가장 큰 C# 파일(외 N = 함께 바뀐 C# 파일 수)이고, C# 변경이 없으면 바뀐 에셋 수를 적었습니다.

<a id="202602"></a>
<details><summary><b>2026.02</b> · 6커밋</summary>

| 날짜 | 커밋 | 작업 내용 | 파일 |
|---|---|---|---|
| 02.06 | `b47ca87b` | **보스** · 보스 AI 스크립트 첫 작성 (탐지·추적·공격 범위, 마스터 클라이언트가 행동 결정) | `BossAI_JW.cs` |
| 02.06 | `8b8c8139` | **보스** · 타깃 거리에 따라 추적·공격 분기, 공격 동작을 RPC로 전달 | `BossAI_JW.cs` |
| 02.25 | `dd73d33a` | **보스** · 호랑이 보스 스킬 스크립트 분리, 체력 비율로 페이즈 판정, 칼날 투사체 추가 | `TigerBossSkills_JW.cs` 외 3 |
| 02.25 | `6f8610fa` | **보스** · 스킬 사이 최소 추적 시간, 공격 후 대기 상태 복귀 | `TigerBossSkills_JW.cs` 외 2 |
| 02.25 | `e044fccc` | **보스** · 보스가 스폰 직후 바로 스킬을 쓰지 않게 첫 스킬 2초 지연 | `TigerBossSkills_JW.cs` |
| 02.25 | `504cf6bf` | **보스** · Photon 방 입장 여부에 따라 칼날 생성 경로 분리 | `BossBladeProjectile_JW.cs` 외 2 |

</details>

<a id="202603"></a>
<details><summary><b>2026.03</b> · 86커밋</summary>

| 날짜 | 커밋 | 작업 내용 | 파일 |
|---|---|---|---|
| 03.03 | `6d448c13` | **몬스터** · 일반 몬스터 첫 작성 (근접 AI · 원거리 공격 · 자폭 · 스포너 · 몬스터 SO) | `MonsterSelfDestruct_JW.cs` 외 5 |
| 03.03 | `ff7bcc9b` | **몬스터** · 일반 몬스터 정리, 몬스터 SO 생성 | `MonsterBasicAI_JW.cs` 외 1 |
| 03.03 | `318191e4` | **몬스터** · 필드 일반 몬스터 3종을 EnemyAI·EnemyHealth 상속 구조로 변경 | `MonsterSpawner_JW.cs` 외 2 |
| 03.04 | `8c8f83af` | **몬스터** · 기존 추적 AI를 유지하며 스탯 초기화·타깃 갱신·정지 후 속도 복구 | `MonsterBasicAI_JW.cs` |
| 03.04 | `acaad421` | **몬스터** · 몬스터 체력 프리팹 설정 | 에셋 3개 |
| 03.04 | `352a3dcf` | **보스** · 칼날 투사체 이동·충돌 처리 보강 | `BossBladeProjectile_JW.cs` 외 1 |
| 03.04 | `a682354d` | **몬스터** · 스포너에 원거리·자폭 몬스터 연결 | `EnemySpawner.cs` 외 2 |
| 03.04 | `12972a69` | **환경** · 빌드 프로필 복구 | 에셋 2개 |
| 03.04 | `18294eb1` | **UI** · 보스 기본 로직과 보스 체력바 스크립트 작성 | `BossUIManager_JW.cs` 외 3 |
| 03.04 | `bb7f2bf7` | **UI** · 보스 체력바 캔버스 배치 | `BossUIManager_JW.cs` |
| 03.05 | `f5d17965` | **UI** · 보스 체력바 완성 | `BossUIManager_JW.cs` 외 2 |
| 03.05 | `c1a7435b` | **플레이어** · 레벨업 규칙 (필요 경험치 점진 증가, 5레벨마다 특성 선택, 그 외 스탯 10% 상승), 대시 게이지 UI | `LevelManager.cs` 외 4 |
| 03.09 | `2a749eac` | **UI** · 상태 바 작업 (경험치·레벨 표시) | `LevelManager.cs` |
| 03.09 | `02073458` | **UI** · 상태 바에 대시 표시 연결 | `PlayerMovement.cs` |
| 03.09 | `0319b9a9` | **UI** · 상태 바 완성, 1~4레벨 레벨업 시 보호막·체력 1칸씩 증가 | `PlayerMovement.cs` 외 3 |
| 03.09 | `c6cc6bcf` | **몬스터** · 일반 몬스터 스폰 조건 수정 | `EnemySpawner.cs` 외 1 |
| 03.09 | `35996c17` | **보스** · 화면 밖으로 나간 칼날 투사체 제거 | `BossBladeProjectile_JW.cs` |
| 03.09 | `21ab8010` | **보스** · 공격 전조 장판 프리팹 추가와 장판 표시 로직 | `TigerBossSkills_JW.cs` |
| 03.09 | `9738dacb` | **보스** · 칼날 투사체 개수·방향 수정, 몬스터 외형 동기화 스크립트 추가 | `TigerBossSkills_JW.cs` 외 2 |
| 03.09 | `78a6ff53` | **보스** · 공격 전조 장판 생성 스크립트 | `TigerBossSkills_JW.cs` 외 1 |
| 03.09 | `49caecce` | **UI** · 경험치 바가 갱신되지 않던 문제 수정 | `TigerBossSkills_JW.cs` 외 2 |
| 03.09 | `1963290c` | **UI** · 특성창이 뜨지 않던 문제 수정 | `FieldQuestManager.cs` 외 1 |
| 03.10 | `71e4c415` | **플레이어** · 스페이스바 차징 레이저 공격 첫 구현 | `PlayerMovement.cs` 외 1 |
| 03.10 | `9215e2f1` | **몬스터** · 일반 몬스터 이미지 적용 | `PlayerStats.cs` 외 1 |
| 03.10 | `873bc33d` | **몬스터** · 몬스터 공격과 공격 장판 수정 중간 저장 | `LaserAnimator.cs` 외 5 |
| 03.10 | `9e1e576a` | **보스** · 임시 레이저 애니메이터 제거, 보스 스킬 정리 | `TigerBossSkills_JW.cs` 외 3 |
| 03.10 | `2bde9a29` | **풀링** · 오브젝트 풀링 첫 단계 (IPoolable, Photon 프리팹 풀) | `PhotonPrefabPool_JW.cs` 외 5 |
| 03.11 | `af87ef0b` | **풀링** · Photon 풀 초기화 보강, 하단 UI 수정 | `PhotonPrefabPool_JW.cs` 외 2 |
| 03.12 | `dfb3b327` | **풀링** · 플레이어 투사체 풀링 적용, LevelManager에 OnLevelUp 이벤트 추가 | `PlayerProjectilePool_JW.cs` 외 5 |
| 03.12 | `9cae4787` | **풀링** · 보스전 전환 시 남아 있던 투사체 정리 | `BossCutsceneManager.cs` 외 1 |
| 03.12 | `b392025b` | **UI** · 궁극기 쿨타임과 아이콘 검은 가림막 표시 | `UltIconBlackFill_JW.cs` 외 1 |
| 03.12 | `a663b401` | **보스** · 이펙트 이미지 추가, 보스 공격 개편 준비 | `TigerBossSkills_JW.cs` 외 5 |
| 03.12 | `7a878a47` | **풀링** · 풀 구조 재설정 (PoolBootstrap 추가) | `PoolBootstrap_JW.cs` 외 3 |
| 03.16 | `4216caa9` | **풀링** · 투사체·몬스터의 풀 반환 경로 수정 | `PhotonPrefabPool_JW.cs` 외 7 |
| 03.16 | `228e54f3` | **풀링** · 풀링을 생성·파괴 대신 활성화·비활성화 방식으로 변경 | `PhotonPrefabPool_JW.cs` 외 8 |
| 03.16 | `61b221f9` | **보스** · 보스 공격 판정을 콜라이더 히트박스로 옮기기 시작 | `BossHitbox_JW.cs` 외 2 |
| 03.16 | `fc7f4f66` | **보스** · 공격 장판 개편 중간 저장 (피해 판정 미연결 상태) | `TigerBossSkills_JW.cs` 외 2 |
| 03.16 | `bf73ad56` | **보스** · 히트박스 판정 수정 | `BossHitbox_JW.cs` 외 1 |
| 03.17 | `91f5374a` | **보스** · 히트박스와 공격 장판 개편 | `TigerBossSkills_JW.cs` |
| 03.17 | `bd57e113` | **연출** · 몬스터·보스 이펙트와 사운드 틀 추가, GIF 애니메이션 에셋 도입 | `GifAnimator.cs` 외 22 |
| 03.19 | `a780baa1` | **연출** · 사서 캐릭터 애니메이션, 플레이어 걷기 스프라이트 | `PlayerGridWalkSprite_JW.cs` 외 6 |
| 03.19 | `ab620d00` | **보스** · 칼날 투사체 풀링 적용 | `BossBladeProjectile_JW.cs` 외 4 |
| 03.23 | `82d6940f` | **환경** · 스프라이트 PPU 320 → 32로 통일 | 에셋 25개 |
| 03.23 | `5617ff5e` | **보스** · 돌진 공격이 맞지 않던 문제 수정 | `TigerBossSkills_JW.cs` 외 5 |
| 03.23 | `2d23b14b` | **몬스터** · 최신 기획서 기준으로 일반 몬스터 수치·투사체 수정 | `PlayerMovement.cs` 외 3 |
| 03.23 | `083640c5` | **보스** · 돌진 화살표 연출 추가, RPC 지연으로 스킬이 겹쳐 시작되는 것 방지 | `TigerBossSkills_JW.cs` |
| 03.24 | `cc453354` | **보스** · 칼날 투사체 방향 오류 수정, 화면 밖 적 비활성화(컬링) | `EnemyFieldCulling_JW.cs` 외 5 |
| 03.24 | `e27f9ab9` | **보스** · 보스 1차전 완성 | `TigerBossSkills_JW.cs` |
| 03.24 | `ee15d6ec` | **환경** · 테스트 씬에 작업 합치기 | 에셋 12개 |
| 03.24 | `077f2122` | **보스** · 보스 2차전 작업 | `TigerBossSkills_JW.cs` 외 2 |
| 03.24 | `5c55e766` | **보스** · 2차전 포효 히트박스 추가 | `TigerBossSkills_JW.cs` 외 1 |
| 03.24 | `73f510f4` | **보스** · 2차전 포효 히트박스 수정 | `TigerBossSkills_JW.cs` |
| 03.24 | `fec8aa7c` | **보스** · 호랑이 보스 1차 완성 | `TigerBossSkills_JW.cs` |
| 03.25 | `fcc547be` | **보스** · 튜토리얼 보스 (호랑이 보스에서 2차전 제외) | `TigerBossTutorial_JW.cs` 외 1 |
| 03.25 | `11b4c26a` | **풀링** · 인게임 풀링 방식 수정 | `PoolBootstrap_JW.cs` 외 2 |
| 03.25 | `a360eb41` | **연출** · 보스 애니메이션 생성기와 보스 애니메이션 적용 | `BossAnimationGenerator.cs` 외 2 |
| 03.25 | `d0e6ad3c` | **연출** · 몬스터 피격 시 데미지 숫자 표시 | `EnemyHitFlashOverlay_JW.cs` 외 2 |
| 03.26 | `1dc7525b` | **연출** · 플레이어 외곽선 이미지 교체 | 에셋 8개 |
| 03.26 | `04ff1ed1` | **연출** · 일반 몬스터 피격 시 0.05초 흰색 플래시 | `EnemyHitFlashOverlay_JW.cs` 외 3 |
| 03.26 | `feebaf9e` | **연출** · 보스 애니메이션 생성기 수정 | `BossAnimationGenerator.cs` |
| 03.26 | `41248096` | **연출** · 보스 이펙트 스프라이트 재분할 | `Weapon.cs` 외 2 |
| 03.26 | `b9f69452` | **연출** · 플레이어 이펙트 스프라이트 재분할 | 에셋 12개 |
| 03.26 | `95737ad9` | **연출** · 몬스터 이펙트 스프라이트 재분할 | 에셋 2개 |
| 03.26 | `f48f4ef3` | **연출** · 전체 이펙트 VFX 제작, 스프라이트 시트 애니메이션 스크립트 | `SimpleSpriteAnim_JW.cs` 외 1 |
| 03.26 | `b8cce25a` | **보스** · 장판 확장을 '속도'에서 '도달 시간' 기준으로 변경, 칼날 크기·스폰 오프셋 정리 | `TigerBossSkills_JW.cs` 외 1 |
| 03.28 | `98b1a825` | **보스** · 난폭한 칼날 표시 크기 배율 필드 추가 | `TigerBossSkills_JW.cs` |
| 03.30 | `8e24bfb9` | **보스** · 공격별 이펙트 위치·크기·회전 보정값 분리 | `TigerBossSkills_JW.cs` |
| 03.30 | `3478136e` | **보스** · 호랑이 보스 프리팹 수정 | 에셋 1개 |
| 03.30 | `80d93a4d` | **보스** · 포효 히트박스 수정, 플레이어 투사체 풀 반환 오류 수정 | `TigerBossSkills_JW.cs` 외 3 |
| 03.30 | `6050d8c2` | **풀링** · 일반 몬스터 풀링 오류 수정, 사서 궁극기 스크립트 추가 | `FieldQuestManager.cs` 외 8 |
| 03.30 | `e625743d` | **보스** · 칼날 3발 중 2발만 나가던 문제 수정 | `TigerBossSkills_JW.cs` 외 1 |
| 03.30 | `0822496d` | **보스** · 돌진 후 휩쓸기 히트박스 수정 | `TigerBossSkills_JW.cs` |
| 03.30 | `a019ef3e` | **보스** · 2차전 패턴 수정 | `TigerBossSkills_JW.cs` |
| 03.30 | `32d0fa23` | **보스** · 디버그 로그 제거 | `TigerBossSkills_JW.cs` |
| 03.30 | `e3e23c0d` | **보스** · 2차전 칼날 투사체 오류 추적 | `TigerBossSkills_JW.cs` |
| 03.30 | `ffac0fce` | **환경** · 몬스터 테스트 씬 수정 | 에셋 1개 |
| 03.31 | `1d59941f` | **풀링** · 칼날 오류 원인은 풀 크기 부족 → 풀 개수 증가로 해결 | `SimpleSpriteAnim_JW.cs` 외 2 |
| 03.31 | `abcffe25` | **보스** · 보스 차징 준비 중 테스트가 멈추던 문제 수정 | `UltimateAction_Causality_JW.cs` 외 1 |
| 03.31 | `512a1787` | **보스** · 돌진 이펙트 수정 | `TigerBossSkills_JW.cs` |
| 03.31 | `dd494c98` | **플레이어** · 궁극기 해금 시 특성창이 함께 뜨던 문제 수정 | `PlayerMovement.cs` 외 4 |
| 03.31 | `44b3af88` | **연출** · 플레이어 대시 이펙트 | `PlayerMovement.cs` 외 1 |
| 03.31 | `a49ca4cf` | **환경** · 빌드 오류 수정 (자폭 몬스터 정리) | `MonsterSelfDestruct_JW.cs` 외 4 |
| 03.31 | `e9630308` | **연출** · 플레이어 실드 이펙트 | `PlayerHealth.cs` 외 1 |
| 03.31 | `2419027c` | **연출** · 일반 차징 레이저 이펙트 | `PlayerHealth.cs` 외 7 |
| 03.31 | `17748e44` | **연출** · 차징 레이저 스프라이트 수정 | `PlayerMovement.cs` 외 1 |
| 03.31 | `237e3091` | **연출** · 궁극기 레이저 이펙트 | `UltimateAction_Causality_JW.cs` 외 3 |

</details>

<a id="202604"></a>
<details><summary><b>2026.04</b> · 65커밋</summary>

| 날짜 | 커밋 | 작업 내용 | 파일 |
|---|---|---|---|
| 04.01 | `c60a11b9` | **연출** · 일반 몬스터 애니메이션, 사망 시 행동·충돌 먼저 차단 | `EnemyHealth.cs` 외 3 |
| 04.01 | `38e880e6` | **몬스터** · 자폭 몬스터 예고 장판 → 피해 판정 → 폭발 → 페이드아웃 순서 처리 | `MonsterSelfDestruct_JW.cs` 외 3 |
| 04.01 | `c98bc27e` | **UI** · 인게임 UI 갱신 (타이머, 차징 UI), 몬스터 투사체 수명 처리 | `PlayerMovement.cs` 외 3 |
| 04.01 | `7dbdadbf` | **UI** · 캐릭터 머리 위 차징 슬라이더 연결 | `PlayerMovement.cs` |
| 04.01 | `0643d7b6` | **UI** · 보스 체력 표시와 궁극기 쿨타임 표시를 게임 상태에 연결 | `PlayerStats.cs` 외 4 |
| 04.01 | `338d6782` | **환경** · 빌드 설정 변경 | 에셋 1개 |
| 04.01 | `88a15c3d` | **환경** · 빌드에서 이펙트가 보이지 않던 문제 수정 | `EnemyHitFlashOverlay_JW.cs` 외 5 |
| 04.02 | `91e9e2e5` | **환경** · 텍스처 메타 일괄 수정 에디터 도구, 스프라이트 외곽선 오류 방지 | `TextureMetaFixer_RC.cs` 외 8 |
| 04.06 | `19dc87ef` | **환경** · 테스트 씬 진입 시 스프라이트 외곽선 생성 오류 제거 | 에셋 2개 |
| 04.06 | `1a1d73ec` | **환경** · 테스트 씬 AbilitySelectManager 연결 복구 | 에셋 1개 |
| 04.06 | `abcdda49` | **연출** · 피격 플래시가 그림자 대신 몸통 스프라이트에 붙도록 수정, 풀 비었을 때 폴백 로그 | `EnemyHitFlashOverlay_JW.cs` 외 3 |
| 04.06 | `865587bc` | **연출** · 일반 몬스터 원형 그림자 | `EnemyHealth.cs` 외 1 |
| 04.06 | `0f22f98c` | **연출** · 플레이어 투사체 애니메이션 변경 | `SimpleSpriteAnim_JW.cs` 외 8 |
| 04.06 | `61c9d941` | **연출** · 몬스터 피격 플래시가 바라보는 방향과 맞지 않던 문제 수정 | `EnemyHitFlashOverlay_JW.cs` 외 5 |
| 04.06 | `21df44bc` | **몬스터** · 몬스터 투사체 트레일, 몬스터별 투사체 풀 분리 | `MonsterProjectile_JW.cs` 외 2 |
| 04.06 | `74cc609b` | **연출** · 피격 흰색 플래시 복원 | `EnemyHitFlashOverlay_JW.cs` |
| 04.06 | `594c94bf` | **연출** · 피격 흰색 플래시 복원 (자폭 몬스터 포함) | `EnemyHitFlashOverlay_JW.cs` 외 1 |
| 04.06 | `981e0f7a` | **몬스터** · 화면 밖 비활성화 시 그림자가 남던 문제 수정 | `EnemyHealth.cs` 외 3 |
| 04.06 | `1fe8dd65` | **환경** · 씬 설정 저장 | 에셋 2개 |
| 04.06 | `845c8b1f` | **플레이어** · 보호막이 있으면 몬스터를 통과하도록 물리 레이어 전환 | `PlayerHealth.cs` 외 1 |
| 04.07 | `34a11e5e` | **플레이어** · 궁극기 수정 시작 (에셋 전체 리임포트 포함) | `PlayerStats.cs` 외 4 |
| 04.07 | `831f0d42` | **플레이어** · 궁극기 수정 | `PlayerMovement.cs` 외 5 |
| 04.07 | `e6465d95` | **멀티** · 잘못된 ViewID로 RPC를 호출하지 않도록 방어 | `PlayerMovement.cs` |
| 04.07 | `0154f173` | **보스** · 보스 컷신·플레이어 체력 관련 버그 수정 | `PlayerMovement.cs` 외 4 |
| 04.07 | `1edfe1bb` | **환경** · 빌드에서 이펙트 애니메이션이 재생되지 않던 문제 수정 | `TigerBossSkills_JW.cs` 외 2 |
| 04.08 | `2ec4619e` | **연출** · 보스 애니메이션 클립 재제작 | 에셋 95개 |
| 04.08 | `44975224` | **보스** · 공격 방향을 애니메이터에 먼저 전달, 이펙트 참조 누락 시 리소스 로드 | `TigerBossSkills_JW.cs` |
| 04.08 | `94e5df52` | **연출** · 사운드 풀 확대, 타격음 쿨타임·확률 샘플링으로 소리 뭉개짐 방지 | `TigerBossSkills_JW.cs` 외 2 |
| 04.09 | `4aeef263` | **연출** · 보스 스프라이트가 뭉개져 보이던 문제 수정 | `TigerBossSkills_JW.cs` |
| 04.09 | `e837b0cd` | **UI** · 차징 공격 중에만 차징 슬라이더 표시 | `PlayerMovement.cs` |
| 04.09 | `7b49cd05` | **연출** · 히트스톱을 피격 플래시 페이드아웃으로 교체, 이펙트는 플래시 대상에서 제외 | `PlayerMovement.cs` 외 3 |
| 04.09 | `d6584036` | **연출** · 피격 플래시 방향 수정 | `EnemyHitFlashOverlay_JW.cs` |
| 04.09 | `9c27d9f1` | **UI** · 플레이어 HUD 매니저 분리 (좌상단 스탯) | `GameManager.cs` 외 2 |
| 04.10 | `753f0cdd` | **UI** · 플레이어 체력·실드 UI | 에셋 1개 |
| 04.10 | `801ff1f8` | **UI** · 하단 캔버스 수정 | 에셋 1개 |
| 04.10 | `feff1064` | **연출** · 차징 이펙트를 공격 방향에 따라 캐릭터 앞뒤로 배치, 쿨타임 비율 UI 전달 | `UltIconBlackFill_JW.cs` 외 2 |
| 04.11 | `a5ea418a` | **보스** · 시전 종료 전 이펙트 표시, 준비 후 전방 반원 판정 | `TigerBossSkills_JW.cs` |
| 04.11 | `0cfa0406` | **보스** · 페이즈별 공격 후보를 섞어 차례로 꺼내는 방식 도입 | `TigerBossSkills_JW.cs` |
| 04.11 | `6b5dd2dd` | **보스** · 무작위 후보 목록 제거 → 거리와 직전 스킬로 다음 공격 선택 | `TigerBossSkills_JW.cs` |
| 04.11 | `af097f72` | **보스** · 돌진 예고 이펙트 시점 조정, 같은 트리거 중복 실행 방지 | `TigerBossSkills_JW.cs` |
| 04.11 | `6d20a7f2` | **UI** · 테스트 씬 UI 수정 | 에셋 2개 |
| 04.11 | `40ce513d` | **보스** · 돌진·시전 상태로 페이즈를 추정하던 코드를 현재 페이즈 조회로 교체 | `TigerBossSkills_JW.cs` |
| 04.11 | `ea155ac1` | **연출** · 일반 몬스터 애니메이션 클립과 컨트롤러 | 에셋 38개 |
| 04.11 | `f30ba38d` | **연출** · 몬스터 애니메이션 스크립트 추가, 기존 AI와 연결 | `MonsterAnimator_JW.cs` 외 5 |
| 04.11 | `acec2077` | **몬스터** · 공격 전 이동 트리거 초기화, 원거리 공격 모션과 발사 사이 대기 | `MonsterRangedAttack_JW.cs` 외 2 |
| 04.11 | `be129566` | **몬스터** · 원거리 발사 대기를 고정 초 → 애니메이션 프레임·FPS 계산으로 변경 | `MonsterRangedAttack_JW.cs` |
| 04.11 | `ff71f1a3` | **보스** · 호랑이 보스 프리팹 수정 | 에셋 1개 |
| 04.11 | `29bef6ef` | **몬스터** · 자폭 몬스터 프리팹 보정 | 에셋 3개 |
| 04.11 | `6607d4c2` | **플레이어** · 조준 위치를 Transform.position → Collider2D.bounds.center로 변경 | `Weapon.cs` |
| 04.12 | `8775c573` | **보스** · 대기 상태인데 스킬 실행 표시가 남아 공격이 막히는 경우 해제 | `TigerBossSkills_JW.cs` 외 1 |
| 04.12 | `e7dd7b9c` | **연출** · Y좌표 기준 정렬 (그림자 −1, 본체 0, 이펙트 +1) | `BossAI_JW.cs` 외 3 |
| 04.12 | `8ea420ff` | **보스** · 근거리에서 칼날을 먼저 쓰지 않아도 할퀴기를 고르도록 조건 완화 | `TigerBossSkills_JW.cs` |
| 04.12 | `e35447a7` | **보스** · 2페이즈 원거리 분기의 포효·돌진 선택 조건 조정 | `TigerBossSkills_JW.cs` 외 1 |
| 04.12 | `1035a474` | **플레이어** · 궁극기 지속 시간에 맞춘 보호막 생성·유지·소멸 | `UltimateAction_Causality_JW.cs` |
| 04.12 | `5c303b84` | **UI** · 하단 캔버스 수정 | 에셋 1개 |
| 04.12 | `6976c396` | **UI** · 보스전 시작 시 타이머 대신 보스 체력바 표시 | `EnemySpawner.cs` 외 4 |
| 04.12 | `d9e008bb` | **연출** · 레벨업 이펙트 (플레이어별 위치, 표시 순서 보정) | `LevelManager.cs` 외 1 |
| 04.12 | `a60f07f1` | **플레이어** · 플레이어 프리팹 수정 | 에셋 1개 |
| 04.12 | `fa56d972` | **연출** · 도망 몬스터·파괴 오브젝트 스프라이트 교체 | 에셋 8개 |
| 04.22 | `d885785e` | **몬스터** · 필드 퀘스트와 몬스터 스폰 연결 수정 | `FieldQuestManager.cs` 외 1 |
| 04.22 | `a2e9be0f` | **몬스터** · 자폭 이펙트 중심축 수정 | `EnemyHealth.cs` 외 4 |
| 04.22 | `818b7cbe` | **몬스터** · 몬스터 컬링·자폭·스폰 버그 수정 | `MonsterSelfDestruct_JW.cs` 외 5 |
| 04.29 | `0f3ed019` | **플레이어** · 차징 레이저의 실제 시각적 길이를 조립 결과로 확정 | `PlayerMovement.cs` 외 4 |
| 04.29 | `d472effd` | **플레이어** · 레이저 스프라이트 회전 보정 시 길이·두께 축이 바뀌는 문제 수정 | `PlayerMovement.cs` |
| 04.29 | `9eaf437b` | **몬스터** · 몬스터가 작게 스폰되던 문제 수정, 사운드 매니저 정리 | `PlayerMovement.cs` 외 10 |

</details>

<a id="202605"></a>
<details><summary><b>2026.05</b> · 49커밋</summary>

| 날짜 | 커밋 | 작업 내용 | 파일 |
|---|---|---|---|
| 05.02 | `1f060ec3` | **플레이어** · 호랑이 플레이어 작업 중간 저장 (캐릭터 데이터·무기 컨트롤러) | `PlayerMovement.cs` 외 4 |
| 05.02 | `0e990cb2` | **플레이어** · 호랑이 캐릭터 SO 생성, 중복 Resources 폴더 삭제 | `Weapon.cs` 외 1 |
| 05.02 | `d96f766f` | **플레이어** · 호랑이 플레이어 작업 중간 저장 | 에셋 4개 |
| 05.02 | `4f06fa28` | **연출** · 피격 플래시 시간 조정 | `EnemyHitFlashOverlay_JW.cs` |
| 05.02 | `0ff068c6` | **UI** · 인게임 진입 5초 만에 퀘스트창이 뜨던 문제 수정 | `FieldQuestManager.cs` |
| 05.03 | `8e89cfe4` | **연출** · 플레이어 피벗을 발밑으로 옮긴 뒤 이펙트가 몸 아래에 나오던 문제 수정 | `PlayerMovement.cs` 외 3 |
| 05.03 | `83f4be4b` | **연출** · 타일맵·몬스터 레이어 조정, Y축 정렬 스크립트 | `YAxisSpriteSort_JW.cs` 외 5 |
| 05.04 | `203632ad` | **몬스터** · 도망 몬스터의 구조물 회피 (스프라이트 Bounds + CircleCast), 플레이 영역 경계 | `EnemyAI.cs` 외 4 |
| 05.04 | `abdd0e87` | **연출** · 도망 몬스터 애니메이션 | `FleeingEnemy.cs` 외 1 |
| 05.04 | `77d3f160` | **몬스터** · 도망·구조물 몬스터 수정 | `EnemyAI.cs` 외 8 |
| 05.04 | `3b75c888` | **연출** · 그림자 수정 | 에셋 4개 |
| 05.06 | `6585baf3` | **연출** · 구조물 몬스터 애니메이션 | `EnemyHealth.cs` |
| 05.06 | `0076ca92` | **UI** · 필드 퀘스트 수정 | `FieldQuestManager.cs` |
| 05.06 | `d3a49260` | **연출** · 인게임 진입 시 타일맵이 보이지 않던 문제 수정 | 에셋 4개 |
| 05.06 | `c2fbec9a` | **멀티** · 일반·보스 몬스터에 PhotonAnimatorView 추가 (2P 화면 방향·애니메이션 동기화) | 에셋 15개 |
| 05.06 | `a7e3bb59` | **연출** · 보스 스프라이트 변경 | `EnemyAI.cs` 외 1 |
| 05.06 | `09915cdb` | **몬스터** · Awake에서 몬스터 크기를 두 배로 키우던 코드 삭제 | `EnemyHealth.cs` |
| 05.06 | `06a910c3` | **연출** · 몬스터 시각 원점 보정 (발밑 피벗과 몸통 중심 분리) | `TigerBossSkills_JW.cs` 외 4 |
| 05.13 | `5882e26f` | **보스** · 근접·원거리 분기 기준을 포효 범위로 통일, 포효를 무피해 연출로 변경 | `TigerBossSkills_JW.cs` 외 2 |
| 05.15 | `2e252d16` | **연출** · 보스 1차전 이펙트가 꺾여 보이던 문제 수정 | 에셋 2개 |
| 05.15 | `5a27cfd2` | **환경** · Grid 프리팹 수정 | 에셋 1개 |
| 05.15 | `19185363` | **보스** · 보스 분기 변경 되돌리기 시도 (작업물 손실 복구 과정) | `TigerBossSkills_JW.cs` 외 2 |
| 05.15 | `66b4c178` | **보스** · 위 되돌리기 취소 | `TigerBossSkills_JW.cs` 외 2 |
| 05.15 | `5c69d8ea` | **보스** · 보스 분기 변경 되돌리기 재시도 | `TigerBossSkills_JW.cs` 외 2 |
| 05.15 | `6a26b260` | **보스** · 복구 과정 중간 저장 | 에셋 3개 |
| 05.15 | `7d96cd5e` | **보스** · 위 커밋 되돌림 | 에셋 3개 |
| 05.15 | `5b605c03` | **보스** · 위 커밋 되돌림 | `TigerBossSkills_JW.cs` 외 2 |
| 05.15 | `48a46db8` | **보스** · 보스 분기 변경 되돌리기 재시도 | `TigerBossSkills_JW.cs` 외 2 |
| 05.15 | `11429ae2` | **보스** · 복구 과정 중간 저장 | 에셋 1개 |
| 05.15 | `9d5cb2bb` | **보스** · 작업물 손실 확인, 재작업 시작 | 에셋 2개 |
| 05.16 | `40992fd9` | **보스** · 재작업: 포효 범위 공통 분기, 원거리 스킬 순서 플래그 정리 | `TigerBossSkills_JW.cs` 외 2 |
| 05.16 | `9442590b` | **보스** · 자식 VFX를 몸통 중심 기준으로 붙이도록 회전축 분리 | `MonsterSelfDestruct_JW.cs` 외 4 |
| 05.17 | `5d004ff5` | **보스** · 호랑이 보스 프리팹 수정 | 에셋 1개 |
| 05.17 | `b6d08ad2` | **보스** · 보스 재작업 | `TigerBossSkills_JW.cs` 외 2 |
| 05.17 | `5e304337` | **보스** · 포효 히트박스 트리거와 보스 버그 수정 | `TigerBossSkills_JW.cs` 외 1 |
| 05.17 | `0ba02e09` | **연출** · 일반 몬스터 폭발 이펙트 | `MonsterBasicAI_JW.cs` 외 2 |
| 05.17 | `d92ac9eb` | **연출** · 일반 몬스터 사운드, 자폭 VFX 수정 | `MonsterSelfDestruct_JW.cs` |
| 05.17 | `3cbfa127` | **연출** · 일반 몬스터 사운드 수정 | 에셋 3개 |
| 05.19 | `8ad7e3d3` | **연출** · 포효 VFX가 보스를 따라다니지 않게 수정 | `TigerBossSkills_JW.cs` |
| 05.19 | `4d44e31c` | **보스** · 할퀴기 도중 타깃 방향이 바뀌면 애니메이션만 멈칫하던 문제 수정 | `TigerBossSkills_JW.cs` |
| 05.19 | `f2899528` | **환경** · 테스트 씬 수정 | 에셋 1개 |
| 05.20 | `17192f25` | **몬스터** · 자폭 몬스터 빨간 예고 표시가 잘려 보이던 문제 수정 | `MonsterSelfDestruct_JW.cs` |
| 05.20 | `865ba2f7` | **연출** · 자폭 이펙트가 더 빨리 사라지게 조정 | `MonsterSelfDestruct_JW.cs` |
| 05.27 | `f70caceb` | **연출** · 플레이어 레이저 VFX, 원거리 몬스터 발사 연출 수정 | `PlayerMovement.cs` 외 2 |
| 05.27 | `64ffbc71` | **환경** · 리소스 정리 커밋 되돌림 (참조 깨짐) | 에셋 183개 |
| 05.27 | `26d9b839` | **환경** · PPU 통일·리소스 정리 커밋 되돌림 (참조 깨짐) | 에셋 327개 |
| 05.27 | `6a9c5710` | **보스** · 보스 히트박스 수정 | 에셋 6개 |
| 05.30 | `ebea9fc4` | **멀티** · 2P 화면에서 몬스터가 버벅이던 문제 수정, 분할형 빔 VFX | `TigerBossSkills_JW.cs` 외 3 |
| 05.30 | `3afa9271` | **풀링** · 로컬 풀이 비면 Resources 폴백, 리소스 경로 캐싱 | `SimpleSpriteAnim_JW.cs` 외 6 |

</details>

<a id="202606"></a>
<details><summary><b>2026.06</b> · 25커밋</summary>

| 날짜 | 커밋 | 작업 내용 | 파일 |
|---|---|---|---|
| 06.02 | `4be4ddb1` | **멀티** · 2P 화면에서 호스트 차징 VFX 방향 수정 시도 | 에셋 2개 |
| 06.02 | `878dab88` | **멀티** · 위 수정 되돌림 | 에셋 2개 |
| 06.02 | `8f90684c` | **플레이어** · 궁극기 중 벽을 통과하던 문제 수정 | `PlayerStats.cs` |
| 06.02 | `807cbd99` | **몬스터** · 사망 연출 종료 처리를 마스터·비마스터로 분리, 자폭 피해 판정 정리 | `MonsterSelfDestruct_JW.cs` 외 2 |
| 06.05 | `1c1eacb2` | **플레이어** · 플레이어 프리팹 수정 | 에셋 1개 |
| 06.10 | `16e00211` | **몬스터** · 도망 몬스터·구조물 몬스터 SO 추가 | 에셋 5개 |
| 06.10 | `7073adbb` | **몬스터** · 일반 몬스터 SO에서 스탯을 읽는 구조로 정리 | `NormalMonsterDataResolver_JW.cs` 외 8 |
| 06.10 | `b35baeaa` | **몬스터** · 몬스터 스탯 적용 스크립트 수정 | `NormalMonsterStatApplier_JW.cs` |
| 06.15 | `dcc17687` | **플레이어** · 호랑이 플레이어 스크립트 초안과 애니메이션 | `UltimateAction_Causality_JW.cs` 외 2 |
| 06.15 | `ca9d3d7a` | **연출** · 호랑이 애니메이션 완성 | `PlayerMovement.cs` |
| 06.16 | `652be0bf` | **플레이어** · 호랑이 투사체 변경, 오프라인 테스트 부트스트랩 | `KJWOfflineTestBootstrap_JW.cs` 외 3 |
| 06.16 | `8f4336a1` | **연출** · 호랑이 돌진 VFX | `PlayerMovement.cs` |
| 06.16 | `7bd6e356` | **연출** · 호랑이 차징 이펙트 | `PlayerMovement.cs` |
| 06.16 | `b2cb7aa8` | **플레이어** · 호랑이 할퀴기 차징 공격 | `PlayerMovement.cs` 외 6 |
| 06.16 | `43e54d55` | **플레이어** · 할퀴기 차징 히트박스 크기 조절 | `PlayerMovement.cs` |
| 06.16 | `9a550490` | **플레이어** · 호랑이 SO 수정 | `GameDataHandler.cs` 외 4 |
| 06.16 | `08cf6206` | **보스** · 보스 칼날 장판 임시 교체 | `UltimateAction_Causality_JW.cs` 외 3 |
| 06.17 | `de45efa9` | **보스** · 장판 크기 필드 정리 (레거시 필드 정의) | `TigerBossSkills_JW.cs` 외 1 |
| 06.17 | `21a3f7da` | **보스** · 보스 스킬 정리 | `TigerBossSkills_JW.cs` |
| 06.17 | `d1d09dbb` | **몬스터** · 소형 몬스터 제작 | 에셋 13개 |
| 06.17 | `9d2093c3` | **몬스터** · 소형 몬스터 풀 등록, 호랑이 이동 속도 6.5 | 에셋 6개 |
| 06.17 | `47f37e15` | **플레이어** · 호랑이 프리팹 수정 | 에셋 1개 |
| 06.17 | `15dc8653` | **플레이어** · 호랑이 차징 히트박스 조정 | 에셋 2개 |
| 06.17 | `1283b305` | **몬스터** · 소형 몬스터 크기 고정 | 에셋 2개 |
| 06.17 | `d61484a1` | **환경** · 빌드 오류 수정 | `PlayerStats.cs` |

</details>

<a id="202607"></a>
<details><summary><b>2026.07</b> · 16커밋</summary>

| 날짜 | 커밋 | 작업 내용 | 파일 |
|---|---|---|---|
| 07.15 | `5a96d0fd` | **플레이어** · 대시 잔상, 쿨타임 완료 시 아이콘 점멸, '가벼운 발걸음' 특성 (대시 횟수 증가) | `UltIconBlackFill_JW.cs` 외 4 |
| 07.15 | `b3d1c9bf` | **UI** · 대시가 남아 있으면 다음 충전 중 가림막을 반투명하게 표시 | `PlayerMovement.cs` 외 1 |
| 07.22 | `bd06d291` | **플레이어** · 플레이어 시스템 개편 시작 | `EnhanceSelectManager.cs` 외 12 |
| 07.23 | `58966c9b` | **UI** · 강화 선택 UI 작업 | `EnhanceSelectManager.cs` 외 6 |
| 07.23 | `daee1315` | **UI** · 레벨업 창 UI 완성 | `EnhanceSelectManager.cs` 외 4 |
| 07.23 | `21e5c0b6` | **플레이어** · 사서 캐릭터 개편 | `PlayerMovement.cs` 외 1 |
| 07.23 | `bb4798a9` | **UI** · 깨지는 UI 제거 | `UltIconBlackFill_JW.cs` 외 3 |
| 07.23 | `a04f0065` | **UI** · 강화 단계 HUD 추가 | `EnhanceStageHUD.cs` 외 1 |
| 07.24 | `6bb40eda` | **플레이어** · 궁극기 3단계 구현 | `UltimateAction_Causality_JW.cs` 외 1 |
| 07.24 | `b46dd2a2` | **UI** · UI 스프라이트 수정 | 에셋 3개 |
| 07.24 | `74ccfb19` | **연출** · 궁극기 레이저 사운드 | `UltimateAction_Causality_JW.cs` |
| 07.24 | `6cb9c88f` | **연출** · 차징 레이저 스프라이트 잘림 수정 | `SimpleSpriteAnim_JW.cs` 외 6 |
| 07.24 | `5c5025ef` | **플레이어** · 보스전 대화창 중 궁극기가 발동되던 문제 수정 | `PlayerStats.cs` 외 1 |
| 07.24 | `2189b8cf` | **멀티** · 멀티에서 레벨업 UI가 동기화되지 않던 문제 수정 | `EnhanceSelectManager.cs` 외 2 |
| 07.27 | `5e2737a0` | **UI** · 궁극기 키 표시 이미지 교체 | 에셋 4개 |
| 07.29 | `68a86f90` | **플레이어** · 차징 공격이 궁극기 전용 탄 소거를 실행하던 문제 수정 | `PlayerMovement.cs` 외 2 |

</details>

<a id="202608"></a>
<details><summary><b>2026.08</b> · 28커밋</summary>

| 날짜 | 커밋 | 작업 내용 | 파일 |
|---|---|---|---|
| 08.05 | `3099ae1c` | **보스** · 포효 히트박스 축소 | 에셋 1개 |
| 08.05 | `ed3aa260` | **UI** · 상태이상 아이콘 표시 일관성 수정 | `PlayerMovement.cs` |
| 08.05 | `6fda27e0` | **보스** · 포효 히트박스 축소 (재적용) | 에셋 1개 |
| 08.05 | `94b5eeef` | **UI** · 상태이상 아이콘 표시 일관성 수정 (재적용) | `PlayerMovement.cs` |
| 08.12 | `1f4c1817` | **UI** · 무적 상태이상 아이콘 슬롯 연결 | `PlayerMovement.cs` 외 2 |
| 08.12 | `a206993c` | **UI** · 사용하지 않는 상태 텍스트 코드 정리 | `PlayerHealth.cs` |
| 08.12 | `f490e02f` | **연출** · 호랑이 보스 인트로 애니메이션 | 에셋 11개 |
| 08.12 | `7b7421e8` | **플레이어** · 차징 공격 레벨업 로직 수정 | `PlayerMovement.cs` 외 6 |
| 08.12 | `3011b7b8` | **환경** · 테스트 씬 수정 | 에셋 1개 |
| 08.12 | `493ac190` | **UI** · 레벨업 창 차징 스킬 단계 표시를 별로 변경 | 에셋 1개 |
| 08.12 | `86dc9e85` | **플레이어** · 궁극기 로직 수정, 시크릿 무기 투사체 | `UltimateAction_Causality_JW.cs` 외 1 |
| 08.12 | `7e70f001` | **UI** · 레벨업 창 스킬 이미지 변경 | `UltimateAction_Causality_JW.cs` |
| 08.12 | `2bdaf7e1` | **UI** · 레벨업 창 이미지 원본 크기로 수정 | 에셋 20개 |
| 08.12 | `ad5ed3c8` | **환경** · 충돌난 병합 되돌림 | `MonsterSpawner_JW.cs` 외 5 |
| 08.12 | `632baebb` | **환경** · 테스트 씬 수정 | 에셋 1개 |
| 08.12 | `de077253` | **UI** · 인게임 레벨 UI 변경 | 에셋 8개 |
| 08.12 | `c8e6ab05` | **연출** · 호랑이 등장 애니메이션 | 에셋 1개 |
| 08.19 | `31aade49` | **플레이어** · 궁극기 단계 규칙 정리 (시작 1단, 퀘스트 완료마다 +1), 웨이브 매니저 자동 생성 | `PlayerStats.cs` 외 9 |
| 08.19 | `d023db4f` | **플레이어** · 궁극기 단계 규칙 수정 (1차 해금 · 2차 쿨60 · 3차 시크릿) | `PlayerStats.cs` 외 2 |
| 08.19 | `11027bab` | **플레이어** · 궁극기 버그 수정 | `PlayerStats.cs` 외 7 |
| 08.19 | `8483a673` | **UI** · 궁극기 아이콘 고정 | 에셋 4개 |
| 08.19 | `e19d2566` | **UI** · 레벨업 창 수정 | `LevelManager.cs` |
| 08.19 | `146d05cb` | **UI** · 레벨업 창 수정 되돌림 | `LevelManager.cs` |
| 08.19 | `b7b46f65` | **UI** · 인게임 궁극기 아이콘이 바뀌지 않게 고정 | `UltIconBlackFill_JW.cs` 외 1 |
| 08.19 | `5e3ecf46` | **몬스터** · 웨이브가 시작되지 않던 문제 수정 | 에셋 2개 |
| 08.19 | `4706cb02` | **보스** · 2차전 Rage 애니메이션 | `TigerBossSkills_JW.cs` 외 4 |
| 08.26 | `df2a4872` | **플레이어** · 2단 궁극기에서 3단 효과가 나오던 문제 수정, 무적 아이콘 제거 | `PlayerStats.cs` 외 1 |
| 08.26 | `54fef69d` | **플레이어** · 1·2단 궁극기 레이저가 가장 가까운 적을 조준, 레벨업 창이 뜨면 이펙트도 정지 | `UltimateAction_Causality_JW.cs` 외 1 |

</details>

<a id="202609"></a>
<details><summary><b>2026.09</b> · 9커밋</summary>

| 날짜 | 커밋 | 작업 내용 | 파일 |
|---|---|---|---|
| 09.10 | `d3bb44d9` | **플레이어** · 플레이어 특성 SO 추가 | `PlayerStats.cs` 외 4 |
| 09.12 | `bf8f510f` | **플레이어** · 특성 SO 추가·수정 | `AbilitySelectManager.cs` 외 2 |
| 09.17 | `1e70a3ae` | **플레이어** · 특성 수정 시도 | `EnhanceStageHUD.cs` 외 3 |
| 09.17 | `d0d4af62` | **플레이어** · 위 수정 되돌림 | `GameDataHandler.cs` |
| 09.18 | `afddba05` | **플레이어** · 특성 수정 완료 | `EnhanceStageHUD.cs` 외 2 |
| 09.18 | `b33a2e57` | **플레이어** · 특성 버그 수정 | 에셋 5개 |
| 09.19 | `3a1d67eb` | **데이터** · 특성 SO를 스프레드시트와 연동 (헤더 이름으로 열 찾기) | `AbilityCsvImporter.cs` 외 3 |
| 09.19 | `36da1410` | **플레이어** · 사서 기본 공격이 꺼질 때 보조 공격도 꺼지던 문제 수정 | `Weapon.cs` |
| 09.26 | `a490114c` | **플레이어** · 호랑이 플레이어 구현 (무기·투사체·캐릭터 데이터) | `PlayerMovement.cs` 외 10 |

</details>

<a id="202610"></a>
<details><summary><b>2026.10</b> · 15커밋</summary>

| 날짜 | 커밋 | 작업 내용 | 파일 |
|---|---|---|---|
| 10.01 | `6c4c30d7` | **플레이어** · 무기 소유권 판정 보강, 발사 간격 이상값 방어, 사서 차징 피해를 시간차로 분할 | `PlayerMovement.cs` 외 3 |
| 10.02 | `9953722a` | **플레이어** · 호랑이 4단 기본 공격 탄환 미표시 수정 (로컬 직접 발사, 무기 활성 조건 예외) | `PlayerMovement.cs` 외 8 |
| 10.03 | `3a135364` | **플레이어** · 호랑이 캐릭터 데이터 필드 정리, 확산각·궁극기 타수 데이터화 | `CharacterData.cs` 외 20 |
| 10.03 | `b11c5c86` | **플레이어** · 호랑이 플레이어 마무리 | `PlayerMovement.cs` 외 4 |
| 10.03 | `bbbf863e` | **플레이어** · 호랑이 플레이어 완성 | `EnhanceSelectManager.cs` 외 5 |
| 10.10 | `81f5cee2` | **데이터** · 빌드에서 특성 후보가 비던 문제 수정 (AbilityCommonPoolBuilder), 호랑이 차징 수정 | `EnhanceSelectManager.cs` 외 9 |
| 10.10 | `48d0b36d` | **플레이어** · 타수 분할 로직 변경, 원거리 몬스터 투사체 속도 4 | `MonsterRangedAttack_JW.cs` 외 3 |
| 10.10 | `181e5595` | **몬스터** · 원거리 몬스터 투사체 속도 4 | `NormalMonsterData.cs` |
| 10.22 | `319c048a` | **플레이어** · 탄속·발사 간격의 중복 배율 제거 (표·프리팹 값 그대로 사용) | `CharacterData.cs` 외 7 |
| 10.26 | `cf342515` | **플레이어** · 수치가 맞지 않던 부분 수정 | `PlayerMovement.cs` 외 1 |
| 10.27 | `30314d9e` | **데이터** · 플레이어 전투 시트 연동 (PlayerCombatCsvImporter, [CsvAttack] Attribute) | `PlayerCombatCsvImporter.cs` 외 12 |
| 10.27 | `435ffbe5` | **데이터** · 보스 데이터·보스 패턴 시트 연동 (BossCsvImporter) | `BossCsvImporter.cs` 외 8 |
| 10.27 | `38e2e1e0` | **데이터** · 시트 연동 수정 | `SheetSyncWindow.cs` 외 2 |
| 10.29 | `6f415eb1` | **UI** · 레벨업 창 단계 아이콘을 캐릭터 SO에서 읽도록 변경 | `EnhanceSelectManager.cs` 외 2 |
| 10.30 | `238471d1` | **환경** · 설정 파일 수정 | 에셋 2개 |

</details>

<a id="202611"></a>
<details><summary><b>2026.11</b> · 16커밋</summary>

| 날짜 | 커밋 | 작업 내용 | 파일 |
|---|---|---|---|
| 11.06 | `39d4f707` | **플레이어** · 투사체 발사 지점 앞으로 조정, UI 표기 수정 | `CharacterData.cs` 외 4 |
| 11.06 | `e544cfbd` | **UI** · 숙련도 궁극기 이미지 수정 | `CharacterData.cs` |
| 11.06 | `fcf45070` | **UI** · 특성창·레벨업 창 페이드 효과 | `AbilitySelectManager.cs` 외 1 |
| 11.07 | `36e4eaa5` | **보스** · 보스 사망 시 붙어 있던 오브젝트도 함께 제거 | `BossHealth.cs` 외 4 |
| 11.07 | `75ac4a50` | **플레이어** · 타수 분할 간격 0.1초 | `CharacterData.cs` 외 4 |
| 11.11 | `bc239254` | **플레이어** · 호랑이 할퀴기 이펙트가 따라오던 문제 수정, 대시 로직 변경 | `PlayerMovement.cs` 외 1 |
| 11.11 | `ef802447` | **데이터** · 이펙트·스킬 이펙트 시트 연동, 호랑이 대시 시트 수정 | `PlayerCombatCsvImporter.cs` 외 3 |
| 11.12 | `8cde4e58` | **보스** · 보스 쿨타임과 공격 간 시간 조정 | `TigerBossSkills_JW.cs` 외 1 |
| 11.13 | `fd801531` | **보스** · 보스 공통 스킬 구조 분리 (BossSkillsBase_JW) | `TigerBossSkills_JW.cs` 외 3 |
| 11.15 | `ffbf3d47` | **보스** · 자라 중간보스 초안 | `MidBossTurtle_JW.cs` 외 6 |
| 11.15 | `554ae94b` | **데이터** · 보스 소환 몬스터·캐릭터 테이블 시트 연동 | `BossSpawnMonsterCsvImporter.cs` 외 17 |
| 11.15 | `98756da6` | **데이터** · 플레이어 전투 시트 추가 연동 | `PlayerCombatCsvImporter.cs` 외 5 |
| 11.19 | `8a3184ac` | **환경** · 설정 수정 | 에셋 2개 |
| 11.25 | `dfa2695d` | **보스** · 중간보스 수치 수정, 먹물벌레 중·소형 몬스터 초안 | `BossSpawnedInkBugBase_JW.cs` 외 9 |
| 11.25 | `31bfb69a` | **데이터** · 먹물벌레 시트 연동 | `SheetSyncWindow.cs` |
| 11.27 | `a159bc3e` | **보스** · 자라 인식 범위를 빨간 장판으로 표시 | `MidBossTurtle_JW.cs` |

</details>

<a id="202612"></a>
<details><summary><b>2026.12</b> · 12커밋</summary>

| 날짜 | 커밋 | 작업 내용 | 파일 |
|---|---|---|---|
| 12.04 | `63f13f14` | **보스** · 자라 중간보스 개편, 먹물벌레 수정 | `MidBossTurtle_JW.cs` 외 9 |
| 12.04 | `5c12bd4d` | **보스** · 자라 깨물기 판정 수정 | `MidBossTurtle_JW.cs` |
| 12.04 | `176b17a4` | **보스** · 자라 깨물기 판정 재수정 | `MidBossTurtle_JW.cs` |
| 12.10 | `bbaaccdb` | **보스** · 보스 체력·레벨 관련 버그 수정 | `TigerBossSkills_JW.cs` 외 7 |
| 12.10 | `53cba40b` | **보스** · 보스 타깃 선택 구조를 BossAI로 통합 | `BossAI_JW.cs` 외 1 |
| 12.10 | `2afc85f4` | **플레이어** · 수치 조정, 플레이어 탐지 범위 표시 | `PlayerDetectRangeIndicator_JW.cs` 외 7 |
| 12.10 | `a2bd9b34` | **멀티** · 보스·몬스터가 멀티 화면에서 어긋나던 문제 수정 | `TigerBossSkills_JW.cs` 외 4 |
| 12.10 | `b2ba802d` | **환경** · Photon 서버 설정 변경 | 에셋 1개 |
| 12.10 | `5c165baf` | **보스** · 돌진이 벽을 통과하던 문제, 돌진 이펙트 방향 수정 | `TigerBossSkills_JW.cs` 외 2 |
| 12.10 | `c065f560` | **멀티** · 2P가 결과창에 남은 채 1P가 다시 시작하면 1P 화면이 멈추던 문제 수정 | `LobbyManager.cs` 외 2 |
| 12.16 | `eb77fddd` | **멀티** · 멀티에서 기본 공격·사서 보조 공격이 인원수만큼 중복으로 맞던 문제 수정 | `Projectile.cs` 외 1 |
| 12.17 | `b7688611` | **플레이어** · 장비 시스템 구현 (장비 드롭, 숙련도 데이터) | `EquipmentDropSet.cs` 외 13 |

</details>

---

**자료 기준** · 팀 저장소(비공개)의 Git 기록에서 제 계정의 커밋만 뽑았습니다 (병합 커밋 제외). 커밋 메시지가 짧거나 비어 있는 커밋은 실제 변경 코드를 확인하고 내용을 적었습니다. 커밋 번호는 원본 저장소의 식별자입니다.
