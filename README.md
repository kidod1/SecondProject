# The Lovernant

2D 뱀서라이크 로그라이트 액션 게임 **The Lovernant** (Unity 2022.3 URP 2D, C#) 소스 코드입니다.  
7대 죄악 능력을 조합해 빌드를 만들고 보스를 공략하는 PC 게임으로, **2024 청강 크로니클(STAGE 25) 출품과 STOVE 데모 출시**를 마쳤습니다.

| 구분 | 링크 |
| --- | --- |
| 시연 영상 (YouTube) | https://www.youtube.com/watch?v=y0SS3rVHg70 |
| 데모 플레이 (STOVE) | https://store.onstove.com/ko/games/4460 |

<p align="center">
  <img src="docs/images/title.jpg" alt="The Lovernant 타이틀 화면" width="760">
</p>

---

## 1. 프로젝트 개요 및 담당 영역

- **개발 기간 / 규모**: 2024.06 ~ 2024.12 (11명 팀 프로젝트)
- **사용 기술**: Unity 2022.3 (URP 2D), C#, Spine, Wwise, Shader Graph, Cinemachine
- **담당 역할**: 클라이언트 메인 프로그래머 (인게임 C# 전체), TA (이펙트 셰이더 제작 및 VFX 조립), Wwise 사운드 연동

| 직접 구현한 영역 | 팀원 작업물 (연동 범위) |
| --- | --- |
| - 인게임 C# 코드 전체 (능력 26종, 시너지 7종, 몬스터, 보스, 웨이브)<br>- 13개 빌드 씬 전환, 파일 저장/불러오기, 컷신, 조건부 튜토리얼<br>- Shader Graph 범용/외곽선 이펙트 셰이더 2종 제작 및 VFX 프리팹 조립<br>- Wwise 게임 상태(RTPC) 사운드 연동 | - 시스템 기획 및 밸런스 수치 설계<br>- 캐릭터 원화 및 Spine 리깅과 애니메이션<br>- 이펙트용 원화 스프라이트 제작<br>- 배경음과 효과음 오디오 리소스 제작 |

---

## 2. 대표 코드 바로가기

포트폴리오 본문에 수록된 핵심 구조와 트러블슈팅을 확인할 수 있는 대표 파일 11개입니다.

| 영역 | 파일 | 역할 |
| --- | --- | --- |
| 빌드 조합 및 스탯 복원 | [`Ability.cs`](Assets/3-Scripts/Player/Ablity/Ability.cs) | 능력 26종 공통 기반 (적용, 레벨업 강화, 다음 레벨 미리보기) |
| 원본 오염 차단 | [`PlayerAbility.cs`](Assets/3-Scripts/Player/Ablity/PlayerAbility.cs) | 획득 시 원본 ScriptableObject를 메모리 사본(`Instantiate`)으로 복제 |
| 중복 합산 방지 | [`IncreaseAttack.cs`](Assets/3-Scripts/Player/Ablity/Abilitys/Normal/IncreaseAttack.cs) | 이전 증가분을 먼저 빼고 새 총합을 더해 씬 전환 중복 누적 방지 |
| 시너지 자동 해금 | [`PlayerAbilityManager.cs`](Assets/3-Scripts/Player/PlayerModules/PlayerAbilityManager.cs) | 레벨업 3선택지, 리롤, 같은 죄악 계열 합계 5 이상 시 시너지 해금 |
| 몬스터 공통 FSM | [`Monster.cs`](Assets/3-Scripts/Monster/Monster.cs) | 4단계 상태 머신과 넉백, 기절, 피격 점멸, 플로팅 데미지 공통 처리 |
| Spine 모션 동기화 | [`Imp.cs`](Assets/3-Scripts/Monster/common%20use/Imp.cs), [`BoomImp.cs`](Assets/3-Scripts/Monster/Lust/BoomImp.cs) | Spine 트랙 완료 대기 커스텀 코루틴과 자폭 예비 동작 취소 처리 |
| 가중치 패턴 보스 | [`MidBoss.cs`](Assets/3-Scripts/Map/Boss/MidBoss.cs), [`LustBoss.cs`](Assets/3-Scripts/Map/LustBoss/LustBoss.cs) | 데이터 가중치 기반 패턴 추첨 및 예고 시점 좌표 고정 장판 |
| 씬 전환 및 저장 | [`PlayManager.cs`](Assets/3-Scripts/Util/PlayManager.cs), [`PlayerDataManager.cs`](Assets/3-Scripts/Player/PlayerModules/PlayerDataManager.cs) | 13개 빌드 씬 한 곳으로 통합 제어 및 스테이지 간 능력/재화 복원 |
| 투사체 풀링 | [`ObjectPool.cs`](Assets/3-Scripts/Player/PlayerModules/ObjectPool.cs) | 생성 빈도가 가장 높은 플레이어 기본 공격 투사체 풀링 |
| 이펙트 셰이더(TA) | [`EFT_Defult.shadergraph`](Assets/8-ShaderGreape/EFT_Defult.shadergraph), [`OutLine_EFF.shadergraph`](Assets/8-ShaderGreape/OutLine_EFF.shadergraph) | UV 스크롤/발광 범용 이펙트 셰이더와 외곽선 발광 셰이더 |
| 컷신 및 사운드 | [`CutsceneManager.cs`](Assets/3-Scripts/Dialogue/CutsceneManager.cs), [`RTPCManager.cs`](Assets/3-Scripts/Sound/RTPCManager.cs) | 인스펙터 배열 기반 Spine 표정 컷신과 Wwise 체력/일시정지 연동 |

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

## 4. 주요 트러블슈팅

| 문제 | 원인 | 해결 및 관련 파일 |
| --- | --- | --- |
| 플레이 중 오른 능력 레벨이 종료 후에도 원본 에셋에 남음 | ScriptableObject 원본 참조를 직접 수정해 디스크 에셋에 변경값이 기록됨 | 획득 시 `Instantiate`로 메모리 사본을 만들어 격리 ([`PlayerAbility.cs`](Assets/3-Scripts/Player/Ablity/PlayerAbility.cs)) |
| 스테이지 전환 시 강화 스탯이 배수로 중복 누적됨 | 다음 씬 복원 시 기존 증가분을 빼지 않고 단순 합산함 | 직전 증가분을 먼저 뺀 뒤 새 총합을 다시 더하도록 수정 ([`IncreaseAttack.cs`](Assets/3-Scripts/Player/Ablity/Abilitys/Normal/IncreaseAttack.cs)) |
| Spine 애니메이션 길이를 고칠 때마다 공격 판정이 어긋남 | 대기 시간을 고정 초 단위 상수(`WaitForSeconds`)로 하드코딩함 | Spine 트랙 완료를 직접 기다리는 커스텀 코루틴 구현 ([`Imp.cs`](Assets/3-Scripts/Monster/common%20use/Imp.cs), [`BoomImp.cs`](Assets/3-Scripts/Monster/Lust/BoomImp.cs)) |
| 출품 직전 특정 구간에서 씬 전환이 꼬여 진행 불가 발생 | 문자열 씬 이름을 호출하는 코드가 여러 UI와 연출 스크립트에 흩어져 있었음 | 빌드 인덱스 기반 `PlayManager.ChangeScene` 한 곳으로 통합 ([`PlayManager.cs`](Assets/3-Scripts/Util/PlayManager.cs)) |

---

## 5. 개발자 정보

- **최종민** (게임 클라이언트 / 게임 서버 프로그래머)
- **Email**: `choihg1014@gmail.com`
