# PLAN: Flow tạo video lồng tiếng nâng cao nhận thức

> Trạng thái: **bản nháp để duyệt**, chưa có code.
> Mục tiêu: từ một vấn đề đang được bàn luận sôi nổi ở Việt Nam, tự động ra video có lồng tiếng tiếng Việt, phụ đề và ảnh chụp thực tế lấy từ internet (có ghi nguồn). Con người duyệt ở các điểm quan trọng.

---

## 1. Tổng quan luồng

```
[1] Săn chủ đề ──▶ [2] Nghiên cứu & kiểm chứng ──▶ [3] Viết kịch bản
        │ ✋ duyệt chủ đề                               │ ✋ duyệt kịch bản
        ▼                                               ▼
[4] Tìm & lọc ảnh thực tế ──▶ [5] Lồng tiếng (TTS) ──▶ [6] Dựng video
        │ ✋ duyệt ảnh                                   │
        ▼                                               ▼
                       [7] QA + xuất bản (mp4, srt, thumbnail, nguồn)
                                     ✋ duyệt cuối
```

Mỗi video là một **episode**, có thư mục riêng `episodes/<YYYY-MM-DD>-<slug>/`. Mỗi bước đọc output của bước trước và ghi file của mình vào đó, nên chạy lại từng bước được mà không phải làm lại từ đầu.

```
episodes/2026-12-08-gia-nha-tang/
├── topic.json          # [1] chủ đề đã chọn + lý do + độ "nóng"
├── research.md         # [2] tóm tắt, số liệu, các góc nhìn
├── sources.json        # [2] danh sách nguồn (URL, ngày, trích dẫn)
├── script.json         # [3] kịch bản chia cảnh: lời đọc + gợi ý hình
├── images/             # [4] ảnh đã tải + manifest.json (nguồn, giấy phép)
├── audio/              # [5] voice từng cảnh + timing
├── render/             # [6] clip trung gian
└── out/                # [7] final.mp4, final.srt, thumbnail.jpg, description.txt
```

---

## 2. Chi tiết từng bước

### [1] Săn chủ đề (Topic discovery)
- **Nguồn tín hiệu**
  - RSS báo chính thống: VnExpress, Tuổi Trẻ, Thanh Niên, Dân Trí, VietnamNet, VTV, Báo Chính phủ.
  - Google Trends (geo=VN), YouTube Trending VN.
  - Mạng xã hội/diễn đàn (tùy chọn, thu thập trong giới hạn điều khoản): Reddit r/VietNam, Voz, TikTok/Facebook (theo dõi thủ công nếu không có API hợp lệ).
- **Xử lý**: gom tiêu đề trong 24–72h → gom cụm theo chủ đề → LLM chấm điểm theo:
  - mức độ được thảo luận (số bài, số nguồn),
  - **giá trị nhận thức/kiến thức** (người xem học được gì?),
  - mức độ có số liệu kiểm chứng được,
  - **mức rủi ro** (chính trị nhạy cảm, tin đồn chưa xác minh, vụ án đang điều tra, đời tư cá nhân → loại hoặc gắn cờ).
- **Output**: top 5 chủ đề + góc tiếp cận gợi ý → ✋ **người chọn 1**.
- Ví dụ loại chủ đề phù hợp: lừa đảo trực tuyến, an toàn thực phẩm, giá nhà/lãi suất, ô nhiễm không khí, sạt lở/ngập, luật mới có hiệu lực (giao thông, thuế, BHXH), sức khỏe tâm thần, AI và việc làm, tiêu dùng thông minh.

### [2] Nghiên cứu & kiểm chứng
- LLM (Claude + công cụ web search) đọc **≥ 3 nguồn độc lập**, ưu tiên: văn bản pháp luật, cơ quan nhà nước, tổ chức quốc tế (WHO, WB, UNDP…), báo chính thống, nghiên cứu khoa học.
- Mọi con số/khẳng định trong `research.md` phải gắn với 1 mục trong `sources.json`. Khẳng định chỉ có 1 nguồn → đánh dấu `unverified`, không đưa vào kịch bản.
- Ghi nhận **các góc nhìn khác nhau** khi vấn đề gây tranh cãi, trình bày cân bằng, tránh kết luận thay người xem.

### [3] Viết kịch bản
- Định dạng mặc định (chỉnh trong config):
  - **Short** 9:16, 60–90 giây (~180–250 từ) cho TikTok/Reels/Shorts.
  - **Long** 16:9, 4–8 phút cho YouTube.
- Cấu trúc: Hook (3–5s) → Bối cảnh → Sự thật/số liệu → Vì sao quan trọng → Bạn có thể làm gì → Kết + nguồn.
- `script.json`: danh sách cảnh, mỗi cảnh có `narration`, `duration_hint`, `visual_query` (từ khóa tìm ảnh, cả tiếng Việt & tiếng Anh), `on_screen_text`, `source_ids`.
- Chuẩn hóa lời đọc cho TTS: viết số thành chữ khi cần, phiên âm từ viết tắt (VD: "BHXH" → "bảo hiểm xã hội"), từ tiếng Anh.
- ✋ **Người duyệt/sửa kịch bản** (bước quan trọng nhất về độ chính xác).

