# Naver Design System

> 네이버. 한국 최대 포털. 그린 브랜드와 정보 밀도 높은 UI.

## Design Philosophy

- **Comprehensive**: 다양한 서비스를 하나의 플랫폼에서
- **Efficient**: 정보를 빠르게 탐색하고 소비
- **Accessible**: 모든 연령대가 사용 가능한 보편적 디자인
- **Consistent**: 수백 개 서비스 간 일관된 경험

## Color System

### Primary

```
Naver Green:           #03C75A
Naver Green Dark:      #02B350
Naver Green Light:     #1DD267
```

### Semantic

```
Red (Error):           #FF3848
Green (Success):       #03C75A
Blue (Link):           #1A73E8
Yellow (Warning):      #FFB600
```

### Gray Scale

```
Gray 900 (Text):       #1E1E1E
Gray 800:              #333333
Gray 700:              #505050
Gray 600:              #666666
Gray 500:              #888888
Gray 400:              #A6A6A6
Gray 300:              #C7C7C7
Gray 200:              #DEDEDE
Gray 100:              #F0F0F0
Gray 50:               #F7F7F7
White:                 #FFFFFF
```

### Background

```
Surface:               #FFFFFF
Background:            #F5F6F8
Search BG:             #FFFFFF
Panel BG:              #F7F7F7
```

## Typography

### Font Family

```css
font-family: 'Noto Sans KR', 'Apple SD Gothic Neo',
  -apple-system, BlinkMacSystemFont, 'Malgun Gothic', sans-serif;

/* 네이버 서비스 전용 */
font-family: 'Naver Nanum Gothic', 'Nanum Gothic', sans-serif;
```

### Scale

```
Display:    36-40px / 700
Heading 1:  24-28px / 700
Heading 2:  20-22px / 700
Heading 3:  17-18px / 700
Body 1:     15-16px / 400
Body 2:     13-14px / 400
Caption:    11-12px / 400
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
4px   8px   10px   12px   16px   20px   24px   30px   40px
```

### Container

```
Max Width:       1130px (portal)
Sidebar:         300px (right panel)
Content Padding: 20px
List Gap:        1px (구분선)
```

### Breakpoints

```
Mobile:     < 640px
Tablet:     640px - 1023px
Desktop:    >= 1024px
Wide:       >= 1280px
```

## Components

### Buttons

```css
/* Primary (Naver Login) */
background: #03C75A;
color: #FFFFFF;
border-radius: 6px;
padding: 13px 24px;
font-weight: 700;
font-size: 16px;
height: 48px;

/* Secondary */
background: #FFFFFF;
color: #1E1E1E;
border: 1px solid #C7C7C7;
border-radius: 6px;

/* Text Button */
color: #1A73E8;
background: transparent;
```

### Search Bar

```css
background: #FFFFFF;
border: 2px solid #03C75A;
border-radius: 10px;
padding: 12px 16px;
font-size: 18px;
height: 52px;
/* 포커스 시 */
box-shadow: 0 2px 8px rgba(3, 199, 90, 0.2);
```

### Cards (News/Content)

```css
background: #FFFFFF;
border: 1px solid #DEDEDE;
border-radius: 8px;
padding: 16px;
/* Hover */
border-color: #03C75A;
```

### Tabs

```css
/* Active */
color: #03C75A;
border-bottom: 2px solid #03C75A;
font-weight: 700;

/* Inactive */
color: #666666;
border-bottom: none;
```

### Input

```css
background: #FFFFFF;
border: 1px solid #DEDEDE;
border-radius: 4px;
padding: 10px 12px;
font-size: 14px;
/* Focus */
border-color: #03C75A;
```

## Elevation & Depth

```
Level 0: none
Level 1: 0 1px 3px rgba(0, 0, 0, 0.06)
Level 2: 0 2px 6px rgba(0, 0, 0, 0.08)
Level 3: 0 4px 12px rgba(0, 0, 0, 0.1)
Level 4: 0 8px 20px rgba(0, 0, 0, 0.12)
```

## Motion & Animation

```css
Duration:
  Fast:    150ms
  Normal:  200ms
  Slow:    300ms

Easing:
  Default: ease
  Enter:   ease-out
  Exit:    ease-in
```

## Iconography

```
Style:     Outlined + Filled (context-dependent)
Sizes:     14px, 16px, 20px, 24px
Color:     Gray 600, Green for active/brand
```

## Dark Mode

```
Surface:           #1E1E1E
Background:        #121212
Elevated:          #292929
Text Primary:      #E0E0E0
Text Secondary:    #888888
Naver Green:       #03C75A (유지)
Border:            #3A3A3A
Search Border:     #03C75A
```

## Do's and Don'ts

### Do
- 네이버 로그인 버튼은 공식 가이드 준수 (그린 배경, 흰색 N 로고)
- 검색 바는 그린 테두리로 브랜드 강조
- 정보 밀도가 높은 레이아웃에서는 구분선 활용
- 링크 텍스트는 파란색(#1A73E8) 사용

### Don't
- 네이버 그린을 에러/경고 표시에 사용하지 않기
- 검색 바 테두리를 다른 색으로 변경하지 않기
- 과도한 여백으로 정보 밀도를 낮추지 않기
- N 로고를 변형하거나 다른 색으로 사용하지 않기
