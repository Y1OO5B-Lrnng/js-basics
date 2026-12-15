# 02_control_flow

> 조건문, 비교와 논리 연산자, 반복문 · 노션 조건문(Condition), 반복문(Loop), 연산자(Operator)

## 레슨

| 레슨 | 원본 | 새로 배운 것 |
|---|---|---|
| [01_condition.html](01_condition.html) | 기본 03 `실습/03_condition.html` | `if`, `else if`, `&&`, `\|\|`, `%`, `Date` |
| [02_loop.html](02_loop.html) | 기본 05 `실습/05_loop.html` | `for`, `while`, 중첩 반복, `break`, 누적 |

## 이론 목차

1. `if` / `else if` / `else`: 위에서부터 처음 참인 블록 하나만 실행돼서 큰 기준부터 쓴다 (01_condition) · [if와 '?'](https://ko.javascript.info/ifelse)
2. 비교 연산자: `==` 와 `===` (01_condition) · [비교 연산자](https://ko.javascript.info/comparison)
3. 논리 연산자: `3 <= month <= 5` 대신 `3 <= month && month <= 5`, 주말은 `||` (01_condition) · [논리 연산자](https://ko.javascript.info/logical-operators)
4. 조건에 쓰는 값: `%` 로 짝수 판별, `Date` 의 `getMonth()` 는 0 부터, `getDay()` 는 요일 (01_condition) · [Date 객체](https://ko.javascript.info/date)
5. `for` 와 누적: 합계 변수는 반복문 밖에서 만든다 (02_loop) · [while과 for](https://ko.javascript.info/while-for)
6. `while`, 중첩 반복, `break`: 조건을 바꾸는 코드가 없으면 무한 반복 (02_loop)
7. 삼항 연산자 `? :`: [projects/01_cart_total](../projects/README.md) 의 배송비 계산에서 씀

## 생각해 본 것

레슨 끝 「생각해 보기」 질문과 내 답 (질문 4개). 직접 돌려 본 답은 (실행해서 확인함), 못 돌려 본 답은 (직접 해 보진 않음) 으로 적었다.

- [01_condition](#01_condition) · [02_loop](#02_loop)

### 01_condition

기본 03. 조건문 · [파일 열기](01_condition.html)

**1. 원본 condition_duplication.html (중첩 if) 과 condition_ifelseif.html 은 결과가 같다. 어느 쪽이 읽기 쉬울까?**

- else if 쪽. 중첩 if 는 조건이 늘수록 들여쓰기가 깊어져서 어느 else 가 어느 if 짝인지 헷갈림.
- else if 는 조건이 위에서 아래로 한 줄씩 늘어서서 순서대로 읽힘.

**2. == 와 === 의 차이는? ('7' == 7 과 '7' === 7)**

- == 는 자료형을 맞춘 뒤 비교해서 '7' == 7 은 true. === 는 자료형까지 같아야 해서 '7' === 7 은 false.
- 뜻하지 않은 형 변환을 막으려고 === 를 씀.

### 02_loop

기본 05. 반복문 · [파일 열기](02_loop.html)

**1. 원본 note_changeConditionFromOuterSpace.html 은 1초 동안 몇 번 반복할까? 그동안 화면은 어떻게 될까?**

- 횟수는 컴퓨터 속도에 따라 다름. 빈 반복이면 1초에 수백만 번 이상 돔 (직접 해 보진 않음).
- 그동안 자바스크립트가 반복문 하나에 묶여 있어서 화면이 굳고 클릭도 안 먹힘.

**2. for 와 while 은 각각 언제 쓰면 좋을까?**

- 몇 번 돌지 정해져 있으면(1~100, 배열 길이) for.
- 횟수는 모르고 멈출 조건만 있으면(입력이 맞을 때까지, 값이 0 이 될 때까지) while.
