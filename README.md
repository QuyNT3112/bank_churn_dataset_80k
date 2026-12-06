# Bank Customer Churn & Retention Analytics (80,000 Customers)

Dự án phân tích rời bỏ khách hàng ngân hàng (**Bank Customer Churn & Retention Analytics**) được xây dựng trên nền tảng **Power BI Project (`.pbip` — PBIR & TMDL)** kết hợp cùng bộ dữ liệu `bank_churn_dataset_80k.csv` (**80.000 khách hàng**, **25 trường thông tin**).

---

## 1. Tổng quan chỉ số toàn hệ thống (Executive KPIs)

| Chỉ số (DAX Measure) | Giá trị thực tế | Ghi chú |
|---|---:|---|
| **Total Customers** | **80,000** | Tổng số khách hàng trong tập dữ liệu |
| **Churned Customers** | **14,400** | Số khách hàng đã rời bỏ (`exit = True`) |
| **Churn Rate** | **18.00%** | Tỷ lệ rời bỏ toàn danh mục |
| **Balance at Risk** | **282,376,186,875 VNĐ** | ~**282.38 tỷ VNĐ** (chiếm **5.77%** tổng số dư `4,894.66 tỷ VNĐ`) |
| **Avg Risk Score** | **0.2693** | Nhóm rời bỏ: **0.3543** \| Nhóm ở lại: **0.2506** (cao hơn **+41.4%**) |

---

## 2. Phân tích chuyên sâu: Yếu tố "Độ gắn kết đa dịch vụ & Chuyển đổi số" (`nums_service` & `digital_behavior`)

Trong toàn bộ các yếu tố nhân khẩu học, tài chính và hành vi, **số lượng dịch vụ sử dụng (`nums_service`)** kết hợp với **mức độ hoạt động trên kênh số (`active_member` / `digital_behavior`)** là hai động lực giải thích mạnh nhất sự sụt giảm tỷ lệ rời bỏ và quy mô dòng tiền rủi ro.

### 2.1. Hiệu ứng "Neo giữ đa dịch vụ" (`nums_service`)
Số liệu từ 80.000 khách hàng cho thấy một **tương quan nghịch tuyến tính rất rõ nét**: khách hàng sử dụng càng nhiều dịch vụ thì tỷ lệ rời bỏ giảm theo cấp số nhân.

| Số dịch vụ (`nums_service`) | Tổng KH | KH rời bỏ | Churn Rate | Balance at Risk (VNĐ) | Tỷ trọng Balance at Risk |
|:---:|---:|---:|---:|---:|---:|
| **1** | 13,519 | 4,553 | **33.68%** | 85,172,454,043 | **30.16%** |
| **2** | 14,860 | 3,827 | **25.75%** | 76,482,161,774 | **27.09%** |
| **3** | 15,256 | 3,037 | **19.91%** | 60,519,581,388 | 21.43% |
| **4** | 12,800 | 1,715 | **13.40%** | 33,798,365,087 | 11.97% |
| **5** | 9,244 | 816 | **8.83%** | 17,022,774,678 | 6.03% |
| **6** | 6,049 | 300 | **4.96%** | 6,567,812,129 | 2.33% |
| **7** | 3,743 | 97 | **2.59%** | 1,794,572,959 | 0.64% |
| **8** | 4,529 | 55 | **1.21%** | 1,018,464,817 | 0.36% |

**Dẫn chứng & Phát hiện cốt lõi:**
- **Nhóm "1–2 dịch vụ" là tâm điểm thất thoát:** Dù chỉ chiếm **35.47%** tổng số khách hàng (`28,379 / 80,000`), nhóm này tạo ra tới **58.19%** tổng số khách hàng rời bỏ (`8,380 / 14,400`) và **57.25%** tổng số dư rủi ro (`161.65 tỷ / 282.38 tỷ VNĐ`).
- **Ngưỡng an toàn từ 5 dịch vụ trở lên:** Khi khách hàng nâng số dịch vụ từ **1 lên 5**, Churn Rate giảm từ **33.68%** xuống **8.83%** (giảm gần **4 lần**). Tại mốc **8 dịch vụ**, Churn Rate chỉ còn **1.21%** — thấp hơn **27.8 lần** so với nhóm 1 dịch vụ.

---

### 2.2. Khoảng cách giữa Kênh số (`mobile`) và Giao dịch truyền thống (`offline`)
Dữ liệu ghi nhận sự đồng nhất hoàn toàn giữa trạng thái `active_member` và kênh hành vi `digital_behavior`:

| Nhóm hành vi | Tổng KH | Tỷ trọng | KH rời bỏ | Churn Rate | Balance at Risk (VNĐ) | Tỷ trọng Balance at Risk |
|---|---:|---:|---:|---:|---:|---:|
| **`offline` (`active_member = False`)** | 62,824 | 78.53% | 13,283 | **21.14%** | 269,139,052,460 | **95.31%** |
| **`mobile` (`active_member = True`)** | 17,176 | 21.47% | 1,117 | **6.50%** | 13,237,134,415 | **4.69%** |

