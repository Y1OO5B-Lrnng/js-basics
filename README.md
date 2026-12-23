# js-basics

> 8. 웹 프론트엔드 › DOM, 자바스크립트 · 2026-12-14
> 실습 원본: `#1-수업공지`. 12/14 「자바스크립트 이해 및 활용」(기본 문법 9개), 12/15 「JS_콜백함수_실습」(콜백 10개), 12/16 「JS_객체실습」(객체 10개)과 배달 앱 과제, 12/17 클로저 수업 코드 2개, 12/21 「DOM_실습세트」(푼 문제만 7개)

- JavaScript 기본 문법, 콜백 함수, 객체, DOM 실습 정리.
- 수업 날짜 순서 대신 JavaScript 이론 순서(값 → 흐름 → 함수 → 객체 → 배열 → DOM → 비동기)로 묶어서 개념별로 복습할 수 있게 한 것이 목표.

## 폴더 구조

- 맨 위 폴더는 개념이고 앞 번호가 이론 순서. 개념 폴더 README 에 레슨 표(원본 파일, 새로 배운 것), 이론 목차, 「생각해 본 것」이 있다.

| 폴더 | 다루는 것 | 원본 | 레슨 수 | 생각해 본 것 |
|---|---|---|---|---|
| [01_values](01_values/README.md) | 출력, 변수와 상수, 자료형, 형 변환, 연산자 | 기본 01, 02 | 2 | [4개](01_values/README.md#생각해-본-것) |
| [02_control_flow](02_control_flow/README.md) | 조건문, 비교와 논리 연산자, 반복문 | 기본 03, 05 | 2 | [4개](02_control_flow/README.md#생각해-본-것) |
| [03_functions](03_functions/README.md) | 함수 선언과 표현식, 호이스팅, 화살표 함수, 일급 함수, 콜백, 고차 함수, 클로저 | 기본 06, 07, 콜백 01, 02, 12/17 수업 코드 | 6 | [8개](03_functions/README.md#생각해-본-것) |
| [04_objects](04_objects/README.md) | 객체, 메서드와 this, 순회, 참조와 복사, 구조 분해, JSON, class | 기본 08, 객체 01 ~ 10 | 11 | [22개](04_objects/README.md#생각해-본-것) |
| [05_arrays](05_arrays/README.md) | 배열 기본, 배열 메서드(forEach, map, filter, reduce, sort, find), 체이닝 | 기본 04, 콜백 03 ~ 07 | 6 | [12개](05_arrays/README.md#생각해-본-것) |
| [06_dom_events](06_dom_events/README.md) | 요소 찾기, 이벤트 리스너, 이벤트 객체, 이벤트 위임 | 콜백 08, DOM 01, 02 | 8 | [2개](06_dom_events/README.md#생각해-본-것) |
| [07_async](07_async/README.md) | setTimeout 실행 순서, 에러 우선 콜백, 콜백 지옥, Promise, async/await, Promise.all | 콜백 09, 배달 앱 과제 | 2 | [5개](07_async/README.md#생각해-본-것) |
| [projects](projects/README.md) | 배운 것을 합친 종합 실습 | 기본 09, 콜백 10 | 2 | [4개](projects/README.md#생각해-본-것) |

### 아직 실습이 없는 이론

- Map 과 Set, Scope
- ES6+: Import & Export

### 폴더 사이 관계

- 레슨 파일끼리는 서로 부르지 않음!

## 생각해 본 것

레슨 끝 「생각해 보기」 질문과 내 답은 개념 폴더 README 「생각해 본 것」에 레슨별로 있다 (질문 61개, 괄호는 질문 수).

- [01_values](01_values/README.md#생각해-본-것) (4) · [02_control_flow](02_control_flow/README.md#생각해-본-것) (4) · [03_functions](03_functions/README.md#생각해-본-것) (8) · [04_objects](04_objects/README.md#생각해-본-것) (22) · [05_arrays](05_arrays/README.md#생각해-본-것) (12) · [06_dom_events](06_dom_events/README.md#생각해-본-것) (2) · [07_async](07_async/README.md#생각해-본-것) (5) · [projects](projects/README.md#생각해-본-것) (4)

## 실행 방법

- 레슨 `.html` 파일을 브라우저로 열고 F12 → Console 탭에서 결과를 본다.
- [06_dom_events](06_dom_events/README.md), [03_functions/06_closure_click_counter](03_functions/06_closure_click_counter.html), [04_objects/10_library_project](04_objects/10_library_project.html), [projects/02_mini_shop_project](projects/02_mini_shop_project.html) 는 화면에서 누르고 입력해서 확인한다.
- 코드를 고친 뒤에는 새로고침(F5)해야 다시 실행된다.

## 헷갈렸던 개념

- **브라우저가 JavaScript 를 쓰는 까닭**
    - 1995년 Netscape 가 브라우저 안에서 도는 언어로 넣었고, 그 뒤 표준이 되어 모든 브라우저에 들어 있다.
    - 남의 코드를 내 컴퓨터에서 설치 없이 바로, 안전하게(sandbox) 돌려야 해서 가벼운 스크립트 언어가 필요했다.
- **`===` 와 `==`**
    - `===`(strict equality)는 자료형까지 같아야 true, `==` 는 자료형을 바꾼 뒤 비교한다 (`'7' == 7` 은 true, `'7' === 7` 은 false).
    - 이 저장소는 [02_control_flow](02_control_flow/README.md) 부터 `===` 만 쓴다.
- **`let` 과 `const`**
    - `let` 은 다시 대입할 수 있고 `const` 는 다시 대입할 수 없다. 둘 다 블록 스코프다.
    - `const` 로 만든 객체와 배열도 안의 값은 바꿀 수 있다. 바꿀 수 없는 것은 변수가 가리키는 대상이다.
- **`NaN` 과 `null`**
    - `NaN` 은 숫자 계산이 실패한 결과이고 자료형은 number 다. `null` 은 값이 일부러 없다는 뜻이다.
    - SQL 의 NULL 은 `null` 에 가깝고, pandas 는 결측값을 NaN 으로 표시한다.
 
## 공부하며 드는 생각

- (26.12.15) js 강의를 들으며 프론트 로직에서 연산 처리가 필요한 상황의 예시를 들었다.(ex. 물류 통계 계산, 사용자가 웹 상에서 빠르게 처리해야하는 계산)
- 단순히 개발에 있어서 백과 프론트를 잘 연결하는 것이 중요하다고 생각했는데 GUI에서만 가볍게 사용되는 기능은 프론트 상에서 처리가 가능하게 끔 로직을 설계해두는 것도 잊지 말아야겠다는 생각이 든다. (너무 전사적인 관점에서만 접근하는 건가..)
