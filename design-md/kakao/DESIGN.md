# Kakao Design System

> 카카오. 기술과 사람이 만드는 더 나은 세상. 노란색 브랜드 아이덴티티.

## Design Philosophy

- **Connected**: 사람과 사람, 사람과 기술을 연결
- **Friendly**: 누구에게나 친근하고 편안한 경험
- **Reliable**: 일상에서 믿고 쓸 수 있는 안정감
- **Playful**: 카카오프렌즈와 함께하는 즐거움

## Color System

### Primary

```
Kakao Yellow:          #FEE500
Kakao Brown:           #3C1E1E
Kakao Black:           #191919
```

### Semantic

```
Red (Error):           #F25555
Green (Success):       #47B881
Blue (Info/Link):      #4A90D9
Yellow (Warning):      #F5A623
```

### Gray Scale

```
Gray 900 (Text):       #191919
Gray 800:              #333333
Gray 700:              #4D4D4D
Gray 600:              #666666
Gray 500:              #999999
Gray 400:              #B3B3B3
Gray 300:              #CCCCCC
Gray 200:              #E0E0E0
Gray 100:              #F0F0F0
Gray 50:               #F9F9F9
White:                 #FFFFFF
```

### Background

```
Surface:               #FFFFFF
Background:            #F6F6F6
Kakao BG:              #FEE500
Chat BG:               #ABC1D1
```

## Typography

### Font Family

```css
font-family: 'Apple SD Gothic Neo', 'Noto Sans KR',
  -apple-system, BlinkMacSystemFont, sans-serif;
```

### Scale

```
Display:    36-48px / 700
Heading 1:  26-28px / 700
Heading 2:  20-22px / 600
Heading 3:  17-18px / 600
Body 1:     15-16px / 400
Body 2:     13-14px / 400
Caption:    11-12px / 400
```

## Spacing & Layout

### Spacing Scale

```
4px   8px   12px   16px   20px   24px   32px   40px   48px
```

### Container

```
Max Width:       480px (카카오톡 기준)
Content Padding: 16px
List Gap:        0 (구분선 사용)
```

## Components

### Buttons

```css
/* Kakao Login */
background: #FEE500;
color: #191919;
border-radius: 6px;
padding: 12px 24px;
font-weight: 600;
font-size: 15px;
height: 44px;

/* Primary (서비스 내) */
background: #191919;
color: #FFFFFF;
border-radius: 8px;

/* Secondary */
background: #F0F0F0;
color: #191919;
```

### Chat Bubble

```css
/* 보낸 메시지 */
background: #FEE500;
color: #191919;
border-radius: 16px;
padding: 8px 12px;
max-width: 65%;

/* 받은 메시지 */
background: #FFFFFF;
color: #191919;
border-radius: 16px;
```

### Cards

```css
background: #FFFFFF;
border-radius: 12px;
overflow: hidden;
border: 1px solid #E0E0E0;
```

### Input

```css
background: #F0F0F0;
border: none;
border-radius: 20px;
padding: 10px 16px;
font-size: 15px;
/* Focus */
background: #FFFFFF;
border: 1px solid #CCCCCC;
```

## Elevation & Depth

```
Level 0: none
Level 1: 0 1px 3px rgba(0, 0, 0, 0.08)
Level 2: 0 2px 6px rgba(0, 0, 0, 0.1)
Level 3: 0 4px 12px rgba(0, 0, 0, 0.12)
```

## Motion & Animation

```css
Duration:
  Fast:    150ms
  Normal:  200ms
  Slow:    300ms

Easing:
  Default: ease-in-out
  Enter:   ease-out
  Exit:    ease-in
```

## Iconography

```
Style:     Filled, rounded
Sizes:     18px, 22px, 26px
Color:     Gray 600 default, Black for active
```

## Dark Mode

```
Surface:           #1E1E1E
Background:        #121212
Elevated:          #2C2C2C
Text Primary:      #E0E0E0
Text Secondary:    #999999
Kakao Yellow:      #FEE500 (유지)
Chat BG:           #1A2733
```

## Do's and Don'ts

### Do
- 카카오 로그인 버튼은 공식 가이드라인 준수 (노란 배경, 검정 텍스트)
- 채팅 인터페이스는 둥근 버블(16px radius) 사용
- 카카오프렌즈 이모티콘은 공식 에셋만 사용
- 노란색은 브랜드 요소와 로그인에만 제한적 사용

### Don't
- 카카오 옐로우를 에러/경고 색상으로 사용하지 않기
- 채팅 버블을 사각형으로 만들지 않기
- 카카오프렌즈 캐릭터를 변형하지 않기
- 노란색 배경 위에 흰색 텍스트 사용하지 않기
