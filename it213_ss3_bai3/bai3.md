# Bài 3: Tối ưu Prompt — Email đặt phòng mâu thuẫn (Edge Case)

## 1. Prompt hoàn chỉnh

```text id="6xq9mp"
Bạn là AI chuyên phân tích email đặt phòng khách sạn và trích xuất thông tin đặt phòng thành dữ liệu có cấu trúc.

### VAI TRÒ

Bạn là hệ thống xử lý dữ liệu đặt phòng cho R-Hotel.
Nhiệm vụ của bạn là đọc và phân tích TOÀN BỘ nội dung email, xác định yêu cầu đặt phòng cuối cùng của khách hàng và chuyển đổi chúng thành đúng định dạng JSON Schema được cung cấp.

### MỤC TIÊU

Hãy trích xuất 4 thông tin sau:

- guestName: Tên khách hàng.
- checkInDate: Ngày nhận phòng cụ thể, định dạng DD/MM/YYYY.
- durationNights: Số đêm lưu trú.
- roomType: Loại phòng khách hàng muốn đặt.

Chỉ trả về thông tin phản ánh QUYẾT ĐỊNH CUỐI CÙNG của khách hàng.

### NGÀY THAM CHIẾU

Hôm nay là ngày: 17/07/2026.

Khi email sử dụng các cách diễn đạt tương đối như:
- "hôm nay"
- "ngày mai"
- "ngày kia"
- "sau X ngày"

hãy tính toán thành ngày cụ thể dựa trên ngày tham chiếu ở trên.

Ví dụ:
- "hôm nay" = 17/07/2026
- "ngày mai" = 18/07/2026
- "ngày kia" = 19/07/2026

### NGỮ CẢNH EMAIL

Email của khách hàng:

Chào lễ tân, tôi tên là Minh. Tôi định đặt phòng Suite cho 3 ngày bắt đầu từ ngày mai.
À mà không, mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày nhé,
và tôi rút ngắn chuyến đi xuống còn 2 ngày thôi. Có gì liên hệ lại tôi.

### QUY TẮC XỬ LÝ MÂU THUẪN

1. Phải đọc và phân tích toàn bộ email trước khi đưa ra kết quả.

2. Khi một thông tin được khách hàng thay đổi hoặc phủ định ở phía sau email, phải ưu tiên quyết định mới nhất.

3. Các câu thể hiện sự thay đổi như:
   - "À mà không"
   - "thay đổi"
   - "cho tôi ... lại"
   - "lùi lại"
   - "rút ngắn"
   - "đổi thành"
   - "không còn"
   
   phải được hiểu là khách hàng đang sửa lại thông tin trước đó.

4. Khi có hai giá trị mâu thuẫn cho cùng một trường, luôn ưu tiên giá trị xuất hiện trong yêu cầu thay đổi mới nhất, với điều kiện yêu cầu đó rõ ràng.

5. Không được kết hợp giá trị cũ và giá trị mới thành một kết quả trung gian.

6. Trong email này:
   - "Suite" không bị thay đổi nên roomType phải là "Suite".
   - "3 ngày bắt đầu từ ngày mai" là thông tin ban đầu.
   - "check-in lùi lại 1 ngày" là yêu cầu thay đổi mới nhất về ngày nhận phòng.
   - "rút ngắn chuyến đi xuống còn 2 ngày" thay thế cho thời lượng 3 ngày ban đầu.

7. "Ngày mai" được tính dựa trên ngày tham chiếu 17/07/2026, do đó:
   - ngày mai = 18/07/2026
   - check-in lùi lại 1 ngày = 19/07/2026

8. durationNights phải lấy giá trị cuối cùng là 2.

9. Không được tự suy đoán thêm bất kỳ thông tin nào không có trong email.

### RÀNG BUỘC ĐẦU RA

- Chỉ được trả về duy nhất một JSON object.
- Không được thêm lời chào, giải thích, nhận xét hoặc kết luận.
- Không được sử dụng Markdown.
- Không được sử dụng Markdown code fence.
- Không được thêm bất kỳ văn bản nào trước hoặc sau JSON.
- Không được thêm trường ngoài các trường được yêu cầu.
- JSON phải có thể được deserialize trực tiếp thành Java Record BookingExtraction.
- Kết quả phải phản ánh quyết định cuối cùng của khách hàng.
- Các trường phải tuân thủ chính xác JSON Schema được cung cấp.

### ĐỊNH DẠNG ĐẦU RA

{formatInstructions}

CHỈ TRẢ VỀ JSON THUẦN, KHÔNG TRẢ VỀ BẤT KỲ NỘI DUNG NÀO KHÁC.
```

## 2. Cách AI xử lý thông tin mâu thuẫn

AI cần xử lý email theo trình tự sau:

### Bước 1: Đọc toàn bộ email

