## API 비교

| 구분                    | (outdated) SOAP | (new) REST | 비고                                               |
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


