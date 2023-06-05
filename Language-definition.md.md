(작성중)

'Devguru'를 구성하는 6개 알파벳 `d`, `e`, `v`, `g`, `r`, `u`의 조합과 패턴을 기반으로 한, 난해한 프로그래밍 언어(Esoteric Programming Language, a.k.a. Esolang)

## 저장공간
### 레지스터
1. `Acc`(Accumulator): 모든 산술연산을 처리하고 메모리/화면 등에 입출력할 때 사용하는 레지스터. 사용자(프로그래머)가 직접 조작 가능한 유일한 레지스터.
2. `Ptr`(Pointer): 임의 메모리 접근 시 메모리를 선택하기 위해 사용하는 레지스터. `de`(getter), `ru`(setter) 명령어로만 조작 가능.
3. `PC`(Program Counter): 현재 실행중인 명령어의 인덱스를 기억하는 레지스터. `re...` 명령어로만 조건부로 조작 가능.

### 메모리
`M1`부터 `M127`까지 총 127개 공간이 있으며, 모두 `char` 타입 (즉, 임의의 메모리 번호 `n`에 대해 -0x80 <= `Mn` <= 0x7F)

접근 방식에 따라 Positive Memory와 Negative Memory로 구분되나, 실제 저장되는 공간은 같음. 즉, `M-n` = -`Mn`
1. Positive Memory: 메모리 번호가 양수인 경우 (예: `M20`). 메모리에 저장된 값을 그대로 불러오거나, 저장할 값을 그대로 저장함.
2. Negative Memory: 메모리 번호가 음수인 경우 (예: `M-20`). 메모리에 저장된 값을 부호를 반전하여 불러오거나, 저장할 값을 부호를 반전하여 저장함.

## 명령어
### `Acc` 조작 명령어
| 명령어 | 문법 | 기능 | 예시 |
|-|-|-|-|
| `d...` | `d[d[d[...]]]` | `d`의 갯수만큼 `Acc`에서 뺀다 | `ddd` -> `Acc` = `Acc` - 3 |
| `v...` | `v[v[v[...]]]` | `v`의 갯수만큼 `Acc`에 더한다 | `vvv` -> `Acc` = `Acc` + 3 |
| `ggg` | `ggg` | `Acc`를 0으로 초기화한다 | `ggg` -> `Acc` = 0 |

### 메모리 조작 명령어
#### 지정 메모리 조작 명령어
```
du	Acc = M1
duu	Acc = M2
duuu	Acc = M3
gu	M1 = Acc
guu	M2 = Acc
guuu	M3 = Acc
```

#### 임의 메모리 조작 명령어
```
de	Acc = Ptr
dee	Acc = M[Ptr]
ru	Ptr = Acc
ruu	M[Ptr] = Acc
```

### 조건부 분기/반복문
```
ge	CKPT #1
gee	CKPT #2
geee	CKPT #3
re	Jump to CKPT #1 if Acc = 0
ree	Jump to CKPT #2 if Acc = 0
reee	Jump to CKPT #3 if Acc = 0
```

### 화면 입출력문
```
gg	Input Acc
rr	Print Acc
```

## 예문
```
devguru
	de	Acc = -M1 = 0
	v	Acc = 1
	gu	M1 = Acc
	ru	Acc += M1
```