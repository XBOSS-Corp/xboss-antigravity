# 엑스보스 XBOSS | 사업자 휴폐업 조회와 건강보험 EDI 공지 확인

<img src="assets/logo.png" alt="엑스보스" width="84" height="84">

엑스보스(XBOSS)로 사업자등록번호의 휴폐업 상태, 건강보험 EDI 공지와 나라장터 제재 내역을 조회합니다. 홈택스 전자세금계산서와 은행 입금 대조, 4대보험 고지, 공공입찰과 광고 성과 분석에 필요한 자료와 연결 조건도 안내합니다.

## 첫 조회

[Antigravity CLI](https://antigravity.google/docs/cli/)를 준비하고 아래 명령을 실행하세요. 같은 이름의 플러그인이 이미 있으면 먼저 설치 출처와 설정을 확인하세요.

```sh
agy plugin install https://github.com/XBOSS-Corp/xboss-antigravity
agy plugin list
```

새 세션에서 **건강보험 EDI 공지 첫 페이지에서 최근 세 건의 날짜와 제목을 알려줘**라고 요청하세요. 조회 전에 표시되는 도구와 입력을 확인합니다. 다른 예제로 **엑스보스 공식 예제 번호 1248100998의 사업 상태를 확인해 줘**를 사용할 수 있습니다. 결과는 조회 시점에 따라 달라집니다.

## 조회 범위와 데이터

- 엑스보스 별도 로그인 없이 사용할 수 있는 공개 조회 도구 9개를 지정했습니다. 건강보험 공지와 자료실, 국세청 사업 상태, 나라장터 제재, 기업 개요와 재무 요약, 통신판매 사업자, 국민연금 및 고용산재보험 가입 사업장입니다. [도구 목록](mcp_config.json)을 확인하세요.
- 호출 시 요청 필드가 https://api.xdata.kr/mcp 로 전송됩니다. 원천기관 장애나 이용 한도가 있을 수 있습니다. 권한이 있는 자료만 사용하고 비밀키, 개인 식별번호, 내부 원장을 입력하지 마세요. 검색 결과가 비어 있으면 원문을 재확인하세요.
- 도구가 보이지 않으면 플러그인의 활성 상태와 MCP 연결을 확인하고 새 세션을 시작하세요. 제거 명령은 `agy plugin uninstall xboss`입니다. [MCP 사용 안내](https://developer.xdata.kr/common-guide/mcp-overview)와 [지원 메일](mailto:support@xboss.biz)을 이용할 수 있습니다.

## 다음 업무에 필요한 자료

조회 결과로 무엇을 준비할지 확인하세요. 아래 첫 항목 외 기관 원본 조회, 자동화 팩은 별도 서비스이며 상품마다 가입, 기관 연결과 요금 조건이 다릅니다. 플러그인은 신고나 송금, 광고 변경을 실행하지 않습니다.

|업무별 안내|확인할 사항|
|---|---|
| [거래처가 정상 영업 중인지 확인](https://xboss.biz/service-products/opendata-nts-status?utm_source=antigravity&utm_medium=plugin&utm_campaign=business_workflows&utm_content=status) | 번호의 하이픈을 제거하고 조회 시점, 상태, 폐업일을 구분합니다. 미등록과 응답 누락은 재확인합니다. |
| [홈택스 전자세금계산서 조회](https://xboss.biz/service-products/%EC%A0%84%EC%9E%90%EC%84%B8%EA%B8%88%EA%B3%84%EC%82%B0%EC%84%9C-%EB%AA%A9%EB%A1%9D?utm_source=antigravity&utm_medium=plugin&utm_campaign=business_workflows&utm_content=invoice) | 매출 구분, 승인번호, 거래처, 합계금액, 작성일을 준비합니다. 수정세금계산서는 원본과 대조합니다. |
| [은행 입금 대조](https://xboss.biz/service-products/mcp-bundle-finance-card-v1?utm_source=antigravity&utm_medium=plugin&utm_campaign=business_workflows&utm_content=bank) | 은행별 입금 내역에 승인번호를 매핑합니다. 분할 입금은 거래번호로 중복을 제거하고 합산합니다. |
| [4대보험 고지 확인](https://xboss.biz/service-products/edi-nhis-edi-hr-payroll-premium-notices-search?utm_source=antigravity&utm_medium=plugin&utm_campaign=business_workflows&utm_content=edi) | 보험별 사업장과 귀속월을 맞춥니다. 정산분, 누락, 0원 고지를 구별합니다. |
| [공공입찰 공고와 참가자격 점검](https://xboss.biz/service-products/public-bid-pack-opportunity-v1-generate?utm_source=antigravity&utm_medium=plugin&utm_campaign=business_workflows&utm_content=bid) | 공고 정정 차수와 마감, 지역, 면허, 실적 조건을 원문과 대조합니다. |
| [네이버 검색광고와 Google 광고 성과 분석](https://xboss.biz/service-products/mcp-bundle-ad-automation-v1?utm_source=antigravity&utm_medium=plugin&utm_campaign=business_workflows&utm_content=ads) | 같은 기간과 통화, 전환 기준을 정합니다. 매체 간 중복 전환은 별도로 확인합니다. |

## 라이선스

[MIT](LICENSE) 라이선스는 이 패키지에 적용됩니다. 외부 서비스와 제공 데이터에는 각 이용 조건이 적용됩니다.
