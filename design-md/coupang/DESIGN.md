# Coupang Design System

> 쿠팡. 로켓배송. 빠르고 효율적인 쇼핑 경험에 최적화된 UI.

## Design Philosophy

- **Speed**: 빠른 탐색과 구매 결정을 돕는 구조
- **Trust**: 가격, 배송, 리뷰 정보의 명확한 전달
- **Efficiency**: 최소 탭으로 주문 완료
- **Value**: 가격 대비 가치를 시각적으로 강조

## Color System

### Primary

```
Coupang Red:           #E52528
Coupang Red Dark:      #CC1F22
Rocket Blue:           #346AFF
```

### Semantic

```
Red (Sale/Error):      #E52528
Blue (Rocket):         #346AFF
Green (Success):       #00891A
Gold (Rating):         #FFBF00
Orange (Wow):          #FF5A00
```

### Gray Scale

```
Gray 900 (Text):       #111111
Gray 800:              #333333
Gray 700:              #555555
Gray 600:              #777777
Gray 500:              #999999
Gray 400:              #BBBBBB
Gray 300:              #DDDDDD
Gray 200:              #EEEEEE
Gray 100:              #F5F5F5
Gray 50:               #FAFAFA
White:                 #FFFFFF
```

### Background

```
Surface:               #FFFFFF
Background:            #F5F5F5
Sale BG:               #FFF0F0
Rocket BG:             #F0F5FF
```

## Typography

### Font Family

```css
font-family: -apple-system, BlinkMacSystemFont, 'Apple SD Gothic Neo',
  'Noto Sans KR', 'Malgun Gothic', sans-serif;
```

### Scale

```
Display:    28-32px / 700
Heading 1:  22-24px / 700
Heading 2:  18-20px / 700
Heading 3:  16-17px / 700
Body 1:     14-15px / 400
Body 2:     13px    / 400
Caption:    11-12px / 400
Price:      18-24px / 700 (tabular-nums)
```

## Components

### Product Card

```css
background: #FFFFFF;
padding: 12px;
border: none;
/* 제품 이미지: 1:1 비율 */
/* 가격: Bold, 크게 */
/* 배송 뱃지: 파란색 또는 빨간색 */

.price { font-size: 20px; font-weight: 700; color: #111111; }
.original-price { font-size: 13px; color: #999999; text-decoration: line-through; }
.discount-rate { font-size: 18px; font-weight: 700; color: #E52528; }
.rocket-badge { color: #346AFF; font-weight: 700; font-size: 12px; }
```

### Buttons

```css
/* Primary (구매하기) */
background: #E52528;
color: #FFFFFF;
border-radius: 4px;
padding: 12px 24px;
font-weight: 700;

/* Cart */
background: #346AFF;
color: #FFFFFF;
border-radius: 4px;

/* Sizes */
Large:  height: 52px; font-size: 17px;
Medium: height: 44px; font-size: 15px;
Small:  height: 36px; font-size: 13px;
```

### Search Bar

```css
background: #FFFFFF;
border: 2px solid #E52528;
border-radius: 4px;
padding: 10px 12px;
font-size: 15px;
```

### Rating Stars

```css
color: #FFBF00;
font-size: 14px;
/* 별점 숫자 */
color: #346AFF;
font-weight: 700;
```

## Elevation & Depth

```
Level 0: none
Level 1: 0 1px 2px rgba(0, 0, 0, 0.06)
Level 2: 0 2px 4px rgba(0, 0, 0, 0.08)
Level 3: 0 4px 8px rgba(0, 0, 0, 0.1)
```

## Do's and Don'ts

### Do
- 가격은 항상 굵고 크게, 할인율은 빨간색
- 로켓배송 뱃지는 파란색으로 강조
- 제품 이미지는 깨끗한 흰 배경에 1:1 비율
- 리뷰 수와 별점을 눈에 띄게 배치
- 탐색 효율을 위해 그리드 레이아웃 사용

### Don't
- 제품 카드에 과도한 그림자나 테두리 넣지 않기
- 가격 외 정보에 빨간색 사용하지 않기
- 제품 이미지를 워터마크나 텍스트로 가리지 않기
- 구매 버튼과 장바구니 버튼을 같은 색으로 하지 않기
