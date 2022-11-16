# 📃 메인 페이지

### 공통 기능. viewport 사이즈에 따른 반응형 레이아웃 적용

> 전체 페이지

| web | responsive |
|-----|-----|
| <img src="https://user-images.githubusercontent.com/105091138/202218693-b3e9e09c-0391-4177-9d3d-012fe32c9f8b.gif" width="600"/> | <img src="https://user-images.githubusercontent.com/105091138/202212860-89de67ce-68a0-44a5-9dac-ac2ce5c4a5a0.gif" width="300"/> |  

### 주요 기능 1. Carousel

>  서비스 예시

| web | responsive |
|-----|-----|
| <img src="https://user-images.githubusercontent.com/105091138/202228814-11e10f05-21d7-423d-8848-81ead7db4cb4.gif" width="600"/> | <img src="https://user-images.githubusercontent.com/105091138/202229159-cae3fda4-b943-48a0-84b1-d7daa937d8a3.gif" width="300"/> |

>  기능 설명
* carousel 라이브러리 중 커스텀 변경이 자유로운 react-slick 을 선택해 프로젝트에 맞는 스타일로 커스터마이징
* viewport 사이즈 변경을 감지하는 custom hook을 구현하여 viewport 사이즈에 따라 Carousel 레이아웃 변경  

### 주요 기능 2. BEST & NEW 대표 상품 썸네일

>  서비스 예시

| web | responsive |
|-----|-----|
| <img src="https://user-images.githubusercontent.com/105091138/202233604-1d984537-9c48-4311-98a9-d618f8e40c71.gif" width="600"/> | <img src="https://user-images.githubusercontent.com/105091138/202234050-1a191589-9673-4adb-926a-37349d75a1bb.gif" width="300"/> |

>  기능 설명
* BEST 상품(누적 판매량 6위 이내의 6개 상품) 썸네일 구현
* NEW 상품(상품 등록일 기준 3일 이내의 상품 중 최신 등록 순 9개 상품) 썸네일 carousel 구현
* 각각의 상품 썸네일 이미지에 마우스 호버 시, 메인 썸네일 이미지에서 서브 썸네일 이미지로 변경
* 할인 중인 상품은 할인 가격으로 가격 변동 표시
