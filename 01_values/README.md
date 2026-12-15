# 01_values

> 출력, 변수와 상수, 자료형, 형 변환, 연산자 · 노션 자바스크립트 소개, 변수, 문자열, 연산자, ES6+ Const & let, 템플릿 리터럴

## 레슨

| 레슨 | 원본 | 새로 배운 것 |
|---|---|---|
| [01_output.html](01_output.html) | 기본 01 `실습/01_output.html` | `alert`, `console.log`, 템플릿 리터럴 `${}` |
| [02_variable.html](02_variable.html) | 기본 02 `실습/02_variable.html` | `let`, `const`, `typeof`, 문자열 + 숫자, `Number()`, `0.1 + 0.2` |

## 이론 목차

1. 스크립트 실행과 출력: `<script>` 는 HTML 을 읽다가 만난 자리에서 실행된다. `alert` 는 확인 전까지 멈추고 `console.log` 는 멈추지 않는다 (01_output) · [Hello, world!](https://ko.javascript.info/hello-world), [alert, prompt, confirm](https://ko.javascript.info/alert-prompt-confirm)
2. 변수와 상수: `let` 은 다시 대입 가능, `const` 는 불가 (02_variable) · [변수와 상수](https://ko.javascript.info/variables)
3. 자료형과 `typeof`: number, string, boolean (02_variable) · [자료형](https://ko.javascript.info/types)
4. 형 변환: `'10' + 5` 는 `'105'`, `'10' - 5` 는 `5`, 숫자로 더하려면 `Number()` (02_variable) · [형 변환](https://ko.javascript.info/type-conversions)
5. 연산자와 실수 계산: `0.1 + 0.2` 가 `0.3` 이 아닌 까닭 (02_variable) · [기본 연산자와 수학](https://ko.javascript.info/operators), [숫자형](https://ko.javascript.info/number)
6. 문자열과 템플릿 리터럴: 따옴표 안은 글자, 백틱 안 `${}` 는 계산한 값 (01_output) · [문자열](https://ko.javascript.info/string)

## 생각해 본 것

레슨 끝 「생각해 보기」 질문과 내 답 (질문 4개). 직접 돌려 본 답은 (실행해서 확인함), 못 돌려 본 답은 (직접 해 보진 않음) 으로 적었다.

- [01_output](#01_output) · [02_variable](#02_variable)

### 01_output

기본 01. 출력 · [파일 열기](01_output.html)

**1. alert 와 console.log 를 실무에서는 각각 언제 쓸까?**

- alert 는 사용자가 꼭 봐야 하는 알림에 씀. 확인을 누를 때까지 페이지가 멈춰서 자주 쓰면 불편함.
- console.log 는 개발할 때 값을 확인하는 디버깅용. 사용자 화면에는 안 보이고 코드도 안 멈춤.

**2. alert 창을 닫기 전에 콘솔에 다음 줄이 찍힐까?**

- 안 찍힘. alert 가 떠 있는 동안 스크립트가 멈춰 있다가, 확인을 눌러야 다음 줄 console.log 가 실행됨.

### 02_variable

기본 02. 변수와 자료형 · [파일 열기](02_variable.html)

**1. 입력창에서 받은 값은 모두 문자열이다. 더하기 전에 무엇을 해야 할까?**

- Number() 로 숫자로 바꾼 뒤 더해야 함. 안 바꾸면 '10' + 5 처럼 글자가 이어 붙어 '105' 가 됨.

**2. let 과 const 중 기본으로 무엇을 쓰는 것이 좋을까?**

- 기본은 const. 다시 대입할 일이 있는 값(반복 횟수, 바뀌는 가격)만 let.
- 실수로 값을 바꾸면 바로 에러가 나서 찾기 쉬움.
