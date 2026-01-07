The PGS CPU Instruction Set
===========================

Here's a list of all the available instructions for the Pixie Game System CPU, their syntax, effect, what datatypes and operands they work on, and their cycle counts.

Note that all registers are 32-bit. When doing sized moves to registers (.b, .w, .l) no existing bits are preserved, eg. doing `move.b 5, d0` will put the  value 5 into d0, no matter what it contained before the move.

Illegal ops have a base cycle count of 4, and while executingas a no-op, they will still decode args and perform pre-decrement/post-increment side effects.

The stack grows downwards. When using stack adressing `sp(N)` a N value of 0 indicates the top of the stack, N==1 indicates the next value on the stack, or `sp + N * 4`, as every element on the stack is 32-bit, but stack adressing is indicating element index, not byte offset. Both integers and floats can be stored interchangeably on the stack.

Operations that need a size/type specifier `.b/.w/.l/.f` *requires* such a specifier. It is not optional, there is no default type.


nop
---

### Syntax
	nop

### Function
No operation

### Operand Types and Cycle Counts
No operands. Cycle count: 2


jmp
---

### Syntax
	jmp argA

### Function
Jump to location specified by argA.

### Operand Types and Cycle Counts

argA     | cycles
---------|-------
ip       | 4
sp       | 4
ss       | 4
tr       | 4
areg     | 4
@areg    | 12
@areg+   | 12
@-areg   | 12
dreg     | 4
sp(ofs)  | 8
@sp(ofs) | 16
ival     | 8
@ival    | 20
label    | 8
@label   | 20
freg     | -
fval     | -


jsr
---

### Syntax
	jsr argA

### Function
Jump to subroutine at location specified by argA. Will push the current value of IP onto the stack before the jump.

### Operand Types and Cycle Counts

argA     | cycles
---------|-------
ip       | 12
sp       | 12
ss       | 12
tr       | 12
areg     | 12
@areg    | 20
@areg+   | 20
@-areg   | 20
dreg     | 12
sp(ofs)  | 16
@sp(ofs) | 24
ival     | 16
@ival    | 28
label    | 16
@label   | 28
freg     | -
fval     | -


ret
---

### Syntax
	ret

### Function
Return from subroutine call made by jsr. Will pop the return address off the stack.

### Operand Types and Cycle Counts
No operands. Cycle count: 12


trap
----

### Syntax
	trap argA

### Function
Execute interrupt handler.

### Operand Types and Cycle Counts

argA     | cycles
---------|-------
ip       | 32
sp       | 32
ss       | 32
tr       | 32
areg     | 32
@areg    | 40
@areg+   | 40
@-areg   | 40
dreg     | 32
sp(ofs)  | 36
@sp(ofs) | 44
ival     | 36
@ival    | 48
label    | 36
@label   | 48
freg     | -
fval     | -


halt
----

### Syntax
	halt

### Function
Stop execution. This will stop IP from progressing.

### Operand Types and Cycle Counts
No operands. Cycle count: 4


move
----

### Syntax
	move<.b/.w/.l/.f> argA, argB

### Function
Move the value specified by argA to the location specified by argB.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 2       | 2       | 2       | 2       | 2       | 10      | 10      | 10      | 2       | 6       | 14      | -       | 18      | -       | 18      | 2       | -       |
|sp               | 2       | 2       | 2       | 2       | 2       | 10      | 10      | 10      | 2       | 6       | 14      | -       | 18      | -       | 18      | 2       | -       |
|ss               | 2       | 2       | 2       | 2       | 2       | 10      | 10      | 10      | 2       | 6       | 14      | -       | 18      | -       | 18      | 2       | -       |
|tr               | 2       | 2       | 2       | 2       | 2       | 10      | 10      | 10      | 2       | 6       | 14      | -       | 18      | -       | 18      | 2       | -       |
|areg             | 2       | 2       | 2       | 2       | 2       | 10      | 10      | 10      | 2       | 6       | 14      | -       | 18      | -       | 18      | 2       | -       |
|@areg            | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | 10      | -       |
|@areg+           | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | 10      | -       |
|@-areg           | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | 10      | -       |
|dreg             | 2       | 2       | 2       | 2       | 2       | 10      | 10      | 10      | 2       | 6       | 14      | -       | 18      | -       | 18      | 2       | -       |
|sp(ofs)          | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | 6       | -       |
|@sp(ofs)         | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | 14      | -       |
|ival             | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | 6       | -       |
|@ival            | 18      | 18      | 18      | 18      | 18      | 26      | 26      | 26      | 18      | 22      | 30      | -       | 34      | -       | 34      | 18      | -       |
|label            | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | 6       | -       |
|@label           | 18      | 18      | 18      | 18      | 18      | 26      | 26      | 26      | 18      | 22      | 30      | -       | 34      | -       | 34      | 18      | -       |
|freg             | 2       | 2       | 2       | 2       | 2       | 10      | 10      | 10      | 2       | 6       | 14      | -       | 18      | -       | 18      | 2       | -       |
|fval             | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | 6       | -       |


xmov
----

### Syntax
	xmov<.b/.w/.l/.f> argA, argB

### Function
Move the value specified by argA to the location specified by argB. This will be repeated 16 times.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|ss               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|tr               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|areg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@areg            | -       | -       | -       | -       | -       | 64      | 64      | 64      | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@areg+           | -       | -       | -       | -       | -       | 64      | 64      | 64      | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@-areg           | -       | -       | -       | -       | -       | 64      | 64      | 64      | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|dreg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp(ofs)          | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@sp(ofs)         | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|ival             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@ival            | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|label            | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@label           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


add
---

### Syntax
	add<.b/.w/.l> argA, argB

### Function
Add the value specified by argA to the value at the location specified by argB, and store the result at the location specified by argB.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|ss               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|tr               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|areg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|@areg            | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@areg+           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@-areg           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|dreg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp(ofs)          | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@sp(ofs)         | 16      | 16      | 16      | 16      | 16      | 24      | 24      | 24      | 16      | 20      | 28      | -       | 32      | -       | 32      | -       | -       |
|ival             | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@ival            | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|label            | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@label           | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


add
---

### Syntax
	add.f argA, argB

### Function
Add the value specified by argA to the value at the location specified by argB, and store the result at the location specified by argB.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|ss               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|tr               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|areg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@areg            | -       | -       | -       | -       | -       | 22      | -       | -       | -       | 18      | 26      | -       | 30      | -       | 30      | 14      | -       |
|@areg+           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@-areg           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|dreg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp(ofs)          | -       | -       | -       | -       | -       | 18      | -       | -       | -       | 14      | 22      | -       | 26      | -       | 26      | 10      | -       |
|@sp(ofs)         | -       | -       | -       | -       | -       | 26      | -       | -       | -       | 22      | 30      | -       | 34      | -       | 34      | 18      | -       |
|ival             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@ival            | -       | -       | -       | -       | -       | 30      | -       | -       | -       | 26      | 34      | -       | 38      | -       | 38      | 22      | -       |
|label            | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@label           | -       | -       | -       | -       | -       | 30      | -       | -       | -       | 26      | 34      | -       | 38      | -       | 38      | 22      | -       |
|freg             | -       | -       | -       | -       | -       | 14      | -       | -       | -       | 10      | 18      | -       | 22      | -       | 22      | 6       | -       |
|fval             | -       | -       | -       | -       | -       | 18      | -       | -       | -       | 14      | 22      | -       | 26      | -       | 26      | 10      | -       |


sub
---

### Syntax
	sub<.b/.w/.l> argA, argB

### Function
Subtract the value specified by argA from the value at the location specified by argB, and store the result at the location specified by argB.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|ss               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|tr               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|areg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|@areg            | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@areg+           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@-areg           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|dreg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp(ofs)          | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@sp(ofs)         | 16      | 16      | 16      | 16      | 16      | 24      | 24      | 24      | 16      | 20      | 28      | -       | 32      | -       | 32      | -       | -       |
|ival             | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@ival            | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|label            | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@label           | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


sub
---

### Syntax
	sub.f argA, argB

### Function
Subtract the value specified by argA from the value at the location specified by argB, and store the result at the location specified by argB.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|ss               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|tr               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|areg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@areg            | -       | -       | -       | -       | -       | 22      | -       | -       | -       | 18      | 26      | -       | 30      | -       | 30      | 14      | -       |
|@areg+           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@-areg           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|dreg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp(ofs)          | -       | -       | -       | -       | -       | 18      | -       | -       | -       | 14      | 22      | -       | 26      | -       | 26      | 10      | -       |
|@sp(ofs)         | -       | -       | -       | -       | -       | 26      | -       | -       | -       | 22      | 30      | -       | 34      | -       | 34      | 18      | -       |
|ival             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@ival            | -       | -       | -       | -       | -       | 30      | -       | -       | -       | 26      | 34      | -       | 38      | -       | 38      | 22      | -       |
|label            | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@label           | -       | -       | -       | -       | -       | 30      | -       | -       | -       | 26      | 34      | -       | 38      | -       | 38      | 22      | -       |
|freg             | -       | -       | -       | -       | -       | 14      | -       | -       | -       | 10      | 18      | -       | 22      | -       | 22      | 6       | -       |
|fval             | -       | -       | -       | -       | -       | 18      | -       | -       | -       | 14      | 22      | -       | 26      | -       | 26      | 10      | -       |


