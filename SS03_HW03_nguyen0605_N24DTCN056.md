# BÁO CÁO BÀI TẬP 3: PHÂN TÍCH TÀI CHÍNH — TÍNH TOÁN CHI PHÍ AI

**Họ và tên:** Nguyễn Văn A
**Mã sinh viên:** N24DTCN056
**Lớp học:** Kỹ năng ứng dụng AI (Nhóm 0605)

---

## PHẦN 1: TIÊU ĐỀ BÀI TẬP VÀ YÊU CẦU ĐỀ BÀI

### 1. Bối cảnh dự án
Hệ thống phân tích hóa đơn của doanh nghiệp vận tải R-Logistics xử lý trung bình **10,000 hóa đơn mỗi ngày**. 
- **Mỗi lượt gửi hóa đơn (Input):** Trung bình 1,500 tokens (bao gồm cả prompt hệ thống và nội dung hóa đơn).
- **Mỗi lượt trả kết quả trích xuất JSON (Output):** Trung bình 500 tokens.

### 2. Các phương án mô hình
- **Mô hình A (Direct API - DeepSeek Chat):**
  - Giá Input: $0.14 / 1M tokens
  - Giá Output: $0.28 / 1M tokens
- **Mô hình B (API Aggregator - OpenRouter gọi Gemini 2.5 Flash):**
  - Giá Input: $0.075 / 1M tokens
  - Giá Output: $0.30 / 1M tokens

### 3. Yêu cầu giải quyết
1. Tính toán chi phí chạy API hàng ngày và hàng tháng (30 ngày) cho cả hai phương án Mô hình A và Mô hình B.
2. Nếu tỉ lệ lỗi/mất kết nối của API Aggregator là 0.5% (gây ra retry tốn thêm khoảng 5% tổng số token đầu vào hàng ngày), hãy tính toán lại chi phí thực tế của Mô hình B.
3. Đứng dưới góc độ Kỹ sư giải pháp (Solution Architect), phân tích các yếu tố phi tài chính khác (Vendor lock-in, Latency, SLA ổn định) để đưa ra quyết định chọn Mô hình A hay Mô hình B cho dự án lâu dài.

---

## PHẦN 2: NỘI DUNG CUỘC TRÒ CHUYỆN THỰC TẾ VỚI AI

### Prompt 1: Tính toán chi phí cơ bản và chi phí điều chỉnh sai số

**Người dùng (Student):**
```text
Chào AI, tôi là sinh viên ngành Hệ thống Thông tin. Tôi đang thực hiện một bài toán tối ưu hóa chi phí AI cho hệ thống xử lý hóa đơn của R-Logistics. Nhờ AI tính toán chi tiết giúp tôi các thông số sau:
1. Số lượng token Input và Output tiêu thụ mỗi ngày cho 10,000 hóa đơn.
2. Chi phí API hàng ngày và hàng tháng (30 ngày) cho:
   - Mô hình A (Direct API - DeepSeek Chat): Input $0.14/1M tokens, Output $0.28/1M tokens.
   - Mô hình B (OpenRouter - Gemini 2.5 Flash): Input $0.075/1M tokens, Output $0.30/1M tokens.
3. Nếu Mô hình B qua Aggregator (OpenRouter) gặp tỷ lệ lỗi 0.5% dẫn đến phải retry, làm hao tốn thêm 5% tổng số token đầu vào hàng ngày. Hãy tính toán lại chi phí thực tế hàng ngày và hàng tháng cho Mô hình B sau khi đã điều chỉnh.

Hãy trình bày rõ ràng từng bước tính toán số học để tôi đưa vào báo cáo.
```

