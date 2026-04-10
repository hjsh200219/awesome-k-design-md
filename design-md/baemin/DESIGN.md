# Baemin Design System

> 배달의민족. 좋은 음식을 먹고 싶은 곳에서. 대담한 타이포그래피와 민트 브랜딩.

## Design Philosophy

- **Bold**: 배민다운 대담한 타이포그래피와 표현
- **Fun**: 유머와 위트가 있는 브랜드 경험
- **Simple**: 복잡한 주문 과정을 간결하게
- **Warm**: 음식과 사람을 연결하는 따뜻함

## Color System

### Primary

```
Mint (Primary):        #5EBEBB
Mint Light:            #0CEFD3
Mint Dark:             #2AC1BC
```

### Semantic

```
Red (Error):           #FF3B30
Green (Success):       #34C759
Yellow (Warning):      #FFCC00
Blue (Info):           #007AFF
```

### Gray Scale

```
Gray 900 (Text):       #222222
Gray 800:              #333333
Gray 700:              #555555
Gray 600:              #888888
Gray 400:              #BBBBBB
Gray 300:              #D5D5D5
Gray 200:              #EEEEEE
Gray 100:              #F5F5F5
Gray 50:               #FAFAFA
White:                 #FFFFFF
Black:                 #000000
```

### Background

```
Surface:               #FFFFFF
Background:            #F5F5F5
Elevated:              #FFFFFF
Banner Mint:           #0CEFD3
```

## Typography

### Font Family

```css
/* 배민 브랜드 서체 (마케팅/히어로) */
font-family: 'BMHANNA', 'BMHANNAAIM', 'BMEULJIROTTF', sans-serif;

/* 서비스 UI 서체 */
font-family: 'Spoqa Han Sans Neo', -apple-system, BlinkMacSystemFont,
  'Segoe UI', 'Noto Sans KR', sans-serif;
```

### Scale

```
Display:    40-56px / 800 / -0.02em   (배민체)
Heading 1:  28-32px / 700 / -0.01em
Heading 2:  22-24px / 700 / -0.01em
Heading 3:  18-20px / 600 / -0.01em
Body 1:     16px    / 400 / 0em
Body 2:     14px    / 400 / 0em
Caption:    12px    / 400 / 0em
```

## Spacing & Layout

### Spacing Scale

```
4px   8px   12px   16px   20px   24px   32px   40px   48px   64px
```

### Container

```
Max Width:       640px (모바일 중심 서비스)
Content Padding: 16px (mobile) / 24px (tablet+)
Card Gap:        12px
```

### Breakpoints

```
Mobile:     < 640px (primary)
Tablet:     640px - 1023px
Desktop:    >= 1024px
```

## Components

### Buttons

```css
/* Primary */
background: #2AC1BC;
color: #FFFFFF;
border-radius: 8px;
padding: 14px 24px;
font-weight: 700;
font-size: 16px;

/* Secondary */
background: #F5F5F5;
color: #333333;

/* CTA (주문하기) */
background: #2AC1BC;
border-radius: 12px;
padding: 16px;
font-size: 17px;
width: 100%;

/* Sizes */
Large:  height: 52px;
Medium: height: 44px;
Small:  height: 36px;
```

### Cards (Restaurant)

```css
background: #FFFFFF;
border-radius: 12px;
overflow: hidden;
box-shadow: 0 1px 4px rgba(0, 0, 0, 0.08);
/* Image ratio: 16:9 */
/* Padding: 12px 16px */
```

### Input

```css
background: #FFFFFF;
border: 1px solid #D5D5D5;
border-radius: 8px;
padding: 12px 16px;
font-size: 16px;
/* Focus */
border-color: #2AC1BC;
```

### Bottom Sheet

```css
background: #FFFFFF;
border-radius: 16px 16px 0 0;
padding: 24px 16px;
box-shadow: 0 -4px 16px rgba(0, 0, 0, 0.1);
```

## Elevation & Depth

```
Level 0: none
Level 1: 0 1px 4px rgba(0, 0, 0, 0.08)
Level 2: 0 2px 8px rgba(0, 0, 0, 0.1)
Level 3: 0 4px 16px rgba(0, 0, 0, 0.12)
Level 4: 0 -4px 16px rgba(0, 0, 0, 0.1) (bottom sheet)
```

## Motion & Animation

```css
Duration:
  Fast:    150ms
  Normal:  250ms
  Slow:    350ms

Easing:
  Default: cubic-bezier(0.25, 0, 0.25, 1)
  Enter:   cubic-bezier(0, 0, 0.2, 1)
  Exit:    cubic-bezier(0.4, 0, 1, 1)
```

## Iconography

```
Style:     Filled + Outlined hybrid
Sizes:     16px, 20px, 24px
Stroke:    2px (outlined)
Color:     Gray 600 default, Primary for active
```

## Dark Mode

```
Surface:           #1C1C1E
Background:        #000000
Elevated:          #2C2C2E
Text Primary:      #FFFFFF
Text Secondary:    #8E8E93
Primary Mint:      #2AC1BC
Border:            #38383A
```

## Do's and Don'ts

### Do
- 배민체는 히어로/마케팅 영역에만 사용
- UI 텍스트에는 Spoqa Han Sans Neo 사용
- 민트 색상은 CTA와 브랜드 강조에만 사용
- 음식 이미지는 따뜻한 톤 보정
- 모바일 퍼스트로 설계 (640px 기준)

### Don't
- 배민체를 본문 텍스트에 사용하지 않기
- 민트 + 빨강을 나란히 배치하지 않기
- 음식 이미지에 필터나 오버레이 남용하지 않기
- 카드 안에 과도한 정보를 넣지 않기