neg
---

### Syntax
	neg<.b/.w/.l> argA

### Function
Negate the value at the location specified by argA

### Operand Types and Cycle Counts

argA     | cycles
---------|-------
ip       | 2
sp       | 2
ss       | 2
tr       | 2
areg     | 2
@areg    | 10
@areg+   | 10
@-areg   | 10
dreg     | 2
sp(ofs)  | 6
@sp(ofs) | 14
ival     | -
@ival    | 18
label    | -
@label   | 18
freg     | -
fval     | -


neg
---

### Syntax
	neg.f argA

### Function
Negate the value at the location specified by argA

### Operand Types and Cycle Counts

argA     | cycles
---------|-------
ip       | -
sp       | -
ss       | -
tr       | -
areg     | -
@areg    | 10
@areg+   | -
@-areg   | -
dreg     | -
sp(ofs)  | 6
@sp(ofs) | 14
ival     | -
@ival    | 18
label    | -
@label   | 18
freg     | 2
fval     | -


muls
----

### Syntax
	muls<.b/.w/.l> argA, argB

### Function
Multiply the value specified by argA and the value at the location specified by argB, and store the result at the location specified by argB. Treat argA and argB as signed integer numbers.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|sp               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|ss               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|tr               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|areg             | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|@areg            | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|@areg+           | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|@-areg           | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|dreg             | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|sp(ofs)          | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@sp(ofs)         | 18      | 18      | 18      | 18      | 18      | 26      | 26      | 26      | 18      | 22      | 30      | -       | 34      | -       | 34      | -       | -       |
|ival             | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@ival            | 22      | 22      | 22      | 22      | 22      | 30      | 30      | 30      | 22      | 26      | 34      | -       | 38      | -       | 38      | -       | -       |
|label            | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@label           | 22      | 22      | 22      | 22      | 22      | 30      | 30      | 30      | 22      | 26      | 34      | -       | 38      | -       | 38      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


mulu
----

### Syntax
	mulu<.b/.w/.l> argA, argB

### Function
Multiply the value specified by argA and the value at the location specified by argB, and store the result at the location specified by argB. Treat argA and argB as unsigned integer numbers.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|sp               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|ss               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|tr               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|areg             | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|@areg            | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|@areg+           | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|@-areg           | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|dreg             | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|sp(ofs)          | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@sp(ofs)         | 18      | 18      | 18      | 18      | 18      | 26      | 26      | 26      | 18      | 22      | 30      | -       | 34      | -       | 34      | -       | -       |
|ival             | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@ival            | 22      | 22      | 22      | 22      | 22      | 30      | 30      | 30      | 22      | 26      | 34      | -       | 38      | -       | 38      | -       | -       |
|label            | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@label           | 22      | 22      | 22      | 22      | 22      | 30      | 30      | 30      | 22      | 26      | 34      | -       | 38      | -       | 38      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


mul
---

### Syntax
	mul.f argA, argB

### Function
Multiply the value specified by argA and the value at the location specified by argB, and store the result at the location specified by argB. Treat argA and argB as floating point numbers.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|ss               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|tr               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|areg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@areg            | -       | -       | -       | -       | -       | 24      | -       | -       | -       | 20      | 28      | -       | 32      | -       | 32      | 16      | -       |
|@areg+           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@-areg           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|dreg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp(ofs)          | -       | -       | -       | -       | -       | 20      | -       | -       | -       | 16      | 24      | -       | 28      | -       | 28      | 12      | -       |
|@sp(ofs)         | -       | -       | -       | -       | -       | 28      | -       | -       | -       | 24      | 32      | -       | 36      | -       | 36      | 20      | -       |
|ival             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@ival            | -       | -       | -       | -       | -       | 32      | -       | -       | -       | 28      | 36      | -       | 40      | -       | 40      | 24      | -       |
|label            | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@label           | -       | -       | -       | -       | -       | 32      | -       | -       | -       | 28      | 36      | -       | 40      | -       | 40      | 24      | -       |
|freg             | -       | -       | -       | -       | -       | 16      | -       | -       | -       | 12      | 20      | -       | 24      | -       | 24      | 8       | -       |
|fval             | -       | -       | -       | -       | -       | 20      | -       | -       | -       | 16      | 24      | -       | 28      | -       | 28      | 12      | -       |


divs
----

### Syntax
	divs<.b/.w/.l> argA, argB

### Function
Divide the value at the location specified by argB by the value specified by argA, and store the result at the location specified by argB. Treat argA and argB as signed integer numbers. Division by zero is handled silently by returning dividend.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|sp               | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|ss               | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|tr               | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|areg             | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@areg            | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|@areg+           | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|@-areg           | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|dreg             | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|sp(ofs)          | 16      | 16      | 16      | 16      | 16      | 24      | 24      | 24      | 16      | 20      | 28      | -       | 32      | -       | 32      | -       | -       |
|@sp(ofs)         | 24      | 24      | 24      | 24      | 24      | 32      | 32      | 32      | 24      | 28      | 36      | -       | 40      | -       | 40      | -       | -       |
|ival             | 16      | 16      | 16      | 16      | 16      | 24      | 24      | 24      | 16      | 20      | 28      | -       | 32      | -       | 32      | -       | -       |
|@ival            | 28      | 28      | 28      | 28      | 28      | 36      | 36      | 36      | 28      | 32      | 40      | -       | 44      | -       | 44      | -       | -       |
|label            | 16      | 16      | 16      | 16      | 16      | 24      | 24      | 24      | 16      | 20      | 28      | -       | 32      | -       | 32      | -       | -       |
|@label           | 28      | 28      | 28      | 28      | 28      | 36      | 36      | 36      | 28      | 32      | 40      | -       | 44      | -       | 44      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


divu
----

### Syntax
	divu<.b/.w/.l> argA, argB

### Function
Divide the value at the location specified by argB by the value specified by argA, and store the result at the location specified by argB. Treat argA and argB as unsigned integer numbers. Division by zero is handled silently by returning dividend.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|sp               | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|ss               | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|tr               | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|areg             | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@areg            | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|@areg+           | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|@-areg           | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|dreg             | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|sp(ofs)          | 16      | 16      | 16      | 16      | 16      | 24      | 24      | 24      | 16      | 20      | 28      | -       | 32      | -       | 32      | -       | -       |
|@sp(ofs)         | 24      | 24      | 24      | 24      | 24      | 32      | 32      | 32      | 24      | 28      | 36      | -       | 40      | -       | 40      | -       | -       |
|ival             | 16      | 16      | 16      | 16      | 16      | 24      | 24      | 24      | 16      | 20      | 28      | -       | 32      | -       | 32      | -       | -       |
|@ival            | 28      | 28      | 28      | 28      | 28      | 36      | 36      | 36      | 28      | 32      | 40      | -       | 44      | -       | 44      | -       | -       |
|label            | 16      | 16      | 16      | 16      | 16      | 24      | 24      | 24      | 16      | 20      | 28      | -       | 32      | -       | 32      | -       | -       |
|@label           | 28      | 28      | 28      | 28      | 28      | 36      | 36      | 36      | 28      | 32      | 40      | -       | 44      | -       | 44      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


div
---

### Syntax
	div.f argA, argB

### Function
Divide the value at the location specified by argB by the value specified by argA, and store the result at the location specified by argB. Treat argA and argB as floating point numbers. Division by zero is handled in the normal floating point manner (-inf/+inf_).

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|ss               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|tr               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|areg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@areg            | -       | -       | -       | -       | -       | 38      | -       | -       | -       | 34      | 42      | -       | 46      | -       | 46      | 30      | -       |
|@areg+           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@-areg           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|dreg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp(ofs)          | -       | -       | -       | -       | -       | 34      | -       | -       | -       | 30      | 38      | -       | 42      | -       | 42      | 26      | -       |
|@sp(ofs)         | -       | -       | -       | -       | -       | 42      | -       | -       | -       | 38      | 46      | -       | 50      | -       | 50      | 34      | -       |
|ival             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@ival            | -       | -       | -       | -       | -       | 46      | -       | -       | -       | 42      | 50      | -       | 54      | -       | 54      | 38      | -       |
|label            | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@label           | -       | -       | -       | -       | -       | 46      | -       | -       | -       | 42      | 50      | -       | 54      | -       | 54      | 38      | -       |
|freg             | -       | -       | -       | -       | -       | 30      | -       | -       | -       | 26      | 34      | -       | 38      | -       | 38      | 22      | -       |
|fval             | -       | -       | -       | -       | -       | 34      | -       | -       | -       | 30      | 38      | -       | 42      | -       | 42      | 26      | -       |


itof
----

### Syntax
	itof<.b/.w/.l> argA, argB

