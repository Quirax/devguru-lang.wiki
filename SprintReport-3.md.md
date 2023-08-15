## 3차 스프린트 결산
* [x] 샘플 코드 작성
* [x] 인터프리터 사용법 작성

### 추가 조치사항
* 조건부 분기/반복 관련 언어 문법 개선
* verbose log 관련 처리

## 세부 내용
### [46a9500](https://github.com/quirax-lee/devguru-lang/commit/46a95003c466176f23c95a11f1649b8d814b400e): 샘플 코드 작성
- [wiki/예제](https://github.com/quirax-lee/devguru-lang/wiki/Examples.md) 문서에 작성
- 예제 목록
  - 부호 확인, 두 수의 크기 비교
  - 덧셈, 뺄셈
  - Hello, world!

### [7b0b580](https://github.com/quirax-lee/devguru-lang/commit/7b0b580412c9e207054f9eabf6df2bb3335c3254) 및 [2a9be9c](https://github.com/quirax-lee/devguru-lang/commit/2a9be9c05df09014809b10927946cf1bab258a9c): 조건부 분기/반복 관련 언어 문법 개선
- Checkpoint 재사용성을 개선함
- 기존 언어 모델에서는 if statement(`eru...` 뒤에 `egu...`가 나오는 형태)인 경우 Checkpoint가 1회용으로밖에 사용되지 못하는 문제(#26)가 있었음
- 이 문제를 해결하기 위해, if statement에서 `egu...`에서는 Checkpoint 값을 저장하지 않고, 단순히 `eru...`의 대상 위치를 지시하는 역할로 국한함
- 또한 if statement에서 `egu...`를 찾는 과정에서 거쳐가는 모든 `egu...`를 실행하여 다른 Checkpoint가 오염되는 문제(#28)가 있었음
- 이 문제를 해결하기 위해, `egu...` 실행 후 해당되는 Checkpoint가 아닌 경우 해당 `egu...`의 동작을 되돌리도록 변경함

### [9f5b8e7](https://github.com/quirax-lee/devguru-lang/commit/9f5b8e7532ac090f84aca57d9eebc724e788dbef): verbose log 관련 처리
- `NODE_ENV`에 따라 처리 (production일 때에는 warn 이상만 표시되도록 처리)

### 인터프리터 사용법 작성
[wiki/인터프리터 사용법](https://github.com/quirax-lee/devguru-lang/wiki/How-to-Use-Interpreter.md) 문서에 작성