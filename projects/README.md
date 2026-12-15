# projects

> 개념 폴더에서 배운 것을 합친 종합 실습

## 레슨

| 레슨 | 원본 | 쓰는 개념 |
|---|---|---|
| [01_cart_total.html](01_cart_total.html) | 기본 09 `실습/09_cart_total.html` | 상수, 객체 배열, 함수, `filter`, for 누적, 삼항 연산자, `toLocaleString`, `console.table` |
| [02_mini_shop_project.html](02_mini_shop_project.html) | 콜백 10 `JS_콜백함수_실습/10_mini_shop_project.html` | `debounce`, 정렬 콜백 객체, `filter → filter → sort`, `map` 으로 화면 그리기, `reduce`, 이벤트 위임 |

## 이론 목차

1. 장바구니 계산기: [01_values](../01_values/README.md) ~ [04_objects](../04_objects/README.md) 를 한 파일에 (01_cart_total)
2. 상태 → 계산 → 그리기(render): 데이터가 바뀌면 화면 전체를 다시 그린다 (02_mini_shop_project)
3. `debounce`: 함수를 받아 새 함수를 돌려주는 고차 함수. 마지막 입력 뒤 잠깐 기다렸다 한 번만 실행하고, `clearTimeout` 할 타이머를 closure 로 기억한다 · [변수의 유효범위와 클로저](https://ko.javascript.info/closure), [call/apply와 데코레이터](https://ko.javascript.info/call-apply-decorators)

## 생각해 본 것

레슨 끝 「생각해 보기」 질문과 내 답 (질문 4개). 직접 돌려 본 답은 (실행해서 확인함), 못 돌려 본 답은 (직접 해 보진 않음) 으로 적었다.

- [01_cart_total](#01_cart_total) · [02_mini_shop_project](#02_mini_shop_project)

### 01_cart_total

기본 09. 종합 — 장바구니 계산기 · [파일 열기](01_cart_total.html)

**1. 쿠폰(정액 2,000원 할인)을 추가하려면 어느 부분을 고치면 될까?**

- 맨 위 상수에 COUPON = 2000 을 더하고 금액 계산 부분만 고침. afterDiscount = sum - discount - COUPON.
- 쿠폰을 배송비 판단 전에 뺄지 뒤에 뺄지(5만원 기준에 넣을지)는 정해야 함 (직접 해 보진 않음).

**2. 계산 함수를 따로 나누어 두면 어떤 점이 좋을까?**

- 할인율이나 합계 규칙이 바뀌면 그 함수 한 곳만 고치면 됨. 다른 장바구니에도 그대로 다시 쓸 수 있고, discountRate('GOLD') 처럼 함수 하나만 따로 불러 결과를 확인하기 쉬움.

### 02_mini_shop_project

콜백 10. 종합 프로젝트 미니 쇼핑몰 · [파일 열기](02_mini_shop_project.html)

**1. debounce 없이 input 이벤트에 render 를 바로 연결하면 '기계식 키보드' 를 입력하는 동안 render 가 몇 번 실행될까? 목록을 서버에서 받아오는 상황이라면 어떤 문제가 생길까?**

- 한글은 자음·모음을 누를 때마다(조합 중에도) input 이 일어나서 ㄱ ㅣ ㄱ ㅖ ㅅ ㅣ ㄱ 띄어쓰기 ㅋ ㅣ ㅂ ㅗ ㄷ ㅡ 로 14번쯤 실행됨 (직접 세어 보진 않음).
- 서버에서 받는다면 글자마다 요청이 가서 서버 부담이 커지고, 응답이 늦게 온 옛 검색어 결과가 최신 결과를 덮어쓸 수도 있음.

**2. 같은 상품을 여러 번 담으면 cart 에 중복으로 들어간다. 수량(qty)으로 관리하려면 어떻게 바꿀까?**

- cart 에 { id, qty } 를 담고, 담기 때 cart.find(c => c.id === id) 로 먼저 찾아서 있으면 qty += 1, 없으면 { id, qty: 1 } 을 push.
- 개수는 qty 합계 reduce, 합계 금액은 price × qty 를 reduce 로 더함 (직접 해 보진 않음).