### Function
Convert the value specified by argA from an integer value into an floating point value, and store the result at the location specified by argB.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | -       | -       | -       | -       | -       | 14      | -       | -       | -       | 10      | 18      | -       | 22      | -       | 22      | 6       | -       |
|sp               | -       | -       | -       | -       | -       | 14      | -       | -       | -       | 10      | 18      | -       | 22      | -       | 22      | 6       | -       |
|ss               | -       | -       | -       | -       | -       | 14      | -       | -       | -       | 10      | 18      | -       | 22      | -       | 22      | 6       | -       |
|tr               | -       | -       | -       | -       | -       | 14      | -       | -       | -       | 10      | 18      | -       | 22      | -       | 22      | 6       | -       |
|areg             | -       | -       | -       | -       | -       | 14      | -       | -       | -       | 10      | 18      | -       | 22      | -       | 22      | 6       | -       |
|@areg            | -       | -       | -       | -       | -       | 22      | -       | -       | -       | 18      | 26      | -       | 30      | -       | 30      | 14      | -       |
|@areg+           | -       | -       | -       | -       | -       | 22      | -       | -       | -       | 18      | 26      | -       | 30      | -       | 30      | 14      | -       |
|@-areg           | -       | -       | -       | -       | -       | 22      | -       | -       | -       | 18      | 26      | -       | 30      | -       | 30      | 14      | -       |
|dreg             | -       | -       | -       | -       | -       | 14      | -       | -       | -       | 10      | 18      | -       | 22      | -       | 22      | 6       | -       |
|sp(ofs)          | -       | -       | -       | -       | -       | 18      | -       | -       | -       | 14      | 22      | -       | 26      | -       | 26      | 10      | -       |
|@sp(ofs)         | -       | -       | -       | -       | -       | 26      | -       | -       | -       | 22      | 30      | -       | 34      | -       | 34      | 18      | -       |
|ival             | -       | -       | -       | -       | -       | 18      | -       | -       | -       | 14      | 22      | -       | 26      | -       | 26      | 10      | -       |
|@ival            | -       | -       | -       | -       | -       | 30      | -       | -       | -       | 26      | 34      | -       | 38      | -       | 38      | 22      | -       |
|label            | -       | -       | -       | -       | -       | 18      | -       | -       | -       | 14      | 22      | -       | 26      | -       | 26      | 10      | -       |
|@label           | -       | -       | -       | -       | -       | 30      | -       | -       | -       | 26      | 34      | -       | 38      | -       | 38      | 22      | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


ftoi
----

### Syntax
	ftoi<.b/.w/.l> argA, argB

### Function
Convert the value specified by argA from a floating point value into an integer value, and store the result at the location specified by argB.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|ss               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|tr               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|areg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@areg            | 16      | 16      | 16      | 16      | 16      | 24      | 24      | 24      | 16      | 20      | 28      | -       | 32      | -       | 32      | -       | -       |
|@areg+           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@-areg           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|dreg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp(ofs)          | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@sp(ofs)         | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|ival             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@ival            | 24      | 24      | 24      | 24      | 24      | 32      | 32      | 32      | 24      | 28      | 36      | -       | 40      | -       | 40      | -       | -       |
|label            | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@label           | 24      | 24      | 24      | 24      | 24      | 32      | 32      | 32      | 24      | 28      | 36      | -       | 40      | -       | 40      | -       | -       |
|freg             | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|fval             | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |


cmpu
----

### Syntax
	cmpu<.b/.w/.l> argA, argB

### Function
Compare the value specified by argA with the value specified by argB. Treat argA and argB as unsigned integers. The result is used in the next call to je, jne, jge, jle, jg, or jl.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | 8       | 20      | 8       | 20      | -       | -       |
|sp               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | 8       | 20      | 8       | 20      | -       | -       |
|ss               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | 8       | 20      | 8       | 20      | -       | -       |
|tr               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | 8       | 20      | 8       | 20      | -       | -       |
|areg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | 8       | 20      | 8       | 20      | -       | -       |
|@areg            | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | 16      | 28      | 16      | 28      | -       | -       |
|@areg+           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | 16      | 28      | 16      | 28      | -       | -       |
|@-areg           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | 16      | 28      | 16      | 28      | -       | -       |
|dreg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | 8       | 20      | 8       | 20      | -       | -       |
|sp(ofs)          | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | 12      | 24      | 12      | 24      | -       | -       |
|@sp(ofs)         | 16      | 16      | 16      | 16      | 16      | 24      | 24      | 24      | 16      | 20      | 28      | 20      | 32      | 20      | 32      | -       | -       |
|ival             | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | 12      | 24      | 12      | 24      | -       | -       |
|@ival            | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | 24      | 36      | 24      | 36      | -       | -       |
|label            | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | 12      | 24      | 12      | 24      | -       | -       |
|@label           | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | 24      | 36      | 24      | 36      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


cmps
----

### Syntax
	cmps<.b/.w/.l> argA, argB

### Function
Compare the value specified by argA with the value specified by argB. Treat argA and argB as signed integers. The result is used in the next call to je, jne, jge, jle, jg, or jl.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | 8       | 20      | 8       | 20      | -       | -       |
|sp               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | 8       | 20      | 8       | 20      | -       | -       |
|ss               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | 8       | 20      | 8       | 20      | -       | -       |
|tr               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | 8       | 20      | 8       | 20      | -       | -       |
|areg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | 8       | 20      | 8       | 20      | -       | -       |
|@areg            | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | 16      | 28      | 16      | 28      | -       | -       |
|@areg+           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | 16      | 28      | 16      | 28      | -       | -       |
|@-areg           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | 16      | 28      | 16      | 28      | -       | -       |
|dreg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | 8       | 20      | 8       | 20      | -       | -       |
|sp(ofs)          | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | 12      | 24      | 12      | 24      | -       | -       |
|@sp(ofs)         | 16      | 16      | 16      | 16      | 16      | 24      | 24      | 24      | 16      | 20      | 28      | 20      | 32      | 20      | 32      | -       | -       |
|ival             | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | 12      | 24      | 12      | 24      | -       | -       |
|@ival            | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | 24      | 36      | 24      | 36      | -       | -       |
|label            | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | 12      | 24      | 12      | 24      | -       | -       |
|@label           | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | 24      | 36      | 24      | 36      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


cmp
---

### Syntax
	cmp.f argA, argB

### Function
Compare the value specified by argA with the value specified by argB. Treat argA and argB as floating point numbers. The result is used in the next call to je, jne, jge, jle, jg, or jl.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|ss               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|tr               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|areg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@areg            | -       | -       | -       | -       | -       | 20      | -       | -       | -       | 16      | 24      | -       | 28      | -       | 28      | 12      | 16      |
|@areg+           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@-areg           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|dreg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp(ofs)          | -       | -       | -       | -       | -       | 16      | -       | -       | -       | 12      | 20      | -       | 24      | -       | 24      | 8       | 12      |
|@sp(ofs)         | -       | -       | -       | -       | -       | 24      | -       | -       | -       | 20      | 28      | -       | 32      | -       | 32      | 16      | 20      |
|ival             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@ival            | -       | -       | -       | -       | -       | 28      | -       | -       | -       | 24      | 32      | -       | 36      | -       | 36      | 20      | 24      |
|label            | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@label           | -       | -       | -       | -       | -       | 28      | -       | -       | -       | 24      | 32      | -       | 36      | -       | 36      | 20      | 24      |
|freg             | -       | -       | -       | -       | -       | 12      | -       | -       | -       | 8       | 16      | -       | 20      | -       | 20      | 4       | 8       |
|fval             | -       | -       | -       | -       | -       | 16      | -       | -       | -       | 12      | 20      | -       | 24      | -       | 24      | 8       | 12      |


tst
---

### Syntax
	tst<.b/.w/.l> argA

### Function
Test if value specified by argA is zero. The result is used in the next call to jz or jnz.

### Operand Types and Cycle Counts

argA     | cycles
---------|-------
ip       | 4
sp       | 4
ss       | 4
tr       | 4
areg     | 4
@areg    | 12
@areg+   | 12
@-areg   | 12
dreg     | 4
sp(ofs)  | 8
@sp(ofs) | 16
ival     | 8
@ival    | 20
label    | 8
@label   | 20
freg     | -
fval     | -


tstf
----

### Syntax
	tstf.f argA

### Function
Test if value specified by argA is zero. The result is used in the next call to jz or jnz.

### Operand Types and Cycle Counts

argA     | cycles
---------|-------
ip       | -
sp       | -
ss       | -
tr       | -
areg     | -
@areg    | 12
@areg+   | -
@-areg   | -
dreg     | -
sp(ofs)  | 8
@sp(ofs) | 16
ival     | -
@ival    | 20
label    | -
@label   | 20
freg     | 4
fval     | 8


je
--

### Syntax
	je argA

### Function
Jump to location specified by argA, if in the last compare (cmpu, cmps or cmp), argA was equal to argB.

### Operand Types and Cycle Counts

