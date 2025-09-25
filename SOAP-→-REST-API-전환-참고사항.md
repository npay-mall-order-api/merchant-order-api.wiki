## 스펙 비교
| 구분                    | (outdated) SOAP | (new) REST | 문서 |
|-------------------------|-------------------------------|------|---------------|
| 사용 기술   | 표준 SOAP 1.1/1.2 | RESTful |  |
| 응답 형식   | XML | JSON | |
| 날짜/시간 규격    | ISO 8601 | ISO 8601 | |
| 오류 코드 |  | 세분화 | ➡ 📖 [API 문서 가이드](https://api.pay.naver.com/npay/partner#tag/%EC%A3%BC%EB%AC%B8-%EC%A1%B0%ED%9A%8C) → Responses → 400/500 (실패) |
| 요청량 제한 | X | O | ➡ 📖 [API 문서 가이드](https://api.pay.naver.com/npay/partner#section/API/%EC%A0%9C%EC%95%BD-%EC%82%AC%ED%95%AD) |
| 인증 방식 | `AccessCredentialsType` 구조체 사용 | OAuth2 - Client Credentials Grant |  |

## 용어 비교
| 구분                    | (outdated) SOAP | (new) REST | 문서 |
|-------------------------|-------------------------------|------|---------------|
| 인증 정보   | `AccessLicense` + `secretKey` | 애플리케이션 `ID` + `시크릿` | |

## 제공 API 비교

| 구분                    | (outdated) SOAP | (new) REST | 비고        |
|-------------------------|-------------------------------|------|---------------|
| 주문조회   | GetChangedProductOrderList | 변경 상품 주문 내역 조회       | |
|           | GetProductOrderInfoList | 상품 주문 상세 내역 조회        | |
|           | GetProductOrderIDList | 상품 주문 번호 목록 조회        | |
|           | - | 조건형 상품 주문 상세 내역 조회 | |
| 발주/발송  | PlaceProductOrder | 발주 확인 처리                 | |
|           | DelayProductOrder | 발송 지연 처리                 | |
|           | ShipProductOrder | 발송 처리                      | |
| 취소      | CancelSale | 취소 요청                      | |
|           | ApproveCancelApplication | 취소 요청 승인                 | |
| 반품      | RequestReturn | 반품 요청                      | |
|           | ApproveReturnApplication | 반품 승인                      | |
|           | RejectReturn | 반품 거부(철회)                | |
|           | WithholdReturn | 반품 보류                      | |
|           | ReleaseReturnHold | 반품 보류 해제                 | |
| 교환      | ApproveCollectedExchange | 교환 수거 완료                 | |
|           | ReDeliveryExchange | 교환 재배송 처리               | |
|           | RejectExchange | 교환 거부(철회)                | |
|           | WithholdExchange | 교환 보류                      | |
|           | ReleaseExchangeHold | 교환 보류 해제                 | |
| 리뷰      | GetPurchaseReviewList | 리뷰 조회                     | |


