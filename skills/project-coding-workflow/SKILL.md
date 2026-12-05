---
name: project-coding-workflow
description: "Luồng chuẩn làm việc với dự án, từ lên ý tưởng đến triển khai, gồm sửa giao diện. Phân 3 tuyến: Tuyến nhanh (Fast Path), Tuyến Lên ý tưởng & Mài sắc yêu cầu (Ideation/Grill/Spec), và Tuyến triển khai Base Code 5 bước (Khảo sát -> Thiết kế/Ponytail -> Triển khai -> Kiểm chứng -> Lưu nhớ)."
---

# Project Coding & Ideation Workflow

Quy trình chuẩn hóa toàn diện từ lúc **thai nghén ý tưởng** đến khi **viết code vào base code dự án**. Luồng này phối hợp chặt chẽ giữa:
- **Tư duy kiến tạo & Thử thách ý tưởng:** `grilling`, `domain-modeling`, `prototype`, `to-spec`.
- **Tính kỷ luật của ECC & Triết lý Ponytail:** `ponytail` (Lazy Senior Dev - The shortest working diff).
- **Quy tắc làm việc cốt lõi:** [`ducanh-code-rule`](../ducanh-code-rule/SKILL.md), `verification-before-completion`, `memory-discipline`.

---

**Sửa giao diện:** Ở mọi tuyến, dùng skill [`a2ui`](https://a2ui.org/) trước khi chỉnh sửa giao diện. Áp dụng hướng dẫn tích hợp A2UI khi yêu cầu liên quan đến UI do agent tạo lúc chạy. Với các chỉnh sửa UI thông thường, dùng các thành phần và kiến trúc hiện có của dự án.

**Tra cứu codebase bằng Graphify (tiết kiệm token):** Ở mọi tuyến (kể cả Fast Path khi cần giải thích luồng code hoặc Bước 1 trước khi sửa base code), nếu dự án (hoặc thư mục app con trong monorepo) đã có `graphify-out/graph.json`, ưu tiên chạy `graphify query "<câu hỏi>"` (cùng `path`, `explain`, `section`; thêm `--graph <đường dẫn>` với monorepo) trước khi `grep` rộng hoặc đọc nhiều file mã nguồn. Chỉ đọc `GRAPH_REPORT.md` khi cần nhìn tổng quan kiến trúc, và chỉ mở file mã nguồn ở đúng vị trí graph chỉ ra hoặc khi cần sửa/debug chi tiết.

## 1. Cơ chế phân tầng tác vụ (3-Lane Routing)

```mermaid
flowchart TD
    A["Nhận yêu cầu từ người dùng"] --> B{"Phân loại mục tiêu"}
    
    B -- "Tra cứu, sửa typo, format, script tạm" --> C["⚡ 1. Tuyến nhanh (Fast Path)<br/>Xử lý trực tiếp, không thủ tục"]
    
    B -- "Ý tưởng mới, bài toán mở, chưa rõ spec" --> D["💡 2. Tuyến Lên ý tưởng (Ideation Path)<br/>Mài sắc yêu cầu, Prototype, Chốt Spec"]
    
    B -- "Đã có spec / Sửa trực tiếp vào Base Code" --> E["🏗️ 3. Tuyến triển khai Base Code<br/>Quy trình 5 bước tinh gọn (Ponytail + ducanh-code-rule)"]

    D -->|"Sau khi chốt Spec & Phương án"| E
```

---

## 2. Tuyến 1: ⚡ Tuyến nhanh (Fast Path)
* **Áp dụng cho:**
  * Giải đáp thắc mắc kỹ thuật, tra cứu cú pháp, giải thích luồng code.
  * Sửa lỗi chính tả (typo), đổi tên biến đơn lẻ không ảnh hưởng public API.
  * Sửa định dạng (formatting), dọn import thừa không thay đổi hành vi.
  * Chạy các script tạm (scratch), đo đạc nhanh hoặc kiểm tra trạng thái môi trường.
* **Hành động:** Thực hiện trực tiếp, ngắn gọn, dứt điểm ngay mà không cần qua các bước thủ tục.

---

## 3. Tuyến 2: 💡 Tuyến Lên ý tưởng & Mài sắc yêu cầu (Ideation & Discovery)
*Áp dụng khi người dùng có ý tưởng mới, bài toán kinh doanh mở, hoặc yêu cầu còn mơ hồ trước khi bắt tay vào code.*

1. **Khơi gợi & Thử thách ý tưởng (`grilling` / `/grill-me`):**
   * Đóng vai trò đối thoại phản biện (Relentless Interviewer) để bóc tách ý tưởng thành **Cây quyết định (Design Tree)**.
   * Đặt các câu hỏi trúng đích theo từng đợt (rounds) kèm câu trả lời khuyến nghị:
     * Đối tượng thụ hưởng (actor/user) là ai?
     * Luồng chính (happy path) và các trường hợp biên/ngoại lệ (edge cases: rớt mạng, retry, timeout, conflict)?
     * Các ranh giới phi chức năng: Tải dự kiến, bảo mật, thời gian đáp ứng?
2. **Mô hình hóa miền nghiệp vụ (`domain-modeling`):**
   * Thống nhất bảng thuật ngữ chung (Glossary), định hình các Thực thể (Entities), Giá trị (Value Objects), và ranh giới nghiệp vụ (Bounded Contexts) để tránh hiểu nhầm khi code.
3. **Thử nghiệm nhanh không ràng buộc (`prototype`):**
   * Dựng một bản mockup giao diện nhỏ, state model giả lập hoặc script thử nghiệm độc lập (throwaway prototype) để người dùng "sờ tận tay" và cảm nhận luồng xử lý trước khi quyết định đưa vào base code.
4. **Cô đọng thành đặc tả kỹ thuật (`to-spec`):**
   * Tổng hợp thành bản Spec chuẩn: **Problem Statement ➔ Solution ➔ Danh sách User Stories** rõ ràng, sẵn sàng chuyển sang giai đoạn code dự án.

---

## 4. Tuyến 3: 🏗️ Tuyến triển khai Base Code (5 Bước tinh gọn)
*Áp dụng khi đã có yêu cầu/spec rõ ràng và bắt đầu tác động vào mã nguồn dự án.*

### Bước 1: Khảo sát & Tra cứu bộ nhớ (Context & Recall)
* **Tra cứu trí nhớ chia sẻ (`recall`):** Kiểm tra Agent Memory xem dự án đã có quyết định kiến trúc, quy ước đặt tên hay lưu ý đặc biệt nào chưa.
* **Tra cứu đồ thị Graphify trước khi quét file (`graphify`):** Nếu dự án (hoặc `<app>/graphify-out/graph.json` trong monorepo) đã có `graph.json`, chạy `graphify query` / `path` / `explain` / `section` trước để khoanh vùng module và callers với ít token nhất, tránh đọc tràn lan toàn bộ codebase.
* **Đọc codebase trước khi sửa:**
  * Lần theo luồng thực tế từ Controller/Entrypoint ➔ Service ➔ Repository ➔ Database/Client.
  * Đọc các callers liên quan để đánh giá phạm vi ảnh hưởng (impact analysis).

### Bước 2: Thiết kế giải pháp & Đề xuất phê duyệt (Design & Propose)
* Dùng `ponytail` để chọn thay đổi nhỏ nhất đáp ứng yêu cầu. Với Java, áp dụng [ducanh-code-rule](../ducanh-code-rule/SKILL.md) khi chọn code tái sử dụng và vị trí đặt code.
* Khi thay đổi truy vấn, dùng [sql-query-tuning](../sql-query-tuning/SKILL.md) để kiểm tra cách lấy dữ liệu, index và phân trang.
* **Nguyên tắc "Đề xuất trước khi đổi logic":**
  * Nếu giải pháp tác động tới nghiệp vụ, luồng async, transaction, locking, validation: **Phải trình bày vấn đề, phương án, phạm vi, ưu/nhược điểm và rủi ro cho người dùng phê duyệt** trước khi bắt tay viết code.
  * Chỉ sửa đúng phạm vi đã chốt, không tự ý mở rộng scope.

### Bước 3: Triển khai tinh gọn (The Smallest Complete Change)
* Triển khai phương án đã chốt ở Bước 2 theo cấu trúc của dự án.
* Với thay đổi code Java, áp dụng mục kiểm thử của [ducanh-code-rule](../ducanh-code-rule/SKILL.md). Chạy test case mới cùng các test liên quan ở Bước 4.

### Bước 4: Tự rà soát & Kiểm chứng bằng chứng (Review, Security & Verification)
* **Rà soát chất lượng & Tinh gọn (`ponytail-review`):**
  * Đánh giá theo thứ tự: Đúng logic ➔ An toàn (transaction, deadlock) ➔ Chịu tải tốt ➔ Tinh gọn (Lean - xóa code thừa, không import bừa bãi).
* Áp dụng [security-audit](../security-audit/SKILL.md) cho bề mặt vừa sửa, gồm truy vấn, phân quyền đối tượng, secret và log.
* **Bằng chứng trước khi công bố (`verification-before-completion`):**
  * Chạy lệnh build / compile thực tế của dự án (`mvn test-compile`, `mvn compile`, `gradle build -x test`,...).
  * Khi thay đổi hành vi của UI hoặc API, chạy luồng bị ảnh hưởng và đính kèm bằng chứng trong báo cáo bàn giao hoặc PR. Ghi bước tái hiện, kết quả mong đợi và kết quả thực tế. Dùng ảnh hoặc clip cho UI khi cần thấy giao diện hay thao tác, và kết quả test tích hợp hoặc phản hồi API đã che dữ liệu nhạy cảm cho backend. Nếu không chạy được luồng, ghi rõ điều kiện còn thiếu.
  * Với luồng web, ưu tiên Chrome DevTools (Chrome Debug) trên máy nếu kiểm chứng được hành vi cần xem.
  * Chỉ khi lệnh kiểm tra trả về thành công (exit code 0) mới kết luận đã hoàn thành tác vụ.

### Bước 5: Chuẩn hóa Commit & Lưu giữ tri thức (Commit & Housekeeping)
* **Viết Commit chuẩn quốc tế (`conventional-commits`):**
  * Soạn Git Commit Message theo chuẩn Conventional Commits: `<type>(<scope>): <mô tả ngắn bằng thể mệnh lệnh>`. Ví dụ: `feat(order): add idempotency key for checkout`.
  * Tuân thủ tính nguyên tử: 1 commit cho 1 thay đổi logic trọn vẹn.
* **Khi cùng một lỗi phải sửa lần thứ hai**, xác định nguyên nhân chung. Trong phạm vi thay đổi, ưu tiên sửa code hoặc API để ngăn lỗi tái diễn. Nếu cần phát hiện lỗi tự động, dùng lint, compiler hoặc test hồi quy theo chính sách kiểm thử ở Bước 3. Với quy ước cần người đánh giá, ghi một ví dụ đúng vào hướng dẫn của dự án.
* **Lưu tri thức (`remember`):**
  * Nếu trong quá trình làm việc phát hiện ra một gotcha (bẫy kỹ thuật), quy ước ngầm của codebase hoặc quyết định được người dùng phê duyệt, lưu ngắn gọn vào Agent Memory để dùng chung cho các phiên làm việc sau.