**Dẫn chứng & Phát hiện cốt lõi:**
- Khách hàng **`offline` / không hoạt động** có tỷ lệ rời bỏ **21.14%**, cao gấp **3.25 lần** nhóm **`mobile` / đang hoạt động** (**6.50%**).
- Nghiêm trọng hơn, nhóm `offline` chiếm tới **92.24%** tổng số ca rời bỏ và **95.31%** tổng lượng tiền gửi có nguy cơ thất thoát (~**269.14 tỷ VNĐ**). Điều này cho thấy việc thiếu gắn kết trên ứng dụng Mobile Banking là tín hiệu sớm rõ ràng nhất của hành vi rời bỏ.

---

### 2.3. Đối chiếu theo Phân khúc Khách hàng (`customer_segment`) & Mức độ Rủi ro (`risk_segment`)
- **Theo `customer_segment`:**
  - `Mass` (`21,436` KH): Churn Rate cao nhất đạt **39.48%** (`8,462` KH rời bỏ; `103.13 tỷ VNĐ` Balance at Risk).
  - `Emerging` (`31,662` KH): Churn Rate **17.62%**, nhưng là phân khúc gây thiệt hại tiền gửi lớn nhất với **157.78 tỷ VNĐ** Balance at Risk (**55.88%** toàn ngân hàng).
  - `Affluent` (`11,210` KH): Churn Rate **3.10%** (`20.26 tỷ VNĐ` Balance at Risk).
  - `Priority` (`15,692` KH): Churn Rate cực thấp **0.07%** (`11` KH rời bỏ; `1.20 tỷ VNĐ` Balance at Risk).
- **Lưu ý quan trọng tại Phễu hành động (Trang 3 — `Retention Action List`):**
  - Tổng khách hàng (`80,000`) → Khách hàng đang ở lại (`65,600`) → Nhóm `risk_segment = "Medium"` (`2,158` KH).
  - Toàn bộ khách hàng `Priority` và `Affluent` hiện đều nằm ở nhóm `risk_segment = "Low"`, nên tầng lọc cuối `Medium Risk + Priority/Affluent` bằng **`0`**. Tuy nhiên, nhóm `risk_segment = "Medium"` trên toàn tập dữ liệu có tỷ lệ rời bỏ thực tế lên tới **58.87%** (`3,089 / 5,247` KH), đồng nghĩa **2,158 khách hàng `Medium Risk` đang ở lại** (thuộc phân khúc `Emerging` và `Mass`) chính là nhóm cần ưu tiên can thiệp giữ chân ngay lập tức.

---

## 3. Khuyến nghị hành động (Actionable Recommendations)

1. **Chiến dịch Cross-sell cho nhóm 1–2 dịch vụ (ưu tiên `Emerging` & `Mass`):** Thiết kế gói combo sản phẩm (thẻ + tiết kiệm + thanh toán tự động) để đẩy khách hàng vượt qua ngưỡng **3–4 dịch vụ**, có thể giảm trực tiếp Churn Rate từ **25–34%** xuống dưới **13%**.
2. **Kích hoạt chuyển đổi số (`offline` → `mobile`):** Tập trung vào **62,824 khách hàng `offline`** (nơi tập trung **95.31%** Balance at Risk) bằng ưu đãi kích hoạt Mobile App và miễn phí giao dịch trực tuyến.
3. **Can thiệp trực tiếp danh sách `2,158` khách hàng `Medium Risk` đang ở lại:** Sử dụng bảng **Retention Priority Action List** ở Trang 3 (đã lọc `exit = False` và sắp xếp giảm dần theo `balance`, `risk_score`) để đội ngũ RM/Call Center liên hệ giữ chân các khách hàng có số dư cao trước khi rời bỏ.

---

## 4. Cấu trúc dự án Power BI (`.pbip`)

```text
bank_churn_dataset_80k/
├── bank_churn_dataset_80k.csv                  # Dữ liệu gốc (80,000 dòng, 25 cột)
├── bank-churn.pbip                             # Tệp mở dự án Power BI Project
├── bank-churn.SemanticModel/                   # Mô hình dữ liệu chuẩn TMDL + 9 DAX Measures
│   ├── definition.pbism
│   └── definition/
│       ├── database.tmdl
│       ├── model.tmdl
│       └── tables/bank_churn_dataset_80k.tmdl
└── bank-churn.Report/                          # Giao diện báo cáo chuẩn PBIR (3 trang, 1280x720)
    ├── definition.pbir
    ├── StaticResources/RegisteredResources/BankingTheme.json
    └── definition/
        ├── report.json
        └── pages/
            ├── ExecutiveOverview01/            # Trang 1: Tổng quan điều hành
            ├── BehavioralRisk02/               # Trang 2: Phân tích hành vi & rủi ro
            └── RetentionAction03/              # Trang 3: Phễu & Danh sách hành động
```
