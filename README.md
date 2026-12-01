# Emberwatch

오리지널 3D 복셀 디오라마 타워 디펜스. 신더워치(cinderwatch)의 규칙·분위기와 bastionfall의
요소를 조합해 엔진부터 새로 만든 게임입니다. 불빛이 감도는 복셀 마을 위로 몰려오는
몬스터 웨이브를 타워와 메테오로 막아내세요. AI 지휘관이 자동 운영도 해줍니다.

- 플레이: https://sigco3111.github.io/emberwatch/
- Patch: https://patch.gg/games/sigco3111/emberwatch
- 한국어/English 언어 전환 지원

## 특징

- 6개 고정 스테이지 복셀 디오라마 맵 (Amber · Desert · Night · Snow · Forest · Lava), 바이옴별 날씨 연출
- 타워 9종: 사냥꾼/대포/빙결탑/첨탑/발리스타/번개탑/연금탑/전쟁북/처형탑, 각 3단 강화 + 각성
- 메테오 스킬: 골드 없이 쿨타임(40초)만 쓰는 액티브 광역기
- 웨이브 조기 호출(스태킹) 보너스 골드, 5번째 웨이브마다 보스
- 고지대 배치 공격력 보너스, 타워 이동/판매/목표 우선순위 설정
- AI 지휘관: 패드를 탭해 직접 지휘로 전환하기 전까지 자동으로 건설·강화·운영
- 잔불(◆) 메타 진행: 노누출 웨이브 +1 · 보스 처치 +3 · 스테이지 클리어 +5 · 업적 달성으로 획득
- 잔불 상점 영구 업그레이드 5종: 시작 골드 +50, 최대 생명 +1, 타워 공격력 +3%, 메테오 쿨다운 -4%(최대 -40%), 처치 골드 +4%
- 도전 모드(수정자 단판), 업적, 플레이 기록(통계) 화면
- GLB 몬스터/보스/타워 모델, Effekseer 이펙트, Web Audio 합성 음향

## 스크린샷

![타이틀](screenshots/emberwatch-title.png)
![게임플레이](screenshots/emberwatch-stage1.png)
![잔불 상점](screenshots/emberwatch-shop.png)

## 플레이 방법

1. 배포 URL을 엽니다: https://sigco3111.github.io/emberwatch/
2. 시작 버튼 → AI 지휘관이 자동으로 방어합니다. 패드를 탭하면 직접 지휘로 전환.
3. 타워를 탭하면 강화·각성·판매·목표 우선순위 변경. 메테오 버튼 탭 후 도로 위 지점 선택.
4. 6개 스테이지 클리어가 목표. 점수는 처치 보상 + 스테이지 클리어 + 잔여 생명 보너스.

## 기술

- 단일 HTML 파일 빌드: `src/`의 모듈 스크립트와 런타임 에셋을 `tools/build.py`가 하나의 index.html(약 11MB)로 인라인
- 렌더링: three.js WebGL, 복셀 디오라마 렌더러(지형/소품 빌더, 머티리얼·디테일 텍스처, 포스트 체인)는 Cinderwatch(MIT) 유래를 저작권 표기와 함께 이식
- 게임 엔진: 웨이브/타워/보스/AI 지휘관 로직은 이 프로젝트에서 새로 작성한 오리지널 코드
- 모델: GLB 몬스터·보스(Quaternius/KayKit, CC0), 타워(YadroGames/Polyfork, CC BY 4.0, 수정)
- 이펙트: Effekseer 런타임(MIT) + CC0 샘플 이펙트, 실행 시점에 wasm 로드
- 음향: Web Audio API 코드 합성(별도 음원 파일 없음)
- 폰트: Galmuri11 (OFL-1.1)
- 메타 진행/설정: localStorage 저장, 한국어/English 전체 UI 이중화

## 구성/라이선스

- 코드: MIT (LICENSE). Cinderwatch 유래 시각 파이프라인의 고지는 NOTICE 참고.
- 폰트: Galmuri11 (OFL).
- 몬스터/보스 모델: Quaternius Cute/Ultimate Monsters, KayKit biome props (모두 CC0).
- 타워 모델: YadroGames "Stylized | Turrets | Pack", Polyfork "Wall Corner Tower"/"Que Pillar Tower" (CC BY 4.0, 수정됨).
- 이펙트: Effekseer 런타임(MIT) + Effekseer 샘플 이펙트(CC0, 크레딧 NOTICE 참고).
- 음향: 코드 합성(cinderwatch MIT 기반).
- 라이선스 전문: LICENSE / NOTICE.