argA     | cycles
---------|-------
ip       | 6
sp       | 6
ss       | 6
tr       | 6
areg     | 6
@areg    | 14
@areg+   | 14
@-areg   | 14
dreg     | 6
sp(ofs)  | 10
@sp(ofs) | 18
ival     | 10
@ival    | 22
label    | 10
@label   | 22
freg     | -
fval     | -


jne
---

### Syntax
	jne argA

### Function
Jump to location specified by argA, if in the last compare (cmpu, cmps or cmp), argA was not equal to argB.

### Operand Types and Cycle Counts

argA     | cycles
---------|-------
ip       | 6
sp       | 6
ss       | 6
tr       | 6
areg     | 6
@areg    | 14
@areg+   | 14
@-areg   | 14
dreg     | 6
sp(ofs)  | 10
@sp(ofs) | 18
ival     | 10
@ival    | 22
label    | 10
@label   | 22
freg     | -
fval     | -


jge
---

### Syntax
	jge argA

### Function
Jump to location specified by argA, if in the last compare (cmpu, cmps or cmp), argA was greater than or equal to argB.

### Operand Types and Cycle Counts

argA     | cycles
---------|-------
ip       | 6
sp       | 6
ss       | 6
tr       | 6
areg     | 6
@areg    | 14
@areg+   | 14
@-areg   | 14
dreg     | 6
sp(ofs)  | 10
@sp(ofs) | 18
ival     | 10
@ival    | 22
label    | 10
@label   | 22
freg     | -
fval     | -


jle
---

### Syntax
	jle argA

### Function
Jump to location specified by argA, if in the last compare (cmpu, cmps or cmp), argA was less than or equal to argB.

### Operand Types and Cycle Counts

argA     | cycles
---------|-------
ip       | 6
sp       | 6
ss       | 6
tr       | 6
areg     | 6
@areg    | 14
@areg+   | 14
@-areg   | 14
dreg     | 6
sp(ofs)  | 10
@sp(ofs) | 18
ival     | 10
@ival    | 22
label    | 10
@label   | 22
freg     | -
fval     | -


jg
--

### Syntax
	jg argA

### Function
Jump to location specified by argA, if in the last compare (cmpu, cmps or cmp), argA was greater than argB.

### Operand Types and Cycle Counts

argA     | cycles
---------|-------
ip       | 6
sp       | 6
ss       | 6
tr       | 6
areg     | 6
@areg    | 14
@areg+   | 14
@-areg   | 14
dreg     | 6
sp(ofs)  | 10
@sp(ofs) | 18
ival     | 10
@ival    | 22
label    | 10
@label   | 22
freg     | -
fval     | -


jl
--

### Syntax
	jl argA

### Function
Jump to location specified by argA, if in the last compare (cmpu, cmps or cmp), argA was less than argB.

### Operand Types and Cycle Counts

argA     | cycles
---------|-------
ip       | 6
sp       | 6
ss       | 6
tr       | 6
areg     | 6
@areg    | 14
@areg+   | 14
@-areg   | 14
dreg     | 6
sp(ofs)  | 10
@sp(ofs) | 18
ival     | 10
@ival    | 22
label    | 10
@label   | 22
freg     | -
fval     | -


jz
--

### Syntax
	jz argA

### Function
Jump to location specified by argA, if in the last test (tst or btst), the result was zero.

### Operand Types and Cycle Counts

argA     | cycles
---------|-------
ip       | 6
sp       | 6
ss       | 6
tr       | 6
areg     | 6
@areg    | 14
@areg+   | 14
@-areg   | 14
dreg     | 6
sp(ofs)  | 10
@sp(ofs) | 18
ival     | 10
@ival    | 22
label    | 10
@label   | 22
freg     | -
fval     | -


jnz
---

### Syntax
	jnz argA

### Function
Jump to location specified by argA, if in the last test (tst or btst), the result was non-zero

### Operand Types and Cycle Counts

argA     | cycles
---------|-------
ip       | 6
sp       | 6
ss       | 6
tr       | 6
areg     | 6
@areg    | 14
@areg+   | 14
@-areg   | 14
dreg     | 6
sp(ofs)  | 10
@sp(ofs) | 18
ival     | 10
@ival    | 22
label    | 10
@label   | 22
freg     | -
fval     | -


dje
---

### Syntax
	dje argA, argB

### Function
Decrement argB, compare it to zero, and jump to location specified by argA, if argB was equal to zero.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|sp               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|ss               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|tr               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|areg             | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|@areg            | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|@areg+           | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|@-areg           | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|dreg             | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|sp(ofs)          | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@sp(ofs)         | 18      | 18      | 18      | 18      | 18      | 26      | 26      | 26      | 18      | 22      | 30      | -       | 34      | -       | 34      | -       | -       |
|ival             | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@ival            | 22      | 22      | 22      | 22      | 22      | 30      | 30      | 30      | 22      | 26      | 34      | -       | 38      | -       | 38      | -       | -       |
|label            | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@label           | 22      | 22      | 22      | 22      | 22      | 30      | 30      | 30      | 22      | 26      | 34      | -       | 38      | -       | 38      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


djne
----

### Syntax
	djne argA, argB

### Function
Decrement argB, compare it to zero, and jump to location specified by argA, if argB was not equal to zero.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|sp               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|ss               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|tr               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|areg             | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|@areg            | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|@areg+           | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|@-areg           | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|dreg             | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|sp(ofs)          | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@sp(ofs)         | 18      | 18      | 18      | 18      | 18      | 26      | 26      | 26      | 18      | 22      | 30      | -       | 34      | -       | 34      | -       | -       |
|ival             | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@ival            | 22      | 22      | 22      | 22      | 22      | 30      | 30      | 30      | 22      | 26      | 34      | -       | 38      | -       | 38      | -       | -       |
|label            | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@label           | 22      | 22      | 22      | 22      | 22      | 30      | 30      | 30      | 22      | 26      | 34      | -       | 38      | -       | 38      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


djge
----

### Syntax
	djge argA, argB

### Function
Decrement argB, compare it to zero, and jump to location specified by argA, if argB was greater than or equal to zero.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|sp               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|ss               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|tr               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|areg             | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|@areg            | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|@areg+           | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|@-areg           | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|dreg             | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|sp(ofs)          | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@sp(ofs)         | 18      | 18      | 18      | 18      | 18      | 26      | 26      | 26      | 18      | 22      | 30      | -       | 34      | -       | 34      | -       | -       |
|ival             | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@ival            | 22      | 22      | 22      | 22      | 22      | 30      | 30      | 30      | 22      | 26      | 34      | -       | 38      | -       | 38      | -       | -       |
|label            | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@label           | 22      | 22      | 22      | 22      | 22      | 30      | 30      | 30      | 22      | 26      | 34      | -       | 38      | -       | 38      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


djle
----

### Syntax
	djle argA, argB

### Function
Decrement argB, compare it to zero, and jump to location specified by argA, if argB was less than or equal to zero.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|sp               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|ss               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|tr               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|areg             | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|@areg            | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|@areg+           | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|@-areg           | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|dreg             | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|sp(ofs)          | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@sp(ofs)         | 18      | 18      | 18      | 18      | 18      | 26      | 26      | 26      | 18      | 22      | 30      | -       | 34      | -       | 34      | -       | -       |
|ival             | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@ival            | 22      | 22      | 22      | 22      | 22      | 30      | 30      | 30      | 22      | 26      | 34      | -       | 38      | -       | 38      | -       | -       |
|label            | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@label           | 22      | 22      | 22      | 22      | 22      | 30      | 30      | 30      | 22      | 26      | 34      | -       | 38      | -       | 38      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


djg
---

### Syntax
	djg argA, argB

### Function
Decrement argB, compare it to zero, and jump to location specified by argA, if argB was greater than zero.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|sp               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|ss               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|tr               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|areg             | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|@areg            | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|@areg+           | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|@-areg           | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|dreg             | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|sp(ofs)          | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@sp(ofs)         | 18      | 18      | 18      | 18      | 18      | 26      | 26      | 26      | 18      | 22      | 30      | -       | 34      | -       | 34      | -       | -       |
|ival             | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@ival            | 22      | 22      | 22      | 22      | 22      | 30      | 30      | 30      | 22      | 26      | 34      | -       | 38      | -       | 38      | -       | -       |
|label            | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@label           | 22      | 22      | 22      | 22      | 22      | 30      | 30      | 30      | 22      | 26      | 34      | -       | 38      | -       | 38      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


djl
---

### Syntax
	djl argA, argB

### Function
Decrement argB, compare it to zero, and jump to location specified by argA, if argB was less than zero.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|sp               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|ss               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|tr               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|areg             | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|@areg            | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|@areg+           | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|@-areg           | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|dreg             | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|sp(ofs)          | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@sp(ofs)         | 18      | 18      | 18      | 18      | 18      | 26      | 26      | 26      | 18      | 22      | 30      | -       | 34      | -       | 34      | -       | -       |
|ival             | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@ival            | 22      | 22      | 22      | 22      | 22      | 30      | 30      | 30      | 22      | 26      | 34      | -       | 38      | -       | 38      | -       | -       |
|label            | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@label           | 22      | 22      | 22      | 22      | 22      | 30      | 30      | 30      | 22      | 26      | 34      | -       | 38      | -       | 38      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


