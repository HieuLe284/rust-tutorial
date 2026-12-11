# Tổng hợp các lệnh, các biến của Rust

Build source:
```bash
rustc main.rs
./main
```


Bảng tra cứu nhanh cú pháp, kiểu dữ liệu, thư viện chuẩn và công cụ dòng lệnh của **Rust** kèm đối chiếu tương đương trên **C++** (bao gồm các tính năng C++17/20/23 khi phù hợp).

## Mục lục

1. [Biến, Hằng số và Ép kiểu](#1-biến-hằng-số-và-ép-kiểu)
2. [Kiểu dữ liệu cơ bản và Kiểu tổng hợp](#2-kiểu-dữ-liệu-cơ-bản-và-kiểu-tổng-hợp)
3. [Toán tử và Khoảng giá trị (Operators & Ranges)](#3-toán-tử-và-khoảng-giá-trị)
4. [Quyền sở hữu, Mượn và Vòng đời (Ownership, Borrowing & Lifetimes)](#4-quyền-sở-hữu-mượn-và-vòng-đời)
5. [Cấu trúc điều khiển luồng (Control Flow)](#5-cấu-trúc-điều-khiển-luồng)
6. [Hàm, Closure và Iterator](#6-hàm-closure-và-iterator)
7. [Struct, Enum, Impl, Trait và Generics](#7-struct-enum-impl-trait-và-generics)
8. [Xử lý lỗi (Error Handling)](#8-xử-lý-lỗi)
9. [Cấu trúc dữ liệu tiêu chuẩn và Con trỏ thông minh (Collections & Smart Pointers)](#9-cấu-trúc-dữ-liệu-tiêu-chuẩn-và-con-trỏ-thông-minh)
10. [Đồng thời và Bất đồng bộ (Concurrency & Async)](#10-đồng-thời-và-bất-đồng-bộ)
11. [Module, Crate và Phạm vi truy cập](#11-module-crate-và-phạm-vi-truy-cập)
12. [Macro, Thuộc tính, Unsafe và FFI](#12-macro-thuộc-tính-unsafe-và-ffi)
13. [Câu lệnh biên dịch và Quản lý dự án (`rustc` & `cargo`)](#13-câu-lệnh-biên-dịch-và-quản-lý-dự-án)

---

## 1. Biến, Hằng số và Ép kiểu

| Rust | Câu lệnh | Ví dụ | Trên C++ | Tác dụng |
| :--- | :--- | :--- | :--- | :--- |
| **Biến bất biến** | `let` | `let x = 5;` | `const int x = 5;` | Biến tạo không thể gán lại giá trị sau khi khởi tạo (khác C++ `const`, biến `let` vẫn có thể *move* quyền sở hữu hoặc *shadow*) |
| **Biến khả biến** | `let mut` | `let mut x = 5; x = 10;` | `int x = 5; x = 10;` | Khai báo biến có thể thay đổi giá trị sau khi khởi tạo (trong Rust biến mặc định bất biến, ngược với C++) |
| **Khai báo tường minh kiểu** | `let x: T` | `let x: i64 = 100;` | `const int64_t x = 100;` | Chỉ định rõ kiểu dữ liệu thay vì để trình biên dịch tự suy luận (*type inference*, tương tự `auto` của C++) |
| **Che khuất biến (Shadowing)** | `let` (khai báo lại) | `let x = "5"; let x: i32 = x.parse().unwrap();` | Không hỗ trợ trong cùng scope (chỉ được ở scope con `{ ... }`) | Tạo biến mới trùng tên trong cùng phạm vi, có thể đổi cả kiểu dữ liệu lẫn tính khả biến |
| **Hằng số biên dịch** | `const` | `const MAX: usize = 100;` | `constexpr size_t MAX = 100;` | Hằng số đánh giá lúc biên dịch, bắt buộc ghi rõ kiểu, được *inline* tại nơi dùng và không có địa chỉ bộ nhớ cố định |
| **Biến tĩnh toàn cục** | `static` | `static APP: &str = "Rust";` | `static const char* const APP = "Rust";` | Biến có địa chỉ bộ nhớ cố định, tồn tại suốt vòng đời chương trình (`'static`), bắt buộc ghi rõ kiểu và phải là kiểu `Sync` |
| **Biến tĩnh toàn cục khả biến** | `static mut` | `static mut CNT: u32 = 0;` | `static uint32_t cnt = 0;` | Biến tĩnh có thể thay đổi; mọi thao tác đọc/ghi đều yêu cầu khối `unsafe` (khuyến nghị dùng `Atomic*` hoặc `Mutex` thay thế) |
| **Bí danh kiểu (Type alias)** | `type` | `type Meters = f64;` | `using Meters = double;` | Đặt tên thay thế cho một kiểu dữ liệu hiện có (không tạo kiểu tách biệt về mặt kiểm tra kiểu) |
| **Ép kiểu tường minh** | `as` | `let y = x as f64;` | `static_cast<double>(x)` | Ép kiểu giữa các kiểu nguyên thủy hoặc con trỏ thô; Rust không ép kiểu ngầm (*implicit conversion*), lưu ý có thể cắt bit khi thu hẹp số nguyên |
| **Chuyển đổi kiểu an toàn** | `From` / `Into` | `let s = String::from("hi"); let n: i64 = 5_i32.into();` | Converting constructor / `operator T()` | Chuyển đổi kiểu tiêu chuẩn, bảo đảm không thất bại và không mất dữ liệu (cài đặt `From<T>` tự động có `Into<U>`) |
| **Chuyển đổi kiểu có thể lỗi** | `TryFrom` / `TryInto` | `let x = u8::try_from(300_i32);` | Hàm chuyển đổi trả về `std::expected` | Chuyển đổi kiểu có kiểm tra biên, trả về `Result<T, Err>` thay vì cắt bit âm thầm như `as` |

---

## 2. Kiểu dữ liệu cơ bản và Kiểu tổng hợp

| Rust | Câu lệnh | Ví dụ | Trên C++ | Tác dụng |
| :--- | :--- | :--- | :--- | :--- |
| **Số nguyên có dấu** | `i8`, `i16`, `i32`, `i64`, `i128` | `let a: i32 = -42;` | `int8_t` .. `int64_t` (`__int128` mở rộng) | Số nguyên có dấu kích thước cố định từ 8 đến 128 bit; mặc định của literal số nguyên là `i32` |
| **Số nguyên không dấu** | `u8`, `u16`, `u32`, `u64`, `u128` | `let b: u8 = 255;` | `uint8_t` .. `uint64_t` (`unsigned __int128`) | Số nguyên không dấu kích thước cố định từ 8 đến 128 bit; `u8` dùng cho byte thay cho `unsigned char` |
| **Số nguyên theo kiến trúc** | `isize`, `usize` | `let idx: usize = 0;` | `ptrdiff_t`, `size_t` | Kích thước bằng độ rộng con trỏ của CPU (32-bit hoặc 64-bit); `usize` bắt buộc dùng để đánh chỉ số mảng/slice |
| **Số thực dấu phẩy động** | `f32`, `f64` | `let pi: f64 = 3.14159;` | `float`, `double` | Số thực chuẩn IEEE 754 độ chính xác đơn (32-bit) và kép (64-bit); mặc định là `f64` |
| **Kiểu logic** | `bool` | `let ok: bool = true;` | `bool` | Lưu giá trị `true` hoặc `false` (1 byte); không tự động ép kiểu qua lại với số nguyên như C++ |
| **Ký tự Unicode** | `char` | `let c: char = '🦀';` | `char32_t` (**không** phải `char` 1 byte của C++) | Đại diện cho một *Unicode scalar value* kích thước cố định **4 byte** |
| **Kiểu đơn vị (Unit)** | `()` | `fn log() -> () {}` | `void` (hoặc `std::monostate`) | Kiểu không chứa dữ liệu (0 byte), là kiểu trả về mặc định của hàm không trả về giá trị |
| **Kiểu không bao giờ trả về (Never)** | `!` | `fn abort_app() -> ! { panic!(); }` | `[[noreturn]] void abort_app();` | Biểu thị hàm hoặc biểu thức không bao giờ kết thúc bình thường (`panic!`, `loop {}`, `return`, `break`); tự tương thích với mọi kiểu |
| **Bộ giá trị (Tuple)** | `(T1, T2, ...)` | `let p: (i32, f64) = (1, 2.5); let x = p.0;` | `std::tuple<int, double>` / `std::pair` | Gom nhiều giá trị có thể khác kiểu với độ dài cố định; truy cập qua `.0`, `.1` hoặc giải cấu trúc `let (a, b) = p;` |
| **Mảng kích thước cố định** | `[T; N]` | `let a: [i32; 3] = [1, 2, 3]; let z = [0; 5];` | `std::array<int, 3>` | Mảng trên *stack* có độ dài cố định lúc biên dịch; truy cập `a[i]` luôn kiểm tra vượt biên (*bounds check*) lúc chạy |
| **Lát cắt mảng (Slice)** | `&[T]` / `&mut [T]` | `let s: &[i32] = &a[0..2];` | `std::span<const int>` / `std::span<int>` (C++20) | Tham chiếu *fat pointer* (con trỏ + độ dài) trỏ tới vùng bộ nhớ liên tiếp mà không sở hữu dữ liệu |
| **Lát cắt chuỗi (String slice)** | `&str` | `let s: &str = "Xin chào";` | `std::string_view` (C++17) | Tham chiếu bất biến tới chuỗi mã hóa **UTF-8 hợp lệ**, không kết thúc bằng ký tự null `\0` như chuỗi C |
| **Chuỗi sở hữu (Heap String)** | `String` | `let mut s = String::from("Hi"); s.push('!');` | `std::string` | Chuỗi UTF-8 cấp phát trên *heap*, thay đổi kích thước động và tự giải phóng khi ra khỏi phạm vi |

---

## 3. Toán tử và Khoảng giá trị

| Rust | Câu lệnh | Ví dụ | Trên C++ | Tác dụng |
| :--- | :--- | :--- | :--- | :--- |
| **Toán tử số học** | `+`, `-`, `*`, `/`, `%` | `let r = 10 % 3; let sum = a.checked_add(b);` | `+`, `-`, `*`, `/`, `%` | Phép tính cơ bản; tràn số nguyên (*overflow*) sẽ `panic` ở *debug* và quay vòng ở *release* — dùng `checked_*`, `wrapping_*`, `saturating_*` để kiểm soát rõ ràng |
| **Gán kết hợp** | `+=`, `-=`, `*=`, `/=`, `%=` | `x += 1;` | `+=`, `-=`, `*=`, `/=`, `%=` (và `++` / `--`) | Tính toán và gán lại vào biến `mut`; Rust **không có** toán tử `++` và `--` (dùng `x += 1` thay thế) |
| **Toán tử so sánh** | `==`, `!=`, `<`, `<=`, `>`, `>=` | `let ok = a >= b;` | `==`, `!=`, `<`, `<=`, `>`, `>=` | So sánh hai giá trị cùng kiểu (yêu cầu trait `PartialEq` / `PartialOrd`), trả về `bool` |
| **Toán tử logic** | `&&`, `\|\|`, `!` | `let ok = a && !b \|\| c;` | `&&`, `\|\|`, `!` | Phép AND, OR (đều đánh giá đoản mạch *short-circuit*) và NOT trên kiểu `bool` |
| **Toán tử thao tác bit** | `&`, `\|`, `^`, `!`, `<<`, `>>` | `let mask = !0_u8 & (1 << 3);` | `&`, `\|`, `^`, `~`, `<<`, `>>` | Thao tác bit (kèm dạng gán `&=`, `\|=`, `^=`, `<<=`, `>>=`); **lưu ý** Rust dùng `!` để đảo bit thay cho `~` của C++ |
| **Khoảng nửa mở (Exclusive)** | `a..b` | `for i in 0..5 {}` (`0` đến `4`) | `std::views::iota(0, 5)` (C++20) | Tạo `Range` từ `a` đến sát `b` (không gồm `b`), dùng cho vòng lặp và cắt slice |
| **Khoảng đóng (Inclusive)** | `a..=b` | `for i in 1..=5 {}` (`1` đến `5`) | `for (int i = 1; i <= 5; ++i)` | Tạo `RangeInclusive` từ `a` đến `b` (gồm cả `b`), dùng được trong vòng lặp và mẫu `match` |
| **Khoảng mở / Toàn phần** | `a..`, `..b`, `..=b`, `..` | `let tail = &v[2..]; let all = &v[..];` | `std::span::subspan(2)` / `begin()..end()` | Khoảng không giới hạn một hoặc cả hai đầu, dùng để cắt slice nhanh hoặc tạo chuỗi lặp vô hạn `(0..)` |

---

## 4. Quyền sở hữu, Mượn và Vòng đời

| Rust | Câu lệnh | Ví dụ | Trên C++ | Tác dụng |
| :--- | :--- | :--- | :--- | :--- |
| **Chuyển quyền sở hữu (Move)** | `let b = a;` | `let s1 = String::from("hi"); let s2 = s1;` | `auto s2 = std::move(s1);` | Mặc định chuyển quyền sở hữu với kiểu không `Copy`; sau khi *move*, trình biên dịch cấm dùng lại `s1` (không có trạng thái *moved-from*) |
| **Sao chép bit giá trị (`Copy`)** | `Copy` | `let a = 5; let b = a;` / `#[derive(Copy, Clone)]` | `TriviallyCopyable` (sao chép mặc định theo giá trị) | Trait đánh dấu kiểu đơn giản trên *stack* (như `i32`, `f64`, `bool`, `&T`) tự động sao chép bit thay vì *move* |
| **Sao chép sâu (Clone)** | `.clone()` | `let s2 = s1.clone();` | Copy constructor (`std::string s2 = s1;`) | Tạo bản sao độc lập (có thể cấp phát *heap*); Rust bắt buộc gọi tường minh thay vì sao chép ngầm như C++ |
| **Mượn bất biến (Shared borrow)** | `&x` / `&T` | `let r: &String = &s;` | `const std::string& r = s;` | Tham chiếu chỉ đọc; cho phép nhiều `&T` cùng lúc nhưng không được sửa dữ liệu gốc trong khi đang mượn |
| **Mượn khả biến (Mutable borrow)** | `&mut x` / `&mut T` | `let r: &mut String = &mut s;` | `std::string& r = s;` (không ép độc quyền) | Tham chiếu độc quyền để sửa đổi; tại một thời điểm chỉ tồn tại duy nhất một `&mut T` và không có `&T` nào khác |
| **Giải tham chiếu (Dereference)** | `*r` | `*r += 1;` | `*ptr += 1;` | Truy cập hoặc gán giá trị mà tham chiếu / con trỏ thông minh (`Deref`/`DerefMut`) trỏ tới (gọi method qua `.` sẽ tự động deref) |
| **Hủy tài nguyên sớm** | `drop(x)` | `drop(file);` | Kết thúc scope `{ ... }` / `ptr.reset()` | Giải phóng tài nguyên (*RAII*) trước khi hết khối lệnh bằng cách nhận quyền sở hữu của `x` rồi hủy ngay lập tức |
| **Chú thích vòng đời (Lifetime)** | `'a` | `fn longest<'a>(x: &'a str, y: &'a str) -> &'a str` | Không có (tự đảm bảo tránh *dangling reference*) | Khai báo ràng buộc thời gian sống giữa các tham chiếu để *borrow checker* đảm bảo không bao giờ có con trỏ treo |
| **Vòng đời tĩnh** | `'static` | `let s: &'static str = "hello";` | Static storage duration (ví dụ string literal) | Dữ liệu tồn tại suốt vòng đời chương trình (hoặc kiểu không chứa tham chiếu ngắn hạn trong ràng buộc `T: 'static`) |
| **Mượn trong mẫu khớp** | `ref` / `ref mut` | `if let Some(ref name) = opt { ... }` | `const auto&` / `auto&` trong structured bindings | Ràng buộc biến bên trong *pattern* dưới dạng tham chiếu `&T`/`&mut T` thay vì *move* giá trị ra khỏi cấu trúc |

---

## 5. Cấu trúc điều khiển luồng

| Rust | Câu lệnh | Ví dụ | Trên C++ | Tác dụng |
| :--- | :--- | :--- | :--- | :--- |
| **Rẽ nhánh điều kiện** | `if` / `else if` / `else` | `let v = if ok { 1 } else { 0 };` | `if (...) {} else {}` và toán tử `ok ? 1 : 0` | Điều kiện bắt buộc là `bool` (không cần `()`); là biểu thức trả về giá trị nên thay thế luôn toán tử ba ngôi `?:` |
| **Khớp mẫu toàn diện** | `match` | `match n { 0 => "zero", 1 \| 2 => "few", x if x > 10 => "big", _ => "other" }` | `switch` / `std::visit` | Khớp mẫu đầy đủ mọi trường hợp (*exhaustive*), hỗ trợ gộp nhánh `\|`, điều kiện phụ (*guard* `if`), không có *fallthrough* |
| **Khớp mẫu gọn cho 1 nhánh** | `if let` | `if let Some(x) = opt { println!("{x}"); }` | `if (opt) { auto& x = *opt; ... }` | Cách viết gọn của `match` khi chỉ quan tâm đúng một mẫu và bỏ qua các trường hợp còn lại |
| **Giải cấu trúc bắt buộc / thoát sớm** | `let ... else` | `let Some(x) = opt else { return; };` | `if (!opt) return; auto& x = *opt;` | Trích xuất giá trị vào scope hiện tại nếu khớp mẫu; nhánh `else` bắt buộc thoát luồng (`return`, `break`, `continue`, `panic!`) |
| **Vòng lặp vô hạn trả giá trị** | `loop` | `let res = loop { if done { break 42; } };` | `while (true) { ... }` | Vòng lặp vô hạn tường minh, có thể trả về một giá trị thông qua `break value;` |
| **Vòng lặp theo điều kiện** | `while` | `while n > 0 { n -= 1; }` | `while (n > 0) { --n; }` | Lặp chừng nào biểu thức điều kiện `bool` còn đúng |
| **Vòng lặp theo khớp mẫu** | `while let` | `while let Some(v) = stack.pop() { ... }` | `while (!stack.empty()) { auto v = stack.back(); stack.pop_back(); }` | Tiếp tục lặp chừng nào biểu thức còn khớp với mẫu chỉ định |
| **Vòng lặp duyệt phần tử** | `for ... in` | `for x in &vec { println!("{x}"); }` | `for (const auto& x : vec)` | Duyệt mọi kiểu cài đặt `IntoIterator` (khoảng, mảng, `Vec`, `HashMap`, iterator...); không có vòng `for (i=0; i<n; ++i)` kiểu C |
| **Thoát vòng lặp** | `break` | `break;` hoặc `break result;` | `break;` | Dừng ngay vòng lặp hiện tại (hoặc vòng lặp có nhãn) và tùy chọn trả về giá trị trong `loop` |
| **Bỏ qua lượt lặp hiện tại** | `continue` | `continue;` hoặc `continue 'outer;` | `continue;` | Chuyển sang vòng lặp kế tiếp ngay lập tức |
| **Nhãn vòng lặp (Loop label)** | `'label:` | `'outer: for i in 0..5 { break 'outer; }` | `goto end_outer;` (hoặc dùng biến cờ) | Gắn nhãn cho vòng lặp (hoặc khối lệnh) để `break` / `continue` thoát trực tiếp vòng lặp ngoài một cách an toàn |
| **Trả về giá trị hàm** | `return` / biểu thức cuối không `;` | `fn add(a: i32, b: i32) -> i32 { a + b }` | `return a + b;` | `return` dùng khi cần thoát sớm; thông thường Rust trả về giá trị của biểu thức cuối cùng **không có dấu chấm phẩy `;`** |

---

## 6. Hàm, Closure và Iterator

| Rust | Câu lệnh | Ví dụ | Trên C++ | Tác dụng |
| :--- | :--- | :--- | :--- | :--- |
| **Khai báo hàm** | `fn` | `fn add(a: i32, b: i32) -> i32 { a + b }` | `int add(int a, int b) { return a + b; }` | Định nghĩa hàm; bắt buộc ghi rõ kiểu tham số và kiểu trả về (nếu khác `()`), không có tham số mặc định hay *overloading* |
| **Hàm đánh giá lúc biên dịch** | `const fn` | `const fn sq(x: i32) -> i32 { x * x }` | `constexpr int sq(int x) { return x * x; }` | Hàm có thể thực thi cả tại thời điểm biên dịch (trong `const`/`static`) lẫn lúc chạy (*runtime*) |
| **Hàm ẩn danh (Closure)** | `\|args\| expr` | `let inc = \|x: i32\| x + 1;` | `auto inc = [&](int x) { return x + 1; };` | Hàm vô danh tự động *capture* biến từ phạm vi ngoài theo chế độ ít ràng buộc nhất (`&`, `&mut`, hoặc *move*) |
| **Closure chiếm quyền sở hữu** | `move \|args\|` | `let f = move \|\| println!("{s}");` | `auto f = [s = std::move(s)]() { ... };` | Ép closure *move* quyền sở hữu mọi biến capture vào bên trong (thường dùng với `thread::spawn` hoặc khi trả về closure) |
| **Con trỏ hàm** | `fn(T) -> R` | `let op: fn(i32, i32) -> i32 = add;` | `int (*op)(int, int) = add;` | Con trỏ tới hàm thường hoặc closure không capture biến ngoài; kích thước đúng bằng 1 con trỏ |
| **Trait cho Closure** | `Fn`, `FnMut`, `FnOnce` | `fn apply<F: Fn(i32) -> i32>(f: F, x: i32) -> i32` | Template callable / `std::function<int(int)>` | Phân loại closure: `Fn` (mượn `&self`, gọi nhiều lần), `FnMut` (mượn `&mut self`, sửa state), `FnOnce` (tiêu thụ `self`, gọi 1 lần) |
| **Tạo Iterator từ tập hợp** | `.iter()`, `.iter_mut()`, `.into_iter()` | `v.iter()` (`&T`), `v.iter_mut()` (`&mut T`), `v.into_iter()` (`T`) | `cbegin()/cend()`, `begin()/end()`, `std::make_move_iterator` | Khởi tạo iterator duyệt phần tử theo tham chiếu chỉ đọc, tham chiếu khả biến, hoặc chiếm quyền sở hữu (tiêu thụ tập hợp) |
| **Biến đổi & Lọc Iterator (Lazy)** | `.map()`, `.filter()` | `v.iter().filter(\|&&x\| x > 0).map(\|&x\| x * 2)` | `std::views::filter`, `std::views::transform` (C++20) | Các *iterator adapter* đánh giá lười (*lazy*, không cấp phát mảng tạm), tối ưu *zero-cost abstraction* tương đương vòng lặp tay |
| **Gộp & Thu thập Iterator** | `.fold()`, `.collect()` | `let s = v.iter().fold(0, \|acc, &x\| acc + x); let out: Vec<_> = it.collect();` | `std::accumulate` / `std::ranges::to<std::vector>()` (C++23) | Kích hoạt thực thi chuỗi iterator để gộp thành 1 giá trị (`fold`, `sum`) hoặc gom vào tập hợp mới (`collect`) |

---

## 7. Struct, Enum, Impl, Trait và Generics

| Rust | Câu lệnh | Ví dụ | Trên C++ | Tác dụng |
| :--- | :--- | :--- | :--- | :--- |
| **Cấu trúc có tên (Named Struct)** | `struct Name { ... }` | `struct Point { x: f64, y: f64 }` | `struct Point { double x; double y; };` | Định nghĩa kiểu dữ liệu gồm các trường có tên (Rust không hỗ trợ kế thừa class, ưu tiên *composition* và *trait*) |
| **Tuple Struct & Unit Struct** | `struct T(U);` / `struct U;` | `struct Color(u8, u8, u8); struct Marker;` | Strong typedef struct / empty tag `struct Marker {};` | Tuple struct tạo kiểu mới (*newtype pattern*) an toàn kiểu; Unit struct nặng 0 byte dùng làm nhãn/marker cho trait |
| **Kiểu liệt kê đại số (Tagged Union)** | `enum` | `enum Msg { Quit, Move { x: i32, y: i32 }, Text(String) }` | `std::variant<Quit, Move, std::string>` (C++17) / `enum class` | Mỗi biến thể (*variant*) có thể mang dữ liệu với cấu trúc riêng biệt, an toàn kiểu hơn `union` C++ |
| **Khối cài đặt phương thức** | `impl` | `impl Point { fn new(x: f64, y: f64) -> Self { Self { x, y } } }` | Member function & static member function của `struct`/`class` | Định nghĩa phương thức (*method*) và hàm liên kết (*associated function*, không có `self`, gọi qua `Point::new(...)`) |
| **Tham số đối tượng & Kiểu hiện tại** | `self`, `&self`, `&mut self`, `Self` | `fn len(&self) -> usize` / `fn clear(&mut self)` | `*this`, `const` method, non-`const` method, tên class | `self` tiêu thụ đối tượng, `&self` mượn chỉ đọc, `&mut self` mượn sửa đổi; `Self` đại diện cho kiểu đang trong `impl`/`trait` |
| **Giao diện hành vi (Trait)** | `trait` | `trait Draw { fn draw(&self); }` | Abstract class (pure virtual) / C++20 `concept` | Định nghĩa tập phương thức chung mà nhiều kiểu có thể cài đặt (có thể chứa sẵn thân hàm mặc định) |
| **Cài đặt Trait cho kiểu** | `impl Trait for Type` | `impl Draw for Point { fn draw(&self) { ... } }` | `class Point : public Draw { void draw() const override; };` | Gắn hành vi của `Trait` cho `Type`; cài được cho cả kiểu có sẵn nếu trait hoặc kiểu thuộc crate hiện tại (*orphan rule*) |
| **Kiểu tổng quát (Generics)** | `<T>` | `struct Boxed<T> { val: T }` / `fn id<T>(x: T) -> T { x }` | `template <typename T>` | Lập trình tổng quát biên dịch qua *monomorphization* (tạo mã riêng cho từng kiểu cụ thể, không tốn chi phí runtime) |
| **Ràng buộc Trait (Trait Bounds)** | `T: Trait` / `where` | `fn show<T>(x: T) where T: Display + Clone` | `template <typename T> requires Displayable<T>` (C++20) | Ràng buộc kiểu generic `T` phải cài đặt các trait yêu cầu; báo lỗi ngay tại định nghĩa hàm thay vì lúc khởi tạo template |
| **Đa hình tĩnh (Static Dispatch)** | `impl Trait` | `fn render(item: &impl Draw)` / `fn make() -> impl Iterator<Item = i32>` | `void render(const Draw auto& item)` (C++20) | Cú pháp gọn cho generic ràng buộc trait (không dùng vtable); ở kiểu trả về giúp ẩn kiểu cụ thể phức tạp |
| **Đa hình động (Dynamic Dispatch)** | `dyn Trait` | `let list: Vec<Box<dyn Draw>> = vec![...];` | `std::vector<std::unique_ptr<Draw>>` (virtual + vtable) | *Trait object* gồm con trỏ dữ liệu + con trỏ *vtable* (*fat pointer*), chứa được nhiều kiểu khác nhau cùng cài đặt một trait |
| **Hàm hủy tài nguyên (Destructor)** | `impl Drop for T` | `impl Drop for File { fn drop(&mut self) { ... } }` | `~File() { ... }` | Tự động chạy khi giá trị ra khỏi phạm vi (*RAII*); không gọi trực tiếp `x.drop()` mà dùng `std::mem::drop(x)` |
| **Kiểu liên kết trong Trait** | `type Item;` | `trait Iterator { type Item; fn next(&mut self) -> Option<Self::Item>; }` | `using value_type = T;` trong class/traits | Khai báo kiểu phụ thuộc gắn duy nhất với mỗi cài đặt `impl Trait for Type`, giúp chữ ký hàm gọn hơn thêm tham số generic |

---

## 8. Xử lý lỗi

| Rust | Câu lệnh | Ví dụ | Trên C++ | Tác dụng |
| :--- | :--- | :--- | :--- | :--- |
| **Giá trị có thể vắng mặt** | `Option<T>` (`Some` / `None`) | `let x: Option<i32> = Some(10);` | `std::optional<int>` (C++17) / thay thế `nullptr` | Biểu thị giá trị có thể có hoặc không tồn tại an toàn lúc biên dịch; Rust **không có** `null` / `nullptr` |
| **Kết quả có thể lỗi** | `Result<T, E>` (`Ok` / `Err`) | `fn parse(s: &str) -> Result<i32, ParseIntError>` | `std::expected<int, Error>` (C++23) / error code / exception | Cơ chế xử lý lỗi có thể phục hồi chuẩn của Rust (không dùng `try/catch` exception); trình biên dịch cảnh báo nếu bỏ qua `Result` |
| **Toán tử lan truyền lỗi** | `?` | `let text = std::fs::read_to_string("a.txt")?;` | Không có (`if (!res) return std::unexpected(res.error());`) | Trích giá trị nếu là `Ok`/`Some`; nếu `Err`/`None` sẽ `return` lỗi ngay cho hàm gọi (tự chuyển đổi kiểu lỗi qua trait `From`) |
| **Lấy giá trị cưỡng bức** | `.unwrap()` / `.expect()` | `let n = "42".parse::<i32>().expect("Số không hợp lệ");` | `opt.value()` (ném exception nếu rỗng) | Lấy giá trị bên trong `Some`/`Ok`, nhưng gây `panic!` dừng luồng nếu là `None`/`Err` (chủ yếu dùng trong test hoặc bất biến chắc chắn) |
| **Giá trị dự phòng khi lỗi/rỗng** | `.unwrap_or()` / `.unwrap_or_else()` | `let port = env_port.unwrap_or(8080);` | `opt.value_or(8080)` | Trả về giá trị mặc định nếu `None`/`Err` (`unwrap_or_else` nhận closure tính toán lười chỉ khi cần) |
| **Chuỗi biến đổi an toàn** | `.map()` / `.and_then()` | `opt.map(\|x\| x * 2).and_then(check_valid)` | `opt.transform(...)` / `opt.and_then(...)` (C++23) | Biến đổi giá trị trong `Option`/`Result` theo chuỗi gọn gàng, tự động giữ nguyên `None`/`Err` nếu gặp lỗi giữa chừng |
| **Lỗi không thể phục hồi** | `panic!` | `panic!("Trạng thái bất hợp lệ: {val}");` | `std::abort()` / `throw std::logic_error(...)` | Dừng ngay luồng hiện tại kèm thông báo lỗi (mặc định *unwind* stack để chạy `Drop`, hoặc `abort` ngay nếu cấu hình `panic = "abort"`) |

---

## 9. Cấu trúc dữ liệu tiêu chuẩn và Con trỏ thông minh

| Rust | Câu lệnh | Ví dụ | Trên C++ | Tác dụng |
| :--- | :--- | :--- | :--- | :--- |
| **Mảng động** | `Vec<T>` / `vec![]` | `let mut v = vec![1, 2, 3]; v.push(4);` | `std::vector<int>` | Mảng lưu liên tiếp trên *heap*, tự động cấp phát mở rộng dung lượng khi cần |
| **Hàng đợi hai đầu** | `VecDeque<T>` | `let mut q = VecDeque::new(); q.push_front(1); q.pop_back();` | `std::deque<int>` | Hàng đợi vòng (*ring buffer*) hỗ trợ thêm/xóa `O(1)` ở cả hai đầu |
| **Bảng băm khóa-giá trị** | `HashMap<K, V>` | `let mut m = HashMap::new(); m.insert("a", 1);` | `std::unordered_map<std::string, int>` | Lưu cặp khóa-giá trị không thứ tự, tra cứu trung bình `O(1)` (mặc định dùng SipHash chống HashDoS); hỗ trợ `.entry(k).or_insert(v)` |
| **Từ điển có thứ tự (B-Tree)** | `BTreeMap<K, V>` | `let mut m = BTreeMap::new(); m.insert(2, "b");` | `std::map<int, std::string>` (cây đỏ-đen) | Lưu cặp khóa-giá trị luôn sắp xếp theo khóa (`Ord`), tra cứu `O(log n)` và thân thiện cache CPU hơn cây nhị phân |
| **Tập hợp không trùng lặp** | `HashSet<T>` / `BTreeSet<T>` | `let mut s = HashSet::new(); s.insert(10);` | `std::unordered_set<int>` / `std::set<int>` | Lưu tập phần tử duy nhất (`HashSet` không thứ tự `O(1)`, `BTreeSet` có thứ tự `O(log n)`), hỗ trợ hợp/giao/hiệu tập hợp |
| **Hàng đợi ưu tiên (Max-Heap)** | `BinaryHeap<T>` | `let mut h = BinaryHeap::new(); h.push(5);` | `std::priority_queue<int>` | Hàng đợi ưu tiên dạng *max-heap* (`pop()` trả phần tử lớn nhất; bọc `std::cmp::Reverse<T>` để tạo *min-heap*) |
| **Con trỏ sở hữu duy nhất** | `Box<T>` | `let b = Box::new(42);` | `std::unique_ptr<int>` (`Box<T>` không bao giờ null) | Cấp phát dữ liệu trên *heap* với quyền sở hữu duy nhất, dùng cho kiểu đệ quy hoặc bọc `dyn Trait` |
| **Đếm tham chiếu đơn luồng** | `Rc<T>` | `let a = Rc::new(5); let b = Rc::clone(&a);` | Không có chuẩn (nhẹ hơn `std::shared_ptr` vì không atomic) | Chia sẻ quyền sở hữu bất biến trong **cùng một luồng** (không phải `Send`/`Sync`), tự hủy khi bộ đếm tham chiếu về 0 |
| **Đếm tham chiếu đa luồng** | `Arc<T>` | `let a = Arc::new(5); let b = Arc::clone(&a);` | `std::shared_ptr<const int>` | *Atomic Reference Counted* — chia sẻ quyền sở hữu an toàn giữa nhiều luồng (thường kết hợp `Arc<Mutex<T>>` để vừa chia sẻ vừa ghi) |
| **Tham chiếu yếu (Weak)** | `Weak<T>` | `let w = Rc::downgrade(&a); let opt = w.upgrade();` | `std::weak_ptr<int>` (`.lock()`) | Tham chiếu không tăng bộ đếm sở hữu, dùng để phá vòng tham chiếu (*reference cycle*) tránh rò rỉ bộ nhớ với `Rc`/`Arc` |
| **Khả biến nội tại** | `Cell<T>` / `RefCell<T>` | `let c = RefCell::new(5); *c.borrow_mut() += 1;` | Từ khóa `mutable` trên thành viên của class | Cho phép sửa dữ liệu dù chỉ có `&T` (đơn luồng): `Cell` cho kiểu `Copy` (get/set), `RefCell` kiểm tra luật mượn lúc chạy (*runtime*) |
| **Sao chép khi ghi (Copy-on-Write)** | `Cow<'a, T>` | `let mut s: Cow<str> = Cow::Borrowed("hi"); s.to_mut().push('!');` | Không có chuẩn (tự cài đặt Copy-on-Write) | Giữ tham chiếu mượn (`Borrowed`) để tránh cấp phát, chỉ tự động clone sang sở hữu (`Owned`) khi thực sự cần sửa đổi |

---

## 10. Đồng thời và Bất đồng bộ

| Rust | Câu lệnh | Ví dụ | Trên C++ | Tác dụng |
| :--- | :--- | :--- | :--- | :--- |
| **Tạo luồng hệ điều hành** | `std::thread::spawn` + `.join()` | `let h = std::thread::spawn(move \|\| 42); let v = h.join().unwrap();` | `std::thread t(...); t.join();` | Khởi chạy luồng OS mới (closure yêu cầu `'static`); `.join()` đợi luồng hoàn tất và nhận giá trị trả về `Result<T, ...>` |
| **Luồng theo phạm vi** | `std::thread::scope` | `std::thread::scope(\|s\| { s.spawn(\|\| println!("{x}")); });` | `std::jthread` (C++20, tự động join) | Tự động *join* tất cả luồng con trước khi thoát `scope`, cho phép mượn trực tiếp biến cục bộ mà không cần `'static` hay `Arc` |
| **Khóa loại trừ tương hỗ** | `Mutex<T>` | `let m = Mutex::new(0); *m.lock().unwrap() += 1;` | `std::mutex` + `std::lock_guard` | **Bọc trực tiếp dữ liệu `T` bên trong khóa** (không thể đọc/ghi nếu chưa `.lock()`); tự mở khóa khi `MutexGuard` bị hủy (*RAII*) |
| **Khóa đọc-ghi** | `RwLock<T>` | `let r = rw.read().unwrap();` / `let mut w = rw.write().unwrap();` | `std::shared_mutex` + `shared_lock` / `unique_lock` (C++17) | Cho phép nhiều luồng đọc đồng thời (`read()`) hoặc một luồng ghi độc quyền (`write()`), bảo vệ trực tiếp dữ liệu `T` |
| **Kênh truyền thông điệp** | `mpsc::channel()` | `let (tx, rx) = std::sync::mpsc::channel(); tx.send(1)?; let v = rx.recv()?;` | Không có chuẩn (`std::queue` + `mutex` + `condition_variable`) | Kênh *Multi-Producer, Single-Consumer* truyền dữ liệu an toàn giữa các luồng bằng cách chuyển quyền sở hữu (clone `tx` cho nhiều nguồn gửi) |
| **Biến nguyên tử (Lock-free)** | `AtomicUsize`, `AtomicBool`, ... | `cnt.fetch_add(1, Ordering::Relaxed);` | `std::atomic<size_t>`, `std::memory_order_relaxed` | Thao tác nguyên tử không cần khóa mutex với mô hình thứ tự bộ nhớ (`Ordering`) tương đồng chuẩn C++11/C++20 |
| **Trait đánh dấu an toàn luồng** | `Send` / `Sync` | `fn run<T: Send + 'static>(val: T)` | Không có (lập trình viên tự kiểm soát *thread-safety*) | `Send` cho phép chuyển giá trị sang luồng khác; `Sync` cho phép chia sẻ `&T` giữa nhiều luồng (`T: Sync` tương đương `&T: Send`) |
| **Hàm bất đồng bộ** | `async fn` / `async { ... }` | `async fn fetch() -> String { ... }` | C++20 Coroutines (`co_await` / `co_return`) | Trả về `impl Future<Output = T>` đánh giá lười (chỉ thực thi khi được *poll* bởi async runtime như `tokio` hoặc `async-std`) |
| **Chờ tác vụ bất đồng bộ** | `.await` | `let data = fetch().await;` | `auto data = co_await fetch();` (C++20) | Tạm dừng tác vụ hiện tại mà không chặn luồng OS cho đến khi `Future` hoàn tất (chỉ dùng trong hàm/khối `async`) |

---

## 11. Module, Crate và Phạm vi truy cập

| Rust | Câu lệnh | Ví dụ | Trên C++ | Tác dụng |
| :--- | :--- | :--- | :--- | :--- |
| **Khai báo module** | `mod` | `mod math { pub fn add(a: i32, b: i32) -> i32 { a + b } }` / `mod utils;` | `namespace math { ... }` / C++20 `export module` | Tổ chức mã nguồn theo cây module (khai báo nội tuyến `{ ... }` hoặc nạp từ tệp `utils.rs` / `utils/mod.rs`) |
| **Nhập biểu tượng vào phạm vi** | `use` (kèm `as` & `{a, b}`) | `use std::collections::{HashMap as Map, HashSet};` | `using std::unordered_map;` / `namespace fs = std::filesystem;` | Đưa hàm, kiểu, trait hoặc module vào phạm vi hiện tại; hỗ trợ đổi tên (`as`), gộp đường dẫn (`{a, b}`) và nhập tất cả (`*`) |
| **Phạm vi hiển thị (Visibility)** | `pub`, `pub(crate)`, `pub(super)` | `pub struct User { pub id: u64, pub(crate) role: u8 }` | `public:` / `private:` | Mặc định mọi thành phần đều riêng tư trong module; `pub` công khai hoàn toàn, `pub(crate)` nội bộ crate, `pub(super)` cho module cha |
| **Đường dẫn tuyệt đối & tương đối** | `crate::`, `super::`, `self::` | `use crate::config::App; use super::helper;` | `::` (global scope), `#include` tương đối | `crate::` từ gốc crate hiện tại, `super::` lùi lên module cha (`..`), `self::` tham chiếu tới chính module hiện tại |
| **Xuất lại biểu tượng (Re-export)** | `pub use` | `pub use self::internal::Parser;` | `using internal::Parser;` trong namespace công khai / C++20 `export import` | Vừa nhập biểu tượng vào phạm vi hiện tại vừa công khai nó dưới đường dẫn ngắn gọn hơn cho người dùng API bên ngoài |

---

## 12. Macro, Thuộc tính, Unsafe và FFI

| Rust | Câu lệnh | Ví dụ | Trên C++ | Tác dụng |
| :--- | :--- | :--- | :--- | :--- |
| **In ra đầu ra chuẩn (`stdout`)** | `println!` / `print!` | `println!("x = {x}, debug = {v:?}");` | `std::println("x = {}", x);` (C++23) / `std::cout` | In chuỗi định dạng kiểm tra kiểu lúc biên dịch; `{}` dùng `Display`, `{:?}` dùng `Debug`, `println!` tự xuống dòng |
| **In ra luồng lỗi (`stderr`)** | `eprintln!` / `eprint!` | `eprintln!("Lỗi: {err}");` | `std::cerr << "Lỗi: " << err << '\n';` | In thông báo lỗi hoặc log ra luồng *standard error* (`stderr`) với cùng cú pháp định dạng như `println!` |
| **Tạo chuỗi định dạng** | `format!` | `let s = format!("{name}: {score:.2}");` | `std::format("{}: {:.2f}", name, score)` (C++20) | Trả về một `String` mới đã định dạng thay vì in ra màn hình |
| **In gỡ lỗi nhanh** | `dbg!` | `let y = dbg!(x * 2) + 1;` | Không có sẵn (tự viết macro in `__FILE__`, `__LINE__`) | In `[file:line] biểu_thức = giá_trị` ra `stderr` (yêu cầu `Debug`) và trả lại quyền sở hữu giá trị để chèn ngay trong biểu thức |
| **Kiểm tra khẳng định** | `assert!`, `assert_eq!`, `assert_ne!`, `debug_assert!` | `assert_eq!(add(2, 2), 4); debug_assert!(i < len);` | `assert(...)` / `EXPECT_EQ` (GoogleTest) | Gây `panic!` nếu sai (`assert*` chạy cả ở *release*; `debug_assert*` chỉ chạy ở *debug* tương tự `NDEBUG` của C++) |
| **Đánh dấu mã chưa cài / bất khả thi** | `todo!`, `unimplemented!`, `unreachable!` | `fn parse() -> i32 { todo!("Cài đặt sau") }` | `std::unreachable()` (C++23) / `throw std::logic_error(...)` | Trả về kiểu `!` giúp mã vẫn biên dịch trong lúc phác thảo và sẽ `panic!` kèm thông báo rõ ràng nếu thực thi tới |
| **Kiểm tra khớp mẫu trả về `bool`** | `matches!` | `let ok = matches!(c, 'a'..='z' \| 'A'..='Z');` | Không có tương đương trực tiếp | Macro ngắn gọn kiểm tra biểu thức có khớp mẫu (kèm optional `if` guard) hay không, trả về `true`/`false` |
| **Định nghĩa Macro khai báo** | `macro_rules!` | `macro_rules! say { ($x:expr) => { println!("{}", $x); }; }` | `#define SAY(x) ...` (nhưng Rust macro an toàn cú pháp) | Macro hoạt động trên cây cú pháp (*AST*) và có tính vệ sinh (*hygienic*), tránh lỗi thay thế văn bản như `#define` C++ |
| **Tự động sinh cài đặt Trait** | `#[derive(...)]` | `#[derive(Debug, Clone, PartialEq, Default)]` | `= default` (constructor, `operator==` C++20) | Procedural macro tự sinh mã cài đặt chuẩn cho các trait phổ biến ngay trên `struct`/`enum` |
| **Khai báo Unit Test** | `#[test]` / `#[cfg(test)]` | `#[cfg(test)] mod tests { #[test] fn ok() { assert_eq!(2 + 2, 4); } }` | Framework ngoài (GoogleTest `TEST(...)`, Catch2) | Đánh dấu hàm kiểm thử chạy bằng `cargo test`; `#[cfg(test)]` chỉ biên dịch mã test khi chạy kiểm thử |
| **Biên dịch có điều kiện** | `#[cfg(...)]` | `#[cfg(target_os = "linux")] fn init() {}` | `#ifdef __linux__ ... #endif` | Bật hoặc tắt đoạn mã theo hệ điều hành, kiến trúc CPU hoặc *feature flag* của Cargo lúc biên dịch |
| **Điều khiển cảnh báo biên dịch** | `#[allow(...)]` / `#[warn(...)]` | `#[allow(dead_code)] fn helper() {}` | `#pragma GCC diagnostic ignored "-W..."` / `[[maybe_unused]]` | Tắt (`allow`), cảnh báo (`warn`), hoặc báo lỗi (`deny`) cho các lint của `rustc` và `clippy` |
| **Khối không an toàn & Con trỏ thô** | `unsafe`, `*const T`, `*mut T` | `let p: *const i32 = &x; let v = unsafe { *p };` | Thao tác con trỏ thô `const int*` / `int*` mặc định | Khoanh vùng nơi lập trình viên tự đảm bảo an toàn bộ nhớ: giải tham chiếu raw pointer, gọi `unsafe`/FFI, đọc/ghi `static mut` hoặc `union` |
| **Giao tiếp C / FFI** | `extern "C"` & `#[no_mangle]` | `#[no_mangle] pub extern "C" fn add(a: i32, b: i32) -> i32 { a + b }` | `extern "C" int add(int a, int b);` | Dùng ABI của C để gọi thư viện C/C++ hoặc xuất hàm Rust; `#[no_mangle]` giữ nguyên tên ký hiệu (ở Rust 2024 dùng `#[unsafe(no_mangle)]`) |

---

## 13. Câu lệnh biên dịch và Quản lý dự án

| Rust | Câu lệnh | Ví dụ | Trên C++ | Tác dụng |
| :--- | :--- | :--- | :--- | :--- |
| **Biên dịch trực tiếp 1 tệp** | `rustc` | `rustc main.rs` | `g++ main.cpp -o main` / `clang++ main.cpp` | Gọi trực tiếp trình biên dịch Rust để tạo tệp thực thi từ một tệp `.rs` độc lập (ví dụ `main.rs`) |
| **Tạo dự án Cargo mới** | `cargo new` / `cargo init` | `cargo new my_app` / `cargo init` (`--lib` cho thư viện) | Tạo thư mục + `CMakeLists.txt` thủ công | Khởi tạo dự án chuẩn gồm `Cargo.toml` và `src/main.rs` (`new` tạo thư mục mới, `init` khởi tạo trong thư mục hiện tại) |
| **Kiểm tra lỗi biên dịch nhanh** | `cargo check` | `cargo check` | `g++ -fsyntax-only main.cpp` | Kiểm tra cú pháp, kiểu và *borrow checker* mà không sinh mã máy, nhanh hơn nhiều so với `cargo build` |
| **Biên dịch chế độ Debug** | `cargo build` | `cargo build` | `cmake --build build` (mặc định Debug) | Biên dịch bản *debug* (biên dịch nhanh, kèm thông tin gỡ lỗi và kiểm tra tràn số), xuất vào `target/debug/` |
| **Biên dịch tối ưu Release** | `cargo build --release` | `cargo build --release` | `cmake -DCMAKE_BUILD_TYPE=Release` / `g++ -O3` | Biên dịch với tối ưu hóa cao cho sản xuất/đo hiệu năng, xuất vào `target/release/` |
| **Biên dịch và chạy chương trình** | `cargo run` | `cargo run -- arg1 arg2` | `cmake --build build && ./build/app arg1 arg2` | Tự động biên dịch lại nếu có thay đổi rồi chạy chương trình; tham số sau `--` được truyền thẳng vào ứng dụng |
| **Chạy bộ kiểm thử** | `cargo test` | `cargo test test_name -- --nocapture` | `ctest --output-on-failure` | Biên dịch và chạy toàn bộ *unit test*, *integration test* và *doc test* (`-- --nocapture` để hiển thị `println!`) |
| **Thêm thư viện phụ thuộc** | `cargo add` | `cargo add serde --features derive` | `vcpkg install` / `conan install` / `FetchContent` | Tự động thêm crate từ `crates.io` kèm phiên bản tương thích vào `[dependencies]` trong `Cargo.toml` |
| **Định dạng mã nguồn chuẩn** | `cargo fmt` | `cargo fmt` (hoặc `cargo fmt --check`) | `clang-format -i` | Tự động căn chỉnh mã nguồn theo chuẩn phong cách chính thức của Rust (`rustfmt`) |
| **Phân tích tĩnh & Gợi ý tối ưu** | `cargo clippy` | `cargo clippy -- -D warnings` | `clang-tidy` / `cppcheck` | Chạy bộ *linter* chính thức phát hiện lỗi tiềm ẩn, mã thừa và gợi ý cách viết chuẩn Rust (*idiomatic Rust*) |
| **Sinh và mở tài liệu API** | `cargo doc --open` | `cargo doc --no-deps --open` | `doxygen Doxyfile` | Biên dịch chú thích tài liệu (`///`, `//!`) thành trang HTML và mở trên trình duyệt (`--no-deps` bỏ qua thư viện phụ thuộc) |
| **Xóa thư mục biên dịch** | `cargo clean` | `cargo clean` | `rm -rf build` / `cmake --build build --target clean` | Xóa toàn bộ tệp biên dịch trung gian trong thư mục `target/` để giải phóng dung lượng hoặc biên dịch sạch lại từ đầu |