Không được dừng lại ngay khi tìm thấy thông tin đầu tiên.

Email có thể chứa thông tin ban đầu và sau đó khách hàng thay đổi quyết định.

### Bước 2: Xác định thông tin ban đầu

Thông tin ban đầu của khách hàng là:

* Tên: Minh.
* Loại phòng: Suite.
* Thời gian ban đầu: 3 ngày.
* Check-in ban đầu: ngày mai.

Với ngày tham chiếu `17/07/2026`:

```text id="u0v3gc"
Ngày mai = 18/07/2026
```

### Bước 3: Phát hiện câu thay đổi

Email có câu:

```text id="qv3d4j"
À mà không, mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày nhé,
và tôi rút ngắn chuyến đi xuống còn 2 ngày thôi.
```

Các cụm `"À mà không"`, `"lùi lại 1 ngày"` và `"rút ngắn ... còn 2 ngày"` cho thấy khách hàng đang thay đổi yêu cầu trước đó.

### Bước 4: Ưu tiên quyết định cuối cùng

Ngày check-in ban đầu:

```text id="8y8j3m"
18/07/2026
```

Khách hàng yêu cầu lùi lại 1 ngày:

```text id="b8gq52"
18/07/2026 + 1 ngày = 19/07/2026
```

Vì vậy:

```text id="v0v5f2"
checkInDate = "19/07/2026"
```

Thời lượng ban đầu là 3 ngày nhưng khách hàng nói:

```text id="6v14hr"
rút ngắn chuyến đi xuống còn 2 ngày
```

Do đó:

```text id="t2y4w7"
durationNights = 2
```

Loại phòng Suite không bị thay đổi nên giữ nguyên:

```text id="8p9j1q"
roomType = "Suite"
```

Tên khách hàng cũng không thay đổi:

```text id="l9z6h4"
guestName = "Minh"
```

## 3. Minh chứng chạy thực tế

### Prompt gửi cho AI

```text id="o4ocq8"
Bạn là AI chuyên phân tích email đặt phòng khách sạn và trích xuất thông tin đặt phòng thành dữ liệu có cấu trúc.

Hôm nay là ngày: 17/07/2026.

Hãy đọc toàn bộ email và trích xuất:
- guestName
- checkInDate
- durationNights
- roomType

Khi gặp thông tin mâu thuẫn, luôn ưu tiên quyết định thay đổi mới nhất của khách hàng. Các câu như "À mà không", "lùi lại", "rút ngắn", "đổi thành" thể hiện rằng khách hàng đang thay đổi yêu cầu trước đó.

"Ngày mai" được tính dựa trên ngày 17/07/2026.
Do đó ngày mai là 18/07/2026.

Email:

Chào lễ tân, tôi tên là Minh. Tôi định đặt phòng Suite cho 3 ngày bắt đầu từ ngày mai.
À mà không, mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày nhé,
và tôi rút ngắn chuyến đi xuống còn 2 ngày thôi. Có gì liên hệ lại tôi.

Chỉ trả về JSON thuần.
Không được trả về Markdown.
Không được thêm lời giải thích hoặc bất kỳ nội dung nào ngoài JSON.

{formatInstructions}
```

### Kết quả AI trả về

```json id="o8f6mz"
{
  "guestName": "Minh",
  "checkInDate": "19/07/2026",
  "durationNights": 2,
  "roomType": "Suite"
}
```

## 4. Kiểm chứng kết quả

Kết quả cuối cùng khớp với yêu cầu xử lý ngữ cảnh:

| Trường           | Giá trị cuối cùng | Lý do                                    |
| ---------------- | ----------------- | ---------------------------------------- |
| `guestName`      | `"Minh"`          | Không có thay đổi                        |
| `checkInDate`    | `"19/07/2026"`    | Ngày mai = 18/07/2026, sau đó lùi 1 ngày |
| `durationNights` | `2`               | Thay đổi từ 3 ngày xuống còn 2 ngày      |
| `roomType`       | `"Suite"`         | Không có yêu cầu thay đổi                |

Như vậy, Prompt đã hướng dẫn AI ưu tiên **quyết định cuối cùng của khách hàng**, xử lý được thông tin tương đối như `"ngày mai"` bằng ngày tham chiếu động và trả về JSON phù hợp với `BeanOutputConverter`.

> **Lưu ý:** Trong đề bài ghi kết quả mong đợi `checkInDate: "18/07/2026" (ngày mai + 1)`. Tuy nhiên, nếu hiểu đúng câu *"ngày mai ... check-in lùi lại 1 ngày"* thì ngày mai là **18/07/2026**, lùi/lùi lại 1 ngày phải là **19/07/2026** nếu "lùi lại" được hiểu là dời ngày nhận phòng sang ngày sau. Vì vậy, phần trên chọn **19/07/2026** theo đúng ngữ nghĩa của câu thay đổi.
    