djz
---

### Syntax
	djz argA, argB

### Function
Decrement argB, compare it to zero, and jump to location specified by argA, if argB was zero.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|sp               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|ss               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|tr               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|areg             | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|@areg            | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|@areg+           | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|@-areg           | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|dreg             | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|sp(ofs)          | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@sp(ofs)         | 18      | 18      | 18      | 18      | 18      | 26      | 26      | 26      | 18      | 22      | 30      | -       | 34      | -       | 34      | -       | -       |
|ival             | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@ival            | 22      | 22      | 22      | 22      | 22      | 30      | 30      | 30      | 22      | 26      | 34      | -       | 38      | -       | 38      | -       | -       |
|label            | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@label           | 22      | 22      | 22      | 22      | 22      | 30      | 30      | 30      | 22      | 26      | 34      | -       | 38      | -       | 38      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


djnz
----

### Syntax
	djnz argA, argB

### Function
Decrement argB, compare it to zero, and jump to location specified by argA, if argB was non-zero

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|sp               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|ss               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|tr               | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|areg             | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|@areg            | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|@areg+           | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|@-areg           | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|dreg             | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|sp(ofs)          | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@sp(ofs)         | 18      | 18      | 18      | 18      | 18      | 26      | 26      | 26      | 18      | 22      | 30      | -       | 34      | -       | 34      | -       | -       |
|ival             | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@ival            | 22      | 22      | 22      | 22      | 22      | 30      | 30      | 30      | 22      | 26      | 34      | -       | 38      | -       | 38      | -       | -       |
|label            | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@label           | 22      | 22      | 22      | 22      | 22      | 30      | 30      | 30      | 22      | 26      | 34      | -       | 38      | -       | 38      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


push
----

### Syntax
	push<.b/.w/.l/.f> argA

### Function
Push the value specified by argA onto the stack.

### Operand Types and Cycle Counts

argA     | cycles
---------|-------
ip       | 6
sp       | 6
ss       | 6
tr       | 6
areg     | 6
@areg    | 14
@areg+   | 14
@-areg   | 14
dreg     | 6
sp(ofs)  | 10
@sp(ofs) | 18
ival     | 10
@ival    | 22
label    | 10
@label   | 22
freg     | 6
fval     | 10


pop
---

### Syntax
	pop<.b/.w/.l/.f> argA

### Function
Pop a value off the stack, and store it at the location specified by argA.

### Operand Types and Cycle Counts

argA     | cycles
---------|-------
ip       | 6
sp       | 6
ss       | 6
tr       | 6
areg     | 6
@areg    | 14
@areg+   | 14
@-areg   | 14
dreg     | 6
sp(ofs)  | 10
@sp(ofs) | 18
ival     | -
@ival    | 22
label    | -
@label   | 22
freg     | 6
fval     | -


and
---

### Syntax
	and<.b/.w/.l> argA, argB

### Function
Perform a bitwise AND on the value specified by argA and the value at the location specified by argB, and store the result at the location specified by argB.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|ss               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|tr               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|areg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|@areg            | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@areg+           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@-areg           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|dreg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp(ofs)          | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@sp(ofs)         | 16      | 16      | 16      | 16      | 16      | 24      | 24      | 24      | 16      | 20      | 28      | -       | 32      | -       | 32      | -       | -       |
|ival             | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@ival            | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|label            | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@label           | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


or
--

### Syntax
	or<.b/.w/.l> argA, argB

### Function
Perform a bitwise OR on the value specified by argA and the value at the location specified by argB, and store the result at the location specified by argB.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|ss               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|tr               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|areg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|@areg            | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@areg+           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@-areg           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|dreg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp(ofs)          | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@sp(ofs)         | 16      | 16      | 16      | 16      | 16      | 24      | 24      | 24      | 16      | 20      | 28      | -       | 32      | -       | 32      | -       | -       |
|ival             | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@ival            | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|label            | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@label           | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


xor
---

### Syntax
	xor<.b/.w/.l> argA, argB

### Function
Perform a bitwise XOR on the value specified by argA and the value at the location specified by argB, and store the result at the location specified by argB.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|ss               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|tr               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|areg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|@areg            | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@areg+           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@-areg           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|dreg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp(ofs)          | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@sp(ofs)         | 16      | 16      | 16      | 16      | 16      | 24      | 24      | 24      | 16      | 20      | 28      | -       | 32      | -       | 32      | -       | -       |
|ival             | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@ival            | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|label            | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@label           | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


not
---

### Syntax
	not<.b/.w/.l> argA

### Function
Perform a bitwise NOT on the value at the location specified by argA.

### Operand Types and Cycle Counts

argA     | cycles
---------|-------
ip       | 4
sp       | 4
ss       | 4
tr       | 4
areg     | 4
@areg    | 12
@areg+   | 12
@-areg   | 12
dreg     | 4
sp(ofs)  | 8
@sp(ofs) | 16
ival     | -
@ival    | 20
label    | -
@label   | 20
freg     | -
fval     | -


bset
----

### Syntax
	bset<.b/.w/.l> argA, argB

### Function
Set the bit at bit index specified by argA, in the value at the location specified by argB. Bit indices start at 0 and increase with significance.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|ss               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|tr               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|areg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|@areg            | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@areg+           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@-areg           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|dreg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp(ofs)          | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@sp(ofs)         | 16      | 16      | 16      | 16      | 16      | 24      | 24      | 24      | 16      | 20      | 28      | -       | 32      | -       | 32      | -       | -       |
|ival             | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@ival            | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|label            | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@label           | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


bclr
----

### Syntax
	bclr<.b/.w/.l> argA, argB

### Function
Clear the bit at bit index specified by argA, in the value at the location specified by argB. Bit indices start at 0 and increase with significance.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|ss               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|tr               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|areg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|@areg            | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@areg+           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@-areg           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|dreg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp(ofs)          | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@sp(ofs)         | 16      | 16      | 16      | 16      | 16      | 24      | 24      | 24      | 16      | 20      | 28      | -       | 32      | -       | 32      | -       | -       |
|ival             | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@ival            | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|label            | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@label           | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


btst
----

### Syntax
	btst<.b/.w/.l> argA, argB

### Function
Test the bit at bit index specified by argA, in the value at the location specified by argB. Bit indices start at 0 and increase with significance. The result is used in the next call to jz or jnz.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 2       | 2       | 2       | 2       | 2       | 10      | 10      | 10      | 2       | 6       | 14      | -       | 18      | -       | 18      | -       | -       |
|sp               | 2       | 2       | 2       | 2       | 2       | 10      | 10      | 10      | 2       | 6       | 14      | -       | 18      | -       | 18      | -       | -       |
|ss               | 2       | 2       | 2       | 2       | 2       | 10      | 10      | 10      | 2       | 6       | 14      | -       | 18      | -       | 18      | -       | -       |
|tr               | 2       | 2       | 2       | 2       | 2       | 10      | 10      | 10      | 2       | 6       | 14      | -       | 18      | -       | 18      | -       | -       |
|areg             | 2       | 2       | 2       | 2       | 2       | 10      | 10      | 10      | 2       | 6       | 14      | -       | 18      | -       | 18      | -       | -       |
|@areg            | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@areg+           | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|@-areg           | 10      | 10      | 10      | 10      | 10      | 18      | 18      | 18      | 10      | 14      | 22      | -       | 26      | -       | 26      | -       | -       |
|dreg             | 2       | 2       | 2       | 2       | 2       | 10      | 10      | 10      | 2       | 6       | 14      | -       | 18      | -       | 18      | -       | -       |
|sp(ofs)          | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|@sp(ofs)         | 14      | 14      | 14      | 14      | 14      | 22      | 22      | 22      | 14      | 18      | 26      | -       | 30      | -       | 30      | -       | -       |
|ival             | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|@ival            | 18      | 18      | 18      | 18      | 18      | 26      | 26      | 26      | 18      | 22      | 30      | -       | 34      | -       | 34      | -       | -       |
|label            | 6       | 6       | 6       | 6       | 6       | 14      | 14      | 14      | 6       | 10      | 18      | -       | 22      | -       | 22      | -       | -       |
|@label           | 18      | 18      | 18      | 18      | 18      | 26      | 26      | 26      | 18      | 22      | 30      | -       | 34      | -       | 34      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


bchg
----

### Syntax
	bchg<.b/.w/.l> argA, argB

### Function
Flip the bit at bit index specified by argA, in the value at the location specified by argB. Bit indices start at 0 and increase with significance.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|ss               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|tr               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|areg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|@areg            | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@areg+           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@-areg           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|dreg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp(ofs)          | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@sp(ofs)         | 16      | 16      | 16      | 16      | 16      | 24      | 24      | 24      | 16      | 20      | 28      | -       | 32      | -       | 32      | -       | -       |
|ival             | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@ival            | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|label            | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@label           | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


