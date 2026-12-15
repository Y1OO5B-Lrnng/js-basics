# 06_dom_events

> 요소 찾기, 이벤트 리스너, 이벤트 객체, 이벤트 위임 · 노션 DOM (Document Object Model)

## 레슨

| 레슨 | 원본 | 새로 배운 것 |
|---|---|---|
| [01_event_listener_callback.html](01_event_listener_callback.html) | 콜백 08 `JS_콜백함수_실습/08_event_listener_callback.html` | `getElementById`, `addEventListener`, `click` · `input` · `submit`, `e.target`, `preventDefault`, 이벤트 위임, `{ once: true }` |

## 이론 목차

1. 요소 찾기와 바꾸기: `getElementById`, `textContent`, `classList`, 새 `li` 붙이기 · [요소 검색하기](https://ko.javascript.info/searching-elements-dom), [문서 수정하기](https://ko.javascript.info/modifying-document)
2. `addEventListener(이벤트, 콜백)`: 콜백은 이벤트가 일어날 때 브라우저가 부른다. 괄호를 붙이면 지금 실행돼 버린다 · [브라우저 이벤트 소개](https://ko.javascript.info/introduction-browser-events)
3. 이벤트 객체 `e`: `e.target`, `submit` 의 새로고침을 막는 `preventDefault` · [브라우저 기본 동작](https://ko.javascript.info/default-browser-action)
4. 이벤트 위임: 부모 하나에 리스너를 달아 나중에 생긴 자식까지 처리 · [버블링과 캡처링](https://ko.javascript.info/bubbling-and-capturing), [이벤트 위임](https://ko.javascript.info/event-delegation)
5. `{ once: true }` 와 이름 있는 콜백 재사용

## 생각해 본 것

레슨 끝 「생각해 보기」 질문과 내 답 (질문 2개). 직접 돌려 본 답은 (실행해서 확인함), 못 돌려 본 답은 (직접 해 보진 않음) 으로 적었다.

- [01_event_listener_callback](#01_event_listener_callback)

### 01_event_listener_callback

콜백 08. 이벤트 리스너 콜백 · [파일 열기](01_event_listener_callback.html)

**1. addEventListener('click', handleOnce()) 처럼 괄호를 붙이면 어떤 일이 생길까?**

- 등록하는 줄에서 handleOnce 가 바로 한 번 실행돼서 클릭 안 해도 메시지와 '첫 클릭' 이 먼저 나옴.
- 그 return 값 undefined 가 리스너로 넘어가서 정작 버튼을 눌러도 아무 일도 안 일어남 (에러도 안 남, 실행해서 확인함).

**2. 삭제 버튼마다 리스너를 다는 방식과 이벤트 위임 방식은 할 일이 1,000개일 때 어떤 차이가 있을까?**

- 버튼마다 달면 리스너 함수가 1,000개 생기고, 새 할 일을 추가할 때마다 또 달아 줘야 함.
- 위임은 ul 에 1개만 있고 클릭이 버블링으로 올라와서 나중에 추가된 버튼도 따로 할 일 없이 처리됨.
