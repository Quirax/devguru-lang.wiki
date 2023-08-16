## 부호 확인
1. 실행 방법: `M3`에 부호를 확인하려는 값을 입력 후 실행
2. 실행 결과: `Acc`의 값이
   1. `-1`: 음수
   2. `0`: 0
   3. `1`: 양수

```
geuuu eruuuuuu v eru eguuuuuu gru gruu eguuuu geu v gru eruuuuu d eruu eguuuuu geuu d gruu eruuuu v eruuu egu d eguu eguuu
```

## 덧셈
1. 실행 방법: `M3`과 `M4`에 더할 수를 각각 입력 후 실행
2. 실행 결과: `Acc = M3 + M4`

```
geuuuu eruuuuuu v eru eguuuuuu gru gruu eguuuu geu v gru eruuuuu d eruu eguuuuu geuu d gruu eruuuu v eruuu eguu geuuu gru geuuuu gruu eguuuu geu d gru geuu v gruu eruuuu v eruuuuu eguuu geuuu gru geuuuu gruu eguuuu geu v gru geuu d gruu eruuuu v eruuuuu egu geuuu gru eguuuuu geu
```

## 뺄셈
1. 실행 방법: `M3`에 본래 수, `M4`에 뺄 수를 각각 입력 후 실행
2. 실행 결과: `Acc = M3 - M4`

```
geuuuu eruuuuuu v eru eguuuuuu gru gruu eguuuu geu v gru eruuuuu d eruu eguuuuu geuu d gruu eruuuu v eruuu eguu geuuu gru geuuuu gruu eguuuu geu v gru geuu v gruu eruuuu v eruuuuu eguuu geuuu gru geuuuu gruu eguuuu geu d gru geuu d gruu eruuuu v eruuuuu egu geuuu gru eguuuuu geu
```

## 두 수의 크기 비교
1. 실행 방법: `M5`와 `M6`에 비교할 두 수를 각각 입력 후 실행
2. 실행 결과: `Acc`의 값이
   1. `-1`: `M6`이 더 큼
   2. `0`: 두 수가 같음
   3. `1`: `M5`가 더 큼
3. 참고: 내부적으로 [`M6`에서 `M5`를 뺀](#뺄셈) 후 그 [결과값의 부호를 확인함](#부호-확인)

```
geuuuuu gruuu geuuuuuu gruuuu geuuuu eruuuuuu v eru eguuuuuu gru gruu eguuuu geu v gru eruuuuu d eruu eguuuuu geuu d gruu eruuuu v eruuu eguu geuuu gru geuuuu gruu eguuuu geu v gru geuu v gruu eruuuu v eruuuuu eguuu geuuu gru geuuuu gruu eguuuu geu d gru geuu d gruu eruuuu v eruuuuu egu geuuu gru v eruuuuu eguuuuu geu gruuu geuuu eruuuuuu v eru eguuuuuu gru gruu eguuuu geu v gru eruuuuu d eruu eguuuuu geuu d gruu eruuuu v eruuu egu d eguu eguuu
```

## Hello, world
1. 실행 방법: `npm start examples/hello_world`
2. 실행 결과: 다음 문구가 출력됨: `Hello, world!`

스크립트는 [이 파일](https://github.com/quirax-lee/devguru-lang/blob/main/examples/hello_world)을 참조
