# Ôn thi Triết học Mác – Lênin (PTIT · BAS1150)

Bộ tài liệu ôn thi trắc nghiệm gồm **532 câu hỏi có đáp án**, tổng hợp từ giáo trình, 5 đề thi mẫu và 15 quiz trên LMS PTIT. Trong đó **148 câu LMS** được tách riêng theo chương và theo từng quiz.

**Bản trực tuyến (khuyên dùng):** https://ngb2604.github.io/on-thi-triet-ptit/ — mở bằng Chrome/Edge để tiến độ được lưu ổn định giữa các lần vào lại.

## Hai tệp chính

| Tệp | Dùng để |
|---|---|
| **`index.html`** | Ứng dụng ôn thi tương tác: mở bằng trình duyệt, không cần mạng (bản v4) |
| **`ngan-hang-triet-hoc.md`** | Bản in/đọc: toàn bộ câu hỏi, đáp án và giải thích, chia theo chương |

Mở `index.html` bằng cách nhấp đúp hoặc kéo thả vào Chrome/Edge. Mọi tiến độ được lưu trong trình duyệt (localStorage, khóa `thml_v4`) — không cần đăng nhập, không gửi dữ liệu đi đâu.

> **Vì sao trước đây vào lại bị reset?** Nếu mở trong khung xem trước / chế độ ẩn danh / trình duyệt chặn lưu trữ, `localStorage` bị chặn nên không lưu được gì. Bản v4 phát hiện điều này và hiện cảnh báo vàng kèm link mở bản GitHub Pages. Trên bản GitHub Pages (https) dữ liệu được lưu thật sự; ngoài ra còn có nút **Sao lưu ra tệp JSON** để phòng khi trình duyệt xóa dữ liệu hoặc khi đổi máy.

## Ứng dụng có gì (v4)

- **Làm liên tục 532 câu** — đi hết ngân hàng từ đầu đến cuối; mỗi câu trả lời được lưu ngay sau khi chọn.
- **★ LMS theo chương** — mục riêng cho 148 câu hỏi LMS: 3 thẻ chương (Chương 1: 30 câu / 3 quiz · Chương 2: 60 câu / 6 quiz · Chương 3: 58 câu / 6 quiz), làm trọn bộ một chương hoặc từng quiz. Câu LMS có nhãn đỏ **★ LMS x.y** nổi bật trong lúc làm bài, tra cứu và xem lại; bộ lọc nguồn có mục **★ Toàn bộ câu hỏi LMS** và chip **★ LMS**.
- **Học theo chương** — thẻ riêng cho Chương 1, 2, 3 và Danh ngôn: xem đã làm bao nhiêu / độ chính xác / số câu sai, nút **Làm liên tục cả chương** và **Câu sai của chương**.
- **Tạm dừng & làm tiếp** — nút “← Tạm dừng” (hoặc rời trang) giữ nguyên lượt đang làm dở; lần sau mở trang sẽ thấy thẻ **Đang làm dở** với nút **Làm tiếp**. Đồng hồ thi thử cũng tạm dừng khi thoát và chạy tiếp khi quay lại.
- **Lưu kết quả mỗi lượt** — mục **Kết quả** lưu tối đa 80 lượt đã hoàn thành (thời gian, chế độ, số câu, số đúng/sai, câu sai + đáp án bạn đã chọn + giải thích). Nhấn vào một lượt để xem chi tiết, **Làm lại các câu sai** hoặc xóa khỏi lịch sử.
- **Câu sai** — danh sách cập nhật liên tục theo tình trạng đúng/sai gần nhất của từng câu (trả lời đúng sẽ gỡ khỏi danh sách); lọc được theo chương/nguồn.
- **Thi thử** — đồng hồ đếm ngược, không lộ đáp án, chỉ ghi tiến độ khi nộp bài.
- **Giải thích kèm trích đoạn giáo trình** — sau khi chọn đáp án (và trong lúc xem lại / tra cứu) hiện lời giải ngắn; với **69 câu có đoạn trích trực tiếp, sát nội dung câu hỏi** sẽ kèm thêm nguyên văn ngắn từ giáo trình hoặc bài giảng (“Theo giáo trình: …”). Trích đoạn được chọn theo hướng ưu tiên độ chính xác: câu nào không đủ căn cứ trích dẫn trực tiếp thì không gắn đoạn, tránh trích dẫn lan man.
- **Câu đánh dấu**, **Danh ngôn** (61 câu, ưu tiên câu nói có trong giáo trình), **Tra cứu** toàn bộ 532 câu (tìm không dấu, in/lưu PDF).
- **Sao lưu / khôi phục** tiến độ, câu sai, lịch sử, lượt đang làm dở ra tệp JSON (mục Kết quả).
- **Tiến độ** — độ chính xác theo chương/nguồn, lịch sử làm bài, trạng thái lưu tự động.
- Lọc theo chương, nguồn (Đề 1–5 / Chương 1–3 / LMS), số câu, đảo câu, đảo đáp án, giao diện sáng/tối.
- Phím tắt: `A`–`D` chọn đáp án, `Enter` câu tiếp, `M` đánh dấu, `←`/`→` chuyển câu.

