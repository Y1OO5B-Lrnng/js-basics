# 05_arrays

> 배열 기본, 배열 메서드, 메서드 체이닝 · 노션 Array, ES6+ 스프레드 오퍼레이터

## 레슨

| 레슨 | 원본 | 새로 배운 것 |
|---|---|---|
| [01_array.html](01_array.html) | 기본 04 `실습/04_array.html` | 인덱스, `length`, `push`, `includes`, 없는 인덱스는 `undefined` |
| [02_make_my_foreach.html](02_make_my_foreach.html) | 콜백 03 `JS_콜백함수_실습/03_make_my_foreach.html` | `forEach` · `map` · `filter` 직접 만들기, 콜백 인자 (요소, 인덱스, 배열) |
| [03_map_filter_grades.html](03_map_filter_grades.html) | 콜백 04 `JS_콜백함수_실습/04_map_filter_grades.html` | 객체 배열에 `map`, `filter`, 조건 콜백을 함수로 분리 |
| [04_reduce_sales.html](04_reduce_sales.html) | 콜백 05 `JS_콜백함수_실습/05_reduce_sales.html` | `reduce` 누적값과 초기값, 합계 · 최댓값 · 그룹별 합계 · 개수 |
| [05_sort_find_products.html](05_sort_find_products.html) | 콜백 06 `JS_콜백함수_실습/06_sort_find_products.html` | `sort` 비교 콜백, `[...arr]` 복사, `localeCompare`, `find` · `findIndex` · `some` · `every` |
| [06_chaining_order_report.html](06_chaining_order_report.html) | 콜백 07 `JS_콜백함수_실습/07_chaining_order_report.html` | `filter → map → sort → reduce` 체이닝, `Object.entries`, `slice` TOP N |

## 이론 목차

