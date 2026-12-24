# CS:APP Bomb Lab: รายงานการวิเคราะห์

ไฟล์ที่ใช้: `bomb` (x86-64 ELF, not stripped, มี debug info) วิเคราะห์ด้วย `objdump -d bomb`, `gdb ./bomb` และ `x/s`, `x/gx`, `x/dw`

เฉลยทั้งหมด (บันทึกในไฟล์ `psol.txt` รันด้วย `./bomb psol.txt`):

```
Border relations with Canada have never been better.
1 2 4 8 16 32
0 207
7 0 DrEvil
ionefg
4 3 2 1 6 5
22
```

ผลทดสอบ: `./bomb psol.txt` แสดง `Congratulations! You've defused the bomb!` (ผ่านทั้ง 6 phase และ secret phase)

---

## Phase 1: เปรียบเทียบสตริง

**Assembly**
```
mov  $0x402400,%esi          # arg2 = address ของสตริงเป้าหมาย
call strings_not_equal       # arg1 (%rdi) = input ของเรา
test %eax,%eax ; je ...      # ต้อง return 0 (เท่ากัน) ไม่งั้น explode_bomb
```
**แนวคิด:** `strings_not_equal(input, 0x402400)` ต้องคืนค่า 0 ดังนั้นอินพุตต้องเท่ากับสตริงที่ 0x402400

**GDB**
```
(gdb) x/s 0x402400
0x402400: "Border relations with Canada have never been better."
```
**คำตอบ:** `Border relations with Canada have never been better.`

---

## Phase 2: ลำดับเลขคูณสอง

**Assembly:** `read_six_numbers` เรียก `sscanf` ด้วย format ที่ 0x4025c3 แล้วเก็บเลข 6 ตัวไว้ที่ `(%rsp)`
```
cmpl $0x1,(%rsp)             # a[0] ต้องเป็น 1
...loop (rbx = &a[1] .. rbp = &a[6]):
mov  -0x4(%rbx),%eax ; add %eax,%eax   # eax = 2 * a[i-1]
cmp  %eax,(%rbx) ; je ...              # a[i] ต้องเท่ากับ 2 * a[i-1]
```
**GDB:** `x/s 0x4025c3` ได้ `"%d %d %d %d %d %d"` (ต้องกรอกเลข 6 ตัวคั่นด้วยช่องว่าง)

**แนวคิด:** a[0] = 1 และ a[i] = 2·a[i-1] ได้ 1, 2, 4, 8, 16, 32
**คำตอบ:** `1 2 4 8 16 32`

---

## Phase 3: switch / jump table

**Assembly**
```
mov  $0x4025cf,%esi ; call sscanf     # format "%d %d" -> a ที่ 0x8(%rsp), b ที่ 0xc(%rsp)
cmpl $0x7,0x8(%rsp) ; ja explode      # a ต้อง <= 7 (unsigned)
jmp  *0x402470(,%rax,8)               # กระโดดตาม jump table
...แต่ละ case: mov $const,%eax
cmp  0xc(%rsp),%eax ; je ok           # b ต้องเท่ากับค่าของ case นั้น
```
**GDB**
```
(gdb) x/s 0x4025cf
0x4025cf: "%d %d"
(gdb) x/8gx 0x402470
0x402470: 0x400f7c 0x400fb9
0x402480: 0x400f83 0x400f8a
0x402490: 0x400f91 0x400f98
0x4024a0: 0x400f9f 0x400fa6
```
จับคู่แต่ละ address กับคำสั่ง `mov` ที่ปลายทาง:

| a | address | ค่า b |
|---|---|---|
| 0 | 0x400f7c | 0xcf = 207 |
| 1 | 0x400fb9 | 0x137 = 311 |
| 2 | 0x400f83 | 0x2c3 = 707 |
| 3 | 0x400f8a | 0x100 = 256 |
| 4 | 0x400f91 | 0x185 = 389 |
| 5 | 0x400f98 | 0xce = 206 |
| 6 | 0x400f9f | 0x2aa = 682 |
| 7 | 0x400fa6 | 0x147 = 327 |

**คำตอบ:** คู่ใดก็ได้ในตาราง เช่น `0 207` (phase นี้มี 8 คำตอบที่ถูกต้อง)

---

## Phase 4: recursion (func4) + ทางเข้า Secret Phase

**Assembly:** `phase_4` อ่าน `"%d %d"` (a, b) ต้องมี `a <= 14` แล้วเรียก `func4(a, 0, 14)` โดยต้องคืน 0 และ `b == 0`

`func4(x, lo, hi)` เป็น binary search: `mid = lo + (hi-lo)/2`
- `mid > x` → `2 * func4(x, lo, mid-1)`
- `mid < x` → `2 * func4(x, mid+1, hi) + 1`
- `mid == x` → 0

