# 📃 상세 페이지

### 공통 기능. viewport 사이즈에 따른 반응형 레이아웃 적용

> 전체 페이지

| web | responsive |
|-----|-----|
| <img src="https://user-images.githubusercontent.com/105091138/203035451-6897b883-5045-40c3-9b47-86608c641b52.gif" width="500"/> | <img src="https://user-images.githubusercontent.com/105091138/203036330-a424b7d1-7533-4281-bcab-d3a0a1da6b73.gif" width="300"/> |  

### 주요 기능 1. 상품 정보 UI

>  서비스 예시

| web | responsive |
|-----|-----|
| <img src="" width="500"/> | <img src="" width="300"/> |

>  기능 설명
* 상품명 앞에 브랜드 표시
* 누적 판매량 상위 10개의 상품은 BEST 태그 뱃지 표시
* 등록일 3일 이내의 상품은 NEW 태그 뱃지 표시
* 재고 없는 상품 SOLDOUT 태그 뱃지 표시
* 할인 상품 SALE 태그 뱃지 표시 및 할인 가격 표시
* 상품 이미지에 마우스 호버 시, 메인 이미지에서 서브 이미지로 변경
* viewport 사이즈 변경을 감지하는 custom hook을 구현하여, viewport 사이즈에 따라 상품 썸네일을 Carousel로 변경

### 주요 기능 2. 상품 옵션 처리

>  서비스 예시

| web | responsive |
|-----|-----|
| <img src="" width="500"/> | <img src="" width="300"/> |

>  기능 설명
* 옵션이 있는 상품은 옵션 선택 드롭다운 UI 구현
* 상품의 수량을 카운트 버튼을 통해 사용자가 입력하면 총 가격(할인 상품인 경우, 할인가 적용 / 옵션 상품인 경우, 옵션별 추가 금액 적용)을 표시
* 옵션을 추가, 삭제, 옵션 수량을 수정하는 함수를 추출하여 반복되는 코드를 최소화, 전역으로 사용할 수 있도록 함수 모듈화
* 사용자가 선택한 옵션 배열을 IndexedDB에 저장하여 장바구니 페이지와 결제 페이지에서 해당 데이터를 사용할 수 있도록 구현

### 주요 기능 3. 페이지 라우팅

>  서비스 예시

| web | responsive |
|-----|-----|
| <img src="" width="500"/> | <img src="" width="300"/> |

>  기능 설명
* 

### 주요 기능 4. 관심 상품

>  서비스 예시

| web | responsive |
|-----|-----|
| <img src="" width="500"/> | <img src="" width="300"/> |

>  기능 설명
* 

### 주요 기능 5. 구매평

>  서비스 예시

| web | responsive |
|-----|-----|
| <img src="" width="500"/> | <img src="" width="300"/> |

>  기능 설명
* 