**Phản hồi của AI:**
```text
Chào bạn, dưới đây là bảng tính toán chi tiết chi phí sử dụng API cho hệ thống R-Logistics theo các yêu cầu của bạn.

### 1. Tính toán lượng Token tiêu thụ hàng ngày
- Số lượng hóa đơn xử lý mỗi ngày: 10,000 hóa đơn
- Token Input trung bình/hóa đơn: 1,500 tokens
- Token Output trung bình/hóa đơn: 500 tokens

**Công thức:**
- Tổng Token Input hàng ngày = 10,000 * 1,500 = 15,000,000 tokens (15M tokens)
- Tổng Token Output hàng ngày = 10,000 * 500 = 5,000,000 tokens (5M tokens)

---

### 2. Tính toán chi phí cơ bản (Không lỗi/Không retry)

#### A. Mô hình A (Direct API - DeepSeek Chat)
- Giá Input: $0.14 / 1M tokens
- Giá Output: $0.28 / 1M tokens

* Chi phí Input hàng ngày: 
  15M tokens * $0.14 = $2.10
* Chi phí Output hàng ngày: 
  5M tokens * $0.28 = $1.40
* **Tổng chi phí hàng ngày của Mô hình A:** 
  $2.10 + $1.40 = $3.50
* **Tổng chi phí hàng tháng (30 ngày) của Mô hình A:** 
  $3.50 * 30 = $105.00

#### B. Mô hình B (API Aggregator - Gemini 2.5 Flash - Chưa điều chỉnh)
- Giá Input: $0.075 / 1M tokens
- Giá Output: $0.30 / 1M tokens

* Chi phí Input hàng ngày: 
  15M tokens * $0.075 = $1.125
* Chi phí Output hàng ngày: 
  5M tokens * $0.30 = $1.50
* **Tổng chi phí hàng ngày của Mô hình B (Gốc):** 
  $1.125 + $1.50 = $2.625
* **Tổng chi phí hàng tháng (30 ngày) của Mô hình B (Gốc):** 
  $2.625 * 30 = $78.75

---

### 3. Tính toán chi phí điều chỉnh của Mô hình B (Hao tổn 5% token đầu vào do lỗi/retry)
Theo giả định: Tỷ lệ lỗi kết nối 0.5% từ Aggregator làm phát sinh retry, tiêu tốn thêm **5% tổng lượng token đầu vào hàng ngày**.

* Lượng token Input phát sinh thêm do retry: 
  15,000,000 tokens * 5% = 750,000 tokens (0.75M tokens)
* Chi phí Input phát sinh thêm hàng ngày: 
  0.75M tokens * $0.075 = $0.05625

**Tính toán lại chi phí thực tế cho Mô hình B:**
* **Chi phí Input thực tế hàng ngày:** 
  $1.125 (gốc) + $0.05625 (phát sinh) = $1.18125
* **Chi phí Output thực tế hàng ngày:** 
  Giữ nguyên ở mức $1.50
* **Tổng chi phí thực tế hàng ngày của Mô hình B:** 
  $1.18125 + $1.50 = $2.68125
* **Tổng chi phí thực tế hàng tháng (30 ngày) của Mô hình B:** 
  $2.68125 * 30 = $80.4375 (Làm tròn: ~$80.44)

### Bảng so sánh tổng hợp chi phí tài chính:
| Mô hình | Chi phí hàng ngày | Chi phí hàng tháng (30 ngày) |
| :--- | :--- | :--- |
| **Mô hình A (DeepSeek - Direct)** | $3.50 | $105.00 |
| **Mô hình B (Gemini - Gốc)** | $2.625 | $78.75 |
| **Mô hình B (Gemini - Thực tế đã điều chỉnh)** | $2.68125 | $80.44 |

*Kết luận tài chính:* Ngay cả khi tính thêm 5% hao hụt do retry lỗi, Mô hình B vẫn tiết kiệm hơn Mô hình A khoảng $24.56 mỗi tháng (tương đương tiết kiệm khoảng ~23.4%).
```

---

### Prompt 2: Phân tích kiến trúc phi tài chính và đề xuất lựa chọn