**แนวคิด:** ผลเป็น 0 ได้เมื่อทุกการเรียกซ้ำเลือกทางซ้าย (ได้ค่า ×2 ของ 0) จน mid == x พอดี จำลองฟังก์ชันด้วย Python สำหรับ x = 0..14 ได้ x ที่ให้ผลเป็น 0 คือ **0, 1, 3, 7** (mid ลำดับแรกคือ 7, 3, 1, 0)

**คำตอบ:** `7 0` (หรือ `0 0`, `1 0`, `3 0`)

**Secret phase:** `phase_defused` (เรียกหลังผ่านครบ 6 phase) เอาอินพุตบรรทัดของ phase 4 มา `sscanf` ด้วย format ที่ 0x402619 และเทียบสตริงที่ 0x402622
```
(gdb) x/s 0x402619
0x402619: "%d %d %s"
(gdb) x/s 0x402622
0x402622: "DrEvil"
```
ดังนั้นพิมพ์บรรทัด phase 4 เป็น `7 0 DrEvil` จึงจะเข้า secret phase

---

## Phase 5: lookup table

**Assembly**
```
call string_length ; cmp $0x6   # ความยาวต้อง = 6
loop i = 0..5:
  movzbl (%rbx,%rax,1),%ecx      # ch = input[i]
  and    $0xf,%edx               # index = ch & 0xf  (ใช้เฉพาะ 4 บิตล่าง)
  movzbl 0x4024b0(%rdx),%edx     # out[i] = table[index]
...เทียบ out กับสตริงที่ 0x40245e
```
**GDB**
```
(gdb) x/s 0x4024b0
"maduiersnfotvbyl..."        # table 16 ตัว (index 0-15)
(gdb) x/s 0x40245e
"flyers"
```
**แนวคิด:** หา index ของแต่ละตัวอักษรของ `flyers` ใน `maduiersnfotvbyl`:

| ตัวอักษร | f | l | y | e | r | s |
|---|---|---|---|---|---|---|
| index (hex) | 9 | 15 (0xf) | 14 (0xe) | 5 | 6 | 7 |

ต้องหาอักขระที่ 4 บิตล่างเท่ากับค่าเหล่านี้ เช่น `i`(0x69) `o`(0x6f) `n`(0x6e) `e`(0x65) `f`(0x66) `g`(0x67)
**คำตอบ:** `ionefg` (ตัวอื่นที่ใช้ได้ เช่น `9?>567`)

---

## Phase 6: linked list เรียงลำดับ

**Assembly (สรุปเป็นช่วง)**
1. อ่านเลข 6 ตัว ต้องอยู่ในช่วง 1-6 และไม่ซ้ำกัน (loop ซ้อนเทียบทีละคู่)
2. ทุกตัวถูกแปลงเป็น `7 - n`
3. ใช้ค่าแต่ละตัวเดินตาม `next` pointer (`mov 0x8(%rdx),%rdx`) จากโหนดแรกที่ 0x6032d0 เพื่อหาโหนดลำดับที่ n แล้วเก็บ pointer ลง array ที่ `0x20(%rsp)`
4. ต่อโหนดใหม่ตามลำดับนั้น แล้วเช็คว่าค่า `(%rbx) >= (next)` ทุกคู่ (เรียงจากมากไปน้อย)

**GDB**
```
(gdb) x/12dw 0x6032d0
0x6032d0 <node1>: 332  1  ...
0x6032e0 <node2>: 168  2  ...
0x6032f0 <node3>: 924  3  ...
```
(โหนดที่ 4-6 อ่านด้วย `x/dw` ต่อไป: node4 = 0x2b3 = 691, node5 = 0x1dd = 477, node6 = 0x1bb = 443)

| โหนด | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| ค่า | 332 | 168 | 924 | 691 | 477 | 443 |

**แนวคิด:** ต้องเรียงจากมากไปน้อย: 924(3), 691(4), 477(5), 443(6), 332(1), 168(2) ได้ลำดับโหนด `3 4 5 6 1 2` แต่โปรแกรมทำ `7 - n` ก่อน จึงต้องกรอก `7 - n` ของแต่ละตัว: 4 3 2 1 6 5
**คำตอบ:** `4 3 2 1 6 5`

---

## Secret Phase: binary search tree

**Assembly:** `secret_phase` อ่านเลขด้วย `strtol` ต้องอยู่ในช่วง 1-1001 แล้วเรียก `fun7(0x6030f0, n)` ต้องคืน 2
`fun7(node, x)` ค้นใน BST: `node == NULL` → -1; `node.val > x` → `2*fun7(left)`; `node.val == x` → 0; `node.val < x` → `2*fun7(right)+1`

