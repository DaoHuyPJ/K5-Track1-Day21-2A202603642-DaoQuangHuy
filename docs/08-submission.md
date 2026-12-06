## Bước 6 · AI log và nộp (10 phút)

Ghi vào `AI_SUPPORT_LOG.md` việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ví dụ:

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Sinh 24 ca và ground truth | AI | Tự giải trước từng ca; sửa 5 ca (A07, A11…) tính sai “thứ Sáu này” |
| Đề xuất rubric | AI | Viết lại 2 tiêu chí còn chữ “phù hợp” thành điều quan sát được |
| Chấm reply | AI Giám khảo | Chấm tay 8 ca, khớp 6/8, sửa rubric câu hỏi lại |
| Chốt ngưỡng và quyết định | Bạn | Commit trước khi chạy v1 |

Không trừ điểm vì dùng AI nhiều. Chỉ trừ khi khai thiếu, hoặc không kiểm lại kết quả AI đưa ra.

Viết README.md ba dòng để trả lời sếp: v1 đạt bao nhiêu, v2 đạt bao nhiêu, quyết định gì và vì sao. Nếu còn giờ, mỗi bàn chia sẻ một lỗi bất ngờ nhất bộ eval bắt được.

## Cách nộp

Repo của bạn:

- Tên repo: `K5-Track1-Day21-MãHọcViên-HọVàTên`, viết không dấu, không cách. Ví dụ: học viên Nguyễn Văn An, mã 2501234, đặt tên `K5-Track1-Day21-2501234-NguyenVanAn`.
- Để Public, để giảng viên mở được.
- Cấu trúc:

```
K5-Track1-Day21-2501234-NguyenVanAn/
├── README.md               ← họ tên, mã HV, bài đã chọn (A/B/C), tên model dùng cho Chat App, 3 dòng trả lời sếp
├── 1-task.md               ← §1
├── 2-dataset.csv           ← §2, đã thêm ca mới ở Bước 5
├── 2-dataset-review.md     ← §2, các ca đã sửa, kết quả soát chéo
├── 3-rubric.md             ← §3, commit TRƯỚC khi có results/v1.csv
├── prompts/
│   ├── app-v1.md
│   ├── app-v2.md
│   └── judge.md
├── results/
│   ├── v1.csv              ← output v1 và các cột điểm
│   └── v2.csv
├── 4-analysis.md           ← §4
├── 5-decision.md           ← §5
└── AI_SUPPORT_LOG.md       ← §6
```

Trình bày bằng đoạn văn, gạch đầu dòng hay bảng đều được. Không đưa dữ liệu thật của khách hay thông tin cá nhân vào repo.

Nộp bài: dán link repo vào bài Lab Submission ngay sau bài này. Link có dạng `https://github.com/ten-github-cua-ban/K5-Track1-Day21-2501234-NguyenVanAn`

Hạn nộp: 23:59 cùng ngày học.

## Tự soi trước khi nộp

| # | Câu hỏi |
|---|---|
| 1 | Chat App có bao giờ thấy đáp án không? |
| 2 | Có ít nhất 20 ca, ít nhất 5 nhóm, và tôi đã sửa ít nhất vài ca ground truth AI tạo sai? |
| 3 | Rubric còn chữ nào kiểu “phù hợp”, “tốt”, “tự nhiên” mà chưa có điều kiện nhìn thấy được không? |
| 4 | `3-rubric.md` có commit trước file kết quả v1 không? |
| 5 | Giám khảo đã được kiểm với nhãn tay chưa, khớp bao nhiêu? |
| 6 | Lỗi nghiêm trọng có được đếm riêng, không gộp vào trung bình? |
| 7 | v2 chạy trên toàn bộ dataset, cùng model, cùng cách chấm với v1? |
| 8 | Quyết định Ship, Iterate hay Revert khớp với luật tôi viết trước? |

## Chấm điểm (100 điểm)