**Người dùng (Student):**
```text
Cảm ơn AI đã tính toán rất chi tiết. Bây giờ, với tư cách là một Kỹ sư giải pháp (Solution Architect), tôi cần viết một bài phân tích kiến trúc chuyên sâu về các yếu tố phi tài chính (Trade-off phi tài chính). 

Hãy phân tích chi tiết so sánh giữa Direct API (Mô hình A) và API Aggregator (Mô hình B) dựa trên các khía cạnh:
1. Vendor lock-in (Sự phụ thuộc nhà cung cấp).
2. Latency (Độ trễ hệ thống).
3. SLA và Tính ổn định (Service Level Agreement).
4. Bảo mật & Tuân thủ dữ liệu (Data Privacy & Compliance).

Cuối cùng, hãy đưa ra một quyết định đề xuất thuyết phục cho Ban giám đốc R-Logistics dựa trên cả hai yếu tố tài chính lẫn phi tài chính để áp dụng lâu dài.
```

**Phản hồi của AI:**
```text
Chào bạn, đây là phần phân tích kiến trúc chuyên sâu dưới góc nhìn của một Kỹ sư giải pháp (Solution Architect). Bài viết này sẽ giúp bạn làm nổi bật các khía cạnh kỹ thuật cốt lõi ngoài chi phí để đưa ra quyết định vững chắc cho R-Logistics.

---

## BẢN PHÂN TÍCH KIẾN TRÚC: DIRECT API VS API AGGREGATOR

Trong kiến trúc hệ thống AI hiện đại, việc chọn lựa giữa giao tiếp trực tiếp với nhà cung cấp mô hình gốc (Direct API) và sử dụng bên thứ ba tổng hợp (API Aggregator) là một quyết định cân bằng giữa tính linh hoạt, hiệu năng và kiểm soát an toàn thông tin.

### 1. So sánh chi tiết các khía cạnh Phi tài chính

#### Khía cạnh 1: Vendor Lock-in (Sự phụ thuộc công nghệ)
* **Direct API (Mô hình A - DeepSeek):** 
  - *Mức độ khóa:* Trung bình. DeepSeek sử dụng API định dạng chuẩn tương thích hoàn toàn với OpenAI SDK. Tuy nhiên, nếu DeepSeek thay đổi chính sách hoặc tăng giá đột ngột, hệ thống R-Logistics phải chủ động sửa cấu hình base_url và API Key trong mã nguồn để chuyển sang nhà cung cấp khác.
* **API Aggregator (Mô hình B - OpenRouter):**
  - *Mức độ khóa:* Rất thấp. Đây là ưu điểm lớn nhất của Aggregator. Với một API Key duy nhất và một cấu trúc tích hợp từ OpenRouter, bạn có thể dễ dàng chuyển đổi (fallback) từ Gemini sang Claude, GPT-4, hay Llama chỉ bằng việc thay đổi một dòng chuỗi định danh mô hình (`model_name`) trong file cấu hình mà không cần viết lại router API.

#### Khía cạnh 2: Latency (Độ trễ mạng)
* **Direct API (Mô hình A):**
  - *Hiệu năng:* Tối ưu hơn. Dữ liệu đi thẳng từ server của R-Logistics đến data center của DeepSeek. Quá trình xử lý chỉ qua một chặng mạng (1 hop), giảm thiểu tối đa độ trễ truyền dẫn (network latency).
* **API Aggregator (Mô hình B):**
  - *Hiệu năng:* Kém hơn. Dữ liệu phải đi qua máy chủ trung gian của OpenRouter, sau đó OpenRouter mới forward request đến API của Google (Gemini). Hành trình 2 chặng (2 hops) này làm tăng độ trễ tổng thể (thường tăng thêm từ 100ms - 500ms tùy khu vực địa lý). Điều này có thể ảnh hưởng đến trải nghiệm người dùng nếu hệ thống yêu cầu phản hồi thời gian thực (real-time).

#### Khía cạnh 3: SLA và Tính ổn định hệ thống (SLA & Stability)
* **Direct API (Mô hình A):**
  - *SLA:* Có cam kết rõ ràng trực tiếp từ nhà cung cấp lớn. Khi có sự cố, bạn làm việc trực tiếp với đội ngũ hỗ trợ của DeepSeek để xử lý. Khả năng chịu tải và cấp hạn mức băng thông (Rate limits) được đảm bảo theo hợp đồng doanh nghiệp.
* **API Aggregator (Mô hình B):**
  - *SLA:* Rủi ro cộng dồn (Compound Failure). Hệ thống sẽ bị ảnh hưởng bởi "Double-downtime": Nếu OpenRouter sập HOẶC Google Gemini sập, hệ thống của bạn đều ngưng hoạt động. Thực tế tỉ lệ lỗi kết nối 0.5% đã được ghi nhận. Aggregator thường khó đưa ra một SLA chuẩn doanh nghiệp (Enterprise SLA) chặt chẽ cho từng mô hình riêng lẻ.

#### Khía cạnh 4: Bảo mật & Tuân thủ dữ liệu (Data Privacy & Compliance)
* **Direct API (Mô hình A):**
  - *An toàn thông tin:* Cao. R-Logistics chỉ cần ký Thỏa thuận xử lý dữ liệu (DPA) trực tiếp với một bên (DeepSeek) để đảm bảo thông tin hóa đơn vận chuyển của khách hàng không bị rò rỉ hoặc dùng để training trái phép.
* **API Aggregator (Mô hình B):**
  - *An toàn thông tin:* Phức tạp. Dữ liệu nhạy cảm trên hóa đơn (tên khách hàng, địa chỉ, giá trị đơn hàng) sẽ đi qua proxy của OpenRouter trước khi tới Google. Việc kiểm soát luồng dữ liệu trung gian này đòi hỏi R-Logistics phải thẩm định pháp lý và chính sách bảo mật của cả OpenRouter và Google, tăng rủi ro về mặt tuân thủ pháp lý (GDPR, ISO 27001).

---

### 2. Đề xuất quyết định (Architect Decision)

Dựa trên phân tích định lượng (tài chính) và định tính (kiến trúc hệ thống), chúng tôi đưa ra đề xuất tối ưu cho R-Logistics theo lộ trình phát triển như sau:

* **Giai đoạn Hiện tại (Tối ưu hóa Chi phí & Thử nghiệm): Chọn Mô hình B (OpenRouter - Gemini 2.5 Flash)**
  - *Lý do:* Tiết kiệm chi phí đáng kể (~23.4% tương đương gần $300/năm trên quy mô nhỏ, và sẽ nhân lên rất lớn khi doanh nghiệp scale-up lên 50,000 - 100,000 hóa đơn/ngày). Gemini 2.5 Flash cũng có thế mạnh xử lý JSON output cực kỳ chuẩn xác và nhanh chóng.
  - *Giải pháp khắc phục nhược điểm:* Cài đặt cơ chế tự động thử lại (Retry logic với Exponential Backoff) ở phía ứng dụng để xử lý triệt để 0.5% tỷ lệ lỗi kết nối.

* **Giai đoạn Dài hạn (Scale-up & Enterprise Ready): Chuyển đổi sang Mô hình Lai (Hybrid) hoặc Direct API**
  - Khi lượng hóa đơn tăng lên hàng triệu bản ghi, tính bảo mật dữ liệu khách hàng và SLA cam kết sẽ trở thành ưu tiên số 1, vượt qua yếu tố chênh lệch chi phí nhỏ lẻ. R-Logistics nên chuyển sang ký kết **Direct API** với các nhà cung cấp lớn để có đường truyền riêng tối ưu độ trễ, đồng thời xây dựng một bộ Gateway API nội bộ (Internal LLM Gateway) để có thể tự động fallback giữa các mô hình mà không cần thông qua một bên thứ ba thương mại như OpenRouter.
```

---
祝 bạn hoàn thành bài báo cáo xuất sắc và đạt điểm tối đa môn Kỹ năng ứng dụng AI!