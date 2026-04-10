# Awesome K-Design MD

> AI 에이전트를 위한 한국 서비스 디자인 시스템 컬렉션

한국 대표 서비스들의 디자인 시스템을 `DESIGN.md` 형식으로 정리한 프로젝트입니다. 프로젝트에 복사하면 AI 에이전트(Claude, Cursor, Copilot 등)가 해당 스타일로 일관된 UI를 생성합니다.

Inspired by [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)

## 사용법

```bash
# 원하는 디자인 시스템을 프로젝트 루트에 복사
cp design-md/toss/DESIGN.md ./DESIGN.md

# AI 에이전트에게 지시
# "DESIGN.md를 참고해서 대시보드 페이지를 만들어줘"
```

## 디자인 시스템 목록

### 금융/핀테크

| 서비스 | 설명 | DESIGN.md |
|--------|------|-----------|
| [토스](https://toss.im) | 금융 슈퍼앱. 미니멀하고 직관적인 UI | [DESIGN.md](design-md/toss/DESIGN.md) |
| [카카오뱅크](https://kakaobank.com) | 모바일 은행. 따뜻한 노란색 기반 | [DESIGN.md](design-md/kakaobank/DESIGN.md) |
| [카카오페이](https://kakaopay.com) | 간편 결제 | [DESIGN.md](design-md/kakaopay/DESIGN.md) |

### 이커머스/커머스

| 서비스 | 설명 | DESIGN.md |
|--------|------|-----------|
| [쿠팡](https://coupang.com) | 로켓배송 이커머스 | [DESIGN.md](design-md/coupang/DESIGN.md) |
| [배달의민족](https://baemin.com) | 배달 플랫폼. 한나체 등 독자 브랜딩 | [DESIGN.md](design-md/baemin/DESIGN.md) |
| [당근](https://daangn.com) | 로컬 중고거래/커뮤니티 | [DESIGN.md](design-md/daangn/DESIGN.md) |
| [무신사](https://musinsa.com) | 패션 플랫폼 | [DESIGN.md](design-md/musinsa/DESIGN.md) |

### 포털/슈퍼앱

| 서비스 | 설명 | DESIGN.md |
|--------|------|-----------|
| [네이버](https://naver.com) | 한국 최대 포털. 그린 컬러 시스템 | [DESIGN.md](design-md/naver/DESIGN.md) |
| [카카오](https://kakaocorp.com) | 카카오 브랜드 시스템 | [DESIGN.md](design-md/kakao/DESIGN.md) |

### 생산성/SaaS

| 서비스 | 설명 | DESIGN.md |
|--------|------|-----------|
| [채널톡](https://channel.io) | 고객 소통 플랫폼 | [DESIGN.md](design-md/channel-talk/DESIGN.md) |
| [플렉스](https://flex.team) | HR/급여 SaaS | [DESIGN.md](design-md/flex/DESIGN.md) |

### 모빌리티

| 서비스 | 설명 | DESIGN.md |
|--------|------|-----------|
| [쏘카](https://socar.kr) | 카셰어링 | [DESIGN.md](design-md/socar/DESIGN.md) |

### 콘텐츠/미디어

| 서비스 | 설명 | DESIGN.md |
|--------|------|-----------|
| [왓챠](https://watcha.com) | OTT 스트리밍 | [DESIGN.md](design-md/watcha/DESIGN.md) |
| [밀리의서재](https://millie.co.kr) | 독서 구독 | [DESIGN.md](design-md/millie/DESIGN.md) |

## DESIGN.md 구조

각 DESIGN.md는 다음 섹션으로 구성됩니다:

```
1. Design Philosophy    - 디자인 철학/원칙
2. Color System         - 색상 팔레트 (Primary, Semantic, Gray scale)
3. Typography           - 폰트, 크기, 행간
4. Spacing & Layout     - 간격, 그리드, 반응형
5. Components           - 버튼, 카드, 인풋, 네비게이션 등
6. Elevation & Depth    - 그림자, 레이어
7. Motion & Animation   - 트랜지션, 이징
8. Iconography          - 아이콘 스타일, 크기
9. Dark Mode            - 다크 모드 색상 매핑
10. Do's and Don'ts     - 디자인 가이드라인
```

## 기여하기

한국 서비스의 DESIGN.md를 추가하고 싶다면:

1. `design-md/<service-name>/DESIGN.md` 생성
2. 위 구조를 따라 작성
3. PR 제출

## 공식 디자인 시스템 참조

| 서비스 | 공식 문서 | 비고 |
|--------|-----------|------|
| 토스 | [TDS Mobile](https://tossmini-docs.toss.im/tds-mobile/) / [Brand](https://brand.toss.im/) | 공개 |
| 당근 | [Seed Design](https://seed-design.io/) / [GitHub](https://github.com/daangn/seed-design) | 공개 (오픈소스) |
| 배달의민족 | [폰트](https://www.woowahan.com/fonts) | 디자인 시스템 비공개 |
| 카카오 | [Login Design Guide](https://developers.kakao.com/docs/latest/ko/kakaologin/design-guide) | 내부 전용 (Kale) |
| 네이버 | [Brand Guide](https://www.navercorp.com/company/brandGuide) | 내부 전용 |
| 쿠팡 | - | 비공개 |

## 라이선스

MIT
