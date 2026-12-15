# 바닥가 MCP — 쿠팡 가격 기록 (Badakga · Coupang Price History)

쿠팡 상품이 **지금 싼 때인지** 바닥가([badakga.com](https://badakga.com))가 매일 기록한 가격으로 알려 주는 원격 MCP 서버예요.
설치할 것 없이 주소만 넣으면 됩니다.

> Remote MCP server that answers "Is this Coupang (Korea) product cheap right now?" using badakga.com's daily price history — current price, recorded low/high with dates, and per-unit prices. No install, no API key.

## 연결 주소 (Endpoint)

| 용도 | 주소 | 방식 |
|---|---|---|
| 일반 (Claude, Cursor, ChatGPT 등) | `https://badakga.com/mcp` | Streamable HTTP |

인증 없음 · 읽기 전용 · 개인 정보를 받지 않아요. (No auth, read-only, no personal data.)

### Claude Desktop / Cursor 설정 예

```json
{
  "mcpServers": {
    "badakga": { "url": "https://badakga.com/mcp" }
  }
}
```

## 도구 (Tools)

| 이름 | 하는 일 |
|---|---|
| `search_products` | 상품 이름·브랜드·모델 코드(예: 32UP830K)·품목(예: 생수 2L)으로 찾고, 지금 가격과 기록 최저·최고가, 지금 사도 되는지 판정을 돌려줘요 |
| `get_product` | 바닥가 상품 키(상품번호-옵션번호)로 한 상품의 가격 기록과 판정을 돌려줘요 |
| `find_price_drops` | 지금 가격이 바닥가 기록 중 가장 낮은 상품을 품목·최소 가격 조건으로 찾아요 |
| `compare_models` | 두 모델(예: 갤럭시 S26 vs 아이폰 17)의 지금 가장 싼 판매가와 기록 최저가를 나란히 보여 줘요 |
| `get_bundle_estimate` | 본체와 같이 사는 세트(게이밍 노트북+쿨러, PS5 세트, 차종별 타이어 4개, PC 견적 등)의 오늘 합계 |
| `find_compatible_parts` | 기기(정수기·음식물처리기·청소기 등)에 맞는 필터·소모품·호환품 |
| `per_unit_price` | 생수·화장지·세제·기저귀처럼 묶음 품목의 1L·1매·1개당 가격 순위 |

## 이렇게 물어보세요 (Examples)

- 에어팟 프로 3 지금 사도 돼?
- 생수 2L 1개당 제일 싼 거 알려줘
- RTX 5070 노트북 요즘 가격 내렸어?
- 갤럭시 S26이랑 S26 울트라 가격 비교해 줘
- 아반떼 타이어 4개 오늘 얼마야?

## 등록된 곳 (Listed on)

- 공식 MCP 목록 (registry.modelcontextprotocol.io): `com.badakga/coupang-price-history`
- [mcpservers.org](https://mcpservers.org/servers/yks85262-lab/badakga-mcp)
- 카카오 PlayMCP: 바닥가 - 쿠팡 가격 기록

## 알아 두세요 (Notes)

- 가격은 **확인 시각 기준**이에요. 결제 전 쿠팡에서 다시 확인하세요.
- 바닥가는 앞으로의 가격을 예측하지 않고, 품질을 평가하지 않아요.
- 바닥가는 쿠팡 파트너스 활동으로 수수료를 받아요. 응답의 상품 링크에는 파트너스 링크가 들어 있어요.

## 문의

https://badakga.com/ai/
