## 변경 한 눈에 보기 👀
##### 1. 기존에 4.1/5.0 으로 나누어 제공되던 API 를 하나의 버전으로 통합 제공 
##### 2. 최대한 기존 운영 노하우를 그대로 활용하실 수 있도록 API 별 기능과 필드 스펙은 최대한 동일하게 유지
##### 3. 주문등록 연동 버전 (1.0/2.1) 에 따라 클레임 기타비용 처리 방법이 달라짐
##### 4. OAuth 2.0 도입으로 인증 과정 표준화
##### 5. 반품요청 시 자동수거지시 (지정반품/일반반품택배) 기능 추가
##### 6. 세분화되고 직관적인 오류 코드 제공

---

## 스펙 비교
| 구분                    | (outdated) SOAP | (new) REST | 문서 |
|-------------------------|-------------------------------|------|---------------|
| 사용 기술   | 표준 SOAP 1.1/1.2 | RESTful |  |
| 응답 형식   | XML | JSON | |
| 날짜/시간 규격    | ISO 8601 | ISO 8601 | |
| 오류 코드 |  | 세분화 | 📖 [API 문서 가이드](https://sandbox-api.pay.naver.com/npay/partner#tag/%EC%A3%BC%EB%AC%B8-%EC%A1%B0%ED%9A%8C) → Responses |
| 요청량 제한 | X | O | 📖 [API 문서 가이드](https://sandbox-api.pay.naver.com/npay/partner#section/API/%EC%A0%9C%EC%95%BD-%EC%82%AC%ED%95%AD) |
| 인증 방식 | `AccessCredentialsType` 구조체 사용 | OAuth2 - Client Credentials Grant |  |

## 용어 비교
| 구분                    | (outdated) SOAP | (new) REST | 문서 |
|-------------------------|-------------------------------|------|---------------|
| 인증 정보   | `AccessLicense` + `secretKey` | 애플리케이션 `ID` + `시크릿` | |

## 제공 API 비교

| 구분                    | ➖(outdated) SOAP | ➕(new) REST | 비고        |
|-------------------------|-------------------------------|------|---------------|
| 주문조회   | GetChangedProductOrderList | 변경 상품 주문 내역 조회       | |
|           | GetProductOrderInfoList | 상품 주문 상세 내역 조회        | |
|           | GetProductOrderIDList | 상품 주문 번호 목록 조회        | ✨신규 제공 |
|           | GetMigratedProductOrderList|         | fade-out |
|           | - | 조건형 상품 주문 상세 내역 조회 | |
| 발주/발송  | PlaceProductOrder | 발주 확인 처리                 | |
|           | DelayProductOrder | 발송 지연 처리                 | |
|           | ShipProductOrder | 발송 처리                      | |
| 취소      | CancelSale | 취소 요청                      | |
|           | ApproveCancelApplication | 취소 요청 승인                 | |
| 반품      | RequestReturn | 반품 요청                      | |
|           | ApproveReturnApplication | 반품 승인                      | |
|           | RejectReturn | 반품 거부(철회)                | |
|           | WithholdReturn | 반품 보류                      | 주문등록 2.1 전용 (기존 동일) |
|           | ReleaseReturnHold | 반품 보류 해제                 | 주문등록 2.1 전용 (기존 동일) |
| 교환      | ApproveCollectedExchange | 교환 수거 완료                 | |
|           | ReDeliveryExchange | 교환 재배송 처리               | |
|           | RejectExchange | 교환 거부(철회)                | |
|           | WithholdExchange | 교환 보류                      | |
|           | ReleaseExchangeHold | 교환 보류 해제                 | |
| 리뷰      | GetPurchaseReviewList | 리뷰 조회                     | |


