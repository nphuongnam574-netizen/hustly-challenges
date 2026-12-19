# hustlyspace Challenges — prototype HACK@HUSTLY 2026

Prototype bấm được cho quy trình tổ chức thử thách: AI soạn đề và rubric, AI gợi ý điểm có trích dẫn nguyên văn, giám khảo duyệt, rồi **mọi** thí sinh, kể cả đội không vào chung kết, nhận nhận xét theo tiêu chí và tự chọn lưu vào hồ sơ năng lực.

Dữ liệu 37 bài trong prototype là giả lập, đúng thể lệ cuộc thi (không dùng dữ liệu người dùng hustlyspace). **Bước 1, 2 và 3 gọi AI thật.**

## 5 bước

1. **Đặt hàng & đề (AI thật):** nhập bài toán, quy mô, thời gian, giải thưởng; AI soạn đề, bài nộp, thể lệ, thời gian và 6 tiêu chí có trọng số. Mọi ô đều sửa được, kể cả tên và mô tả tiêu chí. Trọng số phải cộng đủ 100% mới mở nhận bài. Nếu chưa kết nối AI, trang dùng bản mẫu và báo rõ.
2. **Sơ khảo (AI thật):** nút "Chạy AI thật" chấm hàng loạt các bài có memo (3 bài mẫu giả lập) theo rubric đã chốt, bài AI kém chắc chắn được gắn "Cần đọc kỹ". Các bài khác dùng điểm giả lập. Nút "Duyệt nhanh" duyệt các bài AI chấm đồng đều; bài có cờ thể lệ chỉ chờ BTC xác minh, không bị loại tự động.
3. **Chấm chi tiết:** mỗi tiêu chí có điểm AI, đoạn trích làm căn cứ, nhận xét gửi thí sinh và ô để giám khảo sửa. Khung **"Chấm thử bằng AI thật"** gửi memo tới AI và hiển thị kết quả; đoạn trích nào không khớp nguyên văn với bài sẽ bị đánh dấu để giám khảo kiểm tra.
4. **Công bố:** xếp hạng theo điểm đã duyệt, hiện ngưỡng vào Demo Day, công bố và gửi nhận xét.
5. **Thí sinh:** xem nhận xét từng tiêu chí, chấm độ hữu ích 1–5, đề nghị xem xét lại, lưu kết quả vào hồ sơ với vai trò và phần đóng góp; mặc định chỉ mình thí sinh xem, chia sẻ cho doanh nghiệp là tự chọn.

## AI chạy ở đâu

| Nơi mở trang | AI dùng | Cần gì |
| --- | --- | --- |
| Link Vercel (dùng để nộp bài) | Gemini 3.5 Flash Lite qua `api/brief.js` (bước 1), `api/match.js` (bước 6) và `api/grade.js` (bước 2, 3) | Biến môi trường `GEMINI_API_KEY` trên Vercel |
| Link artifact trong claude.ai | Claude, qua quyền "ask Claude" của trang | Người xem đăng nhập claude.ai và đồng ý lần đầu |

Khóa API chỉ nằm trên máy chủ, trình duyệt không thấy. Máy chủ chỉ nhận memo tối đa 8.000 ký tự và rubric tối đa 8 tiêu chí, rồi tự dựng lời nhắc, nên endpoint không dùng được như một proxy AI tự do. AI chỉ đọc văn bản (memo, bản ghi lời thoại), không xử lý hình ảnh video.

## Chạy và triển khai

**Triển khai lên Vercel (khoảng 5 phút):**

1. Đẩy thư mục này lên một repo GitHub công khai.
2. Vào vercel.com → Add New → Project → chọn repo → Deploy. Không cần build command, không cần cài gói.
3. Vào Project → Settings → Environment Variables, thêm `GEMINI_API_KEY` (lấy ở Google AI Studio). Bấm Redeploy.
4. Mở link Vercel trong tab ẩn danh, vào bước 3, bấm "Chấm bằng AI". Huy hiệu góc phải khung phải ghi "AI thật: Gemini 3.5 Flash Lite (máy chủ)".

**Chạy thử trên máy:** cài Vercel CLI (`npm i -g vercel`), tạo file `.env` từ `.env.example`, rồi chạy `vercel dev` và mở `http://localhost:3000`.

## Cấu trúc

```
index.html      trang prototype (HTML, CSS, JS thuần, không build)
api/brief.js    hàm máy chủ soạn đề và rubric (bước 1)
api/grade.js    hàm máy chủ chấm memo theo rubric (bước 2, 3)
.env.example    mẫu biến môi trường
```

## Giới hạn đã biết

- Ngoài 3 bài có memo, các bài ở bước 2 dùng điểm giả lập; bước 4 và 5 dùng kết quả đã có, không gọi AI thêm.
- Điểm AI là gợi ý; quyết định cuối cùng thuộc giám khảo.
- Chưa có đăng nhập, cơ sở dữ liệu hay giới hạn tần suất gọi; đủ cho demo, chưa đủ cho vận hành thật.

## Hustly Relay (bước 5–7)
- **Bước 5 · Thí sinh:** nhận xét theo tiêu chí; hồ sơ minh chứng tách 3 tầng (kết quả của đội do giám khảo duyệt, phần việc cá nhân tự khai, đồng đội xác nhận); bật *Sẵn sàng nhận cơ hội* với loại cơ hội và thời gian; Relay Inbox để chấp nhận, từ chối, lập đội, tạo liên kết mời và đăng ký.
- **Bước 6 · Chuyển tiếp:** đơn vị tổ chức B đăng một vị trí cụ thể. Bộ lọc cố định (đã bật nhận cơ hội, đúng loại, kịp thời gian) chạy trước; AI thật (`/api/match`) đối chiếu phần việc với nhu cầu, nêu lý do và điều cần hỏi thêm, không suy năng lực cá nhân từ điểm đội. Đơn vị chọn người và gửi lời mời.
- **Bước 7 · Khép vòng:** lời mời đã gửi, chấp nhận, đăng ký thành công; người quay lại, người mới qua liên kết đội, dịch vụ đã dùng (Organize, Relay).

Toàn bộ dữ liệu là dữ liệu minh họa.

## Ba cổng trên một nền tảng
Chọn vai ở thanh trên cùng; ba cổng dùng chung dữ liệu.
- **Ban tổ chức · DN:** không gian *BTC HACK@HUSTLY 2026* (Tạo thử thách, Bài nộp, Công bố & báo cáo) và *Một startup giáo dục* (Thử thách & nhu cầu, Tìm người, Kết quả lời mời).
- **Thí sinh:** Khám phá, Cuộc thi của tôi, Hồ sơ minh chứng, Lời mời.
- **hustly vận hành:** Tổng quan nền tảng (vòng tích lũy, lượt gọi AI), Xác nhận cơ hội, Khách hàng & dịch vụ.

Luồng demo: BTC A chấm và công bố → thí sinh lưu minh chứng, bật sẵn sàng → DN B gửi vị trí → hustly xác nhận còn mở → DN B tìm người bằng AI và mời → thí sinh nhận lời, lập đội, đăng ký → hustly thấy cả vòng.