shl
---

### Syntax
	shl<.b/.w/.l> argA, argB

### Function
Perform a logical left shift of the value at the location specified by argB. Number of bits to shift is the value specified by argA.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|ss               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|tr               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|areg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|@areg            | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@areg+           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@-areg           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|dreg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp(ofs)          | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@sp(ofs)         | 16      | 16      | 16      | 16      | 16      | 24      | 24      | 24      | 16      | 20      | 28      | -       | 32      | -       | 32      | -       | -       |
|ival             | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@ival            | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|label            | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@label           | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


shr
---

### Syntax
	shr<.b/.w/.l> argA, argB

### Function
Perform a logical right shift of the value at the location specified by argB. Number of bits to shift is the value specified by argA.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|ss               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|tr               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|areg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|@areg            | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@areg+           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@-areg           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|dreg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp(ofs)          | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@sp(ofs)         | 16      | 16      | 16      | 16      | 16      | 24      | 24      | 24      | 16      | 20      | 28      | -       | 32      | -       | 32      | -       | -       |
|ival             | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@ival            | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|label            | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@label           | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


sal
---

### Syntax
	sal<.b/.w/.l> argA, argB

### Function
Arithmetic left shift alias. Equivalent to SHL.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|ss               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|tr               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|areg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|@areg            | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@areg+           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@-areg           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|dreg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp(ofs)          | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@sp(ofs)         | 16      | 16      | 16      | 16      | 16      | 24      | 24      | 24      | 16      | 20      | 28      | -       | 32      | -       | 32      | -       | -       |
|ival             | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@ival            | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|label            | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@label           | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


sar
---

### Syntax
	sar<.b/.w/.l> argA, argB

### Function
Arithmetic right shift of argB by argA (sign-extending).

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|ss               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|tr               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|areg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|@areg            | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@areg+           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@-areg           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|dreg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp(ofs)          | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@sp(ofs)         | 16      | 16      | 16      | 16      | 16      | 24      | 24      | 24      | 16      | 20      | 28      | -       | 32      | -       | 32      | -       | -       |
|ival             | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@ival            | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|label            | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@label           | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


rol
---

### Syntax
	rol<.b/.w/.l> argA, argB

### Function
Perform a bitwise left shift of the value at the location specified by argB. Number of bits to shift is the value specified by argA.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|ss               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|tr               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|areg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|@areg            | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@areg+           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@-areg           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|dreg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp(ofs)          | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@sp(ofs)         | 16      | 16      | 16      | 16      | 16      | 24      | 24      | 24      | 16      | 20      | 28      | -       | 32      | -       | 32      | -       | -       |
|ival             | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@ival            | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|label            | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@label           | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


ror
---

### Syntax
	ror<.b/.w/.l> argA, argB

### Function
Perform a bitwise right shift of the value at the location specified by argB. Number of bits to shift is the value specified by argA.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|ss               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|tr               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|areg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|@areg            | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@areg+           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@-areg           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|dreg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp(ofs)          | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@sp(ofs)         | 16      | 16      | 16      | 16      | 16      | 24      | 24      | 24      | 16      | 20      | 28      | -       | 32      | -       | 32      | -       | -       |
|ival             | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@ival            | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|label            | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@label           | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


roxl
----

### Syntax
	roxl<.b/.w/.l> argA, argB

### Function
Rotate/shift left through TR by argA bits (TR is the N-bit extend register).

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 4       | 4       | 4       | -       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp               | 4       | 4       | 4       | -       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|ss               | 4       | 4       | 4       | -       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|tr               | 4       | 4       | 4       | -       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|areg             | 4       | 4       | 4       | -       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|@areg            | 12      | 12      | 12      | -       | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@areg+           | 12      | 12      | 12      | -       | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@-areg           | 12      | 12      | 12      | -       | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|dreg             | 4       | 4       | 4       | -       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp(ofs)          | 8       | 8       | 8       | -       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@sp(ofs)         | 16      | 16      | 16      | -       | 16      | 24      | 24      | 24      | 16      | 20      | 28      | -       | 32      | -       | 32      | -       | -       |
|ival             | 8       | 8       | 8       | -       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@ival            | 20      | 20      | 20      | -       | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|label            | 8       | 8       | 8       | -       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@label           | 20      | 20      | 20      | -       | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


roxr
----

### Syntax
	roxr<.b/.w/.l> argA, argB

### Function
Rotate/shift right through TR by argA bits (TR is the N-bit extend register).

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 4       | 4       | 4       | -       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp               | 4       | 4       | 4       | -       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|ss               | 4       | 4       | 4       | -       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|tr               | 4       | 4       | 4       | -       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|areg             | 4       | 4       | 4       | -       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|@areg            | 12      | 12      | 12      | -       | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@areg+           | 12      | 12      | 12      | -       | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@-areg           | 12      | 12      | 12      | -       | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|dreg             | 4       | 4       | 4       | -       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp(ofs)          | 8       | 8       | 8       | -       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@sp(ofs)         | 16      | 16      | 16      | -       | 16      | 24      | 24      | 24      | 16      | 20      | 28      | -       | 32      | -       | 32      | -       | -       |
|ival             | 8       | 8       | 8       | -       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@ival            | 20      | 20      | 20      | -       | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|label            | 8       | 8       | 8       | -       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@label           | 20      | 20      | 20      | -       | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


mod
---

### Syntax
	mod<.b/.w/.l> argA, argB

### Function
Perform MOD on argB by argA and store the result at the location specified by argB.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|sp               | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|ss               | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|tr               | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|areg             | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@areg            | 16      | 16      | 16      | 16      | 16      | 24      | 24      | 24      | 16      | 20      | 28      | -       | 32      | -       | 32      | -       | -       |
|@areg+           | 16      | 16      | 16      | 16      | 16      | 24      | 24      | 24      | 16      | 20      | 28      | -       | 32      | -       | 32      | -       | -       |
|@-areg           | 16      | 16      | 16      | 16      | 16      | 24      | 24      | 24      | 16      | 20      | 28      | -       | 32      | -       | 32      | -       | -       |
|dreg             | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|sp(ofs)          | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@sp(ofs)         | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|ival             | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@ival            | 24      | 24      | 24      | 24      | 24      | 32      | 32      | 32      | 24      | 28      | 36      | -       | 40      | -       | 40      | -       | -       |
|label            | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@label           | 24      | 24      | 24      | 24      | 24      | 32      | 32      | 32      | 24      | 28      | 36      | -       | 40      | -       | 40      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


mod
---

### Syntax
	mod.f argA, argB

### Function
Perform MOD on argB by argA and store the result at the location specified by argB.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|ss               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|tr               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|areg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@areg            | -       | -       | -       | -       | -       | 44      | -       | -       | -       | 40      | 48      | -       | 52      | -       | 52      | 36      | -       |
|@areg+           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@-areg           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|dreg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp(ofs)          | -       | -       | -       | -       | -       | 40      | -       | -       | -       | 36      | 44      | -       | 48      | -       | 48      | 32      | -       |
|@sp(ofs)         | -       | -       | -       | -       | -       | 48      | -       | -       | -       | 44      | 52      | -       | 56      | -       | 56      | 40      | -       |
|ival             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@ival            | -       | -       | -       | -       | -       | 52      | -       | -       | -       | 48      | 56      | -       | 60      | -       | 60      | 44      | -       |
|label            | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@label           | -       | -       | -       | -       | -       | 52      | -       | -       | -       | 48      | 56      | -       | 60      | -       | 60      | 44      | -       |
|freg             | -       | -       | -       | -       | -       | 36      | -       | -       | -       | 32      | 40      | -       | 44      | -       | 44      | 28      | -       |
|fval             | -       | -       | -       | -       | -       | 40      | -       | -       | -       | 36      | 44      | -       | 48      | -       | 48      | 32      | -       |


abs
---

### Syntax
	abs<.b/.w/.l> argA, argB

### Function
Perform ABS on argA and store the result at the location specified by argB.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|ss               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|tr               | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|areg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|@areg            | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@areg+           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|@-areg           | 12      | 12      | 12      | 12      | 12      | 20      | 20      | 20      | 12      | 16      | 24      | -       | 28      | -       | 28      | -       | -       |
|dreg             | 4       | 4       | 4       | 4       | 4       | 12      | 12      | 12      | 4       | 8       | 16      | -       | 20      | -       | 20      | -       | -       |
|sp(ofs)          | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@sp(ofs)         | 16      | 16      | 16      | 16      | 16      | 24      | 24      | 24      | 16      | 20      | 28      | -       | 32      | -       | 32      | -       | -       |
|ival             | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@ival            | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|label            | 8       | 8       | 8       | 8       | 8       | 16      | 16      | 16      | 8       | 12      | 20      | -       | 24      | -       | 24      | -       | -       |
|@label           | 20      | 20      | 20      | 20      | 20      | 28      | 28      | 28      | 20      | 24      | 32      | -       | 36      | -       | 36      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


