# 04_objects

> 객체, 메서드와 this, 순회, 참조와 복사, 구조 분해, JSON, class · 노션 Object, this, Prototype, ES6+ Enhanced Object Literal, 스프레드, Destructuring, `??`, 기본값 매개변수, `?.`

## 레슨

| 레슨 | 원본 | 새로 배운 것 |
|---|---|---|
| [01_object.html](01_object.html) | 기본 08 `실습/08_object.html` | 객체 리터럴, 점과 대괄호 표기, 속성 추가, 메서드와 `this`, `for...in`, 객체 배열, `console.table` |
| [01_object_literal_basics.html](01_object_literal_basics.html) | 객체 01 `JS_객체실습/01_object_literal_basics.html` | `delete`, `in`, `Object.keys`, `?.` 와 `??` |
| [02_method_and_this.html](02_method_and_this.html) | 객체 02 `JS_객체실습/02_method_and_this.html` | 메서드 축약 문법, `return this` 체이닝, 화살표 함수의 `this` |
| [03_object_iteration.html](03_object_iteration.html) | 객체 03 `JS_객체실습/03_object_iteration.html` | `Object.values` · `entries` · `fromEntries`, 객체를 배열로 바꿔 `filter` · `map` |
| [04_reference_and_copy.html](04_reference_and_copy.html) | 객체 04 `JS_객체실습/04_reference_and_copy.html` | 참조 복사, 얕은 복사 `{ ...obj }`, `structuredClone`, `Object.freeze` |
| [05_destructuring_spread.html](05_destructuring_spread.html) | 객체 05 `JS_객체실습/05_destructuring_spread.html` | 구조 분해(이름 바꾸기, 기본값, rest), 옵션 객체, 단축 속성, 계산된 속성 이름 |
| [06_object_array_crud.html](06_object_array_crud.html) | 객체 06 `JS_객체실습/06_object_array_crud.html` | 객체 배열의 추가 · 조회 · 수정 · 삭제, 원본을 안 고치는 업데이트 |
| [07_json_api_transform.html](07_json_api_transform.html) | 객체 07 `JS_객체실습/07_json_api_transform.html` | `JSON.parse` · `JSON.stringify`, API 응답을 화면용으로 변환, 그룹별 집계 |
| [08_constructor_and_class.html](08_constructor_and_class.html) | 객체 08 `JS_객체실습/08_constructor_and_class.html` | 생성자 함수와 `prototype`, `class`, getter · setter, `static` |
| [09_class_inheritance.html](09_class_inheritance.html) | 객체 09 `JS_객체실습/09_class_inheritance.html` | `extends` · `super`, 오버라이딩, `#private`, `throw` |
| [10_library_project.html](10_library_project.html) | 객체 10 `JS_객체실습/10_library_project.html` | `Book` · `Library` class, `localStorage`, `render()`, 이벤트 위임 |

## 이론 목차

