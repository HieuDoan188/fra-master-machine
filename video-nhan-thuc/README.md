# Video Nhận Thức (video-nhan-thuc)

Flow tạo video có lồng tiếng tiếng Việt về các vấn đề đang được bàn luận ở Việt Nam, nhằm nâng cao nhận thức và kiến thức. Video dùng ảnh chụp thực tế lấy từ internet, có ghi nguồn và giấy phép.

👉 Kế hoạch chi tiết: [PLAN.md](PLAN.md)

## Cấu trúc

```
video-nhan-thuc/
├── PLAN.md                 # Kế hoạch & kiến trúc (đang chờ duyệt)
├── config/
│   ├── settings.example.yaml   # Cấu hình mẫu, copy thành settings.yaml
│   └── .env.example            # Mẫu API key, copy thành .env (không commit)
├── prompts/                # Prompt cho LLM ở từng bước (topic, research, script, image-judge)
├── pipeline/               # Code từng bước 1→7 (chưa viết)
├── assets/
│   ├── music/              # Nhạc nền miễn phí bản quyền
│   ├── fonts/              # Font hỗ trợ tiếng Việt
│   └── branding/           # Logo, intro, outro
├── episodes/               # Mỗi video một thư mục <ngày>-<slug> (nội dung gitignored)
└── docs/                   # Ghi chú pháp lý, hướng dẫn chọn nguồn ảnh…
```