## Nội dung

| Nguồn (nhãn gắn với câu hỏi) | Số câu |
|---|---:|
| 5 đề thi mẫu (Đề 1–5) | 249 |
| Câu hỏi theo chương (Chương 1–3) | 115 |
| Quiz LMS (15 bài × 10 câu, đã lọc trùng) | 148 |
| Danh ngôn & tác giả (ưu tiên câu nói trong giáo trình) | 61 |
| **Tổng câu hỏi duy nhất (đã loại trùng)** | **532** |

Một số câu có thể mang nhiều nhãn nguồn (ví dụ vừa thuộc đề mẫu vừa được xếp theo chương), nên tổng các dòng theo nhãn lớn hơn tổng số câu duy nhất. Phân bố theo chương: Chương 1 — 109, Chương 2 — 192, Chương 3 — 170, Danh ngôn — 61. Trong 471 câu của ngân hàng gốc có 69 câu được gắn trích đoạn giáo trình/bài giảng trực tiếp.

## Lưu ý

- Với câu lấy từ **đề tổng hợp**, nhãn chương được phân loại tự động theo từ khóa nên có thể lệch đôi chút. Nhãn này chỉ để lọc cho tiện, không phải thông tin chính thức.
- Đáp án các câu **quiz LMS** được biên soạn lại theo nội dung bài giảng (nền tảng không công bố đáp án chính thức). Đáp án đề thi mẫu lấy từ file đáp án gốc.
- Một số câu trong đề mẫu thuộc phần Kinh tế chính trị / CNXH khoa học (ngoài ba chương Triết học) nhưng vẫn được giữ lại vì có trong đề bạn cung cấp.
- Dữ liệu chỉ nằm trong trình duyệt đang dùng: xóa cache/site data hoặc đổi máy sẽ mất — hãy **Sao lưu ra tệp** ở mục Kết quả. Dùng cùng một trình duyệt (Chrome/Edge) trên cùng máy để giữ tiến độ.

## Tái tạo / chỉnh sửa

Dữ liệu gốc nằm ở `questions.json` (471 câu) và `quotes.py` (61 câu danh ngôn); bản đã làm giàu là `questions_enriched.json` (thêm trích đoạn giáo trình `x`/`xs` và lời giải). Mã nguồn giao diện v4 ở thư mục `src/`:

- `src/style.css` — CSS
- `src/body.html` — khung HTML
- `src/app_core.js` — lưu trữ, phiên làm dở, timer, logic làm bài
- `src/app_views.js` — trang chủ, thẻ chương, kết quả/lịch sử, thống kê, tra cứu, sao lưu/khôi phục

```powershell
cd C:\AutomationApp\triet
python build.py
python rechapter.py
python fix_data.py
python enrich.py
python make_site.py
```

Chuỗi này tạo lại `questions.json` từ dữ liệu thô, gán lại chương, áp các chỉnh sửa đáp án đã soát, làm giàu giải thích/trích đoạn giáo trình rồi ghép `src/` thành `index.html` (chỗ chèn dữ liệu là `__DATA__`) và ghi đè `ngan-hang-triet-hoc.md`.
`snippets.py` là bộ chọn trích đoạn giáo trình/bài giảng đang dùng (ưu tiên độ chính xác, có các câu trích đã kiểm chứng thủ công trong `MANUAL`); `excerpts.py` là kho trích đoạn cũ, `topics.py` phân loại chủ đề, `fix_data.py` ghi lại các đáp án đã sửa.
`app_template.html` là bản v3 cũ, không còn được dùng.

## Deploy lên GitHub Pages

Repo công khai: https://github.com/ngb2604/on-thi-triet-ptit (nhánh `main`, chỉ gồm `index.html` + `README.md`; **không bao giờ** đưa `token.txt`, `materials/`, `text/` hay dữ liệu thô lên repo công khai).

Để cập nhật bản trực tuyến: tạo thư mục tạm chỉ chứa `index.html` vừa build + README ngắn, commit & push vào repo trên. Pages đã bật ở chế độ legacy từ nhánh `main` (`/`).

Lưu ý lịch sử: tài khoản từng đặt tên miền tùy chỉnh `giasuconnect.me` cho repo `ngb2604/ngb2604.github.io` (repo chỉ có CNAME + README), khiến mọi project site bị chuyển hướng sang `giasuconnect.me` đang không hoạt động. Ngày 15/12/2026 đã gỡ tên miền đó khỏi Pages của `ngb2604.github.io` để `https://ngb2604.github.io/on-thi-triet-ptit/` hoạt động. Nếu muốn dùng lại `giasuconnect.me` với GitHub Pages: trỏ DNS (A/AAAA hoặc CNAME) về GitHub Pages rồi thêm lại custom domain trong Settings → Pages của repo `ngb2604.github.io`.
