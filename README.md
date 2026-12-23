# 이노런치 외부 위젯 (innolunch)

이노런치(구내식당) 주간 식단표를 보여 주는 정적 위젯입니다. 빌드 과정 없이 정적 파일만으로 동작하며, Cloudflare Pages 등 정적 호스팅에 그대로 올려 사용합니다.

## 파일 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 위젯 화면 (오늘/선택한 요일의 메뉴 카드와 요일 탭) |
| `menu.json` | 주간 식단 데이터 (요일별 메인·국·반찬 목록, 휴무일, 원산지 표기) |
| `README.md` | 이 안내 문서 |

- `index.html`은 같은 폴더의 `menu.json`을 자동으로 읽어 표시합니다. `menu.json`을 새 주차 데이터로 교체하면 위젯 내용이 갱신됩니다.
- `menu.json`을 읽지 못해도 `index.html`에 들어 있는 기본 식단으로 표시됩니다.

## Cloudflare Pages 연결 설정

- 연동 방식: Git 저장소(GitHub `david-k1080/innolunch`) 연결
- Framework preset: `None`
- Build command: 비움 (빌드 없음)
- Output directory: `/`
- 브랜치: `main`

## 현재 데이터

- 주차: 12/21 ~ 12/24 (2026년 12월 21일 ~ 24일)
- 출처: 한국홈푸드 주간 식단표
- 12/25(금) 성탄절은 휴무입니다.
