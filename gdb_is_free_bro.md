# gdb is free bro !!

do you know how to use gdb ?

**Author: devobass, vtnam**

## reckon
như cũ nhen, 

```bash
$ file main
main: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=56e76a84994cad2a2e453bf929dd453603ab5a3d, for GNU/Linux 3.2.0, with debug_info, not stripped
```
dựa vô hint của đề thì mình sẽ tiếp cận bài nì với **gdb** , để ý thông tin file có `pie` nên nhớ nó sẽ bị dời địa chỉ khi chạy, lát đặt breakpoint phải để ý :D

chạy thử, chương trình hỏi `Your flag is:`, nhập bậy thì in `WRONG!` rồi hỏi lại.

## static analysis

nhìn sơ qua thì, luồng chính cũng đơn giản thui:

1. `main` đọc chuỗi bằng `scanf`, rồi gọi `compare(FLAG_ARR, input)`. trả về 0 thì in **"Correct!"**, còn không thì **"WRONG!"** và hỏi lại.
2. `compare` kiểm tra `strlen(input) == 0x33` (51 kí tự) trước, sai độ dài là thoát luôn.
3. qua được rồi thì chạy vòng lặp: với mỗi vị trí `i` gọi `decrypt_at_offset(FLAG_ARR, i)` để ra **kí tự đúng** thứ `i`, đem so với `input[i]`.

`decrypt_at_offset(FLAG_ARR, i)` không "beginner friendly" lắm.. nên mình bỏ qua và ngó sang gdb thử. 

chúng ta có hàm `compare`, lệnh so sánh nằm ở `compare+0x5d`:

```
cmp    eax, ecx
```
ngay trước lệnh này thì `eax` là kí tự **đúng** (kết quả của `decrypt_at_offset`), còn `ecx` là kí tự mình nhập. vậy thì chỉ cần dừng đúng chỗ đó rồi đọc `eax` là xong, khỏi cần hiểu `decrypt_at_offset` làm gì.

## my solution

đầu tiên tạo input dài đúng 51 kí tự (kí tự gì cũng được, miễn đúng độ dài để qua được bước check `strlen`):

```bash
python3 -c "print('A'*51)" > input.txt
```

rồi viết script gdb `solve.gdb`:

```
set pagination off
break *compare+0x5d
commands
silent
printf "%c", $eax
set $ecx = $eax
continue
end
run < input.txt
```

chạy script:

```bash
$ gdb -batch -nx -x solve.gdb ./main
...
W1{gdb_1s_fr33_br0_n3v3r_r3ly_0n_ps3ud0c0d3_ahrial}Your flag is: Correct!
[Inferior 1 (process 754) exited normally]
```

chương trình tự in `Correct!` ở cuối, vậy là flag chuẩn rồi nè. thử nhập lại ngoài gdb cũng ra `Correct!` luôn.

flag: **W1{gdb_1s_fr33_br0_n3v3r_r3ly_0n_ps3ud0c0d3_ahrial}** 

### takeaway

bài đầu tiên dùng gdb (GDB Baby Step không tínhh), mình đã học được nhiều lắm (ˊᗜˋ)
