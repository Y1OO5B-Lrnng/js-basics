# 04_objects

> 객체, 점과 대괄호 표기, 메서드와 this, for...in · 노션 Object, this

## 레슨

| 레슨 | 원본 | 새로 배운 것 |
|---|---|---|
| [01_object.html](01_object.html) | 기본 08 `실습/08_object.html` | 객체 리터럴, 점과 대괄호 표기, 속성 추가, 메서드와 `this`, `for...in`, 객체 배열, `console.table` |

## 이론 목차

1. 객체 리터럴 `{ 키: 값 }` 과 속성 읽기: 점 표기, 대괄호 표기, 공백 있는 키는 대괄호만 (01_object) · [객체](https://ko.javascript.info/object)
2. 속성 바꾸기와 추가: 없던 키에 대입하면 새로 생긴다 (01_object)
3. 메서드와 `this`: 메서드를 화살표 함수로 바꾸면 `this` 가 달라진다 (01_object) · [메서드와 this](https://ko.javascript.info/object-methods)
4. `for...in` 과 `obj[key]`: `obj.key` 는 이름이 'key' 인 속성을 찾는다 (01_object)
5. 객체 배열: [05_arrays](../05_arrays/README.md) 의 `map`, `filter`, `reduce` 가 다루는 데이터 모양
6. 함수를 값으로 담은 객체: [03_functions](../03_functions/README.md) 의 `04_callback_calculator` 기호표 `ops`

## 생각해 본 것

레슨 끝 「생각해 보기」 질문과 내 답 (질문 2개). 직접 돌려 본 답은 (실행해서 확인함), 못 돌려 본 답은 (직접 해 보진 않음) 으로 적었다.

- [01_object](#01_object)

### 01_object

기본 08. 객체 · [파일 열기](01_object.html)

**1. 메서드를 화살표 함수 () => {} 로 바꾸면 this.name 은 어떻게 될까?**

- person 을 가리키지 않음. 화살표 함수는 자기 this 가 없어서 바깥(여기선 전역 window)의 this 를 씀.
- window.name 은 보통 빈 문자열이라 '가 밥을/를 먹습니다.' 처럼 이름이 빠짐 (브라우저에서 실행해서 확인함).

**2. 원본 object_create.html 은 실행해도 아무것도 안 보인다. 이유는?**

- let product = { … } 로 객체를 만들기만 하고 alert 나 console.log 로 출력하는 줄이 없어서 (교안에 실린 원본 코드로 확인).
- 만든 객체는 F12 콘솔에 product 를 입력하면 볼 수 있음.
