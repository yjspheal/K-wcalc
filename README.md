# K-wcalc: 근무일 계산기

**[workday.randpixo.com](https://workday.randpixo.com)**

일정을 잡을 때마다 달력을 보며 주말과 공휴일, 대체공휴일을 하나씩 빼서 근무일을 세는 게 번거로워서 만든 계산기입니다. 근무 요일이 월~금이 아닌 경우도 계산할 수 있습니다.

[randpixo.com](https://randpixo.com)의 하위 서비스로, 퍼즐 게임은 [AI-Game-Factory](https://github.com/yjspheal/ai-game-factory) 저장소에 있습니다.

<img src="screenshot.png" width="300" alt="K-근무일 계산기 화면">

## 기능

- 두 날짜 사이의 근무일·공휴일·주말 일수 계산
- 특정 날짜에서 N 근무일 전후의 날짜 계산
- 근무 요일 지정 (기본 월~금, 예: 화·목·토 근무)
- 공휴일 포함/제외 선택
- 회사 창립기념일 같은 커스텀 휴일 추가 (이름 지정 가능)
- 공휴일 데이터가 없는 연도가 계산 범위에 들어가면 화면에 경고 표시

## 공휴일 데이터를 다루는 방식

공휴일은 [공공데이터포털 한국천문연구원 특일 정보 API](https://www.data.go.kr/data/15012690/openapi.do)(`getRestDeInfo`) 기준이라 대체공휴일·임시공휴일·선거일도 반영됩니다.

정적 사이트에서 API를 바로 부르면 서비스 키가 브라우저에 그대로 드러납니다. 그래서 페이지는 API를 호출하지 않고, GitHub Actions가 매월 1일 데이터를 받아 `holidays.js`에 커밋하도록 했습니다. 키는 저장소 Secret에만 있고, 사이트는 커밋된 파일만 읽습니다.

### 자동 갱신 설정

1. 공공데이터포털에서 위 API 활용 신청 후 서비스키(일반 인증키)를 발급받습니다.
2. 저장소 **Settings → Secrets and variables → Actions**에 `HOLIDAY_API_KEY`로 등록합니다.
3. **Actions → Update holidays → Run workflow**로 바로 실행할 수도 있습니다. (연도 지정 가능)

키가 없으면 워크플로는 건너뛰며, `holidays.js`를 직접 고쳐도 됩니다.

### 로컬에서 갱신

```bash
HOLIDAY_API_KEY=<서비스키> npm run update-holidays          # 작년~내년
HOLIDAY_API_KEY=<서비스키> npm run update-holidays 2027 2028 # 연도 지정
```

## 개발

순수 HTML·CSS·JavaScript로 만들었고 빌드 과정이 없습니다. 로컬에서는 `index.html`을 브라우저로 열면 됩니다.

```bash
npm install
npm test   # 서울/뉴욕 두 시간대에서 계산·UI 테스트
```

날짜 계산은 사용자 컴퓨터의 시간대에 따라 하루씩 어긋나기 쉬워서, 테스트를 서울과 뉴욕 두 시간대에서 모두 돌립니다.
