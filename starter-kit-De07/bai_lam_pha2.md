# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 07
- **Họ tên:Vũ Đức Việt Anh**
- **Lớp:HN-KS26-CNTT2**
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Claude
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:https://claude.ai/share/7b8c128a-f38c-4230-9db5-9eecb2ef7883**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file tochanh/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Dòng 4: `height: 300px;` trong quy tắc `img` | Ở mọi bề rộng, ảnh trong thẻ bị ép cao 300px nên méo, sai tỉ lệ 3:2. Ví dụ ở 390px, ảnh là 317×300px thay vì khoảng 317×211px. | Thay bằng `height: auto;` và đổi `width: 100%` thành `max-width: 100%` theo Mục 4.7. |
| 2 | Dòng 15 và 21: `@media (min-width: 1024px)` đặt trước `@media (min-width: 768px)` | Từ 1024px, cả hai truy vấn cùng đúng, quy tắc 768px viết sau ghi đè `flex-basis` thành 48% nên vẫn chỉ có 2 thẻ mỗi hàng thay vì 3. | Đặt khối 768px trước, khối 1024px sau. |
| 3 | Dòng 17: `flex-basis: 33.33%;` | Từ 1024px (kể cả sau khi sửa lỗi 2), 3 thẻ × 33,33% cộng 2 khoảng `gap` 1rem vượt quá 100% nên thẻ thứ ba xuống dòng, mỗi hàng chỉ còn 2 thẻ. | Dùng `flex-basis: 31%;` như Mục 4.7. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 351 | Không |
| 768px | 2 | 331,77 | Không |
| 1280px | 3 | 357,11 | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Không có chỗ sai: số thẻ mỗi hàng ở 390px, 768px và 1280px đúng như Mục 4.7 (1, 2 và 3 thẻ), trang không cuộn ngang.