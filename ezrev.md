# EzRev 

Download the challenge at /chall and submit your answer at /submit. A tick is 30 seconds long, but what changes between ticks?

**Author: ryou**

## reckon

bài cho một địa chỉ http, lấy binary ở `/chall` và nộp password ở `/submit` để lấy flag. 

tải thử `chall` xem đã nhen.

```bash
$ file chall
chall: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=e163592be215e766b700cceb723759dd7b2ab45a, for GNU/Linux 3.2.0, not stripped
```

dựa vào hint của bài thì mình đoán, ~30s thì sẽ có gì đó thay đổi? mình đã thử reload trang nhưng địa chỉ http không có gì khác, nên có lẽ thứ thay đổi là file `chall` tải về.

bingo! sau khi chờ 30s, 60s và tải `chall` từ đường link. mình có thế thấy mảng `ops` thay đổi (kích thước và giá trị) trong khi các hàm và `expected` thì giữ nguyên (cảm tạ vì đây là file `not stripped` nên symbol table sẽ cho mình biết vị trí và kích thước của từng mảng, khỏi phải đoán offset ^^)

## static analysis

từ mã giả IDA, `main`:

1. đọc input bằng, cắt `\n`, bắt buộc đúng **32 kí tự**.
2. nạp 32 byte vào 2 thanh ghi SIMD 128-bit: `s1__1` giữ 16 byte đầu, `si128` giữ 16 byte sau.
3. duyệt `ops` theo từng cặp `(opcode, operand)`:

| opcode | phép toán lên mỗi byte |
|---|---|
| 1 | XOR với operand |
| 2 | ADD operand (mod 256) |
| 3 | SUB operand (mod 256) |
| khác | bỏ qua |

4. `memcmp` 32 byte kết quả với `expected`, khớp thì nhả flag.

có vài điểm đáng chú ý, ở các case của opcode thì đều bắt đầu bằng:

```
      v18 = _mm_cvtsi32_si128(v12);
      v19 = _mm_unpacklo_epi8(v18, v18);
      v20 = _mm_shuffle_epi32(_mm_unpacklo_epi16(v19, v19), 0);
```

đại khái thì, 
- chuỗi `unpacklo_epi8 → unpacklo_epi16 → shuffle_epi32` thực chất là `_mm_set1_epi8(v12)`: nhân bản 1 byte `v12` ra cả 16 byte của thanh ghi.
- hậu tố `epi8` nghĩa là cộng/trừ **theo từng byte**, tràn thì quay vòng (mod 256), không có carry giữa các byte. nên mỗi vị trí được biến đổi độc lập, và `s1__1`, `si128` chịu cùng một chuỗi phép toán.
- điều kiện dừng của vòng lặp là `(char *)&ops + N`, với `N` chính là kích thước mảng `ops`.

XOR, ADD và SUB mod 256 đều là song ánh trên 1 byte, nên cả chuỗi **đảo ngược được**. không cần brute-force, chỉ cần chạy ngược từ `expected`.

## my solution

duyệt các bước theo thứ tự ngược lại, mỗi phép lấy nghịch đảo: XOR giữ nguyên, ADD thành SUB, SUB thành ADD.

```python
def solve(ops, expected):
    data = list(expected)
    steps = [(ops[i], ops[i + 1]) for i in range(0, len(ops) - 1, 2)]
    for op, a in reversed(steps):
        if op == 1:   data = [b ^ a for b in data]
        elif op == 2: data = [(b - a) & 0xFF for b in data]  
        elif op == 3: data = [(b + a) & 0xFF for b in data]  
    return bytes(data)
```

vì độ dài `ops` đổi nên không hardcode offset được. mình đọc `.symtab` của ELF để lấy địa chỉ (`st_value`) và kích thước (`st_size`) của mỗi mảng. địa chỉ này là địa chỉ ảo, khác vị trí trong file, nên phải đổi sang offset file trước khi cắt byte (dùng `address_offsets` của `pyelftools`).

```python
import io
import requests
from elftools.elf.elffile import ELFFile   # pip install pyelftools

BASE = "http://<ip>:<port>"

def get_sym(elf, raw, name):
    # tham khảo: pyelftools (examples đọc symbol table), man 5 elf (Elf64_Sym, Elf64_Phdr)
    sym = elf.get_section_by_name(".symtab").get_symbol_by_name(name)[0]
    off = next(elf.address_offsets(sym["st_value"]))   # vaddr -> offset trong file
    return list(raw[off:off + sym["st_size"]])

s = requests.Session()  
raw = s.get(BASE + "/chall").content
elf = ELFFile(io.BytesIO(raw))

ops = get_sym(elf, raw, "ops")
expected = get_sym(elf, raw, "expected")

pw = solve(ops, expected)
print(len(ops), repr(pw))

r = s.post(BASE + "/submit", data=pw)
print(r.status_code, r.text)
```

chạy script ra:

```bash
$ python solve.py
110 b'wZBohUYqoU2Jcd6kTERkAibBEVP7j5SM'
200 W1{http_server_is_a_great_way_to_send_chall_isnt_it??!}
```

flag: **W1{http_server_is_a_great_way_to_send_chall_isnt_it??!}**

## references

- `man 5 elf`: https://man7.org/linux/man-pages/man5/elf.5.html (`Elf64_Sym`: `st_value`, `st_size`; `Elf64_Phdr`: `p_vaddr`, `p_offset`)
- pyelftools: https://github.com/eliben/pyelftools (đọc symbol table, hàm `address_offsets` trong `elffile.py`)
- Intel Intrinsics Guide: https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html (`_mm_unpacklo_epi8`, `_mm_unpacklo_epi16`, `_mm_shuffle_epi32`, `_mm_add_epi8`, `_mm_sub_epi8`)
- requests, Session Objects: https://requests.readthedocs.io

### takeaway

script bền tránh khi file binary thay đổi. mình đã học được rất nhiều (^ω^) 
