# The Lovernant

2D 뱀서라이크 로그라이트 액션 게임 **The Lovernant** (Unity 2022.3 URP 2D, C#) 소스 코드 저장소입니다.  
7대 죄악 능력을 조합해 빌드를 구성하며 웨이브와 보스를 공략하는 PC 게임으로, **2024 청강 크로니클(STAGE 25) 출품 및 STOVE 데모 출시**를 완료했습니다.

| 구분 | 링크 |
| --- | --- |
| 시연 영상 (YouTube) | https://www.youtube.com/watch?v=y0SS3rVHg70 |
| 데모 플레이 (STOVE) | https://store.onstove.com/ko/games/4460 |

<p align="center">
  <img src="docs/images/title.jpg" alt="The Lovernant 타이틀 화면" width="760">
</p>

---

## 1. 프로젝트 개요 및 담당 영역

- **장르 / 플랫폼**: 2D 뱀서라이크 로그라이트 액션 (PC)
- **개발 기간 / 규모**: 2024.06 ~ 2024.12 (11명 팀 프로젝트)
- **사용 기술**: Unity 2022.3 (URP 2D), C#, Spine, Wwise, Shader Graph, Cinemachine
- **담당 역할**: 클라이언트 메인 프로그래머 (인게임 C# 코드 전체), TA (이펙트 셰이더 제작 및 VFX 조립), Wwise 사운드 연동

| 직접 구현한 영역 | 팀원 작업물 (연동 범위) |
| --- | --- |
| - 인게임 C# 코드 전체 (능력 26종, 시너지 7종, 몬스터, 보스, 웨이브)<br>- 13개 빌드 씬 전환 흐름, 직렬화 세이브/로드, 컷신, 조건부 튜토리얼<br>- Shader Graph 범용/외곽선 이펙트 셰이더 2종 제작 및 VFX 프리팹 조립<br>- Wwise 게임 상태(RTPC) 사운드 연동 | - 게임 시스템 기획 및 밸런스 수치 설계<br>- 캐릭터 원화 및 Spine 리깅과 애니메이션<br>- 이펙트용 원화 스프라이트 제작<br>- 배경음과 효과음 오디오 리소스 제작 |

---

## 2. 핵심 코드 바로가기 (모듈별 연관 구조)

포트폴리오 본문과 코드 소개서에 수록된 핵심 시스템과 실제 연동되는 스크립트 경로입니다.

### 2-1. 능력 26종 / 시너지 7종 빌드 조합과 스탯 복원
- [`Ability.cs`](Assets/3-Scripts/Player/Ablity/Ability.cs) - 능력 26종 공통 추상 ScriptableObject 계층 (적용, 강화, 다음 레벨 미리보기)
- [`PlayerAbility.cs`](Assets/3-Scripts/Player/Ablity/PlayerAbility.cs) - 획득 시 원본 에셋을 메모리 사본(`Instantiate`)으로 복제해 디스크 원본 오염 차단
- [`IncreaseAttack.cs`](Assets/3-Scripts/Player/Ablity/Abilitys/Normal/IncreaseAttack.cs) - 직전 적용 증가분을 먼저 뺀 뒤 새 총합을 다시 더해 씬 전환 시 스탯 중복 누적 방지
- [`PlayerAbilityManager.cs`](Assets/3-Scripts/Player/PlayerModules/PlayerAbilityManager.cs) / [`AbilityManager.cs`](Assets/3-Scripts/Player/Ablity/AbilityManager.cs) - 레벨업 무작위 3선택지, 리롤, 동일 죄악 계열 합계 5 이상 시 시너지 자동 해금
- [`SynergyAbility.cs`](Assets/3-Scripts/Player/Ablity/SynergyAbility/SynergyAbility.cs) - 7대 죄악 고유 시너지 7종 기반 클래스

### 2-2. 몬스터 4단계 FSM, Spine 모션 동기화, 가중치 패턴 보스 2종
- [`Monster.cs`](Assets/3-Scripts/Monster/Monster.cs) / [`MonsterState.cs`](Assets/3-Scripts/Monster/FSM/MonsterState.cs) - 감지/추격/공격/재정비 4단계 FSM과 넉백, 기절, 피격 점멸, 플로팅 데미지 공통 모듈
- [`Imp.cs`](Assets/3-Scripts/Monster/common%20use/Imp.cs) - Spine 0번 트랙 완료를 감시하는 커스텀 코루틴 명령(`WaitForSpineAnimationComplete`)
- [`BoomImp.cs`](Assets/3-Scripts/Monster/Lust/BoomImp.cs) - 모션 길이가 바뀌어도 폭발 시점을 자동 일치시키고 예비 동작 중 처치 시 폭발 취소
- [`MidBoss.cs`](Assets/3-Scripts/Map/Boss/MidBoss.cs) / [`BossPatternData.cs`](Assets/3-Scripts/DataScripts/Boss/BossPatternData.cs) - 나태 보스(벨페고르) 가중치 기반 패턴 추첨 및 예고 시점 좌표 고정
- [`LustBoss.cs`](Assets/3-Scripts/Map/LustBoss/LustBoss.cs) / [`LustBossPatternData.cs`](Assets/3-Scripts/DataScripts/Boss/LustBossPatternData.cs) - 색욕 보스 4종 패턴 및 데이터 에셋
- [`MonsterSpawner.cs`](Assets/3-Scripts/Monster/MonsterSpawner.cs) - ScriptableObject 기반 지역별 웨이브 스포너

### 2-3. 단일 진입점 씬 파이프라인, 세이브/로드, 오브젝트 풀링
- [`PlayManager.cs`](Assets/3-Scripts/Util/PlayManager.cs) - 13개 빌드 씬을 빌드 인덱스 순서로 일원화해 제어하는 단일 씬 전환 진입점
- [`PlayerDataManager.cs`](Assets/3-Scripts/Player/PlayerModules/PlayerDataManager.cs) - 스테이지 전환 시 보유 능력, 레벨, 재화를 파일로 직렬화해 다음 씬에서 복원
- [`ObjectPool.cs`](Assets/3-Scripts/Player/PlayerModules/ObjectPool.cs) / [`Projectile.cs`](Assets/3-Scripts/Player/PlayerModules/Projectile.cs) - 초당 생성 빈도가 가장 높은 플레이어 기본 공격 투사체 풀링

### 2-4. 이펙트 셰이더(TA), 데이터 기반 컷신, Wwise 사운드
- [`EFT_Defult.shadergraph`](Assets/8-ShaderGreape/EFT_Defult.shadergraph) / [`OutLine_EFF.shadergraph`](Assets/8-ShaderGreape/OutLine_EFF.shadergraph) - UV 스크롤과 발광을 지원하는 범용 이펙트 셰이더 및 외곽선 발광 셰이더
- [`CutsceneManager.cs`](Assets/3-Scripts/Dialogue/CutsceneManager.cs) / [`DialogueManager.cs`](Assets/3-Scripts/Dialogue/DialogueManager.cs) - 인스펙터 배열만으로 캐릭터, 말풍선, Spine 표정을 조합하는 대화 컷신
- [`TutorialDialogueManager.cs`](Assets/3-Scripts/Dialogue/TutorialDialogueManager.cs) - 사망 후 재진입 시 초반 안내를 자동 생략하는 조건부 튜토리얼
- [`RTPCManager.cs`](Assets/3-Scripts/Sound/RTPCManager.cs) / [`SoundManager.cs`](Assets/3-Scripts/Sound/SoundManager.cs) - 플레이어 체력 비율과 일시정지 상태를 실시간 반영하는 Wwise 연동

---

## 3. 씬 흐름 및 인게임 스크린샷

<p align="center">
  <img src="docs/images/scene_flow.png" alt="The Lovernant 씬 전환 및 상태 유지 구조" width="760">
</p>

| 레벨업 3선택지 및 리롤 UI | 나태 보스(벨페고르) 가중치 탄막 및 예고 레이저 |
| :---: | :---: |
| <img src="docs/images/levelup.jpg" alt="레벨업 능력 선택 UI" width="400"> | <img src="docs/images/boss.jpg" alt="나태 보스 패턴" width="400"> |
| **시너지 스킬(메테오) 및 자체 제작 셰이더 VFX** | **인스펙터 배열 기반 Spine 표정 대화 컷신** |
| <img src="docs/images/vfx.jpg" alt="시너지 메테오 VFX" width="400"> | <img src="docs/images/cutscene.jpg" alt="대화 컷신 연출" width="400"> |

---

## 4. 주요 트러블슈팅 요약

| 문제 | 원인 | 해결 및 관련 파일 |
| --- | --- | --- |
| 플레이 중 오른 능력 레벨이 종료 후에도 원본 에셋에 남음 | ScriptableObject 원본 참조를 직접 수정해 디스크 에셋에 변경값이 기록됨 | 획득 시 `Instantiate`로 런타임 메모리 사본을 생성해 격리 ([`PlayerAbility.cs`](Assets/3-Scripts/Player/Ablity/PlayerAbility.cs)) |
| 스테이지 전환 시 강화 스탯이 배수로 중복 누적됨 | 다음 씬 복원 시 기존 증가분을 빼지 않고 단순 합산함 | 직전 적용분(`previousTotalIncrease`)을 먼저 뺀 뒤 새 총합을 다시 더하도록 수정 ([`IncreaseAttack.cs`](Assets/3-Scripts/Player/Ablity/Abilitys/Normal/IncreaseAttack.cs)) |
| Spine 애니메이션 길이를 고칠 때마다 몬스터 공격 판정이 어긋남 | 타격 대기 시간을 고정 초 단위 상수(`WaitForSeconds`)로 하드코딩함 | `CustomYieldInstruction` 기반 `WaitForSpineAnimationComplete`로 트랙 완료를 직접 감시 ([`Imp.cs`](Assets/3-Scripts/Monster/common%20use/Imp.cs), [`BoomImp.cs`](Assets/3-Scripts/Monster/Lust/BoomImp.cs)) |
| 출품 직전 특정 구간에서 씬 전환이 꼬여 진행 불가 발생 | 문자열 씬 이름 호출 코드가 여러 UI와 연출 스크립트에 흩어져 있었음 | 빌드 인덱스 기반 `PlayManager.ChangeScene` 단일 진입점으로 전수 통합 ([`PlayManager.cs`](Assets/3-Scripts/Util/PlayManager.cs)) |

---

## 5. 개발자 정보

- **최종민** (게임 클라이언트 / 게임 서버 프로그래머)
- **Email**: `choihg1014@gmail.com`
