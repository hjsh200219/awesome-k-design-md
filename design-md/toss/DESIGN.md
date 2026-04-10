# Toss Design System

> 복잡한 금융을 쉽고 직관적으로. 미니멀하고 신뢰를 주는 디자인.

## Design Philosophy

- **Easy**: 복잡한 금융을 누구나 이해할 수 있게
- **Clear**: 정보 계층이 명확하고, 한 화면에 하나의 목적
- **Trustworthy**: 절제된 디자인으로 신뢰감 전달
- **Delightful**: 마이크로 인터랙션으로 즐거운 경험

## Color System

### Primary

```
Toss Blue (Primary):   #0064FF
Blue 500:              #3182F6
Blue 600:              #1B64DA
Blue 700:              #1957C2
```

### Semantic

```
Red (Error/Danger):    #F04452
Red Dark:              #E42939
Green (Success):       #03B26C
Green Dark:            #029359
Orange (Warning):      #FE9800
Purple (Info):         #A234C7
```

### Gray Scale

```
Gray 900 (Text):       #191F28
Gray 800:              #333D4B
Gray 700:              #4E5968
Gray 600:              #6B7684
Gray 500:              #8B95A1
Gray 400:              #B0B8C1
Gray 300:              #D1D6DB
Gray 200:              #E5E8EB
Gray 100:              #F2F4F6
Gray 50:               #F9FAFB
White:                 #FFFFFF
```

### Background

```
Surface:               #FFFFFF
Background:            #F9FAFB
Elevated:              #FFFFFF
Overlay:               rgba(0, 0, 0, 0.4)
```

## Typography

### Font Family

```css
font-family: 'Toss Product Sans', 'Tossface', -apple-system,
  BlinkMacSystemFont, 'Bazier Square', 'Noto Sans KR', sans-serif;
```

### Scale

```
Display:    50-60px / 700 / -0.015em
Heading 1:  36-40px / 700 / -0.01em
Heading 2:  28-30px / 600 / -0.01em
Heading 3:  22-24px / 600 / -0.01em
Body 1:     17-18px / 400 / -0.01em
Body 2:     15-16px / 400 / -0.01em
Caption:    13-14px / 400 / -0.005em
```

### Line Height

```
Tight:      1.3
Normal:     1.5
Relaxed:    1.7
```

## Spacing & Layout

### Spacing Scale

```
4px   8px   12px   16px   20px   24px   32px   40px   48px   64px   80px
```

### Container

```
Max Width:       1140px
Section Padding: 80px (desktop) / 48px (mobile)
Content Gap:     24-32px
```

### Breakpoints

```
Mobile:     < 640px
Tablet:     640px - 1023px
Desktop:    >= 1024px
```

## Components

### Buttons

```css
/* Primary */
background: #3182F6;
color: #FFFFFF;
border-radius: 8px;
padding: 12px 24px;
font-weight: 600;
font-size: 16px;

/* Secondary */
background: #F2F4F6;
color: #333D4B;
border-radius: 8px;

/* Ghost */
background: transparent;
color: #3182F6;

/* Sizes */
Large:  padding: 16px 32px; font-size: 17px;
Medium: padding: 12px 24px; font-size: 16px;
Small:  padding: 8px 16px;  font-size: 14px;
```

### Cards

```css
background: #FFFFFF;
border-radius: 16px;
padding: 24px;
box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
/* Hover */
transform: translateY(-2px);
box-shadow: 0 4px 16px rgba(0, 0, 0, 0.12);
transition: all 0.2s ease;
```

### Input

```css
background: #F2F4F6;
border: 1.5px solid transparent;
border-radius: 10px;
padding: 14px 16px;
font-size: 16px;
/* Focus */
border-color: #3182F6;
background: #FFFFFF;
outline: none;
```

### Navigation

```css
/* Top Bar */
height: 56px;
background: rgba(255, 255, 255, 0.95);
backdrop-filter: blur(12px);
border-bottom: 1px solid #E5E8EB;

/* Bottom Tab (Mobile) */
height: 56px;
background: #FFFFFF;
border-top: 1px solid #E5E8EB;
```

## Elevation & Depth

```
Level 0: none
Level 1: 0 1px 3px rgba(0, 0, 0, 0.06)
Level 2: 0 2px 8px rgba(0, 0, 0, 0.08)
Level 3: 0 4px 16px rgba(0, 0, 0, 0.12)
Level 4: 0 8px 32px rgba(0, 0, 0, 0.16)
```

## Motion & Animation

```css
/* Duration */
Instant:   100ms
Fast:      200ms
Normal:    300ms
Slow:      500ms

/* Easing */
Default:   cubic-bezier(0.33, 0, 0.67, 1)
Enter:     cubic-bezier(0, 0, 0.33, 1)
Exit:      cubic-bezier(0.67, 0, 1, 1)
Bounce:    cubic-bezier(0.34, 1.56, 0.64, 1)
```

## Iconography

```
Style:     Outlined, 1.5px stroke
Sizes:     16px, 20px, 24px, 32px
Color:     Inherits text color
```

## Dark Mode

```
Surface:           #17171C
Background:        #0D0D0F
Elevated:          #202027
Gray 900 (Text):   #ECECEF
Gray 600:          #6B6B78
Gray 400:          #45454B
Primary Blue:      #4A9DFF
Border:            #2C2C35
```

## Do's and Don'ts

### Do
- 한 화면에 하나의 핵심 액션만 배치
- 충분한 여백으로 정보 계층을 표현
- 숫자와 금액은 모노스페이스 또는 고정폭으로 표시
- 중요한 액션에만 Primary 색상 사용
- 부드러운 모서리(border-radius 8-16px) 사용

### Don't
- 한 화면에 여러 CTA를 경쟁시키지 않기
- 강한 그림자나 테두리를 남용하지 않기
- 빨간색을 장식 용도로 사용하지 않기 (에러/위험 전용)
- 텍스트를 12px 미만으로 줄이지 않기
- 불필요한 애니메이션 추가하지 않기
