# hihihaha
hihihihi, let's laugh out loud and get free points :)

**Author: vtnam**

## reckon

kiểm tra nhanh thông tin file trước khi đọc code đã nè.

```bash
$ file hihihaha
hihihaha: ELF 32-bit LSB executable, Intel i386, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux.so.2, BuildID[sha1]=7906b39f303747ffa51c492a52d71bcb443fc516, for GNU/Linux 3.2.0, not stripped
```

vẫn là `not stripped` nên tên hàm giữ nguyên hết, nhìn vào `main` thấy ngay 3 nhánh `hardCode`, `numberGroup`, và `string` tương ứng với 3 phần của flag.

## static analysis

từ mã giả IDA, luồng chương trình đi theo từng lựa chọn ở `main`:

1. `hardCode` (option 1): đọc chuỗi tối đa 64 byte và so sánh trực tiếp với `"Hello WanaW1n"`, đúng thì trả về mảnh 1
2. `numberGroup` (option 2): đọc dãy 6 số nguyên thỏa điều kiện, trả về mảnh 2.
3. `string` (option 3): đọc chuỗi dài đúng `24` kí tự, mỗi kí tự qua `(s[i] ^ 0x2F) - 17` (ép kiểu `char` 8-bit) phải bằng mảng `arr_u` (24 byte) cho sẵn, khớp thì nhả mảnh 3.

## my solution

`hardCode`: terminal của bạn đâu?
```bash
$ ./hihihaha
Supported authentication methods:
1. Hard-coded password
2. A group of numbers
3. String
Enter your choice: 1
Enter the hard-coded password (option 1):
Hello WanaW1n
```

`numberGroup`: tính tay lần lượt từng giá trị cũng được, nhưng mình là coder mà :D
```part2.py
nums = [0] * 6
nums[0] = 7
nums[1] = 3 * nums[0] + 4

for j in range(2, 6):
    if j & 1:
        nums[j] = 3 * (nums[j - 2] ^ nums[j - 1])
    else:
        nums[j] = 2 * nums[j - 2] + nums[j - 1]

print(" ".join(map(str, nums)))
```
vậy dãy số hợp lệ là ```7 25 39 186 264 1302```.

`string`: mỗi byte xử lí độc lập từng vị trí nên chỉ cần đảo ngược phép toán và mask `& 0xFF` cho gọn giống bài trước:

```python
expected = [
    0x45, 0x2F, 0x49, 0xFE, 0x33, 0x30, 0x2F, 0x47,
    0xFE, 0x36, 0x2F, 0x47, 0xFE, 0x4A, 0x2F, 0xFE,
    0x4C, 0x39, 0x48, 0xFE, 0x30, 0x2F, 0x47, 0xFD,
]

passwrd = []

for i in range(len(expected)):
    val = ((expected[i] + 0x11) ^ 0x2F) & 0xFF
    passwrd.append(chr(val))

print("".join(passwrd))

```

chạy script ra chuỗi ```you know how to rev now!```.

nối 3 mảnh ghép này lại và nhận điểm thôi~

```W1{hihi_haha_you_solved_it_do_you_find_reverse_funny??}```

### takeaway

yes, i do find reverse funny - said an absolute noob in this field :)