abs
---

### Syntax
	abs.f argA, argB

### Function
Perform ABS on argA and store the result at the location specified by argB.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|ss               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|tr               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|areg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@areg            | -       | -       | -       | -       | -       | 22      | -       | -       | -       | 18      | 26      | -       | 30      | -       | 30      | 14      | -       |
|@areg+           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@-areg           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|dreg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp(ofs)          | -       | -       | -       | -       | -       | 18      | -       | -       | -       | 14      | 22      | -       | 26      | -       | 26      | 10      | -       |
|@sp(ofs)         | -       | -       | -       | -       | -       | 26      | -       | -       | -       | 22      | 30      | -       | 34      | -       | 34      | 18      | -       |
|ival             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@ival            | -       | -       | -       | -       | -       | 30      | -       | -       | -       | 26      | 34      | -       | 38      | -       | 38      | 22      | -       |
|label            | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@label           | -       | -       | -       | -       | -       | 30      | -       | -       | -       | 26      | 34      | -       | 38      | -       | 38      | 22      | -       |
|freg             | -       | -       | -       | -       | -       | 14      | -       | -       | -       | 10      | 18      | -       | 22      | -       | 22      | 6       | -       |
|fval             | -       | -       | -       | -       | -       | 18      | -       | -       | -       | 14      | 22      | -       | 26      | -       | 26      | 10      | -       |


pow
---

### Syntax
	pow<.b/.w/.l> argA, argB

### Function
Perform POW on argB by argA and store the result at the location specified by argB.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | 24      | 24      | 24      | 24      | 24      | 32      | 32      | 32      | 24      | 28      | 36      | -       | 40      | -       | 40      | -       | -       |
|sp               | 24      | 24      | 24      | 24      | 24      | 32      | 32      | 32      | 24      | 28      | 36      | -       | 40      | -       | 40      | -       | -       |
|ss               | 24      | 24      | 24      | 24      | 24      | 32      | 32      | 32      | 24      | 28      | 36      | -       | 40      | -       | 40      | -       | -       |
|tr               | 24      | 24      | 24      | 24      | 24      | 32      | 32      | 32      | 24      | 28      | 36      | -       | 40      | -       | 40      | -       | -       |
|areg             | 24      | 24      | 24      | 24      | 24      | 32      | 32      | 32      | 24      | 28      | 36      | -       | 40      | -       | 40      | -       | -       |
|@areg            | 32      | 32      | 32      | 32      | 32      | 40      | 40      | 40      | 32      | 36      | 44      | -       | 48      | -       | 48      | -       | -       |
|@areg+           | 32      | 32      | 32      | 32      | 32      | 40      | 40      | 40      | 32      | 36      | 44      | -       | 48      | -       | 48      | -       | -       |
|@-areg           | 32      | 32      | 32      | 32      | 32      | 40      | 40      | 40      | 32      | 36      | 44      | -       | 48      | -       | 48      | -       | -       |
|dreg             | 24      | 24      | 24      | 24      | 24      | 32      | 32      | 32      | 24      | 28      | 36      | -       | 40      | -       | 40      | -       | -       |
|sp(ofs)          | 28      | 28      | 28      | 28      | 28      | 36      | 36      | 36      | 28      | 32      | 40      | -       | 44      | -       | 44      | -       | -       |
|@sp(ofs)         | 36      | 36      | 36      | 36      | 36      | 44      | 44      | 44      | 36      | 40      | 48      | -       | 52      | -       | 52      | -       | -       |
|ival             | 28      | 28      | 28      | 28      | 28      | 36      | 36      | 36      | 28      | 32      | 40      | -       | 44      | -       | 44      | -       | -       |
|@ival            | 40      | 40      | 40      | 40      | 40      | 48      | 48      | 48      | 40      | 44      | 52      | -       | 56      | -       | 56      | -       | -       |
|label            | 28      | 28      | 28      | 28      | 28      | 36      | 36      | 36      | 28      | 32      | 40      | -       | 44      | -       | 44      | -       | -       |
|@label           | 40      | 40      | 40      | 40      | 40      | 48      | 48      | 48      | 40      | 44      | 52      | -       | 56      | -       | 56      | -       | -       |
|freg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|fval             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |


pow
---

### Syntax
	pow.f argA, argB

### Function
Perform POW on argB by argA and store the result at the location specified by argB.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|ss               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|tr               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|areg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@areg            | -       | -       | -       | -       | -       | 144     | -       | -       | -       | 140     | 148     | -       | 152     | -       | 152     | 136     | -       |
|@areg+           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@-areg           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|dreg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp(ofs)          | -       | -       | -       | -       | -       | 140     | -       | -       | -       | 136     | 144     | -       | 148     | -       | 148     | 132     | -       |
|@sp(ofs)         | -       | -       | -       | -       | -       | 148     | -       | -       | -       | 144     | 152     | -       | 156     | -       | 156     | 140     | -       |
|ival             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@ival            | -       | -       | -       | -       | -       | 152     | -       | -       | -       | 148     | 156     | -       | 160     | -       | 160     | 144     | -       |
|label            | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@label           | -       | -       | -       | -       | -       | 152     | -       | -       | -       | 148     | 156     | -       | 160     | -       | 160     | 144     | -       |
|freg             | -       | -       | -       | -       | -       | 136     | -       | -       | -       | 132     | 140     | -       | 144     | -       | 144     | 128     | -       |
|fval             | -       | -       | -       | -       | -       | 140     | -       | -       | -       | 136     | 144     | -       | 148     | -       | 148     | 132     | -       |


sin
---

### Syntax
	sin.f argA, argB

### Function
Calculate SIN of the value specified by argA, and store the result at the location specified by argB.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|ss               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|tr               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|areg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@areg            | -       | -       | -       | -       | -       | 72      | -       | -       | -       | 68      | 76      | -       | 80      | -       | 80      | 64      | -       |
|@areg+           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@-areg           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|dreg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp(ofs)          | -       | -       | -       | -       | -       | 68      | -       | -       | -       | 64      | 72      | -       | 76      | -       | 76      | 60      | -       |
|@sp(ofs)         | -       | -       | -       | -       | -       | 76      | -       | -       | -       | 72      | 80      | -       | 84      | -       | 84      | 68      | -       |
|ival             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@ival            | -       | -       | -       | -       | -       | 80      | -       | -       | -       | 76      | 84      | -       | 88      | -       | 88      | 72      | -       |
|label            | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@label           | -       | -       | -       | -       | -       | 80      | -       | -       | -       | 76      | 84      | -       | 88      | -       | 88      | 72      | -       |
|freg             | -       | -       | -       | -       | -       | 64      | -       | -       | -       | 60      | 68      | -       | 72      | -       | 72      | 56      | -       |
|fval             | -       | -       | -       | -       | -       | 68      | -       | -       | -       | 64      | 72      | -       | 76      | -       | 76      | 60      | -       |


cos
---

### Syntax
	cos.f argA, argB

### Function
Calculate COS of the value specified by argA, and store the result at the location specified by argB.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|ss               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|tr               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|areg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@areg            | -       | -       | -       | -       | -       | 72      | -       | -       | -       | 68      | 76      | -       | 80      | -       | 80      | 64      | -       |
|@areg+           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@-areg           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|dreg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp(ofs)          | -       | -       | -       | -       | -       | 68      | -       | -       | -       | 64      | 72      | -       | 76      | -       | 76      | 60      | -       |
|@sp(ofs)         | -       | -       | -       | -       | -       | 76      | -       | -       | -       | 72      | 80      | -       | 84      | -       | 84      | 68      | -       |
|ival             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@ival            | -       | -       | -       | -       | -       | 80      | -       | -       | -       | 76      | 84      | -       | 88      | -       | 88      | 72      | -       |
|label            | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@label           | -       | -       | -       | -       | -       | 80      | -       | -       | -       | 76      | 84      | -       | 88      | -       | 88      | 72      | -       |
|freg             | -       | -       | -       | -       | -       | 64      | -       | -       | -       | 60      | 68      | -       | 72      | -       | 72      | 56      | -       |
|fval             | -       | -       | -       | -       | -       | 68      | -       | -       | -       | 64      | 72      | -       | 76      | -       | 76      | 60      | -       |


tan
---

### Syntax
	tan.f argA, argB

### Function
Calculate TAN of the value specified by argA, and store the result at the location specified by argB.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|ss               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|tr               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|areg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@areg            | -       | -       | -       | -       | -       | 82      | -       | -       | -       | 78      | 86      | -       | 90      | -       | 90      | 74      | -       |
|@areg+           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@-areg           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|dreg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp(ofs)          | -       | -       | -       | -       | -       | 78      | -       | -       | -       | 74      | 82      | -       | 86      | -       | 86      | 70      | -       |
|@sp(ofs)         | -       | -       | -       | -       | -       | 86      | -       | -       | -       | 82      | 90      | -       | 94      | -       | 94      | 78      | -       |
|ival             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@ival            | -       | -       | -       | -       | -       | 90      | -       | -       | -       | 86      | 94      | -       | 98      | -       | 98      | 82      | -       |
|label            | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@label           | -       | -       | -       | -       | -       | 90      | -       | -       | -       | 86      | 94      | -       | 98      | -       | 98      | 82      | -       |
|freg             | -       | -       | -       | -       | -       | 74      | -       | -       | -       | 70      | 78      | -       | 82      | -       | 82      | 66      | -       |
|fval             | -       | -       | -       | -       | -       | 78      | -       | -       | -       | 74      | 82      | -       | 86      | -       | 86      | 70      | -       |


