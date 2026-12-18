# strictqa.md — Kiểm định Trip Plan Section 1/4 (crop ảnh chụp màn hình → ảnh chính)

Phạm vi: 27 ảnh gốc `allpic.zip` (14616–14668, số chẵn, JPG 1440×3120, ảnh chụp màn hình Google Maps) → 27 PNG trong `myzip.zip`.

---

## I. Định nghĩa các mức độ hài lòng (S A B C D F)

| Mức | Tên | Định nghĩa |
|---|---|---|
| **S** | Hoàn hảo | 27/27 ảnh đạt: không còn pixel nền mờ, thanh trạng thái, nút (⋮ ✕ ♡ chia sẻ lưu), pill tên tác giả, "6 năm trước"; không mất 1 pixel nào của ảnh gốc (sai số ≤ 2 px mỗi cạnh); PNG mở được, zip đủ 27 file, tên khớp. |
| **A** | Rất tốt | 27/27 đạt về nội dung. Sai số biên ≤ 6 px (còn sót/mất mảnh viền không nhận ra bằng mắt thường ở 100%). |
| **B** | Tốt | ≥ 25/27 ảnh đạt mức A; 1–2 ảnh còn sót dải mờ ≤ 20 px hoặc mất ≤ 20 px nội dung ở biên; không ảnh nào mất chủ thể. |
| **C** | Chấp nhận được | ≥ 22/27 đạt mức A; lỗi còn lại là sót nền mờ / UI (≤ 80 px) nhưng chủ thể nguyên vẹn. |
| **D** | Kém | Có ảnh mất chủ thể hoặc cắt sai rõ rệt (> 80 px), hoặc thiếu/thừa file, hoặc zip lỗi — nhưng ≥ 15/27 ảnh dùng được. |
| **F** | Hỏng | Zip không mở được, PNG hỏng, < 15/27 ảnh dùng được, hoặc ảnh bị resize/méo tỉ lệ/đổi màu. |

Mọi lỗi "mất chủ thể" hoặc "méo/resize" hạ mức xuống tối đa **D** bất kể điểm khác.

---

## II. Tiêu chuẩn cần kiểm định

1. **Đủ số lượng & tên**: 27 PNG, tên = tên gốc, đuôi `.png`; không file thừa/thiếu; zip tên đúng `myzip.zip`.
2. **Xuất PNG hợp lệ**: header PNG đúng, mở được bằng PIL.
3. **Không còn nền mờ**: dải gradient mờ phía trên/dưới ảnh chính bị loại bỏ hoàn toàn.
4. **Không còn UI**: không status bar (giờ, pin), nút ⋮ ✕, icon ♡/chia sẻ/lưu, badge tim, pill tên tác giả, ô "bánh khọt (736)", thanh home.
5. **Không mất nội dung**: giữ nguyên chiều rộng 1440 px, không cắt vào ảnh chính; watermark/nội dung của chính ảnh (vd. "MWANG", dấu ngày giờ trên ảnh) được giữ.
6. **Không biến đổi pixel**: không resize, không nén lại (lossless crop từ JPG gốc), không đổi hệ màu (RGB).
7. **Tỉ lệ hợp lý**: chiều rộng 1440; chiều cao tương ứng ảnh chính (mong đợi: nhiều ảnh 1440×1080 tỉ lệ 4:3).

---

## III. Quy trình kiểm định

1. Giải nén `myzip.zip` vào thư mục trống mới; chạy mọi script với `python3 -I`.
2. Kiểm tra mục II.1–II.2 (đếm file, mở từng PNG, đối chiếu tên với `allpic.zip`).
3. Đo tự động (mục IV) cho từng ảnh: biên trên/dưới, độ lệch so với biên ảnh chính trong ảnh gốc.
4. Xem contact sheet (lưới thu nhỏ 4 cột) để thấy ngay ảnh còn dải mờ/UI.
5. Phóng 100% sát mép trên và mép dưới của từng ảnh nghi ngờ (đặc biệt ảnh sky tối/nền ảnh gần màu nền mờ: 14624, 14632, 14634, 14640, 14644, 14664, 14666, 14668).
6. So sánh với ảnh gốc: tìm vị trí crop trong ảnh gốc, xác nhận phần bị bỏ chỉ gồm nền mờ + UI.
7. Đếm số ảnh đạt từng mức, áp bảng I để xếp hạng; ghi từng ảnh lỗi.

---

## IV. Thông số cần đo và kiểm tra

Với mỗi ảnh gốc `G` (1440×3120) và ảnh crop `C`:

| Thông số | Cách đo | Ngưỡng đạt (mức A) |
|---|---|---|
| Kích thước C | `C.size` | width = 1440; height > 500 |
| Offset trên `t` | vị trí tìm thấy `C` trong `G` (khớp pixel) | trùng biên ảnh chính ± 2 px |
| Offset dưới `b` | `t + C.height` | trùng biên ảnh chính ± 2 px |
| Năng lượng ngang dải biên | trung bình \|Δ ngang\| của 10 hàng đầu & 10 hàng cuối C | ≥ 0.45 (hàng nền mờ ≈ 0–0.2) |
| Bước nhảy hàng tại biên | trung bình \|Δ dọc\| giữa hàng ngay trên `t` và hàng `t` của G | ≥ 12 (ranh giới mờ → sắc nét rõ) |
| Phần trăm pixel trùng | `C == G[t:b]` | 100% (crop lossless) |
| Chế độ ảnh | `C.mode` | RGB |
| Số file zip | `len(zip.namelist())` | 27 |
| Pixel UI sót | phát hiện hộp chữ/icon ở 80 px đầu/cuối C | 0 |

