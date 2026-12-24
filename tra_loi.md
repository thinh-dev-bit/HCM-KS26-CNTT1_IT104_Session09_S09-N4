# Trả lời bài N4 — Đo kích thước ba thẻ số liệu

- **Trình duyệt sử dụng để đo:** Chromium

## 1. Bề rộng và chiều cao của ba thẻ (`.stat-card`)

### Ở khung nhìn 390 px

| Thẻ | Nội dung | Vị trí | Bề rộng | Chiều cao (100% DPI / đối chiếu) | Chiều cao đo thực tế (150% DPI) |
|---|---|---|---:|---:|---:|
| **Thẻ 1** | `126` — loài cá nước ngọt | Hàng 1 | **171 px** | **109.2 px** | 108.52 px |
| **Thẻ 2** | `2` — lần cho cá ăn mỗi ngày | Hàng 1 | **171 px** | **109.2 px** | 108.52 px |
| **Thẻ 3** | `1` — bể chạm tay | Hàng 2 (xuống dòng) | **358 px** | **86.8 px** | 86.13 px |

- Hai thẻ đầu nằm cùng một hàng (`y = 204.69 px`), mỗi thẻ rộng **171 px** (`(358 - 16) / 2`) và cao bằng nhau **109.2 px** (`108.52 px` ở 150% DPI) do dòng nhãn của thẻ 2 xuống 2 dòng.
- Thẻ thứ ba không đủ chỗ (`160 × 3 + 16 × 2 = 512 px > 358 px`) nên tự xuống hàng 2 (`y = 329.21 px`), giãn hết bề ngang dòng là **358 px** và cao **86.8 px** (`86.13 px` ở 150% DPI).

### Ở khung nhìn 1280 px

| Thẻ | Nội dung | Vị trí | Bề rộng | Chiều cao (100% DPI / đối chiếu) | Chiều cao đo thực tế (150% DPI) |
|---|---|---|---:|---:|---:|
| **Thẻ 1** | `126` — loài cá nước ngọt | Hàng 1 | **405.3 px** (`405.33 px`) | **86.8 px** | 86.13 px |
| **Thẻ 2** | `2` — lần cho cá ăn mỗi ngày | Hàng 1 | **405.3 px** (`405.33 px`) | **86.8 px** | 86.13 px |
| **Thẻ 3** | `1` — bể chạm tay | Hàng 1 | **405.3 px** (`405.33 px`) | **86.8 px** | 86.13 px |

- Cả ba thẻ nằm gọn trên một hàng (`y = 168.29 px`), mỗi thẻ rộng **405.3 px** (`(1248 - 32) / 3 = 405.33 px`) và cao **86.8 px** (`86.13 px` ở 150% DPI) vì nhãn của cả ba thẻ đều vừa trong 1 dòng.

*(Ghi chú kỹ thuật: Chiều cao chuẩn theo CSS ở 100% DPI là `38.4 + 22.4 + 24 + 2 = 86.8 px` với 1 dòng nhãn và `38.4 + 44.8 + 24 + 2 = 109.2 px` với 2 dòng nhãn. Khi đo trên Windows ở tỉ lệ hiển thị 150% DPI, viền `border: 1px` được làm tròn theo lưới thiết bị thành `0.67 px` mỗi cạnh nên tổng chiều cao đo được nhỏ hơn đúng `0.67 px` — lần lượt là `86.13 px` và `108.52 px`.)*

## 2. Đối chiếu

- **Ở 390 px:** Hai thẻ đầu nằm cùng hàng, rộng `171 px`, cao `109.2 px` (`108.52 px` ở 150% DPI); thẻ thứ ba xuống dòng, rộng `358 px`, cao `86.8 px` (`86.13 px` ở 150% DPI) — **khớp đối chiếu**.
- **Ở 1280 px:** Cả ba thẻ nằm trên một hàng, mỗi thẻ rộng `405.3 px` (`405.33 px`), cao `86.8 px` (`86.13 px` ở 150% DPI) — **khớp đối chiếu**.

## 3. Vì sao hai thẻ cùng hàng cao bằng nhau mà không phải đặt `height`?

Vì `.stats` là hộp linh hoạt (`display: flex`) theo hướng ngang (`flex-direction: row` mặc định) và giữ nguyên thuộc tính mặc định **`align-items: stretch`**. Khi các thẻ con `.stat-card` không đặt `height` cố định, trình duyệt sẽ tự động kéo giãn chiều cao theo trục phụ (trục dọc) của tất cả các thẻ nằm trên **cùng một hàng flex** cho bằng với thẻ cao nhất trong hàng đó.

Cụ thể ở 390 px, trên hàng 1, thẻ 2 có nội dung nhãn dài nên tự xuống 2 dòng (`109.2 px`), khiến thẻ 1 (dù chỉ có 1 dòng chữ) tự giãn dọc bằng đúng chiều cao thẻ 2. Còn thẻ 3 đã xuống một hàng flex riêng nên chỉ giữ chiều cao theo nội dung của chính hàng đó (`86.8 px`).
