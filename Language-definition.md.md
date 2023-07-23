'Devguru'를 구성하는 6개 알파벳 `d`, `e`, `v`, `g`, `r`, `u`의 조합과 패턴을 기반으로 한, 난해한 프로그래밍 언어(Esoteric Programming Language, a.k.a. Esolang)

## 저장공간
### 레지스터
1. `Acc`(Accumulator): 모든 산술연산을 처리하고 메모리/화면 등에 입출력할 때 사용하는 레지스터. 사용자(프로그래머)가 직접 조작 가능한 유일한 레지스터.
2. `Ptr`(Pointer): 임의 메모리 접근 시 메모리를 선택하기 위해 사용하는 레지스터. `de`(getter), `ru`(setter) 명령어로만 조작 가능.
3. `PC`(Program Counter): 현재 실행중인 명령어의 인덱스를 기억하는 레지스터. `re...` 명령어로만 조건부로 조작 가능.

### 메모리
`M1`부터 `M255`까지 총 255개 공간이 있으며, 모두 `char` 타입 (즉, 임의의 메모리 번호 `n`에 대해 -0x80 <= `Mn` <= 0x7F)

## 명령어
### `Acc` 조작 명령어
| 명령어 | 문법 | 기능 | 예시 |
|-|-|-|-|
| `d...` | `d[d[d[...]]]` | `d`의 갯수만큼 `Acc`에서 뺀다 | `ddd` -> `Acc` = `Acc` - 3 |
| `v...` | `v[v[v[...]]]` | `v`의 갯수만큼 `Acc`에 더한다 | `vvv` -> `Acc` = `Acc` + 3 |

### 메모리 조작 명령어
#### 지정 메모리 조작 명령어
| 명령어 | 문법 | 기능 | 예시 |
|-|-|-|-|
| `geu...` | `geu[u[u[...]]]` | `u`의 갯수에 해당하는 `Memory`의 값을 `Acc`에 로드한다 | `geuuu` -> `Acc` = `M3` |
| `gru...` | `gru[u[u[...]]]` | `u`의 갯수에 해당하는 `Memory`에 `Acc`의 값을 저장한다 | `gruuu` -> `M3` = `Acc` |

#### 임의 메모리 조작 명령어
| 명령어 | 문법 | 기능 | 예시 |
|-|-|-|-|
| `reu`  | `reu`  | `Ptr`의 값을 `Acc`에 로드한다 | `reu` -> `Acc` = `Ptr` |
| `reuu` | `reuu` | `Ptr`의 값에 해당하는 `Memory`의 값을 `Acc`에 로드한다 | `reuu` -> `Acc` = `M[Ptr]` |
| `rgu`  | `rgu`  | `Acc`의 값을 `Ptr`에 저장한다 | `rgu` -> `Ptr` = `Acc` |
| `rguu` | `rguu` | `Ptr`의 값에 해당하는 `Memory`에 `Acc`의 값을 저장한다 | `rguu` -> `M[Ptr]` = `Acc` |

### 조건부 분기/반복문
| 명령어 | 문법 | 기능 | 예시 |
|-|-|-|-|
| `egu...`  | `egu[u[u[...]]]`  | `u`의 갯수에 해당하는 `Checkpoint`를 현재 `PC`로 지정한다 | `eguuu` -> `CKPT #3` = `PC` |
| `eru...`  | `eru[u[u[...]]]`  | `Acc != 0`일 때, `u`의 갯수에 해당하는 `Checkpoint`의 값으로 Jump한다 | `eruuu` -> `PC` = `CKPT #3` |
- 조건부 분기문의 경우(`egu...`가 `eru...` 뒤에 나타나는 경우)에 사용한 `Checkpoint`는 사용 후 초기화됨 (이후 재사용 가능)
- 언어적 한계로, Acc를 줄여가는 형태의 반복문에 최적임
  - Acc를 늘려가야 하는 경우, 그 역방향에 해당하는 값을 감산하여 메모리에 보관하는 방식을 써야 함

### 화면 입출력문
| 명령어 | 문법 | 기능 | 예시 |
|-|-|-|-|
| `reuuu` | `reuuu` | `stdin`으로부터 값을 가져와 `Acc`에 저장 | `reuuu` -> `Acc` = (`stdin`) |
| `rguuu` | `rguuu` | `Acc`의 값을 `stdout`에 출력 (ASCII 코드로 처리) | `rguuu` -> (`stdout`) = `Acc` |

## 예문
```
devguru
	de	Acc = -M1 = 0
	v	Acc = 1
	gu	M1 = Acc
	ru	Acc += M1
```