1. 배열 기본: 인덱스는 0 부터, 마지막은 `length - 1` (01_array) · [배열](https://ko.javascript.info/array)
2. 배열 메서드의 정체: for 문 + 콜백 호출. `map` 은 콜백의 return 값을 모으고 `filter` 는 true 인 요소만 모은다 (02_make_my_foreach) · [배열과 메서드](https://ko.javascript.info/array-methods)
3. `map`, `filter` 로 객체 배열 다루기 (03_map_filter_grades)
4. `reduce`: (누적값, 현재 요소) 와 초기값의 역할 (04_reduce_sales)
5. `sort` 와 검색: 비교 콜백은 음수 · 0 · 양수, `sort` 는 원본을 바꿔서 복사본을 정렬 (05_sort_find_products) · [나머지 매개변수와 전개 구문](https://ko.javascript.info/rest-parameters-spread)
6. 메서드 체이닝: 각 단계 콜백을 이름 있는 함수로 분리, 순서를 바꾸면 결과가 달라짐 (06_chaining_order_report) · [Object.keys, values, entries](https://ko.javascript.info/keys-values-entries)

## 생각해 본 것

레슨 끝 「생각해 보기」 질문과 내 답 (질문 12개). 직접 돌려 본 답은 (실행해서 확인함), 못 돌려 본 답은 (직접 해 보진 않음) 으로 적었다.

- [01_array](#01_array) · [02_make_my_foreach](#02_make_my_foreach) · [03_map_filter_grades](#03_map_filter_grades) · [04_reduce_sales](#04_reduce_sales) · [05_sort_find_products](#05_sort_find_products) · [06_chaining_order_report](#06_chaining_order_report)

### 01_array

기본 04. 배열 · [파일 열기](01_array.html)

**1. cart[cart.length] 에 값을 넣으면 어떻게 될까?**

- 맨 끝 다음 자리라서 값이 끝에 하나 더 붙고 length 가 1 늘어남. push 와 같은 결과.

**2. 원본 array_basic.html 의 alert 결과에서 {} 는 왜 [object Object] 로 보일까?**

- alert 는 받은 값을 문자열로 바꿔 보여 주는데, 객체를 문자열로 바꾸면 기본으로 '[object Object]' 가 됨.
- 안을 보려면 console.log 나 JSON.stringify 를 씀.

### 02_make_my_foreach

콜백 03. forEach · map · filter 직접 만들기 · [파일 열기](02_make_my_foreach.html)

**1. myForEach 의 결과를 const r = myForEach(...) 로 받으면 r 에는 무엇이 들어갈까?**

- undefined. myForEach 에는 return 이 없어서. 내장 forEach 도 같아서 결과를 모으려면 map 을 씀.

**2. myFilter 의 콜백이 true/false 대신 숫자 0 이나 문자열을 return 하면 어떻게 될까?**

- if 가 참·거짓으로 바꿔 판단함. 0, '' 는 거짓이라 빠지고, 0 이 아닌 숫자나 빈칸 아닌 문자열은 참이라 담김.

### 03_map_filter_grades

콜백 04. map · filter 성적 처리 · [파일 열기](03_map_filter_grades.html)

**1. 평균을 구하고(map) → 합격자를 고르고(filter) → 이름만 뽑는(map) 과정을 한 줄로 이어 쓸 수 있을까?**

- 가능함. map 과 filter 는 새 배열을 return 해서 뒤에 바로 점(.)으로 이어 붙일 수 있음 (메서드 체이닝).
- students.map(평균 콜백).filter(a => a.avg >= 70).map(a => a.name) → 직접 돌려 보니 합격자 4명 이름 배열이 나옴.

**2. 과목이 10개로 늘어나면 평균 계산 코드를 어떻게 바꾸는 것이 좋을까?**

- 과목 점수를 scores: [95, 88, …] 처럼 배열로 두고 s.scores.reduce((sum, x) => sum + x, 0) / s.scores.length 로 계산함.
- 과목 수가 바뀌어도 평균 코드는 그대로 둘 수 있음.

### 04_reduce_sales

콜백 05. reduce 카페 매출 집계 · [파일 열기](04_reduce_sales.html)

**1. 총 매출을 구하는 reduce 에서 초기값 0 을 빼면 결과가 어떻게 될까? 직접 실행해 보고 이유를 설명해 보자.**

- '[object Object]1000065009000100005500' 이라는 이상한 문자열이 나옴 (실행해서 확인함).
- 초기값이 없으면 첫 요소(주문 객체)가 sum 이 되고 둘째 요소부터 돎. 객체 + 숫자는 문자열 이어 붙이기가 돼서 뒤로 계속 붙음.

**2. map 과 filter 로 할 수 있는 일을 reduce 하나로도 할 수 있다. 그래도 map/filter 를 쓰는 이유는?**

- 이름만 봐도 하는 일이 보임. map 은 바꾸기, filter 는 고르기라 읽는 사람이 콜백 속을 안 뜯어봐도 됨.
- reduce 는 누적값 모양까지 따라가야 해서 합계·그룹 묶기처럼 여러 값을 하나로 모을 때 씀.

### 05_sort_find_products

콜백 06. sort · find · some · every 상품 목록 · [파일 열기](05_sort_find_products.html)

**1. [10, 9, 100, 1].sort() 의 결과는? 비교 콜백 없이 숫자를 정렬하면 왜 이상한 결과가 나올까?**

- [1, 10, 100, 9] (실행해서 확인함). 콜백이 없으면 숫자를 문자열로 바꿔 사전 순으로 비교해서 '10' 이 '9' 보다 앞에 옴.

**2. find 결과가 undefined 일 때 pick.name 을 출력하면 어떻게 될까? 어떻게 대비할까?**

- TypeError: Cannot read properties of undefined (reading 'name') 에러가 나고 그 뒤 코드가 멈춤.
- if (pick) 으로 먼저 확인하거나 pick?.name 처럼 옵셔널 체이닝을 쓰면 에러 대신 undefined 가 나옴.

### 06_chaining_order_report

콜백 07. 메서드 체이닝 주문 정산 리포트 · [파일 열기](06_chaining_order_report.html)

**1. 체이닝 순서를 .map(toSettlement).filter(isPaid) 로 바꾸면 결과가 어떻게 될까? 왜 그럴까?**

- 빈 배열이 나옴 (실행해서 확인함, 결제 완료 0건). toSettlement 가 만든 객체에는 status 속성이 없어서 isPaid 가 모든 주문에 false 를 return 함. 바꾸기 전 원래 속성으로 거르는 filter 를 먼저 둬야 함.

**2. 'pending' 주문도 "예상 매출"로 함께 보고 싶다면 어떤 콜백 하나만 바꾸면 될까?**

- isPaid 하나만 o => o.status === 'paid' || o.status === 'pending' 으로 바꾸면 됨. 나머지 단계는 그대로.
