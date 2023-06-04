```
d, e, v, g, r, u

Var = M0 = Acc, M1, M2, M3, M4, M5, ..., M127
-Var = -M1, -M2, -M3, -M4, -M5, ..., -M128 = -Acc
모든 변수는 char 타입 (i.e. -0x80 <= Mn <= 0x7F)

e	Acc <- Acc + 1
	Acc <- Acc - 1

d	Acc -= 1
dd	Acc -= 2
ddd	Acc -= 3
de	Acc = Ptr
dee	Acc = M[Ptr]
deee
du	Acc = M1
duu	Acc = M2
duuu	Acc = M3
v	Acc += 1
vv	Acc += 2
vvv	Acc += 3
g
gg	Input Acc
ggg	Acc = 0
ge	CKPT #1
gee	CKPT #2
geee	CKPT #3
gu	M1 = Acc
guu	M2 = Acc
guuu	M3 = Acc
r
rr	Print Acc
rrr
re	Jump to CKPT #1 if Acc = 0
ree	Jump to CKPT #2 if Acc = 0
reee	Jump to CKPT #3 if Acc = 0
ru	Ptr = Acc
ruu	M[Ptr] = Acc
ruuu

devguru
	de	Acc = -M1 = 0
	v	Acc = 1
	gu	M1 = Acc
	ru	Acc += M1
```