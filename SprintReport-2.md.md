## 2차 스프린트 결산
* [x] PTR 이용 메모리 임의 접근 구현
* [x] 조건부 분기/반복문 구현

### 추가 조치사항
* 언어 설계 정리

## 세부 내용
### 언어 설계 정리
[언어 정의](https://github.com/quirax-lee/devguru-lang/wiki/Language-definition.md) 문서에 언어 설계를 좀 더 명확히 정리

### [1721e3c](https://github.com/quirax-lee/devguru-lang/commit/1721e3c7f04322bfb03a0e22dcb6f5bf79cd6076):  임의 메모리 접근 및 조작 구현
언어 정의 상 임의 메모리 접근 및 조작 명령어 구현

| 명령어 | 문법 | 기능 | 예시 |
|-|-|-|-|
| `reu`  | `reu`  | `Ptr`의 값을 `Acc`에 로드한다 | `reu` -> `Acc` = `Ptr` |
| `reuu` | `reuu` | `Ptr`의 값에 해당하는 `Memory`의 값을 `Acc`에 로드한다 | `reuu` -> `Acc` = `M[Ptr]` |
| `rgu`  | `rgu`  | `Acc`의 값을 `Ptr`에 저장한다 | `rgu` -> `Ptr` = `Acc` |
| `rguu` | `rguu` | `Ptr`의 값에 해당하는 `Memory`에 `Acc`의 값을 저장한다 | `rguu` -> `M[Ptr]` = `Acc` |

### [7886dda](https://github.com/quirax-lee/devguru-lang/commit/7886ddab4543b1a7aff9aac666a564d4b741154d): 조건부 분기/반복문 구현
- 언어 정의상 조건부 분기/반복문 구현
    | 명령어 | 문법 | 기능 | 예시 |
    |-|-|-|-|
    | `egu...`  | `egu[u[u[...]]]`  | `u`의 갯수에 해당하는 `Checkpoint`를 현재 `PC`로 지정한다 | `eguuu` -> `CKPT #3` = `PC` |
    | `eru...`  | `eru[u[u[...]]]`  | `Acc != 0`일 때, `u`의 갯수에 해당하는 `Checkpoint`의 값으로 Jump한다 | `eruuu` -> `PC` = `CKPT #3` |
- Jump 명령어의 실행 조건으로 `Acc != 0`이 되도록 변경
- 체크포인트가 지정되지 않은 경우 Jump 명령어 내에서 Machine을 trace하여 체크포인트를 찾는 형태로 구현
- 명령어 내에서 발생한 예외를 interpreter에서 catch하여 표시하도록 interpreter 내에 `try-catch` 블록 추가
- 언어적 한계로, Acc를 줄여가는 형태의 반복문에 최적임
  - Acc를 늘려가야 하는 경우, 그 역방향에 해당하는 값을 감산하여 메모리에 보관하는 방식을 써야 함
  - 분기문인 경우, 분기문에 사용한 Checkpoint는 재사용하기 어려울 수 있음을 감안해야 함

## 3차 스프린트 계획
- 샘플 코드 작성 및 테스트