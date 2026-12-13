# hackvohantienBIDV

can you help me reverse this apk file ?

**Author: vtnam**

## reckon 

vẫn như cũ, kiểm tra thông tin file đã nè.

```bash
$ file hackvohantienBIDV.apk
hackvohantienBIDV.apk: Zip archive data, at least v2.0 to extract
```
đây là một file Android `.apk` nên không phải binary ELF linux như mấy bài trước. 

## static analysis

dùng jadx để đọc file java, xem qua class `Checker` trong `com.ctf.easyapk`, mình nắm được luồng kiểm tra như sau:

1. kiểm tra chuỗi input phải bắt đầu bằng `W1{`, kết thúc bằng `}` và có tổng độ dài đúng bằng `21`
2. cắt phần ruột bên trong (dài `17` ký tự) làm hai đoạn:
+ 8 ký tự đầu (`checkPart1`):** từng ký tự đem XOR với `KEY = "droid"` (lặp theo `i % KEY.length()`) rồi so sánh với mảng `ENC`
+ 9 ký tự sau (`checkPart2`):** đảo ngược chuỗi bằng `StringBuilder(str).reverse()`, encode base64 (flag `2`) rồi so sánh với giá trị của `R.string.secret`

lúc tìm giá trị của `R.string.secret` mình cũng hơi loay hoay xíu vì chưa quen làm việc với resource của bài `.apk` trên jadx, nhìn trong code chỉ thấy gọi `context.getString(R.string.secret)` chứ chưa thấy chuỗi gốc nằm ở đâu. 

mò một hồi thì tìm được chuỗi `"eTNuMG1fM3Qx"` (Resources > resources.arsc > res/values > strings.xml).

## my solution

hai phần kiểm tra khá độc lập và không cần brute-force gì phức tạp, mình viết luôn script python đảo ngược từng phần rồi ghép lại cho lẹ:

+ phần đầu chỉ cần XOR ngược lại với `KEY = "droid"` để lấy 8 ký tự đầu.
+ phần sau decode base64 chuỗi `"eTNuMG1fM3Qx"` rồi đảo ngược chuỗi `[::-1]` để lấy 9 ký tự cuối.

```sol.py
import base64

ENC = [87, 8, 48, 88, 10, 2, 67, 1]

KEY = "droid"

passwrd = []

for i in range(8):
    val = ENC[i] ^ ord(KEY[i % 5])
    passwrd.append(chr(val))

secret = "eTNuMG1fM3Qx"

tmp = base64.b64decode(secret).decode("utf-8")[::-1]

passwrd.append(tmp)

print("W1{" + "".join(passwrd) + "}")

```

chỉ việc lấy đúng `ENC`, `KEY` và chuỗi `secret` đem đi đảo ngược lại theo đúng chiều chương trình xử lí là ra liền.

chạy script và ta thu được flag: **W1{3z_1nf1n1t3_m0n3y}** 

### takeaway

mình định mở file bằng ***jadx-gui** để đọc mã nguồn java cho dễ, nhưng chạy lên mới nhớ máy chưa cài **JDK** nên bị báo thiếu môi trường java ngay lúc mở tool :( ai cũng là newbie lần đầu thử sức với file .apk thì nhớ để ý nhen! 
