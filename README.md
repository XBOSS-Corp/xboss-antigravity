# 엑스보스 XBOSS | 사업자 휴폐업 조회와 건강보험 EDI 공지 확인

<img src="assets/logo.png" alt="엑스보스" width="84" height="84">

엑스보스(XBOSS)로 사업자등록번호의 휴폐업 상태, 건강보험 EDI 공지와 나라장터 제재 내역을 조회합니다. 홈택스 전자세금계산서와 은행 입금 대조, 4대보험 고지, 공공입찰과 광고 성과 분석에 필요한 자료와 연결 조건도 안내합니다.

## 첫 조회

[Antigravity CLI](https://antigravity.google/docs/cli/)를 준비하고 아래 명령을 실행하세요. 같은 이름의 플러그인이 이미 있으면 먼저 설치 출처와 설정을 확인하세요.

```sh
agy plugin install https://github.com/XBOSS-Corp/xboss-antigravity
agy plugin list
```

Google 계정으로 Antigravity에 로그인하고 새 대화를 여세요. 엑스보스 가입이나 사업장 인증서 없이 공개 공지부터 확인할 수 있습니다.

```text
건강보험 EDI 공지사항 위에서 세 건을 날짜와 함께 보여줘
```

상단에 고정된 공지와 최근 게시글의 순서는 다를 수 있습니다. 게시일이 가장 최근인 글이 필요하면 이렇게 요청하세요.

```text
건강보험 EDI 공지 첫 페이지에서 최근 세 건의 날짜와 제목을 알려줘
```

- “건보 EDI에 뭐 올라왔어? 맨 위 공지 세 개만 알려줘.”처럼 평소 표현으로도 요청할 수 있습니다.
- 권한 확인 창이 뜨면 엑스보스의 공개 공지 목록과 요청한 페이지만 확인하세요. 이 조회에 터미널 명령 실행, 업무 파일 쓰기, 인증서 등록은 필요하지 않습니다.
- 실행 계획만 나오면 일반 대화에서 다시 요청하세요. 응답에 나온 게시일과 제목은 조회한 페이지 범위의 결과입니다.
- 방법만 알고 싶다면 “건강보험 EDI 공지를 어디서 확인하는지 방법만 설명해 줘. 실제로 조회하진 마.”라고 요청하세요.

### 조회가 되지 않을 때

`agy plugin list`에서 `xboss`가 활성 상태인지 확인하고 새 대화를 여세요. 개인별 고지액은 공개 공지에서 확인할 수 없습니다. 문제가 계속되면 [지원 메일](mailto:support@xboss.biz)에 CLI 버전과 오류 문구만 알려 주세요. 인증 정보와 업무 자료는 보내지 마세요.

<details>
<summary>관리자가 확인할 조회 정보</summary>

건강보험 공지 요청의 서버는 `xboss_public`이고 도구는 `nhis_edi__public__notices__list`입니다. 첫 페이지의 입력은 `{"page":1}`입니다. 사용자가 요청문에 이 이름을 입력할 필요는 없습니다.

</details>

다음으로 **엑스보스 공식 예제 번호 1248100998의 사업 상태를 한 번 조회해 줘**라고 요청할 수 있습니다. 실제 조회 결과는 시점에 따라 달라집니다.

## 조회 범위와 데이터

- 엑스보스 별도 로그인 없이 사용할 수 있는 공개 조회 도구 9개를 지정했습니다. 건강보험 공지와 자료실, 국세청 사업 상태, 나라장터 제재, 기업 개요와 재무 요약, 통신판매 사업자, 국민연금 및 고용산재보험 가입 사업장입니다. [도구 목록](mcp_config.json)을 확인하세요.
- 호출 시 요청 필드가 https://api.xdata.kr/mcp 로 전송됩니다. 원천기관 장애나 이용 한도가 있을 수 있습니다. 권한이 있는 자료만 사용하고 비밀키, 개인 식별번호, 내부 원장을 입력하지 마세요. 검색 결과가 비어 있으면 원문을 재확인하세요.
- 플러그인을 제거할 때는 `agy plugin uninstall xboss`를 사용하세요. [MCP 사용 안내](https://developer.xdata.kr/common-guide/mcp-overview)와 [지원 메일](mailto:support@xboss.biz)을 이용할 수 있습니다.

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
