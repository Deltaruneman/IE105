# IE105 — Hệ thống Phát hiện Bất thường Giao dịch & Rà soát AML (Web App)

Phiên bản Web App kiến trúc **FastAPI + Frontend Dashboard + SQLite State**, phát triển từ notebook nghiên cứu [IE105_Phat_Hien_Rui_Ro_Giao_Dich_VN_Optimized.ipynb](IE105_Phat_Hien_Rui_Ro_Giao_Dich_VN_Optimized.ipynb) và hỗ trợ chạy trực tiếp trên **Google Colab** lẫn máy cá nhân.

## Cấu trúc dự án

```text
├── core/
│   ├── config.py        # Cấu hình ngưỡng kỹ thuật, pháp lý (as_of=2026-11-24) & schema
│   ├── rules.py         # Vector hóa reporting_candidates() và aml_review_flags() (giữ NA)
│   ├── features.py      # Đặc trưng nhân quả 24h dùng chung cho batch và online
│   ├── modeling.py      # Huấn luyện & so sánh 8 mô hình (4 supervised + 4 unsupervised)
│   └── pipeline.py      # RiskEngine tách riêng 3 đầu ra độc lập
├── app/
│   ├── main.py          # FastAPI REST API + phục vụ frontend trên cùng 1 cổng (8000)
│   ├── schemas.py       # Pydantic schemas
│   └── storage.py       # SQLite lưu lịch sử nhân quả 24h & hàng đợi chuyên viên AML
├── frontend/
│   ├── index.html       # Dashboard 4 tab (Tổng quan 8 model, Online Tx, Batch CSV, Queue)
│   ├── styles.css
│   └── app.js
├── tests/
│   └── test_core.py     # Kiểm thử rule, parity online/batch và FastAPI endpoints
├── train.py             # Script huấn luyện offline tạo artifacts_vn_8models/
├── run_server.py        # Khởi chạy Uvicorn local
└── IE105_WebApp_Colab.ipynb  # Notebook chạy Web App trên Google Colab
```

## Chạy trên Google Colab (Khuyên dùng)

1. Đẩy thư mục dự án lên GitHub hoặc Google Drive.
2. Mở [IE105_WebApp_Colab.ipynb](IE105_WebApp_Colab.ipynb) trên Google Colab.
3. Chạy lần lượt các cell:
   - Chọn `GITHUB_REPO_URL` hoặc `USE_GOOGLE_DRIVE = True`.
   - Cài đặt thư viện (`requirements.txt`).
   - Huấn luyện 8 mô hình (`python train.py --max-step 48`, hoặc `--demo-synthetic` để test nhanh).
   - Khởi chạy FastAPI và mở giao diện qua `serve_kernel_port_as_window(8000)` hoặc `cloudflared` (`*.trycloudflare.com`).

## Chạy trên máy cá nhân (Local)

```bash
pip install -r requirements.txt

# 1. Huấn luyện với PaySim (tự tải qua kagglehub) hoặc trỏ --csv tới file cục bộ
python train.py --max-step 48
# Hoặc smoke-test nhanh không cần tải PaySim:
# python train.py --demo-synthetic

# 2. Chạy Web App (API + Frontend tại http://127.0.0.1:8000)
python run_server.py --host 127.0.0.1 --port 8000

# 3. Chạy unit tests
pytest -v
```

## Lưu ý nghiệp vụ & pháp lý

- Hệ thống xuất **3 đầu ra độc lập**: (1) ứng viên báo cáo theo ngưỡng, (2) dấu hiệu kỹ thuật cần rà soát AML, (3) điểm mô hình gian lận/bất thường. Không đầu ra nào tự kết luận hành vi phạm tội.
- Thiếu dữ liệu đầu vào (VN/KYC) được giữ `NA`, tuyệt đối không tự coi là `False`.
- Phiên bản quy tắc mặc định áp dụng mốc rà soát `2026-11-24` (Luật 14/2022/QH15, QĐ 11/2023/QĐ-TTg, Thông tư 27/2025/TT-NHNN). Với giao dịch từ `01/12/2026` trở đi (hiệu lực Luật 23/2026/QH16), giao diện hiển thị cảnh báo phiên bản quy tắc.
