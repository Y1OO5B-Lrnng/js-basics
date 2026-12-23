# 07_async

> setTimeout 실행 순서, 에러 우선 콜백, 콜백 지옥, Promise, async/await · 노션 ES6+ Promise, Async & Await

## 레슨

| 레슨 | 원본 | 새로 배운 것 |
|---|---|---|
| [01_async_callback.html](01_async_callback.html) | 콜백 09 `JS_콜백함수_실습/09_async_callback.html` | `setTimeout(콜백, 0)` 순서, 에러 우선 콜백 `(err, data)`, 콜백 지옥, `promisify`, `async` / `await`, `try...catch` |
| [02_async_delivery.html](02_async_delivery.html) | 12/16 과제 `async_delivery_pratice.html` | 실패 원인이 여러 개인 에러 우선 콜백, 4단계 주문 흐름, `Promise.all` 로 동시 요청 |

## 이론 목차

1. `setTimeout` 콜백은 지금 코드가 다 끝난 뒤 실행된다 (`A → C → B`) · [setTimeout과 setInterval](https://ko.javascript.info/settimeout-setinterval), [이벤트 루프](https://ko.javascript.info/event-loop)
2. 에러 우선 콜백: 성공은 `callback(null, data)`, 실패는 `callback(new Error(…))`. 비동기 함수는 `return` 으로 값을 돌려줄 수 없다 · [콜백](https://ko.javascript.info/callbacks)
3. 콜백 지옥: 재고 확인 → 결제 → 배송을 콜백 안에 콜백으로 이으면 들여쓰기가 깊어진다
4. Promise 와 promisify: 콜백 함수를 Promise 를 돌려주는 함수로 감싼다 · [프라미스](https://ko.javascript.info/promise-basics), [프라미스화](https://ko.javascript.info/promisify)
5. `async` / `await` 와 `try...catch`: 같은 흐름을 위에서 아래로 읽히게 쓴다 · [async와 await](https://ko.javascript.info/async-await), [try..catch](https://ko.javascript.info/try-catch)
6. `Promise.all`: 서로 기다릴 필요가 없는 요청을 동시에 보낸다. 하나라도 실패하면 전체가 실패 (02_async_delivery) · [프라미스 API](https://ko.javascript.info/promise-api)

## 생각해 본 것

레슨 끝 「생각해 보기」 질문과 내 답 (질문 5개). 직접 돌려 본 답은 (실행해서 확인함), 못 돌려 본 답은 (직접 해 보진 않음) 으로 적었다.

- [01_async_callback](#01_async_callback) · [02_async_delivery](#02_async_delivery)

### 01_async_callback

콜백 09. 비동기 콜백과 콜백 지옥 · [파일 열기](01_async_callback.html)

**1. getUser 안에서 return user 를 하면 const u = getUser(1) 로 회원 정보를 받을 수 있을까?**

- 못 받음. u 는 undefined (실행해서 확인함). getUser 는 setTimeout 을 걸어 두기만 하고 바로 끝나고, return 은 300ms 뒤 도는 setTimeout 콜백의 return 이라 getUser 를 부른 쪽으로 안 돌아옴. 그래서 결과를 콜백으로 넘김.

**2. part3 에 '포장' 단계를 하나 더 넣는다면 콜백 방식과 async/await 방식 중 어느 쪽이 고치기 쉬울까?**

- async/await 쪽. await packP(paid) 한 줄만 끼우면 되고 에러는 catch 하나가 다 받음.
- 콜백 방식은 ship 호출을 한 겹 더 안쪽으로 옮기고 if (err) 검사도 또 써야 해서 들여쓰기가 깊어짐.

### 02_async_delivery

콜백 10. 실무 시나리오 — 배달 앱 주문 처리 · [파일 열기](02_async_delivery.html)

**1. part4 세 번째 주문(FREE9999)은 실패했는데 주문번호 D-2003 은 이미 쓰였다. 실제 서비스라면 무엇이 문제일까? 쿠폰 검사를 장바구니 확인보다 먼저 하도록 바꾸려면 콜백 방식과 async/await 방식 중 어느 쪽이 쉬울까?**

- 주문이 안 됐는데 번호만 쓰여서 중간 번호가 빔. 번호로 주문 건수를 세거나 기록을 맞춰 볼 때 헷갈림.
- 번호는 모든 검사를 통과한 뒤에 만드는 게 맞음. 순서 바꾸기는 async/await 가 쉬움. await 두 줄의 위치와 넘기는 변수만 고치면 되고, 콜백 방식은 중첩 구조를 통째로 다시 짜야 함.

**2. part5 를 Promise.all 대신 await 세 번으로 쓰면 몇 ms 걸릴까? 반대로 part4 주문 흐름은 왜 Promise.all 로 바꿀 수 없을까?**

- 약 900ms. 하나가 끝나야 다음을 시작해서 300ms 가 세 번 더해짐.
- 주문 흐름은 뒤 단계가 앞 단계의 결과(orderId, payAmount)를 받아야 해서 동시에 시작할 수 없음.

**3. part5 에서 getRestaurantP('R1') 를 getRestaurantP('R2') 로 바꾸면 어떻게 출력될까?**

- '화면 로딩 실패 : 영업 준비 중입니다 : 피자나라 역삼점' 한 줄만 나옴. Promise.all 은 하나라도 실패하면 전체가 reject 라 성공한 메뉴와 리뷰도 못 씀. 성공한 것만이라도 보여 주려면 Promise.allSettled 를 씀.
