# JavaScript 실습 (javascript_sample)

2026.04 ~ 2026.08, 
**JavaScript 기초부터 심화, 퀴즈, DOM 실습까지** 단계별로 정리한 수업 실습 저장소입니다. 
번호 순서대로 보면 문법 → 비동기 → 모듈 → DOM 순으로 이어집니다.

---

## 1. 문법 기초

| 파일 | 주제 |
|---|---|
| `00_variables.js` | `const` / `let`, 변수 선언과 재할당, `undefined` |
| `01_dataType.js` | 원시 타입과 자료형 확인 |
| `02_operator.js` | 산술·비교·논리 연산자 |
| `03_controlFlow.js` | `if` / `switch` 등 조건 분기 |
| `03-1_quiz.js` | 조건문 퀴즈 |
| `04_loop.js` | `for`, `while` 등 반복문 |
| `04-1_quiz.js` | 반복문 퀴즈 |
| `05_function.js` | 함수 선언·표현식, 매개변수와 반환 |
| `06_Object.js` | 객체 리터럴, 속성·메서드 |
| `07_collectionType.js` | 배열 · Map 등 컬렉션 |
| `08_set.js` | `Set` 자료구조 |
| `09_short-circuit.js` | `&&` / `||` 단락 평가 |
| `10_exception.js` | `try` / `catch` 예외 처리 |
| `11_module.js` | `export` / `import` (named export) |

## 2. 비동기

| 파일 | 주제 |
|---|---|
| `12_async.js` | 비동기 처리 기본 |
| `12-1_callback.js` | 콜백 함수 |
| `12-2_promise_ex.js` | Promise |
| `12-3_async_await` | `async` / `await` (확장자 없이 저장된 실습 파일) |

## 3. 퀴즈

| 파일 | 내용 |
|---|---|
| `08_setQuizLotto.js` | `Math.random()`과 `Set`으로 중복 없는 로또 번호 6개 뽑기, 배열로 변환 후 정렬 |

## 4. 모듈 실습 (`module/`)

| 파일 | 역할 |
|---|---|
| `module/app.js` | 진입점, 모듈 불러와 실행 |
| `module/greet.js` | 인사말 모듈 |
| `module/math.js` | 계산 함수 모듈 |
| `module/user.js` | 사용자 정보 모듈 |
| `module/package.json` | `"type": "module"` 설정 (ES Module) |

## 5. DOM 실습

`dom_test1.html` ~ `dom_test7.html` — 브라우저에서 요소 선택, 이벤트 처리, 화면 조작을 단계별로 실습한 HTML 파일입니다.

---

## 실행 방법

```bash
node 00_variables.js          # Node로 실행
node module/app.js            # ES Module 예제

# DOM 실습은 브라우저에서 파일 열기
open dom_test1.html
```

---

## 폴더 구조

```
javascript_sample/
├─ 00_variables.js ~ 12-3_async_await   # 문법 · 비동기 실습
├─ 03-1_quiz.js, 04-1_quiz.js, 08_setQuizLotto.js   # 퀴즈
├─ module/                              # ES Module 실습 (app, greet, math, user)
├─ dom_test1.html ~ dom_test7.html      # DOM 실습
└─ .gitignore
```