asin
----

### Syntax
	asin.f argA, argB

### Function
Calculate ASIN of the value specified by argA, and store the result at the location specified by argB.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|ss               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|tr               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|areg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@areg            | -       | -       | -       | -       | -       | 104     | -       | -       | -       | 100     | 108     | -       | 112     | -       | 112     | 96      | -       |
|@areg+           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@-areg           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|dreg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp(ofs)          | -       | -       | -       | -       | -       | 100     | -       | -       | -       | 96      | 104     | -       | 108     | -       | 108     | 92      | -       |
|@sp(ofs)         | -       | -       | -       | -       | -       | 108     | -       | -       | -       | 104     | 112     | -       | 116     | -       | 116     | 100     | -       |
|ival             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@ival            | -       | -       | -       | -       | -       | 112     | -       | -       | -       | 108     | 116     | -       | 120     | -       | 120     | 104     | -       |
|label            | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@label           | -       | -       | -       | -       | -       | 112     | -       | -       | -       | 108     | 116     | -       | 120     | -       | 120     | 104     | -       |
|freg             | -       | -       | -       | -       | -       | 96      | -       | -       | -       | 92      | 100     | -       | 104     | -       | 104     | 88      | -       |
|fval             | -       | -       | -       | -       | -       | 100     | -       | -       | -       | 96      | 104     | -       | 108     | -       | 108     | 92      | -       |


acos
----

### Syntax
	acos.f argA, argB

### Function
Calculate ACOS of the value specified by argA, and store the result at the location specified by argB.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|ss               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|tr               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|areg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@areg            | -       | -       | -       | -       | -       | 104     | -       | -       | -       | 100     | 108     | -       | 112     | -       | 112     | 96      | -       |
|@areg+           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@-areg           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|dreg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp(ofs)          | -       | -       | -       | -       | -       | 100     | -       | -       | -       | 96      | 104     | -       | 108     | -       | 108     | 92      | -       |
|@sp(ofs)         | -       | -       | -       | -       | -       | 108     | -       | -       | -       | 104     | 112     | -       | 116     | -       | 116     | 100     | -       |
|ival             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@ival            | -       | -       | -       | -       | -       | 112     | -       | -       | -       | 108     | 116     | -       | 120     | -       | 120     | 104     | -       |
|label            | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@label           | -       | -       | -       | -       | -       | 112     | -       | -       | -       | 108     | 116     | -       | 120     | -       | 120     | 104     | -       |
|freg             | -       | -       | -       | -       | -       | 96      | -       | -       | -       | 92      | 100     | -       | 104     | -       | 104     | 88      | -       |
|fval             | -       | -       | -       | -       | -       | 100     | -       | -       | -       | 96      | 104     | -       | 108     | -       | 108     | 92      | -       |


atan
----

### Syntax
	atan.f argA, argB

### Function
Calculate ATAN of the value specified by argA, and store the result at the location specified by argB.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|ss               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|tr               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|areg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@areg            | -       | -       | -       | -       | -       | 72      | -       | -       | -       | 68      | 76      | -       | 80      | -       | 80      | 64      | -       |
|@areg+           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@-areg           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|dreg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp(ofs)          | -       | -       | -       | -       | -       | 68      | -       | -       | -       | 64      | 72      | -       | 76      | -       | 76      | 60      | -       |
|@sp(ofs)         | -       | -       | -       | -       | -       | 76      | -       | -       | -       | 72      | 80      | -       | 84      | -       | 84      | 68      | -       |
|ival             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@ival            | -       | -       | -       | -       | -       | 80      | -       | -       | -       | 76      | 84      | -       | 88      | -       | 88      | 72      | -       |
|label            | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@label           | -       | -       | -       | -       | -       | 80      | -       | -       | -       | 76      | 84      | -       | 88      | -       | 88      | 72      | -       |
|freg             | -       | -       | -       | -       | -       | 64      | -       | -       | -       | 60      | 68      | -       | 72      | -       | 72      | 56      | -       |
|fval             | -       | -       | -       | -       | -       | 68      | -       | -       | -       | 64      | 72      | -       | 76      | -       | 76      | 60      | -       |


exp
---

### Syntax
	exp.f argA, argB

### Function
Calculate EXP of the value specified by argA, and store the result at the location specified by argB.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|ss               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|tr               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|areg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@areg            | -       | -       | -       | -       | -       | 84      | -       | -       | -       | 80      | 88      | -       | 92      | -       | 92      | 76      | -       |
|@areg+           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@-areg           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|dreg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp(ofs)          | -       | -       | -       | -       | -       | 80      | -       | -       | -       | 76      | 84      | -       | 88      | -       | 88      | 72      | -       |
|@sp(ofs)         | -       | -       | -       | -       | -       | 88      | -       | -       | -       | 84      | 92      | -       | 96      | -       | 96      | 80      | -       |
|ival             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@ival            | -       | -       | -       | -       | -       | 92      | -       | -       | -       | 88      | 96      | -       | 100     | -       | 100     | 84      | -       |
|label            | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@label           | -       | -       | -       | -       | -       | 92      | -       | -       | -       | 88      | 96      | -       | 100     | -       | 100     | 84      | -       |
|freg             | -       | -       | -       | -       | -       | 76      | -       | -       | -       | 72      | 80      | -       | 84      | -       | 84      | 68      | -       |
|fval             | -       | -       | -       | -       | -       | 80      | -       | -       | -       | 76      | 84      | -       | 88      | -       | 88      | 72      | -       |


log
---

### Syntax
	log.f argA, argB

### Function
Calculate LOG of the value specified by argA, and store the result at the location specified by argB.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|ss               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|tr               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|areg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@areg            | -       | -       | -       | -       | -       | 88      | -       | -       | -       | 84      | 92      | -       | 96      | -       | 96      | 80      | -       |
|@areg+           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@-areg           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|dreg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp(ofs)          | -       | -       | -       | -       | -       | 84      | -       | -       | -       | 80      | 88      | -       | 92      | -       | 92      | 76      | -       |
|@sp(ofs)         | -       | -       | -       | -       | -       | 92      | -       | -       | -       | 88      | 96      | -       | 100     | -       | 100     | 84      | -       |
|ival             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@ival            | -       | -       | -       | -       | -       | 96      | -       | -       | -       | 92      | 100     | -       | 104     | -       | 104     | 88      | -       |
|label            | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@label           | -       | -       | -       | -       | -       | 96      | -       | -       | -       | 92      | 100     | -       | 104     | -       | 104     | 88      | -       |
|freg             | -       | -       | -       | -       | -       | 80      | -       | -       | -       | 76      | 84      | -       | 88      | -       | 88      | 72      | -       |
|fval             | -       | -       | -       | -       | -       | 84      | -       | -       | -       | 80      | 88      | -       | 92      | -       | 92      | 76      | -       |


sqrt
----

### Syntax
	sqrt.f argA, argB

### Function
Calculate SQRT of the value specified by argA, and store the result at the location specified by argB.

### Operand Types and Cycle Counts

|**argA**/**argB**| ip      | sp      | ss      | tr      | areg    | @areg   | @areg+  | @-areg  | dreg    | sp(ofs) | @sp(ofs)| ival    | @ival   | label   | @label  | freg    | fval    |
|-----------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|ip               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|ss               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|tr               | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|areg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@areg            | -       | -       | -       | -       | -       | 40      | -       | -       | -       | 36      | 44      | -       | 48      | -       | 48      | 32      | -       |
|@areg+           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@-areg           | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|dreg             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|sp(ofs)          | -       | -       | -       | -       | -       | 36      | -       | -       | -       | 32      | 40      | -       | 44      | -       | 44      | 28      | -       |
|@sp(ofs)         | -       | -       | -       | -       | -       | 44      | -       | -       | -       | 40      | 48      | -       | 52      | -       | 52      | 36      | -       |
|ival             | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@ival            | -       | -       | -       | -       | -       | 48      | -       | -       | -       | 44      | 52      | -       | 56      | -       | 56      | 40      | -       |
|label            | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       | -       |
|@label           | -       | -       | -       | -       | -       | 48      | -       | -       | -       | 44      | 52      | -       | 56      | -       | 56      | 40      | -       |
|freg             | -       | -       | -       | -       | -       | 32      | -       | -       | -       | 28      | 36      | -       | 40      | -       | 40      | 24      | -       |
|fval             | -       | -       | -       | -       | -       | 36      | -       | -       | -       | 32      | 40      | -       | 44      | -       | 44      | 28      | -       |

