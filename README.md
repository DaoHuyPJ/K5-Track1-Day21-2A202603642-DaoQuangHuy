# Lab ngày 21 · AI Evaluation Playbook

AI Thực Chiến · K5 · Track 1 · Ngày 21

Bạn có một tính năng AI. Làm thế nào biết nó chạy ổn khi gặp nhiều khách hàng? Trong lab này, bạn dựng một bộ evaluation nhỏ, chạy phiên bản v1, phân tích lỗi, cải thiện prompt và chạy lại để ra quyết định **Ship, Iterate hoặc Revert** dựa trên bằng chứng.

**Làm cá nhân · 120 phút · Nộp link repo GitHub trên LMS trước 23:59 cùng ngày học.** Không cần API key hoặc biết code. Bạn cần một công cụ chat AI và Google Sheets hoặc Excel.

## Bắt đầu

1. Từ repo lớp, chọn **Use this template → Create a new repository**. Tạo repo **Public** tên `K5-Track1-Day21-MaHocVien-HoVaTen`, viết không dấu, không cách; ví dụ `K5-Track1-Day21-2501234-NguyenVanAn`. Nếu nút template không có, tạo repo riêng rồi sao chép nội dung repo lớp.
2. Điền thông tin ở cuối README này. Không đưa dữ liệu thật của khách hoặc thông tin cá nhân của người khác vào repo Public.
3. Đọc [Đề bài và cách làm](docs/01-overview.md), chọn bài toán ở [Chặng 1](docs/03-task.md). Muốn chắc chắn hoàn thành trong giờ, chọn [bài A: trợ lý đặt vé](docs/02-example.md).
4. Mở ba cuộc chat riêng: **Trợ lý**, **App** và **Giám khảo**. Chat App không được xem ground truth. Dùng cùng model cho App v1 và v2.
5. Làm lần lượt các chặng bên dưới. Điền các file ở thư mục gốc; chỉ tạo `results/v1.csv` sau khi đã commit rubric và quality bar.
6. Nộp link repo Public của bạn tại bài **Lab Submission** trên LMS trước 23:59 cùng ngày học.

| Chặng | Nội dung | Kết quả chính |
|---|---|---|
| [1](docs/03-task.md) | Chọn bài toán và định nghĩa task | `1-task.md` |
| [2](docs/04-dataset.md) | Tạo và tự soát dataset | `2-dataset.csv`, `2-dataset-review.md` |
| [3](docs/05-rubric.md) | Vibe check, rubric, graders, quality bar | `3-rubric.md`, `prompts/judge.md` |
| [4](docs/06-run.md) | Chạy v1 và phân tích lỗi | `results/v1.csv`, `4-analysis.md` |
| [5](docs/07-improve.md) | Sửa prompt, đo lại, quyết định | `prompts/app-v2.md`, `results/v2.csv`, `5-decision.md` |
| [Nộp bài](docs/08-submission.md) | AI log, checklist, cấu trúc và tiêu chí chấm | `AI_SUPPORT_LOG.md`, README |

Đọc [bài toán mẫu và 6 ca minh họa](docs/02-example.md) nếu chọn A. File [examples/bus-sample.csv](examples/bus-sample.csv) chỉ là ví dụ; dataset nộp cần ít nhất 20 ca thuộc ít nhất 5 nhóm, có ground truth đã tự soát và ghi lại quá trình soát.

## Thứ tự cần giữ

1. Chốt task, dataset, rubric, ngưỡng chất lượng và luật quyết định. **Commit `3-rubric.md` trước khi tạo hoặc commit `results/v1.csv`.**
2. Chạy v1: chỉ đưa input cho Chat App, không đưa đáp án. Chấm và phân tích theo tiêu chí, nhóm ca và mã ca; đếm lỗi nghiêm trọng riêng.
3. Đổi prompt một lần, chạy lại **toàn bộ** dataset với cùng model và cách chấm; ghi cả ca cải thiện lẫn regression. Thêm ít nhất 2 ca mới vào dataset sau khi so sánh, ghi rõ phiên bản dataset.
4. Ghi rõ AI giúp gì và bạn đã kiểm thế nào. Không chấm điểm dựa trên việc v2 cao hay thấp, mà chấm quy trình và bằng chứng.

Chi tiết và thang điểm 100: [hướng dẫn nộp bài](docs/08-submission.md).

## Thông tin học viên

- Họ và tên: <!-- Điền -->
- Mã học viên: <!-- Điền -->
- Bài đã chọn: A / B / C <!-- Chọn một -->
- Công cụ và model dùng cho Chat App v1 và v2: <!-- Điền -->

## Ba dòng trả lời sếp

- Kết quả v1: <!-- Điền sau khi chạy -->
- Kết quả v2: <!-- Điền sau khi chạy -->
- Quyết định Ship / Iterate / Revert và lý do theo luật đã chốt: <!-- Điền -->
