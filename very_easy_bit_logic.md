# Very_easy_bit_logic

In the kingdom of eternal night, love is not always TRUE. Sometimes, you just need to XOR the right heart.

**Author: Kotoha**

## reckon
trước hết thì, kiểm tra thông tin file đã nè.

```bash
$ file challenge
challenge: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=1bdae9ad94364cefe17956b26a6840278d7880ee, for GNU/Linux 3.2.0, not stripped
```
thấy ```not stripped``` là vui vẻ rồi, bảng kí hiệu và hàm gốc vẫn được giữ nguyên nên đọc code dễ hiểu hơn nhiều nè.

## static analysis
ban đầu mình mở binary bằng ***Ghidra** để đọc decompile, những Ghidra dịch lỗi nên mảng ```KEY_MASTER``` (gồm 4 giá trị) bị tràn 3 cái xuống dưới nên mình trầy trật phết :( 

sau đổi qua IDA thì đây là luồng xử lí của chương trình mà mình nằm được:
1. nhận chuỗi input từ người dùng
2. duyệt qua từng kí tự của input, thực hiện vài thao tác với bit và XOR với mảng ```KEY_MASTER```
3. kết quả sau khi biến đổi từng kí tự sẽ được đem đi so sánh lần lượt với mảng dữ liệu có sẵn trong binary. khớp toàn bộ thì chương trình in ra **"Flag is correct!"**, còn không thì **Wrong flag! See you next time!**.

## my solution
thay vì invert thủ công từng phép toán bit thì mình nhận thấy bài này xử lí **độc lập từng kí tự** (kí tự thứ i chỉ phụ thuộc vào chính nó và phần tử tương ứng của ```KEY_MASTER```) + không gian tìm kiếm của 1 kí tự nên mình **brute-force** từng byte cho nhanh :D

```sol.py

def mba_xor_3 (a1: int, a2: int) -> int:
    return a2 & (~a1 & 255) | ((~a2 & 255) & a1)  & 255

MASTER_KEY = [0x13, 0x37, 0x42, 0x69]

def quantum(a1: int, a2) -> int:
    a2 = (a2 & 0x7F) - (a2 & 0x80)
    v2 = mba_xor_3(a1, ((69 * a2 + 31) ^ (8 * a2)) & 255);
    v5 = (8 * v2) | (v2 >> 5)
    v6 = v5 + 90
    v3 = mba_xor_3((((v6 - 90) >> 3) | (32 * (v6 - 90))) & 255, MASTER_KEY[a2 & 3]);
    return mba_xor_3(v3, ((69 * a2 + 31) ^ (8 * a2)) & 255)

passwrd = []

expected = [
    0x44, 0x06, 0x39, 0x25, 0x66, 0x5A, 0x2B, 0x07,
    0x7C, 0x42, 0x31, 0x36, 0x67, 0x40, 0x2B, 0x05,
    0x7A, 0x50, 0x2A, 0x1D, 0x4C, 0x41, 0x23, 0x05,
    0x76, 0x59, 0x36, 0x00, 0x7D, 0x52, 0x3F
]

for i in range(len(expected)):
    for c in range (256):
        if (quantum(c, i) == expected[i]):
            passwrd.append(chr(c))
            break

print("".join(passwrd))
```
chỉ đơn giản là copy phần logic biến đổi bit tư mã giả của IDA sang và chỉnh lại cho đúng cú pháp Python thui, có điều nhớ ép kiểu ```& 0FF``` để tránh tràn số nhen.

chạy script và ta thu được flag: **W1{Luminous_twilight_valentine}** <3 

### takeaway
IDA >> Ghidra (imo!!) và đàn anh trong ban tổ chức thật sự rất tốt bụng (*ˊᗜˋ*)