### [4] Tìm & lọc ảnh chụp thực tế
Đây là bước rủi ro bản quyền cao nhất, nên chia theo **thứ tự ưu tiên nguồn**:

| Ưu tiên | Nguồn | Giấy phép | Ghi chú |
|---|---|---|---|
| 1 | Wikimedia Commons API | CC BY / CC BY-SA / PD | Ảnh thực tế VN khá nhiều (địa danh, sự kiện) |
| 2 | Openverse API (gồm Flickr CC) | CC | Lọc `license_type=commercial,modification` |
| 3 | Pexels / Unsplash / Pixabay API | Giấy phép riêng, dùng thương mại được | Ảnh đời sống, không phải ảnh sự kiện cụ thể |
| 4 | Cổng thông tin cơ quan nhà nước | Tùy trang | Kiểm tra điều khoản từng trang |
| 5 | Ảnh báo chí | **Có bản quyền** | Chỉ dùng dạng *trích dẫn*: chụp màn hình bài báo có hiện rõ tên báo + ghi nguồn, thời lượng ngắn, phục vụ bình luận. Không tải ảnh gốc đem dùng lại |

- Pipeline: `visual_query` → gọi API theo thứ tự trên → lọc theo độ phân giải, tỉ lệ khung, trùng lặp (perceptual hash) → LLM vision chấm độ khớp với cảnh → chọn 1–3 ảnh/cảnh.
- `images/manifest.json` lưu cho từng ảnh: `url`, `author`, `license`, `license_url`, `source_page`, `retrieved_at`, `scene_id`. File này dùng để sinh phần ghi nguồn trên video và trong mô tả.
- **Không dùng**: ảnh có mặt người nổi rõ trong ngữ cảnh tiêu cực (nạn nhân, nghi phạm, trẻ em), ảnh giả do AI tạo nhưng trình bày như ảnh thật, ảnh có watermark của bên khác.
- ✋ **Người duyệt** lưới ảnh (contact sheet HTML) trước khi dựng.
- Thiếu ảnh phù hợp → fallback: đồ họa số liệu (chart) hoặc ảnh minh họa, **ghi rõ "ảnh minh họa"**.

### [5] Lồng tiếng (TTS tiếng Việt)
| Lựa chọn | Ưu | Nhược |
|---|---|---|
| **Azure TTS** (`vi-VN-HoaiMyNeural`, `vi-VN-NamMinhNeural`) | Chất lượng tốt, trả về **word timing** (dùng làm phụ đề), SSML | Trả phí theo ký tự (có free tier) |
| **FPT.AI TTS** / **Viettel AI TTS** | Giọng Việt tự nhiên, nhiều giọng vùng miền (Bắc/Trung/Nam) | Không có word timing → cần căn bằng Whisper |
| Google Cloud TTS (vi-VN Neural2/Wavenet) | Ổn định, có timepoint qua SSML mark | Giọng hơi "máy" hơn |
| ElevenLabs | Rất tự nhiên, clone giọng | Đắt, đôi khi phát âm tiếng Việt sai dấu |
| `edge-tts` (miễn phí) | Dùng giọng Azure, không cần key | Không chính thức, chỉ nên dùng để thử |

- Đề xuất: **Azure** làm mặc định, `edge-tts` khi prototype, cấu hình để đổi nhà cung cấp.
- Tạo audio **từng cảnh** → độ dài thật của audio quyết định độ dài cảnh.
- Hậu kỳ audio: chuẩn hóa loudness (−14 LUFS cho mạng xã hội), nhạc nền nhỏ (ducking) từ thư viện nhạc miễn phí bản quyền (YouTube Audio Library, Pixabay Music).

### [6] Dựng video
- Công cụ: **Python + FFmpeg** (MoviePy làm lớp tiện ích). Phương án nâng cao sau: Remotion (React) nếu cần motion graphic đẹp.
- Mỗi cảnh: ảnh + hiệu ứng **Ken Burns** (zoom/pan chậm) + chữ trên màn hình + chuyển cảnh nhẹ.
- **Phụ đề** burn-in kiểu karaoke từ word timing (font hỗ trợ tiếng Việt: Be Vietnam Pro, Inter), đồng thời xuất `.srt` riêng.
- Góc dưới mỗi ảnh: dòng nhỏ "Ảnh: <tác giả>/<nguồn> – <giấy phép>".
- Intro/outro + logo kênh lấy từ `assets/branding/`.
- Cảnh kết: "Nguồn tham khảo" liệt kê nguồn chính.