| Phần | Điểm | Đạt khi | Không có điểm khi |
|---|---|---|---|
| §1 Task | 10 | Input và output có giá trị hợp lệ rõ, có ràng buộc, ít nhất 5 ca biên | Đầu ra là “câu trả lời hay”; không có ca biên |
| §2 Dataset | 25 | Ít nhất 20 ca, ít nhất 5 nhóm, ca đa dạng (10); ground truth có dấu vết soát tay: ca đã sửa, lý do (10); soát chéo 5 ca với bạn (5) | Nguyên dataset AI sinh, không sửa ca nào; ca diễn đạt lại nhau |
| §3 Rubric và graders | 20 | Tiêu chí quan sát được, thang 0–2 có ví dụ (6); lỗi nghiêm trọng tách riêng (4); quality bar bằng số và luật quyết định, commit trước v1 (5); mỗi tiêu chí có cách chấm, ưu tiên luật, Judge đã kiểm với nhãn tay (5) | Ngưỡng viết sau khi có kết quả; Judge chấm mọi thứ; Judge chưa kiểm |
| §4 Chạy và phân tích | 20 | Bảng điểm theo tiêu chí và theo nhóm (6); lỗi nghiêm trọng đếm riêng (4); ít nhất 3 nhóm lỗi có mã ca (6); tách quan sát và giả thuyết (4) | Chỉ một con số trung bình; nhóm lỗi không có mã ca |
| §5 Sửa và quyết định | 15 | Thay đổi gắn với nhóm lỗi (4); chạy lại toàn bộ dataset, chỉ ra ca cải thiện và ca thụt lùi (5); quyết định theo luật viết trước (4); thêm ít nhất 2 ca mới vào dataset (2) | Chỉ chạy lại ca hỏng; Ship khi lỗi nghiêm trọng tăng |
| §6 AI log | 10 | Khai đủ, ranh giới AI và bạn rõ, có kiểm lại | Một dòng “dùng ChatGPT” |

## Gợi ý chia thời gian

| Phút (120) | Phút (90, bản rút gọn) | Việc |
|---|---|---|
| 0–10 | 0–5 | Coach mở đầu và làm mẫu 2 ca bài A |
| 10–20 | 5–12 | Bước 0–1 · Chọn bài toán, định nghĩa task |
| 20–45 | 12–32 | Bước 2 · Dataset (5 phút cuối soát chéo) |
| 45–65 | 32–47 | Bước 3 · Vibe check, rubric, ngưỡng, commit |
| 65–90 | 47–67 | Bước 4 · Chạy v1, chấm, kiểm Giám khảo, phân tích |
| 90–110 | 67–85 | Bước 5 · Prompt v2, chạy lại, quyết định |
| 110–120 | 85–90 | Bước 6 · AI log, nộp, chia sẻ |

Bản 90 phút: bài A bắt buộc, dataset đúng 20 ca, soát chéo còn 3 ca, kiểm Giám khảo còn 5 ca, bỏ phần chia sẻ cuối. Không bỏ phần soát ground truth và không bỏ bước commit ngưỡng trước khi chạy.

## Mang về sau khóa học

Năm bước ở trên là bản rút gọn của một playbook dùng được cho mọi dự án AI: chatbot, RAG, voice AI, coding agent hay AI automation. Khi làm dự án thật, bạn mở rộng ở ba chỗ lab này cố ý bỏ qua:

- Improve không chỉ bằng prompt: đổi model, sửa nguồn tri thức (RAG), sửa tool hay workflow, thêm guardrail và đường lùi. Các kỹ thuật tự tối ưu prompt như DSPy hay GEPA chỉ đáng dùng khi đã có bộ eval tin được, vì chúng tối ưu đúng theo con số bộ eval đưa ra.
- Chạy mỗi phiên bản nhiều lần: kết quả model dao động giữa các lần chạy, chênh vài điểm có thể chỉ là nhiễu (video 05).
- Chấm hành động, không chỉ lời nói: lab chỉ chấm trường trích xuất và câu trả lời. Với agent có gọi tool (đặt vé thật), cần thêm outcome, trajectory và tool-use evaluation như Part 04 của slide.
- Online eval: lấy mẫu lượt dùng thật, chấm tiếp, và đưa kiểu lỗi mới về dataset (video 03).

Mỗi artifact dùng cho việc gì:

| Artifact | Dùng để |
|---|---|
| Task definition | Chốt phạm vi: AI phải làm gì, không làm gì |
| Dataset và ground truth | Quyết định kiểm cái gì, và đúng là thế nào |
| Rubric và quality bar | Định nghĩa “tốt” và “đủ tốt để ship” |
| Graders | Đo, lặp lại được |
| Kết quả và error analysis | Biết chuyện gì đã xảy ra, vì sao |
| Improvement plan | Biết sửa gì trước |
| Quyết định và dataset có phiên bản | Biết có được ship không, và lần sau không lùi lại |

> Dataset tells us what to test. Rubric tells us what good means. Graders tell us how to measure. Results tell us what happened. Error analysis tells us why. The improvement plan tells us what to change.

---
