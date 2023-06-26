## 1차 스프린트 결산
* [x] 스크립트 입력
* [x] 명령어 단위별 tokenize
* [x] 테스트 스크립트 작성
* [x] Acc 조작 구현
* [x] 메모리 저장 및 로드 구현
* [x] 화면 입출력 구현

### 추가 조치사항
* 각종 객체 정의
* 언어 완성

## 세부 내용
### 언어 완성
[언어 정의](https://github.com/quirax-lee/devguru-lang/wiki/Language-definition.md) 문서에 언어의 설계를 정의

### [11895a6](https://github.com/quirax-lee/devguru-lang/commit/11895a6a20879aac334e8dab1de5c3af31544bb0): 스크립트 입력
- 구현 내용
    - Standard Input Prompt를 통해 입력하는 방식 (+ pipe를 통해 파일로부터 입력받는 방식) 구현
    - 파일에 직접 접근하여 입력받는 방식 구현
- 구현을 위해 node 기본 라이브러리인 `readline`을 이용

### [2a9be9c](https://github.com/quirax-lee/devguru-lang/commit/2a9be9c05df09014809b10927946cf1bab258a9c): 명령어 단위별 토큰화
- 토큰화 과정은 모든 등록된 Operator에 대해 스크립트를 Operator 객체의 배열로 분할하는 형태로 되어 있음
- 개인적으로 아쉬운 부분: 이후 스프린트에서 시간이 되면 개선할 내용
    - `flatMap` 및 `filter`를 사용하는 등 보다 덜 객체지향적인 방법으로 작성되어 있음
    - 배열 내에 `string`형과 `Operator` 객체 모두를 담게 하는 등 덜 함수형인 방법으로 작성되어 있음

### [666a6f4](https://github.com/quirax-lee/devguru-lang/commit/666a6f408155ff92c8e19a8bb3760237cb44ca82): 각종 객체 정의
[개발계획서](https://github.com/quirax-lee/devguru-lang/wiki/Plan.md)에 정의된 대로 다음의 클래스들을 정의
- `AbstractExpression`: 아래 Expression들의 틀을 담당하는 객체
    - `Operator` (Nonterminal Expression): `Memory`, `Register`, `Checkpoint` 객체 등으로부터 전달된 값을 이용하여 명령을 수행
    - `TerminalExpression`: 값에 대한 wrapper 역할. getter 및 setter 정의
        - `Memory`: `Machine`의 `Memory` 객체
        - `Register`: `Machine`의 Accumulator, Pointer, Program Counter
        - `Checkpoint`: `Machine`에 등록된 checkpoint 위치
- `Machine` (Context): Operator 배열, Memory 배열, Register 객체(ACC, PTR, PC) 및 Checkpoint 배열을 관리
- `Interpreter` (Parser): 스크립트를 파싱해 Machine에 저장하고, Machine 객체로부터 다음 명령어 객체를 받아와 해당 객체를 실행

### [1aee881](https://github.com/quirax-lee/devguru-lang/commit/1aee8811c52275483bf69b7e14c8e15850a496f4): 테스트 스크립트 작성
주어진 스크립트가 잘 동작하는지 확인하고, 스크립트 실행 이후의 Machine의 상태를 볼 수 있도록 구현

### [e88654f](https://github.com/quirax-lee/devguru-lang/commit/e88654fbaad7baa8d84bd23940c0b1a872e9baf4): `Acc` 조작 구현
- 언어 정의 상 `Acc` 조작 명령어를 구현
    | 명령어 | 문법 | 기능 | 예시 |
    |-|-|-|-|
    | `d...` | `d[d[d[...]]]` | `d`의 갯수만큼 `Acc`에서 뺀다 | `ddd` -> `Acc` = `Acc` - 3 |
    | `v...` | `v[v[v[...]]]` | `v`의 갯수만큼 `Acc`에 더한다 | `vvv` -> `Acc` = `Acc` + 3 |
- `Operator` 내에서 `Machine` 내 객체를 불러오기 위해, `Interpreter`에서 `Operator` 객체 생성 시 내장된 `Machine` 객체도 제공하도록 함
    - `Operator` 실행 시에는 `Operator.getMachine()` 메소드를 이용해 내부에서 불러와 사용할 수 있음

### [0a266e3](https://github.com/quirax-lee/devguru-lang/commit/0a266e3cf29a30761cf42bcc9542b5f8120e4bf7): 지정 메모리 저장 및 로드 구현
언어 정의 상 지정 메모리 조작 명령어를 구현
| 명령어 | 문법 | 기능 | 예시 |
|-|-|-|-|
| `geu...` | `geu[u[u[...]]]` | `u`의 갯수에 해당하는 `Memory`의 값을 `Acc`에 로드한다 | `geuuu` -> `Acc` = `M3` |
| `gru...` | `gru[u[u[...]]]` | `u`의 갯수에 해당하는 `Memory`에 `Acc`의 값을 저장한다 | `gruuu` -> `M3` = `Acc` |

### [782aa21](https://github.com/quirax-lee/devguru-lang/commit/782aa21fb5da0a88c2e8fb8a654b7a82d11b4590): 화면 입출력 구현
- 언어 정의 상 화면 입출력문을 구현
    | 명령어 | 문법 | 기능 | 예시 |
    |-|-|-|-|
    | `reuuu` | `reuuu` | `stdin`으로부터 값을 가져와 `Acc`에 저장 | `reuuu` -> `Acc` = (`stdin`) |
    | `rguuu` | `rguuu` | `Acc`의 값을 `stdout`에 출력 (ASCII 코드로 처리) | `rguuu` -> (`stdout`) = `Acc` |
- 입력 시 비동기 처리가 필수적이므로, 명령어 실행은 비동기가 기본이 되도록 변경
    - 비동기 처리를 수행하는 `asyncRun()` 메소드를 정의하고, `Interpreter`에서는 `asyncRun()`을 기본적으로 호출하도록 함
    - 동기 처리시 `run()` 메소드를 그대로 사용하도록, `asyncRun()` 메소드에서 `run()` 메소드를 기본적으로 호출하도록 함
    - 비동기 처리를 지원하도록 `Interpreter` 및 테스트 스크립트 등을 변경함

## 2차 스프린트 계획
- Pointer 이용 임의 메모리 접근 구현
- 조건부 분기/반복문 구현