**GDB:** `x/3gx 0x6030f0` ได้ `0x24 (=36)`, left = `0x603110`, right = `0x603130` อ่านโหนดลูกไปเรื่อย ๆ ได้ต้นไม้:
```
36
├─ 8
│   ├─ 6  (1, 7)
│   └─ 22 (20, 35)
└─ 50
    ├─ 45  (40, 47)
    └─ 107 (99, 1001)
```
**แนวคิด:** ผลลัพธ์เป็นการเก็บ "เส้นทาง" ไว้ในบิต: ไปซ้าย = ×2 (บิต 0), ไปขวา = ×2+1 (บิต 1) เจอค่าเป้าหมาย = 0 ดังนั้นผล 2 (binary `10`) หมายถึงเดินซ้ายจาก root แล้วขวา แล้วหยุดที่ค่าเป้าหมาย
- x = 22: 36 > 22 → ซ้ายไป 8; 8 < 22 → ขวาไป 22; เจอ (0) → fun7(8) = 2·0+1 = 1 → fun7(36) = 2·1 = **2**
- x = 20: ไป 36 → 8 → 22 เหมือนเดิม แต่ 22 > 20 จึงซ้ายไป 20 เจอ (0) → fun7(22) = 0 → fun7(8) = 1 → fun7(36) = **2**

จำลองกับต้นไม้จริงด้วย Python ยืนยันว่า x ที่ให้ `fun7 == 2` มีเพียง **20 และ 22**
**คำตอบ:** `22` (หรือ `20`)

---

## ภาคผนวก: บันทึกการรัน GDB จริง

รันด้วย `gdb ./bomb` (ต้องอยู่ในโฟลเดอร์ที่มีไฟล์ `bomb`) และใช้ไฟล์ `psol.txt` เป็นอินพุต

**1. ตั้ง breakpoint กันระเบิด และ disassemble**
```
(gdb) break explode_bomb
Breakpoint 1 at 0x40143a
(gdb) break phase_1
Breakpoint 2 at 0x400ee0
(gdb) disassemble phase_1
   0x0000000000400ee0 <+0>:   sub    $0x8,%rsp
   0x0000000000400ee4 <+4>:   mov    $0x402400,%esi
   0x0000000000400ee9 <+9>:   call   0x401338 <strings_not_equal>
   0x0000000000400eee <+14>:  test   %eax,%eax
   0x0000000000400ef0 <+16>:  je     0x400ef7 <phase_1+23>
   0x0000000000400ef2 <+18>:  call   0x40143a <explode_bomb>
   0x0000000000400ef7 <+23>:  add    $0x8,%rsp
   0x0000000000400efb <+27>:  ret
```
**วิเคราะห์:** `%esi` (อาร์กิวเมนต์ที่ 2) ถูกตั้งเป็น 0x402400 ก่อนเรียก `strings_not_equal` ถ้าผลไม่เป็น 0 จะกระโดดไปเรียก `explode_bomb`

**2. หยุดที่ phase_1 แล้วดูอินพุตกับสตริงเป้าหมาย**
```
(gdb) run psol.txt
Breakpoint 2, 0x0000000000400ee0 in phase_1 ()
(gdb) x/s $rdi
0x603780 <input_strings>:  "Border relations with Canada have never been better."
(gdb) x/s 0x402400
0x402400:  "Border relations with Canada have never been better."
(gdb) info registers rdi rsi
rdi            0x603780            6305664
rsi            0x603780            6305664
```
**วิเคราะห์:** `%rdi` ชี้ไปที่อินพุตของเรา (`input_strings`) สตริงทั้งสองเหมือนกัน จึงผ่านด่านนี้ (ตรงนี้ `rsi` ยังเป็นค่าเดิม เพราะเรายังไม่ได้รันคำสั่ง `mov $0x402400,%esi`)

**3. หยุดที่ phase_5 ดูอินพุต**
```
(gdb) x/s $rdi
0x6038c0 <input_strings+320>:  "ionefg"
```
อินพุตของ phase 5 ถูกเก็บที่ offset +320 = 5 บรรทัด × 64 ไบต์ จึงเป็นบรรทัดที่ 5

**4. ทดสอบว่า breakpoint กันระเบิดได้จริง (ป้อนคำตอบผิด)**
```
(gdb) run bad.txt          # bad.txt มีข้อความ "wrong answer"
Breakpoint 1, 0x000000000040143a in explode_bomb ()
(gdb) bt
#0  0x000000000040143a in explode_bomb ()
#1  0x0000000000400ef7 in phase_1 ()
#2  0x0000000000400e3f in main () at bomb.c:74
```
**วิเคราะห์:** โปรแกรมหยุดก่อนระเบิด `bt` บอกว่าถูกเรียกจาก `phase_1` ที่ `main` บรรทัด 74 ของ `bomb.c`

**5. ผลทดสอบสุดท้าย (โปรแกรมผ่านครบเมื่อรันในจอ GDB)**
```
Phase 1 defused. How about the next one?
That's number 2.  Keep going!
Halfway there!
So you got that one.  Try this one.
Good work!  On to the next...
Curses, you've found the secret phase!
Wow! You've defused the secret stage!
Congratulations! You've defused the bomb!
```
