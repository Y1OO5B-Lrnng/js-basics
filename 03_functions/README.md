# 03_functions

> 함수 선언과 표현식, 호이스팅, 화살표 함수, 일급 함수, 콜백, 고차 함수, 클로저 · 노션 함수(Function), Closure, ES6+ Arrow Function

## 레슨

| 레슨 | 원본 | 새로 배운 것 |
|---|---|---|
| [01_function.html](01_function.html) | 기본 06 `실습/06_function.html` | 선언적 함수, 익명 함수, 매개변수, `return`, 호이스팅 |
| [02_callback.html](02_callback.html) | 기본 07 `실습/07_callback.html` | 콜백 `repeat(n, callback)`, `forEach` · `filter` · `map` 맛보기, `setTimeout` 맛보기 |
| [03_function_is_value.html](03_function_is_value.html) | 콜백 01 `JS_콜백함수_실습/01_function_is_value.html` | 함수 이름과 호출의 차이, 함수를 변수에 담기, `typeof` 가 `function` |
| [04_callback_calculator.html](04_callback_calculator.html) | 콜백 02 `JS_콜백함수_실습/02_callback_calculator.html` | 고차 함수, 선언문 · 표현식 · 화살표 세 가지 콜백, 객체에 함수 담기 |
| [05_closure_bank_account.html](05_closure_bank_account.html) | 12/17 수업 코드 | closure 로 잔액 숨기기, 부를 때마다 따로 생기는 변수 |
| [06_closure_click_counter.html](06_closure_click_counter.html) | 12/17 수업 코드 | 버튼마다 따로 세는 `clickCount`, 이벤트 콜백과 closure |

## 이론 목차

1. 함수 선언, 매개변수, `return`: `return` 이 없으면 `undefined` (01_function) · [함수](https://ko.javascript.info/function-basics)
2. 함수 표현식과 호이스팅: 선언문은 선언 전에 부를 수 있고, 변수에 담은 함수는 못 부른다. `let` 과 같은 이름의 `function` 은 SyntaxError (01_function) · [함수 표현식](https://ko.javascript.info/function-expressions)
3. 함수도 값(일급 함수): `sayHello` 는 함수 자체, `sayHello()` 는 실행 결과 (03_function_is_value) · [객체로서의 함수](https://ko.javascript.info/function-object)
4. 콜백: 다른 함수에 넘겨서 그쪽이 부르게 하는 함수. 넘길 때 괄호를 붙이지 않는다 (02_callback, 03_function_is_value)
5. 화살표 함수: `(a, b) => a * b` (04_callback_calculator) · [화살표 함수 기본](https://ko.javascript.info/arrow-functions-basics)
6. 고차 함수: `calc(a, b, operation)` 처럼 함수를 받는 함수. 동작을 바꿀 때 `calc` 는 그대로 두고 콜백만 바꾼다 (04_callback_calculator)
7. 클로저(closure): 함수와, 그 함수가 만들어질 때 둘러싸고 있던 변수들의 묶음. 바깥 함수가 끝나도 안쪽 함수가 쓰는 변수는 남는다 (05_closure_bank_account, 06_closure_click_counter) · [변수의 유효범위와 클로저](https://ko.javascript.info/closure)
8. 이어지는 곳: 배열 메서드 콜백은 [05_arrays](../05_arrays/README.md), 이벤트 콜백은 [06_dom_events](../06_dom_events/README.md), 타이머 콜백은 [07_async](../07_async/README.md)

## 생각해 본 것

레슨 끝 「생각해 보기」 질문과 내 답 (질문 8개). 직접 돌려 본 답은 (실행해서 확인함), 못 돌려 본 답은 (직접 해 보진 않음) 으로 적었다.

- [01_function](#01_function) · [02_callback](#02_callback) · [03_function_is_value](#03_function_is_value) · [04_callback_calculator](#04_callback_calculator)

### 01_function

기본 06. 함수 · [파일 열기](01_function.html)

**1. 원본 function_priority.html 은 왜 실행되지 않을까? (콘솔 에러 확인 · let 과 같은 이름의 function)**

- let 으로 만든 이름과 같은 이름의 function 선언이 같은 범위에 있어서 SyntaxError(Identifier has already been declared).
- 문법 에러는 실행 전에 걸려서 script 전체가 한 줄도 안 돎.

**2. return 이 없는 함수를 호출한 결과를 출력하면 무엇이 나올까?**

- undefined. 돌려줄 값이 없으면 자바스크립트가 undefined 를 돌려줌.

### 02_callback

기본 07. 콜백 함수 · [파일 열기](02_callback.html)

**1. 콜백 함수를 쓰면 repeat 함수를 고치지 않고도 할 일을 바꿀 수 있다. 어떤 장점이 있을까?**

- 반복하는 틀(repeat)과 할 일(콜백)이 나뉘어서 repeat 하나를 여러 곳에서 다시 씀.
- 새 동작이 필요하면 함수만 새로 만들어 넘기면 되고, 이미 잘 돌던 repeat 은 안 건드려도 됨.

**2. 이벤트 연결 button.onclick = function () {} 도 콜백일까?**

- 콜백 맞음. 내가 부르는 게 아니라 버튼이 눌렸을 때 브라우저가 대신 불러 주는 함수라서.

### 03_function_is_value

콜백 01. 함수도 값이다 · [파일 열기](03_function_is_value.html)

**1. run(sayHello(), '영희') 라고 쓰면 어떤 오류가 날까? 왜 그럴까?**

- TypeError: callback is not a function. sayHello() 가 먼저 실행돼서 함수 대신 문자열 '안녕하세요, undefined님' 이 넘어가고, run 안에서 그 문자열을 callback(value) 로 부르려다 에러가 남.

**2. 콜백을 쓰면 run 함수를 고치지 않고도 다른 동작을 시킬 수 있다. 이것이 왜 편리할까?**

- 언제 부를지는 run 이 정하고 무엇을 할지는 콜백이 정해서 둘이 나뉨. 새 동작은 함수만 새로 넘기면 되고 run 은 안 건드려도 됨.

### 04_callback_calculator

콜백 02. 콜백 계산기 · [파일 열기](04_callback_calculator.html)

**1. 나머지 연산('%')을 추가하려면 어느 곳을 고치면 될까? calc 는 고쳐야 할까?**

- 콜백 하나(const mod = (a, b) => a % b)를 만들고 ops 에 '%': mod 한 줄만 더하면 됨. calc 는 안 고쳐도 됨.

**2. printCalc(10, '^', 3) 처럼 없는 기호를 넣으면 어떤 오류가 날까? 어떻게 막을 수 있을까?**

- ops['^'] 가 undefined 라서 calc 안에서 TypeError: operation is not a function 이 남.
- printCalc 첫 줄에서 if (!ops[symbol]) 로 검사해 '지원하지 않는 기호' 를 출력하고 return 하면 막을 수 있음.
