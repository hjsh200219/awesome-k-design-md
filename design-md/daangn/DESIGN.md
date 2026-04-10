# Daangn Design System

> 당근. 가까운 이웃과 함께하는 따뜻한 거래. Seed Design System 기반.

## Design Philosophy

- **Local**: 동네 기반의 따뜻하고 친근한 경험
- **Trust**: 이웃 간 신뢰를 시각적으로 표현
- **Simple**: 누구나 쉽게 거래할 수 있는 직관적 구조
- **Organic**: 자연스럽고 부드러운 인터랙션

## Color System

### Primary

```
Carrot 500 (Primary):  #FF6F0F
Carrot 600:            #F05705
Carrot 700:            #CC4700
Carrot 400:            #FF9E66
Carrot 300:            #FFBC97
```

### Semantic

```
Red (Error):           #FF4133
Green (Success):       #1AA174
Blue (Info/Link):      #009CEB
Yellow (Warning):      #FFC700
```

### Gray Scale

```
Gray 900 (Text):       #1A1C20
Gray 800:              #2E3035
Gray 700:              #42444A
Gray 600:              #5E6066
Gray 500:              #868B94
Gray 400:              #ACB1BA
Gray 300:              #C4C9D1
Gray 200:              #DCDFE3
Gray 100:              #EAECEF
Gray 50:               #F7F8FA
White:                 #FFFFFF
```

### Background

```
Surface:               #FFFFFF
Background:            #F7F8FA
Elevated:              #FFFFFF
Carrot Background:     #FFF4ED
```

## Typography

### Font Family

```css
font-family: 'Karrot Sans', -apple-system, BlinkMacSystemFont,
  'Apple SD Gothic Neo', 'Noto Sans KR', sans-serif;
```

### Scale

```
Display:    42-64px / 700 / -0.02em
Heading 1:  28-32px / 700 / -0.01em
Heading 2:  22-24px / 700 / -0.01em
Heading 3:  18-20px / 600 / -0.005em
Body 1:     16-17px / 400 / 0em
Body 2:     14-15px / 400 / 0em
Caption:    12-13px / 400 / 0em
```

### Line Height

```
Tight:      1.3
Normal:     1.5
Relaxed:    1.65
```

## Spacing & Layout

### Spacing Scale

```
2px  4px  8px  12px  16px  20px  24px  32px  40px  48px  56px  64px
```

### Container

```
Max Width:       640px (mobile-first)
Content Padding: 16px
Card Gap:        8px
Section Gap:     32px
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
background: #FF6F0F;
color: #FFFFFF;
border-radius: 8px;
padding: 12px 20px;
font-weight: 700;
font-size: 16px;

/* Secondary */
background: #F7F8FA;
color: #1A1C20;

/* Outline */
background: transparent;
border: 1px solid #DCDFE3;
color: #1A1C20;

/* Sizes */
Large:  height: 52px; border-radius: 10px;
Medium: height: 44px; border-radius: 8px;
Small:  height: 36px; border-radius: 6px;
```

### Cards (Product Listing)

```css
/* 가로 리스트 카드 */
display: flex;
padding: 16px;
border-bottom: 1px solid #EAECEF;
gap: 16px;

/* 이미지 썸네일 */
width: 108px;
height: 108px;
border-radius: 8px;
object-fit: cover;
```

### Badge

```css
/* 가격 태그 */
font-size: 17px;
font-weight: 700;
color: #1A1C20;

/* 상태 뱃지 */
background: #FFF4ED;
color: #FF6F0F;
border-radius: 4px;
padding: 2px 6px;
font-size: 12px;
font-weight: 600;
```

### Input

```css
background: #FFFFFF;
border: 1px solid #DCDFE3;
border-radius: 8px;
padding: 12px 16px;
font-size: 16px;
/* Focus */
border-color: #FF6F0F;
box-shadow: 0 0 0 3px rgba(255, 111, 15, 0.1);
```

### Tab Bar

```css
/* Bottom Navigation */
height: 56px;
background: #FFFFFF;
border-top: 1px solid #EAECEF;
/* Active */
color: #1A1C20;
/* Inactive */
color: #ACB1BA;
```

## Elevation & Depth

```
Level 0: none
Level 1: 0 1px 2px rgba(0, 0, 0, 0.06)
Level 2: 0 2px 8px rgba(0, 0, 0, 0.08)
Level 3: 0 4px 12px rgba(0, 0, 0, 0.1)
Level 4: 0 8px 24px rgba(0, 0, 0, 0.12)
```

## Motion & Animation

```css
Duration:
  Micro:   100ms
  Fast:    200ms
  Normal:  300ms
  Slow:    400ms

Easing:
  Standard:  cubic-bezier(0.4, 0, 0.2, 1)
  Enter:     cubic-bezier(0, 0, 0.2, 1)
  Exit:      cubic-bezier(0.4, 0, 1, 1)
```

## Iconography

```
Style:     Outlined, rounded
Sizes:     16px, 20px, 24px, 28px
Stroke:    1.5px
Corner:    Round cap, round join
```

## Dark Mode

```
Surface:           #1A1C20
Background:        #121314
Elevated:          #2E3035
Text Primary:      #FFFFFF
Text Secondary:    #868B94
Primary Carrot:    #FF8A3D
Border:            #42444A
```

## Do's and Don'ts

### Do
- 당근 오렌지는 CTA와 핵심 액션에만 사용
- 제품 사진은 자연광 느낌으로 (과도한 보정 X)
- 가격은 굵고 크게, 위치와 시간은 작고 연하게
- 리스트는 구분선(1px)으로 깔끔하게 분리
- 온도 배지 등 신뢰 지표를 적극 표시

### Don't
- 당근 오렌지를 배경색으로 넓게 사용하지 않기
- 한 화면에 너무 많은 뱃지/태그 사용하지 않기
- 제품 이미지를 정사각형 외 비율로 자르지 않기
- 네거티브 표현(경고, 차단)에 오렌지를 사용하지 않기
