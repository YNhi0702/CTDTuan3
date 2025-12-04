# LAB03 - Phân tích cú pháp (Parser) cho ngôn ngữ KPL
# 20225657 - Bùi Ý Nhi
## Giới thiệu
Bài lab này thực hiện xây dựng bộ phân tích cú pháp (Syntax Parser) cho ngôn ngữ KPL (K Programming Language) - một ngôn ngữ lập trình đơn giản giống Pascal.

## Cấu trúc thư mục

```
LAB03/
├── Bài1/                 # Bài tập 1 - Parser hoàn chỉnh
│   ├── charcode.c/h     # Xử lý mã ký tự
│   ├── error.c/h        # Xử lý lỗi
│   ├── reader.c/h       # Đọc file nguồn
│   ├── scanner.c/h      # Phân tích từ vựng (Lexical Analysis)
│   ├── token.c/h        # Định nghĩa token
│   ├── parser.c/h       # Phân tích cú pháp (Syntax Analysis)
│   ├── main.c           # Chương trình chính
│   ├── Makefile         # File build
│   └── test/            # Thư mục test cases
│       ├── example1.kpl
│       ├── example2.kpl
│       ├── example3.kpl
│       ├── example4.kpl
│       ├── result1.txt
│       ├── result2.txt
│       ├── result3.txt
│       └── result4.txt
└── Bài2/                # Bài tập 2 (tương tự Bài1)
```

## Tính năng

Parser hỗ trợ phân tích đầy đủ cú pháp ngôn ngữ KPL.

### 1. Biên dịch chương trình

```bash
cd Bài1
make
```

Hoặc

```bash
cd Bài2
make
```

File thực thi sẽ được tạo trong thư mục `build/parser`

### 2. Chạy parser

```bash
./build/parser test/example1.kpl
```

Hoặc:

```bash
./build/parser <đường_dẫn_file_kpl>
```

### 3. Kiểm tra kết quả

Parser sẽ in ra quá trình phân tích cú pháp, bao gồm:
- Các token được đọc (dòng, cột, loại token, giá trị)
- Các bước phân tích cú pháp (parsing statements, expressions, etc.)

So sánh output với file `result*.txt` tương ứng để kiểm tra tính đúng đắn.

### 4. Xóa file build

```bash
make clean
```

Lệnh này sẽ xóa toàn bộ thư mục `build/` chứa các file `.o` và file thực thi.
## Ghi chú

- Parser chỉ kiểm tra cú pháp (syntax), không kiểm tra ngữ nghĩa (semantic)
- Tất cả file build được đặt trong thư mục `build/` để dễ quản lý
- Sử dụng `make clean` để xóa sạch các file tạm
