# Spin the Name

Spin the Name은 항목을 넣고 돌림판을 돌려 하나를 뽑는 웹 도구입니다. 실서비스는 https://spinthename.net 에서 볼 수 있습니다. 화면은 영어, 한국어, 일본어, 중국어 번체, 베트남어, 태국어, 인도네시아어 7개 언어를 지원합니다.

## 주요 기능

- **돌림판 뽑기**: 항목을 넣고 돌려 하나를 고릅니다.
- **조 나누기(짝 정하기)**: 이름 목록을 무작위로 여러 조로 나눕니다.
- **계산기**: 기본 계산기와 퍼센트 계산기를 제공합니다.
- **발표 순서**: 돌림판으로 발표 순서를 정합니다. 한 번에 뽑기와 하나씩 뽑기를 지원합니다.
- **점심 메뉴**: 돌림판으로 메뉴를 고릅니다.
- **공유 링크**: 항목 목록을 URL 해시에 담아 같은 목록을 다른 사람과 공유할 수 있습니다.
- **무작위 방식**: 암호학적 난수(`crypto.getRandomValues`)로 항목을 고릅니다.

## 기술 스택

| 영역 | 사용 기술 |
|---|---|
| 프레임워크 | Astro 7.4.4 (정적 출력) |
| 언어 | TypeScript 6.0.3, Astro 컴포넌트, `.mjs` 도구 스크립트 |
| 배포 | Cloudflare Workers Static Assets |
| 테스트 | Node 내장 테스트 러너(`node --test`) |

## 구조

- **페이지 목록**: `src/lib/pages.ts` 한 곳에서 관리합니다. 머리말 메뉴, 언어 링크, 사이트맵, 빌드 검사, 화면 시험이 이 목록을 따릅니다.
- **글**: `src/content/pages/<언어>/` 아래 파일로 둡니다. 홈 화면 문구는 `src/content/home/`에 있습니다.
- **다국어 문자열**: `src/lib/i18n.ts`에서 관리합니다.
- **출력 방식**: `output: 'static'`으로 정적 파일만 만듭니다.

## 실행 방법

필요 환경: Node 22.23.4 (`.nvmrc`에 적힌 버전)

```sh
npm install
npm run dev       # 개발 서버
npm run build     # 정적 빌드 (dist/)
npm run preview   # 빌드 결과 미리보기
```

## 품질 관리

| 명령 | 확인하는 것 |
|---|---|
| `npm test` | 단위 시험(시험 파일 23개). 무작위, 공유 링크, 계산, 언어, 페이지 목록 등을 다룹니다. |
| `npm run check` | Astro와 TypeScript 타입 검사 |
| `npm run check:dist` | 빌드 결과물 검사 |
| `npm run e2e` | 화면 시험 |
| `npm run perf` | 성능 시험 |
| `npm run verify` | 위 시험을 모두 순서대로 실행합니다. |

배포 전에는 `npm run release-check`로 빌드와 검사를 한 번에 돌립니다.

## 라이선스

이 저장소는 [PolyForm Strict License 1.0.0](https://polyformproject.org/licenses/strict/1.0.0)을 따릅니다.

- 개인 학습, 연구, 취미 등 비상업적 목적으로 쓸 수 있습니다.
- 상업적 목적으로 쓰는 것은 허용되지 않습니다.
- 소스 코드를 다른 사람에게 배포하거나, 수정본과 2차 저작물을 만드는 것은 허용되지 않습니다.
