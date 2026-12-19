# Hustly Relay (hustlyspace Challenges) · HACK@HUSTLY 2026

- **Đội thi:** Hút nêu hờ mu
- **Hướng đề xuất:** Pivot mô hình kinh doanh (Hustly Relay)
- **Demo trực tuyến:** https://hustly-challenges.vercel.app

Prototype tương tác cho hạ tầng tổ chức, sơ khảo có hỗ trợ AI và chuyển tiếp cơ hội từ cuộc thi A sang đơn vị B. Toàn bộ 37 bài nộp và hồ sơ là dữ liệu giả lập, không sử dụng dữ liệu cá nhân người dùng hustlyspace.

## Ba cổng trên một nền tảng

Chọn vai ở thanh trên cùng; cả ba cổng dùng chung dữ liệu:

1. **Ban tổ chức · Doanh nghiệp**
   - *BTC HACK@HUSTLY 2026 (Cuộc thi A):* **Tạo thử thách** (AI soạn đề và 6 tiêu chí có trọng số tổng 100%), **Bài nộp** (AI sơ khảo hàng loạt & chấm chi tiết kèm trích dẫn nguyên văn, giám khảo duyệt điểm), **Công bố & báo cáo**.
   - *Một startup giáo dục (Thử thách B):* **Thử thách & nhu cầu**, **Tìm người** (bộ lọc cứng chạy trước + AI đối chiếu phần việc cá nhân với nhu cầu vị trí mới, không suy năng lực cá nhân từ điểm đội), **Kết quả lời mời**.
2. **Thí sinh:** **Khám phá**, **Cuộc thi của tôi** (mọi đội kể cả không vào chung kết đều nhận nhận xét từng tiêu chí), **Hồ sơ minh chứng** (3 tầng: kết quả đội, phần việc tự khai, đồng đội xác nhận; mặc định ẩn, tự bật *Sẵn sàng nhận cơ hội*), **Lời mời** (chấp nhận, lập đội, đăng ký).
3. **hustly vận hành:** **Tổng quan nền tảng** (vòng tích lũy và lượt gọi AI theo việc), **Xác nhận cơ hội**, **Khách hàng & dịch vụ**.

## AI chạy thật ở đâu

Máy chủ Vercel gọi **Gemini 3.5 Flash Lite** cho cả 3 tác vụ cần đọc văn bản (thời hạn và điều kiện dùng bộ lọc cứng, không gọi AI):

- `api/brief.js` — Soạn đề, thể lệ và 6 tiêu chí rubric từ mô tả bài toán.
- `api/grade.js` — Chấm memo theo rubric, trích dẫn nguyên văn (tự cảnh báo nếu trích không khớp) và viết nhận xét cho thí sinh.
- `api/match.js` — Đối chiếu phần việc cá nhân ở cuộc thi A với vị trí mới ở đơn vị B, nêu lý do và một câu nên hỏi thêm.

Khóa API nằm hoàn toàn trên máy chủ (`GEMINI_API_KEY`), trình duyệt không thấy. AI chỉ đóng vai trò gợi ý; không tự động loại bài hay tự gửi lời mời.

## Luồng thử nhanh

1. **Ban tổ chức · DN → BTC HACK@HUSTLY 2026:** mở *Tạo thử thách* bấm **Soạn đề và rubric** → sang *Bài nộp* bấm **Chấm bằng AI** (hoặc mở *Team Đèn Bàn*) → bấm **Duyệt điểm** → *Công bố & báo cáo* bấm **Publish results**.
2. **Thí sinh:** xem nhận xét ở *Cuộc thi của tôi* → vào *Hồ sơ minh chứng* lưu đóng góp cá nhân và bật **Sẵn sàng nhận cơ hội**.
3. **Hustly Relay:** đổi đơn vị sang *Một startup giáo dục* → gửi vị trí ở *Thử thách & nhu cầu* → sang **hustly vận hành → Xác nhận cơ hội** bấm **Xác nhận còn mở** → quay lại *Tìm người* bấm **Tìm người phù hợp** và gửi lời mời → sang **Thí sinh → Lời mời** chấp nhận và đăng ký → kiểm tra lại vòng tích lũy ở **hustly vận hành → Tổng quan**.

## Cấu trúc mã nguồn

```text
index.html      Giao diện prototype 3 cổng (HTML, CSS, JS thuần, không cần build)
api/brief.js    Serverless function soạn đề và rubric
api/grade.js    Serverless function chấm memo có trích dẫn
api/match.js    Serverless function đối chiếu cơ hội Hustly Relay
package.json    Cấu hình ES Module cho Vercel
.env.example    Mẫu biến môi trường
```

## Chạy cục bộ và triển khai

- **Triển khai Vercel:** import repo GitHub vào Vercel (không cần build command) → thêm biến môi trường `GEMINI_API_KEY` (từ Google AI Studio) trong *Settings → Environment Variables* → bấm **Redeploy**.
- **Chạy trên máy:** cài Vercel CLI (`npm i -g vercel`), tạo file `.env` chứa `GEMINI_API_KEY=...`, chạy `vercel dev` và mở `http://localhost:3000`.

## Giới hạn bản prototype

- Ngoài 3 bài mẫu có memo để AI chấm thật, các bài còn lại ở danh sách dùng điểm giả lập.
- MVP hiện phân tích văn bản (memo, bản ghi lời thoại), chưa xử lý hình ảnh video.
- Chưa tích hợp đăng nhập, cơ sở dữ liệu hay giới hạn tần suất gọi; phục vụ trình diễn luồng sản phẩm.
