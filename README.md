# 🎵 Melody Space – Hệ thống quản lý nhân sự & vận hành chuỗi (Giai đoạn 1)

> **Business Analysis project** · Học phần Phân tích nghiệp vụ (BA) · Học viện Ngân hàng · Nhóm 1 · 2026
>
> 🇬🇧 *A complete BA deliverable set (Project Scope → User Stories → Acceptance Criteria, BPMN & Wireframes) for an HR & shift-management system serving a 4-branch music-studio chain in Hà Nội.*

---

## 📌 Tóm tắt nhanh

| | |
|---|---|
| **Khách hàng giả định** | Công ty TNHH Melody Space – phòng tập nhạc theo giờ, cho thuê nhạc cụ, hỗ trợ kỹ thuật âm thanh |
| **Quy mô** | 4 chi nhánh tại Hà Nội · 29 nhân sự |
| **Vấn đề** | Quản lý ca làm bằng Google Sheet + Zalo → thao tác thủ công, sai sót chấm công, thiếu người giờ cao điểm, điều động liên chi nhánh mất thời gian |
| **Giải pháp đề xuất** | Hệ thống tập trung: hồ sơ nhân sự, phân quyền, đăng ký/điều phối ca, nghỉ phép, nhượng ca |
| **Phạm vi bài này** | Giai đoạn 1 – Số hóa vận hành và quản lý nhân sự cốt lõi |
| **Quy mô tài liệu** | **5 Theme · 13 Epic · 33 User Story** – mỗi story đều có BPMN, Acceptance Criteria, Wireframe |

---

## 📂 Tài liệu trong repo (đọc theo thứ tự)

| # | Tài liệu | Nội dung | Xem |
|---|---|---|---|
| 1 | **Project Scope Statement (PSS)** | Mục tiêu, bối cảnh, vấn đề nghiệp vụ, stakeholder, trong/ngoài phạm vi, WBS, rủi ro, ràng buộc | [📄 Mở file](./01_PSS_Project_Scope_Statement.pdf) |
| 2 | **User Stories (US)** | Danh sách user story theo Theme → Epic | [📄 Mở file](./02_User_Stories.pdf) |
| 3 | **Acceptance Criteria (AC)** | Với mỗi story: BPMN → Acceptance Criteria → Wireframe | [📄 Mở file](./03_Acceptance_Criteria.pdf) |

```mermaid
flowchart LR
    A["1. PSS<br/>Phạm vi & mục tiêu"] --> B["2. User Stories<br/>Theme → Epic → Story"]
    B --> C["3. Acceptance Criteria<br/>BPMN + AC + Wireframe"]
```

---

## 🧩 Cấu trúc yêu cầu

```mermaid
mindmap
  root((Melody Space<br/>Giai đoạn 1))
    Theme 1: Hồ sơ nhân sự & phân quyền
      Truy cập và bảo mật
      Quản lý hồ sơ & phân quyền
    Theme 2: Đăng ký ca làm việc
      Khung lịch tuần & định biên
      Đăng ký ca trực tuyến
    Theme 3: Điều phối lịch làm việc
      Cảnh báo thiếu định biên / xung đột
      Điều chỉnh & chốt lịch tuần
      Điều động liên chi nhánh
    Theme 4: Quản lý nghỉ phép
      Gửi & hủy đơn
      Phê duyệt
      Theo dõi & tra cứu
    Theme 5: Quản lý nhượng ca
      Tạo / hủy / phản hồi
      Phê duyệt
      Tìm kiếm & lọc lịch sử
```

| Theme | Số Epic | Số User Story |
|---|:--:|:--:|
| 1. Quản lý hồ sơ nhân sự & phân quyền | 2 | 10 |
| 2. Đăng ký ca làm việc | 2 | 5 |
| 3. Điều phối lịch làm việc | 3 | 6 |
| 4. Quản lý nghỉ phép | 3 | 6 |
| 5. Quản lý nhượng ca | 3 | 6 |
| **Tổng** | **13** | **33** |

---

## 🎯 Mục tiêu Giai đoạn 1

- Thay thế 100% việc quản lý bằng Google Sheet/Zalo tại 4 chi nhánh
- Số hóa hồ sơ của toàn bộ nhân sự; phân quyền theo vai trò
- Đồng bộ lịch ca, nghỉ phép, nhượng ca theo thời gian thực
- Tự động khóa ô đăng ký khi đủ người; cảnh báo ca thiếu định biên hoặc trùng lịch

> Giai đoạn 2 (ngoài phạm vi bài này): chấm công GPS, dashboard quản trị, hợp đồng điện tử, kết nối máy chấm công, nhật ký thao tác.

---

## 🛠️ Kỹ năng BA thể hiện trong dự án

- **Xác định phạm vi:** Project Scope Statement, WBS, stakeholder, giả định – rủi ro – ràng buộc
- **Thu thập & đặc tả yêu cầu:** User Story theo mô hình Theme → Epic → Story
- **Mô hình hóa quy trình:** BPMN (As-is/To-be theo từng chức năng)
- **Tiêu chí nghiệm thu:** Acceptance Criteria chi tiết cho từng story
- **Thiết kế giao diện:** Wireframe minh họa luồng người dùng
- **Công cụ:** Microsoft Word (soạn tài liệu), BPMN (mô hình hóa quy trình), Wireframe (thiết kế giao diện)

---

## 👥 Nhóm thực hiện (Nhóm 1)

Phạm Thị Thu Dịu (Nhóm trưởng) · Vũ Nam Khánh · **Nguyễn Thu Lan** · Lường Thị Hà Linh · Đỗ Quang Thanh

**Giảng viên hướng dẫn:** ThS. An Phương Điệp

### 🙋 Phần đóng góp của tôi (Nguyễn Thu Lan)

- Phụ trách **Theme 5 – Quản lý nhượng ca** trong tài liệu Acceptance Criteria (3 Epic, 6 User Story):
  - Epic 5.1: Tạo, hủy và phản hồi yêu cầu nhượng ca
  - Epic 5.2: Phê duyệt yêu cầu nhượng ca
  - Epic 5.3: Tìm kiếm và lọc lịch sử nhượng ca
- Đối chiếu Acceptance Criteria với User Story để đảm bảo nhất quán giữa hai tài liệu
- Tham gia cùng nhóm xây dựng Project Scope Statement và bộ User Story của toàn dự án

---

## ℹ️ Ghi chú

Đây là bài tập học phần, nội dung doanh nghiệp và số liệu mang tính giả định phục vụ học tập.