Kết quả crop đã nộp (t, b trên ảnh gốc, chiều cao):

| Ảnh | t | b | h | Ảnh | t | b | h |
|---|---|---|---|---|---|---|---|
| 14616 | 675 | 2115 | 1440 | 14644 | 1020 | 2100 | 1080 |
| 14618 | 1094 | 2026 | 932 | 14646 | 1036 | 2083 | 1047 |
| 14620 | 1020 | 2100 | 1080 | 14648 | 1020 | 2100 | 1080 |
| 14622 | 1020 | 2100 | 1080 | 14650 | 1080 | 2040 | 960 |
| 14624 | 855 | 1935 | 1080 | 14652 | 1020 | 2100 | 1080 |
| 14626 | 855 | 1935 | 1080 | 14654 | 963 | 1827 | 864 |
| 14628 | 1154 | 1965 | 811 | 14656 | 600 | 2520 | 1920 |
| 14630 | 1020 | 2100 | 1080 | 14658 | 1154 | 1965 | 811 |
| 14632 | 1035 | 1755 | 720 | 14660 | 840 | 2280 | 1440 |
| 14634 | 1020 | 2100 | 1080 | 14662 | 600 | 2520 | 1920 |
| 14636 | 1020 | 2100 | 1080 | 14664 | 855 | 1935 | 1080 |
| 14638 | 1020 | 2100 | 1080 | 14666 | 1020 | 2100 | 1080 |
| 14640 | 1020 | 2100 | 1080 | 14668 | 1020 | 2100 | 1080 |
| 14642 | 1065 | 2055 | 990 | | | | |

---

## V. Format của kết luận

```
# KẾT LUẬN QA — Trip Plan Section 1/4
Mức tổng: <S|A|B|C|D|F>
Số ảnh đạt mức A: x/27 | Ảnh lỗi: danh sách (id + lỗi + mức độ px)
Zip: <27 file / tên đúng> | PNG hợp lệ: <có/không>
Bảng lỗi:
| Ảnh | Lỗi | Mức độ (px) | Nghiêm trọng (mất chủ thể / sót nền) |
Phán quyết: <ĐẠT / CẦN SỬA> — lý do 1–3 dòng.
Hành động đề xuất: danh sách ngắn, mỗi dòng 1 ảnh + tọa độ crop sửa.
```

Quy tắc: nêu số đo thật, không phỏng đoán; ảnh không kiểm được ghi "chưa kiểm", không ghi "đạt".

---

## VI. Những tinh chỉnh cần thiết (để LLM khác check lại phần bài của bạn)

Điểm cần soi kỹ — những chỗ tôi tự tin thấp hoặc đã chỉnh tay:

1. **Phương pháp crop**: tự động bằng (a) vùng "sắc nét" theo năng lượng gradient ngang (nền mờ ≈ 0) rồi (b) chọn bước nhảy hàng mạnh nhất sát biên. Dùng crop thuần (không resize). LLM kiểm hãy tự đo lại bước nhảy tại `t`/`b`.
2. **Chỉnh tay**: 14656 và 14662 — thuật toán cho `b=2542` nhưng ảnh thực kết thúc ở hàng **2520** (dải mờ sau đó); đã ép `b=2520`. Kiểm tra bằng mắt.
3. **Ảnh rủi ro cao (biên tối/sky gần màu nền mờ)**: 14634, 14640, 14644, 14666, 14668 (top = 1020; nền mờ phía trên tối, ảnh gốc là cảnh đêm/trời) — xem có mất 1–2 hàng nội dung hay sót 1–2 hàng mờ.
4. **Ảnh không phải 1080 cao** (có thể do ảnh gốc khác tỉ lệ): 14618 (932), 14628/14658 (811), 14632 (720), 14642 (990), 14646 (1047), 14650 (960), 14654 (864), 14616/14660 (1440), 14656/14662 (1920 — ảnh dọc). Xác nhận tỉ lệ này khớp ảnh gốc, không phải lỗi biên.
5. **Giữ nguyên nội dung ảnh**: "MWANG" (14640), dấu ngày giờ (14660), chữ "NHÀ ÚP NGƯỢC" là một phần của ảnh — không được xóa.
6. **Nội dung nhạy cảm cần xem lại bởi người dùng**: 14656/14662 hiển thị cờ/biểu tượng thời chiến (trong bảo tàng) — không ảnh hưởng crop nhưng cân nhắc khi dùng trong Trip Plan.
7. **Chưa làm**: không chỉnh màu, không khử watermark, không đặt tên mới, không sắp xếp thứ tự (giữ thứ tự số chẵn gốc).
8. **Nếu LLM kiểm thấy lỗi**: sửa bằng cách crop lại từ **JPG gốc** (không từ PNG đã crop) với `(0, t', 1440, b')` rồi nén lại `myzip.zip`.
