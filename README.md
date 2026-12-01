# Emberwatch

오리지널 3D 타워 디펜스. 신더워치(cinderwatch)의 규칙·분위기와 bastionfall의
요소를 조합해 엔진부터 새로 만든 게임입니다. 6개 고정 스테이지, 웨이브+보스,
스태킹, 고지대 보너스, 발리스타/메테오/빙결 등 타워 5종+메테오 스킬, AI 지휘관 자동 운영,
GLB 몬스터/타워 모델, 바이옴별 날씨·합성 음향, Effekseer 이펙트.

## 플레이 방법

1. 배포 URL을 엽니다: https://sigco3111.github.io/emberwatch/
2. 시작 버튼 → AI 지휘관이 자동으로 방어합니다. 패드를 탭하면 직접 지휘로 전환.
3. 타워: 사냥꾼/대포/빙결탑/첨탑/발리스타. 메테오는 타워가 아니라 골드 없이 쿨타임(40초)만 쓰는 스킬 버튼(탭 후 도로 위 지점 선택). 타워를 탭하면 강화·판매·목표 우선순위 변경.
4. 웨이브 조기 호출(스태킹) 시 보너스 골드. 5번째 웨이브마다 보스.
5. 6개 스테이지 클리어가 목표. 점수는 처치 보상 + 스테이지 클리어 + 잔여 생명 보너스.

## 스크린샷

![타이틀](screenshots/emberwatch-title.png)
![스테이지1](screenshots/emberwatch-stage1.png)

## 구성/라이선스

- 코드: 이 저장소의 게임 코드는 Cinderwatch를 바탕으로 한 이전 프로토타입과 달리 신규 작성(일부 생성 코드 패턴은 cinderwatch MIT 라이선스에 기반 — NOTICE 참고).
- 폰트: Galmuri11 (OFL).
- 모델: Quaternius Cute/Ultimate Monsters, KayKit biome props (모두 CC0).
- 이펙트: Effekseer 런타임(MIT) + Effekseer Sample/제작자 이펙트(CC0, 크레딧 NOTICE 참고).
- 음향: 코드 합성(cinderwatch MIT 기반).
- 라이선스 전문: LICENSE / NOTICE.

## 스테이지

1 Amber 지그재그 · 2 Desert 나선 · 3 Night 외곽 루프 · 4 Snow 더블백 · 5 Forest 넓은 8자 · 6 Lava 테라스 스위치백
- 타워 모델: YadroGames "Stylized | Turrets | Pack", Polyfork "Wall Corner Tower"/"Que Pillar Tower" (CC BY 4.0, 수정됨).