1. 객체 리터럴 `{ 키: 값 }` 과 속성 읽기: 점 표기, 대괄호 표기, 공백 있는 키는 대괄호만 (01_object) · [객체](https://ko.javascript.info/object)
2. 속성 바꾸기와 추가: 없던 키에 대입하면 새로 생긴다 (01_object)
3. 메서드와 `this`: 메서드를 화살표 함수로 바꾸면 `this` 가 달라진다 (01_object) · [메서드와 this](https://ko.javascript.info/object-methods)
4. `for...in` 과 `obj[key]`: `obj.key` 는 이름이 'key' 인 속성을 찾는다 (01_object)
5. 객체 배열: [05_arrays](../05_arrays/README.md) 의 `map`, `filter`, `reduce` 가 다루는 데이터 모양
6. 함수를 값으로 담은 객체: [03_functions](../03_functions/README.md) 의 `04_callback_calculator` 기호표 `ops`
7. 순회: 객체에는 `map` 이 없어서 `Object.entries` → `filter` · `map` → `Object.fromEntries` (03_object_iteration) · [Object.keys, values, entries](https://ko.javascript.info/keys-values-entries)
8. 참조와 복사: 객체를 대입하면 참조가 복사된다. 전개는 겉 한 겹만, `structuredClone` 은 안쪽까지 복사 (04_reference_and_copy) · [참조에 의한 객체 복사](https://ko.javascript.info/object-copy)
9. 구조 분해와 전개: 기본값은 `undefined` 일 때만 쓰이고, 전개는 뒤에 펼친 값이 이긴다 (05_destructuring_spread) · [구조 분해 할당](https://ko.javascript.info/destructuring-assignment)
10. 없을 수도 있는 값: `?.` 로 읽고 `??` 로 기본값 (01_object_literal_basics, 07_json_api_transform) · [옵셔널 체이닝](https://ko.javascript.info/optional-chaining), [null 병합 연산자](https://ko.javascript.info/nullish-coalescing-operator)
11. JSON: `Date` 는 문자열이 되고 `undefined` 와 메서드는 빠진다 (07_json_api_transform, 10_library_project) · [JSON과 메서드](https://ko.javascript.info/json)
12. class: 같은 모양의 객체를 만드는 틀. 메서드는 prototype 에 하나만 있다 (08_constructor_and_class) · [클래스 기본 문법](https://ko.javascript.info/class)
13. 상속과 캡슐화: 부모 메서드가 `this.finalPrice()` 를 부르면 자식이 바꾼 것이 불린다 (09_class_inheritance) · [클래스 상속](https://ko.javascript.info/class-inheritance), [private, protected](https://ko.javascript.info/private-protected-properties-methods)

## 생각해 본 것

레슨 끝 「생각해 보기」 질문과 내 답 (질문 22개). 직접 돌려 본 답은 (실행해서 확인함), 못 돌려 본 답은 (직접 해 보진 않음) 으로 적었다.

- [01_object](#01_object) · [01_object_literal_basics](#01_object_literal_basics) · [02_method_and_this](#02_method_and_this) · [03_object_iteration](#03_object_iteration) · [04_reference_and_copy](#04_reference_and_copy) · [05_destructuring_spread](#05_destructuring_spread) · [06_object_array_crud](#06_object_array_crud) · [07_json_api_transform](#07_json_api_transform) · [08_constructor_and_class](#08_constructor_and_class) · [09_class_inheritance](#09_class_inheritance) · [10_library_project](#10_library_project)

### 01_object

기본 08. 객체 · [파일 열기](01_object.html)

**1. 메서드를 화살표 함수 () => {} 로 바꾸면 this.name 은 어떻게 될까?**

- person 을 가리키지 않음. 화살표 함수는 자기 this 가 없어서 바깥(여기선 전역 window)의 this 를 씀.
- window.name 은 보통 빈 문자열이라 '가 밥을/를 먹습니다.' 처럼 이름이 빠짐 (브라우저에서 실행해서 확인함).

**2. 원본 object_create.html 은 실행해도 아무것도 안 보인다. 이유는?**

- let product = { … } 로 객체를 만들기만 하고 alert 나 console.log 로 출력하는 줄이 없어서 (교안에 실린 원본 코드로 확인).
- 만든 객체는 F12 콘솔에 product 를 입력하면 볼 수 있음.

### 01_object_literal_basics

객체 01. 객체 리터럴 기초 · [파일 열기](01_object_literal_basics.html)

**1. product.made in 이라고 쓰면 어떤 일이 생길까?**

- 문법 에러(SyntaxError)가 나고 스크립트 전체가 실행되지 않음. 공백에서 이름이 끊겨서 product.made 와 연산자 in 으로 읽힘.
- 그래서 공백이 있는 키는 product['made in'] 처럼 대괄호로 씀.

**2. 재고가 0 일 때 product.stock || '정보 없음' 과 product.stock ?? '정보 없음' 의 결과는 각각?**

- || 는 '정보 없음', ?? 는 0. || 는 왼쪽이 falsy(0, '', false, NaN, null, undefined)면 오른쪽을 쓰고, ?? 는 null 과 undefined 일 때만 오른쪽을 씀. 재고 0 은 정상 값이라 ?? 가 맞음.

### 02_method_and_this

객체 02. 메서드와 this — 은행 계좌 · [파일 열기](02_method_and_this.html)

**1. const f = account.info;  f();  처럼 메서드를 변수에 꺼내서 호출하면 this 는 무엇이 될까?**

- window. this 는 만든 곳이 아니라 부른 방법으로 정해져서, 점 앞에 객체가 없으면 account 가 아님 (strict mode 면 undefined).
- 여기서는 this.balance 가 undefined 라 won 안에서 TypeError 가 남. account.info.bind(account) 로 this 를 묶어 두면 해결됨.

**2. 잔액을 account.balance = 999999 처럼 밖에서 마음대로 바꿀 수 있다. 어떻게 막을 수 있을까?**

- 잔액을 밖에서 안 보이는 곳에 둠. class 의 #balance(private 필드)나 클로저의 지역 변수로 숨기고 deposit, withdraw 로만 바꾸게 함.

### 03_object_iteration

객체 03. 객체 순회 — 성적표와 가격표 · [파일 열기](03_object_iteration.html)

**1. for...in 대신 for (const [subject, score] of Object.entries(scores)) 로 쓰면 무엇이 편할까?**

- 키와 값을 한 번에 변수로 받아서 scores[subject] 로 다시 꺼내지 않아도 됨. for...in 은 물려받은 속성까지 도는데 entries 는 자기 속성만 줌.

**2. 객체에는 map 이나 filter 메서드가 없다. 그래도 객체 데이터를 걸러 내려면 어떤 순서로 처리하면 될까?**

- Object.entries 로 [키, 값] 배열로 바꾸고 → filter, map 으로 거르고 바꾼 뒤 → Object.fromEntries 로 다시 객체로 만듦.

### 04_reference_and_copy

객체 04. 참조와 복사 · [파일 열기](04_reference_and_copy.html)

**1. 함수에 객체를 넘기고 함수 안에서 속성을 바꾸면 함수 밖의 객체도 바뀔까? 왜 그럴까?**

- 바뀜. 매개변수에 참조가 복사돼서 함수 안과 밖이 같은 객체를 가리킴. 매개변수에 새 객체를 대입하는 건 밖에 영향이 없음.

**2. 장바구니 상태를 바꿀 때 "원본을 고치지 않고 새 객체를 만든다(불변 업데이트)" 는 방식이 왜 실무에서 권장될까?**

- 원본이 남아 있어서 이전 상태와 비교하거나 되돌릴 수 있고, 같은 객체를 쓰는 다른 코드가 몰래 바뀌는 일이 없음.
- 참조가 달라졌는지(===)만 봐도 바뀐 걸 알 수 있어서 React 같은 화면 라이브러리도 이 방식을 씀.

### 05_destructuring_spread

객체 05. 구조 분해 · 전개 · 단축 속성 · [파일 열기](05_destructuring_spread.html)

**1. 구조 분해에서 order 에 coupon: null 이 있었다면 coupon 은 '없음' 일까 null 일까?**

- null. 구조 분해 기본값은 값이 undefined 일 때만 쓰임. null 도 막으려면 꺼낸 뒤 coupon ?? '없음' 을 씀.

**2. 설정 병합을 { ...userOptions, ...defaults } 순서로 쓰면 결과가 어떻게 달라질까?**

- fontSize 가 14 가 됨. 뒤에 펼친 defaults 가 사용자 설정을 덮어써서 사용자가 바꾼 값이 사라짐.

### 06_object_array_crud

객체 06. 객체 배열 CRUD — 회원 관리 · [파일 열기](06_object_array_crud.html)

**1. 회원을 삭제한 뒤 새 회원을 추가하면 id 는 2 가 될까 5 가 될까? 어느 쪽이 안전할까?**

- 5. nextId 는 늘기만 해서 지운 번호를 다시 안 씀. 2 를 다시 쓰면 예전 2번 회원의 주문 같은 기록이 새 회원 것으로 보여서 5 가 안전함.
- DB 의 AUTO_INCREMENT 와 같은 방식.

**2. members 가 회원 10만 명이라면 findMember 가 매번 find 로 찾는 방식은 어떤 점이 아쉬울까?**

- 앞에서부터 하나씩 비교해서 최악에는 10만 번 봄. 자주 찾는다면 id 를 키로 하는 Map 이나 객체를 만들어 두고 바로 꺼내는 게 나음.
- DB 에서 인덱스를 거는 것과 같은 이유.

### 07_json_api_transform

객체 07. JSON 과 API 응답 데이터 변환 · [파일 열기](07_json_api_transform.html)

**1. 서버가 실수로 잘린 문자열 '{"status":"ok"' 을 보냈다면 JSON.parse 에서 어떤 일이 생길까? 어떻게 대비할까?**

- SyntaxError 가 나고 그 뒤 코드가 멈춤. JSON.parse 를 try/catch 로 감싸고 catch 에서 안내 문구나 기본값으로 처리함.

**2. 화면용 데이터(rows)를 따로 만들지 않고 orders 를 그대로 화면에 그리면 어떤 불편이 있을까?**

- 금액, 할인 계산과 ?. 검사를 화면 코드 곳곳에서 되풀이해야 함. 서버가 데이터 모양을 바꾸면 화면 코드를 다 고쳐야 하는데, rows 가 있으면 변환하는 곳 하나만 고치면 됨.

### 08_constructor_and_class

객체 08. 생성자 함수와 class · [파일 열기](08_constructor_and_class.html)

**1. new 를 빼고 const x = Product('키보드', 59000); 처럼 호출하면 x 와 this 는 각각 무엇이 될까?**

- x 는 undefined (return 이 없어서), this 는 window. 그래서 name 과 price 가 전역에 생겨 버림. strict mode 면 this 가 undefined 라 TypeError.
- class 는 new 없이 부르면 바로 TypeError 가 나서 이런 실수를 막아 줌.

**2. grade 를 속성(this.grade = 'BASIC')으로 저장하지 않고 getter 로 만든 이유는 무엇일까?**

- 포인트가 바뀔 때마다 등급을 같이 고치지 않아도 되게 하려고. getter 는 읽을 때마다 point 로 계산해서 둘이 어긋날 일이 없음.

### 09_class_inheritance

객체 09. class 상속과 캡슐화 — 상품 관리 · [파일 열기](09_class_inheritance.html)

**1. Product 의 describe 에서 this.finalPrice() 대신 this.price 를 썼다면 모니터의 설명은 어떻게 나올까?**

- [할인 20%] 모니터 219,000원. 할인 표시는 붙는데 가격은 정가로 나와서, 175,200원으로 계산하는 sell 과 어긋남.

**2. sell 에서 재고가 부족할 때 throw 대신 return 0 을 하면 어떤 문제가 생길 수 있을까?**

- 0원에 팔린 것인지 실패한 것인지 구분이 안 됨. 부르는 쪽이 확인을 잊으면 실패한 판매도 성공처럼 넘어감. throw 는 처리하지 않으면 멈춰서 바로 드러남.

### 10_library_project

객체 10. 종합 프로젝트 도서 대출 관리 · [파일 열기](10_library_project.html)

**1. load() 에서 new Book(…) 으로 복원하지 않고 JSON 에서 꺼낸 객체를 그대로 쓰면 어디가 고장 날까?**

- isBorrowed 가 고장 남. JSON 에는 데이터만 있고 getter 는 class 쪽에 있어서 book.isBorrowed 가 undefined 가 됨.
- 그래서 대출한 책도 새로고침하면 [대출] 버튼이 보이고, 대출 중 권수도 0 으로 나오고, 같은 책이 또 대출됨.

**2. 대출 기한(빌린 날짜 + 14일)과 연체 표시를 추가하려면 Book · Library · render 중 어디를 고쳐야 할까?**

- 셋 다. Book 에 빌린 날짜와 get isOverdue(계산), Library 의 borrow 와 giveBack 에서 날짜 저장과 지우기, render 쪽은 연체 표시만.
- 연체 판단은 Book 한 곳에 둠. 날짜는 JSON 을 거치면 문자열이 되니까 비교할 때 new Date 로 되돌려야 함.
