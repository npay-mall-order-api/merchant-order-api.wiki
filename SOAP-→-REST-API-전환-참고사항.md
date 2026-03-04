## API 변경 한 눈에 보기👀
### 유지되는 점
👉기존 운영 노하우를 그대로 활용하실 수 있도록 API 별 기능과 필드 스펙은 최대한 동일하게 유지

### 개선되는 점
✨기존에 4.1/5.0 으로 나누어 제공되던 API 를 하나의 버전으로 통합 제공<br />
&nbsp;&nbsp;&nbsp;&nbsp;API 가 통합됨에 따라 주문 버전 (1.0/2.1) 에 따라 클레임 기타비용 처리 방법이 변경됨<br />
✨OAuth 2.0 도입으로 인증 과정 표준화<br />
✨조건형 상품 주문 상세 내역 조회 API 신규 제공<br />
&nbsp;&nbsp;&nbsp;&nbsp;기존에는 변경상태 (`LastChangedTypeCode`) 기반으로 제공되었으나, 사용자가 필요한 상태의 주문을 직관적으로 조회 가능한 API 를 추가로 제공<br />
✨세분화되고 직관적인 오류 코드 제공<br />
✨페이징 기능 제공<br />
✨반품요청 시 자동수거지시 (지정반품/일반반품택배) 기능 추가<br />
✨수량클레임 기능 추가 예정 (2.1 주문만 가능)<br />
&nbsp;&nbsp;&nbsp;&nbsp;수량클레임 : 하나의 상품주문에서 수량단위로도 취소/반품/교환할 수 있는 기능

---

## 운영 변경 한 눈에 보기👀
✨API 개발 가이드를 웹으로 제공 <br />
&nbsp;&nbsp;&nbsp;&nbsp;(기존) PDF 파일 → (변경) 웹<br />
✨API 공지사항/릴리즈노트 등을 깃헙에서 제공<br />
&nbsp;&nbsp;&nbsp;&nbsp;(기존) 메일 →(변경) 깃헙<br />
✨API 연동 중 기술지원 문의 답변은 깃헙에서 진행<br />
&nbsp;&nbsp;&nbsp;&nbsp;(기존) 메일 → (변경) 깃헙

--- 

## 변경 일정 타임라인
1.  **2026년 03월 04일: REST API 공식 오픈**
    * 이날 이후 발생하는 **모든 신규 요청건**은 무조건 **REST**로만 연동 가능합니다.
    * SOAP 방식의 신규 연동은 더 이상 지원되지 않습니다.

2.  **~2027년 6월 이전 : SOAP → REST 전환 필요**
    * 기존에 SOAP 방식을 사용 중인 곳은 이 기간 내에 반드시 REST로 전환을 완료해야 합니다.

3.  **2027년 6월 이후~ : SOAP 서비스 종료 (Fade Out)**
    * SOAP 호출이 완전히 차단되며, 이후에는 **호출 및 응답이 불가능**합니다.

---

### 📊 연동 방식 비교 요약

| 구분 | 2026. 03. 04 이전 | 2026. 03. 04 이후 | 2027. 6월 이후 |
| :--- | :---: | :---: | :---: |
| **신규 연동** | SOAP 연동 | **REST 연동** | **REST 연동** |
| **기존 SOAP 유지** | 유지 가능 | **전환 권고 기간** | **사용 불가 (차단)** |
| **주요 사항** | - | REST API 오픈 | SOAP 서비스 종료 |




※ 변경 자세히 보기 : 
[Npay주문형가맹점API_주문관리API변경사항안내_260304.pdf](https://github.com/user-attachments/files/25595437/Npay.API_.API._260304.pdf)


---

## 스펙 비교
| 구분                    | ➖(outdated) SOAP | ➕(new) REST | 문서 |
|-------------------------|-------------------------------|------|---------------|
| 사용 기술   | 표준 SOAP 1.1/1.2 | RESTful |  |
| 응답 형식   | XML | JSON | |
| 날짜/시간 규격    | ISO 8601 | ISO 8601 | |
| 오류 코드 |  | 세분화 | 📖 [API 문서 가이드](https://sandbox-api.pay.naver.com/npay/partner#tag/%EC%A3%BC%EB%AC%B8-%EC%A1%B0%ED%9A%8C) → Responses |
| 요청량 제한 | X | O | 📖 [API 문서 가이드](https://sandbox-api.pay.naver.com/npay/partner#section/API/%EC%A0%9C%EC%95%BD-%EC%82%AC%ED%95%AD) |
| 인증 방식 | `AccessCredentialsType` 구조체 사용 | OAuth2 - Client Credentials Grant |  |

## 용어 비교
| 구분                    | ➖(outdated) SOAP | ➕(new) REST | 문서 |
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
