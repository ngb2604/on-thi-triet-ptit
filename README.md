# Ôn thi Triết học Mác – Lênin (PTIT · BAS1150)

**Mở ứng dụng:** https://ngb2604.github.io/on-thi-triet-ptit/

Ngân hàng **518 câu hỏi trắc nghiệm** có đáp án và giải thích, tổng hợp từ giáo trình, đề thi mẫu và quiz LMS. Toàn bộ ứng dụng nằm trong một tệp `index.html` duy nhất, không cần cài đặt, không cần mạng, không thu thập dữ liệu.

## Tính năng

- **Làm liên tục 518 câu** — đi hết ngân hàng từ đầu đến cuối, tự động lưu sau từng câu và cho phép làm tiếp đúng chỗ đang dở khi quay lại.
- **Học theo chương** — chọn Chương 1, 2, 3 hoặc Danh ngôn: làm liên tục toàn bộ câu của chương, hoặc chỉ luyện các câu từng làm sai trong chương đó.
- **Lưu kết quả mọi lượt** — mỗi lượt hoàn thành được lưu vào mục **Kết quả**, kèm danh sách câu sai, đáp án bạn đã chọn và giải thích; có thể làm lại câu sai hoặc xóa khỏi lịch sử.
- **Tạm dừng & làm tiếp** — rời trang giữa chừng (kể cả bài thi thử) sẽ được lưu lại; lần sau mở sẽ thấy nút **Làm tiếp**. Đồng hồ thi thử cũng tạm dừng khi thoát.
- **Thi thử có tính giờ**, **Câu sai**, **Câu đánh dấu**, **Danh ngôn**, **Tra cứu / in PDF**, thống kê theo chương & nguồn.
- **Sao lưu / khôi phục** tiến độ ra tệp JSON (mục Kết quả) để đổi máy hoặc khi trình duyệt xóa dữ liệu.
- Giao diện sáng/tối, phím tắt `A`–`D` chọn đáp án, `Enter` câu tiếp, `M` đánh dấu, `←`/`→` chuyển câu.

## Dữ liệu được lưu ở đâu?

Tiến độ, câu sai, câu đánh dấu, lịch sử và lượt đang làm dở được lưu trong **localStorage của trình duyệt** trên chính máy bạn đang dùng (khóa `thml_v4`). Không có máy chủ nào nhận dữ liệu này.

- Nên mở bằng **Chrome / Edge** (trên cùng một máy, cùng một trình duyệt) để dữ liệu được giữ lâu dài.
- Nếu mở trong khung xem trước, chế độ ẩn danh hoặc trình duyệt chặn lưu trữ, ứng dụng sẽ hiện cảnh báo màu vàng; khi đó hãy mở bản trực tuyến ở trên hoặc tải `index.html` về mở trực tiếp.
- Xóa dữ liệu trang / cache trình duyệt sẽ xóa tiến độ — hãy **Sao lưu ra tệp** ở mục Kết quả trước khi dọn trình duyệt, hoặc để chuyển sang máy khác.

## Lưu ý

- Với câu lấy từ đề tổng hợp, nhãn chương được phân loại tự động theo từ khóa nên có thể lệch đôi chút; nhãn chỉ để lọc cho tiện.
- Đáp án các câu quiz LMS được biên soạn lại theo nội dung bài giảng (nền tảng không công bố đáp án chính thức). Đáp án đề thi mẫu lấy từ tệp đáp án gốc.
- Tài liệu chỉ dùng cho mục đích ôn tập cá nhân.
