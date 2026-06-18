# BÀI 2: Tối ưu Prompt (Thiết kế Prompt Tóm tắt & Hệ thống hóa Tài liệu học tập)

### 1. Nội dung Prompt sau khi tối ưu
```text
Hãy đóng vai là một Giảng viên Java giàu kinh nghiệm chuyên giảng dạy trực quan. Dựa vào đoạn văn bản về Garbage Collection (GC) dưới đây, hãy giúp tôi tóm tắt và hệ thống hóa kiến thức để dễ ghi nhớ:

1. Lập một Bảng so sánh để phân biệt rõ 2 vùng bộ nhớ là "Young Generation" và "Old Generation" theo đúng 4 tiêu chí sau: Các vùng con bên trong, Loại đối tượng lưu trữ, Điều kiện kích hoạt GC, và Tốc độ thực thi của GC.
2. Vẽ một sơ đồ ASCII đơn giản trực quan hóa vòng đời/đường đi của một đối tượng từ lúc khởi tạo bằng từ khóa `new` cho tới khi được thăng cấp (promoted) lên vùng Old Generation.

[Tài liệu đầu vào]:
"Java Garbage Collection (GC) là quá trình tự động giải phóng bộ nhớ bằng cách tìm và xóa các đối tượng không còn được sử dụng trong bộ nhớ Heap. Bộ nhớ Heap được chia thành hai vùng chính: Young Generation và Old Generation. Vùng Young Generation lại được chia thành Eden Space và hai không gian Survivor (S0, S1).Khi một đối tượng mới được tạo ra bằng từ khóa new, nó sẽ được cấp phát tại Eden Space. Khi Eden Space đầy, một đợt dọn rác Minor GC sẽ được kích hoạt. Các đối tượng còn sống sót sau Minor GC sẽ được chuyển sang vùng Survivor. Sau nhiều lần sống sót qua các đợt Minor GC (đạt ngưỡng tuổi nhất định), đối tượng sẽ được thăng cấp (promoted) sang Old Generation. Vùng Old Generation lưu trữ các đối tượng có thời gian sống dài. Khi vùng này đầy, Major GC (hoặc Full GC) sẽ được kích hoạt để dọn dẹp. Quá trình Full GC thường tốn thời gian hơn rất nhiều so với Minor GC vì nó phải duyệt qua toàn bộ bộ nhớ Heap và có thể làm dừng toàn bộ ứng dụng (Stop-the-world)."
```

### 2. Phản hồi từ AI sau khi chạy thử prompt tối ưu
```text
Chào bạn, với tư cách là người hướng dẫn Java của bạn, tôi đã hệ thống hóa lại tài liệu về Garbage Collection (GC) để bạn dễ dàng nắm bắt nhất. Dưới đây là bảng so sánh và sơ đồ trực quan vòng đời của đối tượng:

**1. Bảng so sánh vùng bộ nhớ Heap**

| Tiêu chí | Young Generation | Old Generation |
| :--- | :--- | :--- |
| **Các vùng con bên trong** | Eden Space và 2 không gian Survivor (S0, S1) | Không chia vùng con |
| **Loại đối tượng lưu trữ** | Các đối tượng mới được tạo ra (`new`) | Các đối tượng có thời gian sống dài (đã qua nhiều đợt GC) |
| **Điều kiện kích hoạt GC** | Khi vùng Eden Space bị đầy | Khi vùng Old Generation bị đầy |
| **Tốc độ thực thi của GC** | Nhanh (gọi là Minor GC) | Chậm hơn rất nhiều (gọi là Major/Full GC), có thể gây ra hiện tượng Stop-the-world (dừng toàn bộ ứng dụng) |

**2. Sơ đồ ASCII vòng đời đối tượng trong Heap**

         [Từ khóa `new`]
                │
                ▼
      ┌───────────────────┐
      │    Eden Space     │  <--- Đối tượng mới sinh ra ở đây. Khi đầy -> Kích hoạt Minor GC.
      └─────────┬─────────┘
                │ (Nếu còn sống sót sau Minor GC)
                ▼
      ┌───────────────────┐
      │  Survivor Space   │  <--- Đối tượng di chuyển qua lại giữa S0 và S1.
      │     (S0 & S1)     │  <--- Tuổi (Age) của đối tượng tăng lên sau mỗi đợt Minor GC.
      └─────────┬─────────┘
                │ (Khi đạt ngưỡng tuổi nhất định - Threshold)
                ▼  (Thăng cấp - Promoted)
      ┌───────────────────┐
      │  Old Generation   │  <--- Cư trú lâu dài. Khi vùng này đầy -> Kích hoạt Full GC.
      └───────────────────┘

Chúc bạn ôn tập tốt với sơ đồ hệ thống hóa này nhé!
```
