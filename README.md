# hustlyspace Challenges — prototype HACK@HUSTLY 2026

Prototype bấm được cho quy trình tổ chức thử thách: AI soạn đề và rubric, AI gợi ý điểm có trích dẫn nguyên văn, giám khảo duyệt, rồi **mọi** thí sinh, kể cả đội không vào chung kết, nhận nhận xét theo tiêu chí và tự chọn lưu vào hồ sơ năng lực.

Dữ liệu 37 bài trong prototype là giả lập, đúng thể lệ cuộc thi (không dùng dữ liệu người dùng hustlyspace). Bước 3 có một phần **chạy AI thật** trên memo bạn dán vào.

## 5 bước

1. **Đặt hàng & đề:** nhập bài toán, quy mô, thời gian, giải thưởng; AI trả về đề, thể lệ, timeline và 6 tiêu chí có trọng số. Trọng số phải cộng đủ 100% mới mở nhận bài.
2. **Sơ khảo:** 37 bài giả lập với điểm gợi ý, cờ thể lệ và nhãn "Cần đọc kỹ". Bài có cờ chỉ chờ BTC xác minh, không bị loại tự động.
3. **Chấm chi tiết:** mỗi tiêu chí có điểm AI, đoạn trích làm căn cứ, nhận xét gửi thí sinh và ô để giám khảo sửa. Khung **"Chấm thử bằng AI thật"** gửi memo tới AI và hiển thị kết quả; đoạn trích nào không khớp nguyên văn với bài sẽ bị đánh dấu để giám khảo kiểm tra.
4. **Công bố:** xếp hạng theo điểm đã duyệt, hiện ngưỡng vào Demo Day, công bố và gửi nhận xét.
5. **Thí sinh:** xem nhận xét từng tiêu chí, chấm độ hữu ích 1–5, đề nghị xem xét lại, lưu kết quả vào hồ sơ với vai trò và phần đóng góp; mặc định chỉ mình thí sinh xem, chia sẻ cho doanh nghiệp là tự chọn.

## AI chạy ở đâu

| Nơi mở trang | AI dùng | Cần gì |
| --- | --- | --- |
| Link Vercel (dùng để nộp bài) | Gemini 2.5 Flash qua `api/grade.js` | Biến môi trường `GEMINI_API_KEY` trên Vercel |
| Link artifact trong claude.ai | Claude, qua quyền "ask Claude" của trang | Người xem đăng nhập claude.ai và đồng ý lần đầu |

Khóa API chỉ nằm trên máy chủ, trình duyệt không thấy. Máy chủ chỉ nhận memo tối đa 8.000 ký tự và rubric tối đa 8 tiêu chí, rồi tự dựng lời nhắc, nên endpoint không dùng được như một proxy AI tự do. AI chỉ đọc văn bản (memo, bản ghi lời thoại), không xử lý hình ảnh video.

## Chạy và triển khai

**Triển khai lên Vercel (khoảng 5 phút):**

1. Đẩy thư mục này lên một repo GitHub công khai.
2. Vào vercel.com → Add New → Project → chọn repo → Deploy. Không cần build command, không cần cài gói.
3. Vào Project → Settings → Environment Variables, thêm `GEMINI_API_KEY` (lấy ở Google AI Studio). Bấm Redeploy.
4. Mở link Vercel trong tab ẩn danh, vào bước 3, bấm "Chấm bằng AI". Huy hiệu góc phải khung phải ghi "AI thật: Gemini 2.5 Flash (máy chủ)".

**Chạy thử trên máy:** cài Vercel CLI (`npm i -g vercel`), tạo file `.env` từ `.env.example`, rồi chạy `vercel dev` và mở `http://localhost:3000`.

## Cấu trúc

```
index.html      trang prototype (HTML, CSS, JS thuần, không build)
api/grade.js    hàm máy chủ gọi Gemini, kiểm tra đầu vào, trả JSON
.env.example    mẫu biến môi trường
```

## Giới hạn đã biết

- Bước 1, 2, 4 dùng dữ liệu và điểm giả lập; chỉ khung chấm ở bước 3 gọi AI thật.
- Điểm AI là gợi ý; quyết định cuối cùng thuộc giám khảo.
- Chưa có đăng nhập, cơ sở dữ liệu hay giới hạn tần suất gọi; đủ cho demo, chưa đủ cho vận hành thật.