### [7] QA & xuất bản
- Kiểm tra tự động: thời lượng, loudness, phụ đề lệch, ảnh nào thiếu giấy phép, khẳng định nào thiếu nguồn, từ cấm/nhạy cảm.
- Sinh `description.txt` (mô tả + hashtag + danh sách nguồn + ghi công ảnh) và `thumbnail.jpg`.
- ✋ **Duyệt cuối** rồi mới đăng. Giai đoạn đầu đăng thủ công; tự động đăng (YouTube Data API, TikTok Content Posting API) để sau.

---

## 3. Công nghệ đề xuất

| Thành phần | Lựa chọn |
|---|---|
| Ngôn ngữ | Python 3.11+ |
| Điều phối | CLI đơn giản (`typer`): `vnt topic`, `vnt research`, … `vnt run --until script` |
| LLM | Claude API (nghiên cứu, kịch bản, chấm ảnh bằng vision) |
| Thu thập | `feedparser`, `httpx`, `trafilatura` (trích nội dung bài báo), `pytrends` |
| Ảnh | Wikimedia/Openverse/Pexels API, `Pillow`, `imagehash` |
| TTS | Azure Speech SDK / FPT.AI / `edge-tts` |
| Căn phụ đề | `faster-whisper` (khi TTS không có timing) |
| Dựng | FFmpeg, MoviePy |
| Cấu hình | `config/settings.yaml` + `.env` cho API key (đã gitignore) |

Chi phí ước tính mỗi video short: LLM ~0,1–0,5 USD, TTS ~0,01–0,05 USD, ảnh miễn phí. Video long: x4–x6.

---

## 4. Pháp lý & đạo đức (bắt buộc đọc)

- **Nội dung**: tuân thủ Luật An ninh mạng 2018 và Nghị định 147/2024/NĐ-CP về quản lý dịch vụ internet và thông tin trên mạng. Không đưa tin chưa kiểm chứng, không xúc phạm cá nhân/tổ chức, không bình luận vụ án chưa có kết luận.
- **Bản quyền ảnh**: Luật Sở hữu trí tuệ cho phép trích dẫn hợp lý có ghi nguồn để bình luận/minh họa, nhưng **không** cho phép lấy ảnh báo chí về dùng lại tùy ý. Luôn ưu tiên ảnh CC/PD/stock, lưu giấy phép cho mọi ảnh.
- **Quyền hình ảnh cá nhân** (Bộ luật Dân sự, Điều 32): tránh ảnh người thường bị nhận diện rõ khi chưa được đồng ý.
- **Minh bạch AI**: ghi rõ "Giọng đọc AI" trong mô tả; các nền tảng (YouTube, TikTok) yêu cầu gắn nhãn nội dung tổng hợp/AI khi phù hợp.
- **Không** dùng ảnh do AI tạo mà trình bày như ảnh thực tế.

---

## 5. Lộ trình triển khai

| Giai đoạn | Nội dung | Kết quả |
|---|---|---|
| **P0** (1–2 ngày) | Khung project, config, CLI, cấu trúc episode | Chạy được `vnt new <slug>` |
| **P1** (3–4 ngày) | Bước 3 → 5 → 6 với **kịch bản và ảnh nhập tay** | Video đầu tiên từ kịch bản viết sẵn |
| **P2** (3–4 ngày) | Bước 4: tìm ảnh tự động + manifest giấy phép + contact sheet duyệt ảnh | Ảnh có nguồn đầy đủ |
| **P3** (3–5 ngày) | Bước 1–2: săn chủ đề + nghiên cứu có nguồn | Từ RSS ra kịch bản nháp |
| **P4** (2–3 ngày) | Bước 7: QA tự động, mô tả, thumbnail | Gói xuất bản hoàn chỉnh |
| **P5** (tùy chọn) | Lịch chạy định kỳ, tự động đăng, dashboard theo dõi | Bán tự động hằng ngày |

Làm P1 trước để có video thật sớm, đánh giá chất lượng giọng và hình rồi mới tự động hóa phần đầu.

---

## 6. Câu hỏi cần anh/chị chốt

1. **Định dạng chính**: Short 9:16 (TikTok/Reels/Shorts) hay Long 16:9 (YouTube), hay cả hai?
2. **Giọng đọc**: nam/nữ, giọng Bắc/Nam? Ngân sách TTS (dùng thử miễn phí hay trả phí Azure/FPT.AI)?
3. **Tần suất**: bao nhiêu video/tuần? Mức tự động mong muốn (bán tự động có duyệt, hay gần như tự động)?
4. **Tên kênh/nhận diện**: đã có logo, màu chủ đạo, intro chưa?
5. **Nhóm chủ đề ưu tiên** hoặc **chủ đề cần tránh**?
6. **Project này đặt trong repo `fra-master-machine` (repo thi MTM-26) có ổn không**, hay tách sang repo riêng?
