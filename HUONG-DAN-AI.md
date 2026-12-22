# Bật chấm tự luận bằng AI cho Studino

Phần tự luận trên Studino có 5 câu Bài 3–4 và chế độ đối chiếu từ khóa trên thiết bị. Chấm AI cần triển khai hàm Supabase và tài khoản OpenAI API có hạn mức sử dụng.

1. Trong dự án Supabase của Studino, mở Edge Functions và tạo hàm tên `grade-history-essay` từ nội dung `supabase/functions/grade-history-essay/index.ts`.
2. Trong phần Secrets của dự án Supabase, thêm `OPENAI_API_KEY` bằng khóa API của bạn. Nhập khóa trực tiếp trong Supabase. Không đưa khóa vào GitHub hoặc gửi trong trò chuyện.
3. Triển khai hàm. Đăng nhập Studino rồi mở Tự luận, viết bài và chọn Chấm bằng AI.

Mỗi lần chấm gửi câu trả lời đến OpenAI và có thể phát sinh phí API. Học sinh nên tránh nhập thông tin cá nhân. Điểm AI là gợi ý ôn tập và giáo viên có thể xem lại.

Nếu hàm chưa được triển khai, dùng nút Đối chiếu ý chính. Chế độ này dò từ khóa và có thể bỏ sót cách diễn đạt tương đương.
