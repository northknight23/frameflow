# AI Video Generation

Ứng dụng Windows dành cho người làm video cá nhân. Từ một câu ý tưởng, bạn có thể duyệt kịch bản, tạo lời thoại tiếng Việt, dựng chuyển động và sửa riêng từng cảnh trước khi xuất video.

> **Trạng thái dự án** — Kiến trúc V2 đang chờ duyệt. Thư mục hiện có tài liệu thiết kế. Chưa có mã nguồn ứng dụng, trình cài đặt hoặc lệnh chạy. Các tính năng dưới đây mô tả mục tiêu phát triển.

## Bản thử đầu tiên

> Cáo giấy mang hạt giống đi tìm mưa.

Với ý tưởng này, bản thử sẽ tạo một video papercraft 2D dài **30 giây**, có giọng Việt và phụ đề theo câu. Người dùng có thể sửa lời hoặc thay hình ở một cảnh mà vẫn giữ các cảnh đã duyệt. Thời lượng 30 giây là mục tiêu của bài thử.

| Cảnh | Thời gian minh họa | Hình ảnh và chuyển động |
| --- | --- | --- |
| Nhặt hạt | 0–8 giây | Cáo cúi xuống nhặt hạt. Máy quay tiến gần. |
| Tìm mưa | 8–20 giây | Cáo đi qua rừng. Các lớp cây dịch chuyển theo bước chân. |
| Nảy mầm | 20–30 giây | Mưa rơi, hạt nảy mầm. Máy quay lùi để thấy toàn cảnh. |

### Từ ý tưởng đến bản dựng

1. **Chọn bố cục** ngang hoặc dọc ngay khi tạo dự án. Chọn bộ phong cách (skill) papercraft và nhập ý tưởng.
2. **Duyệt kịch bản.** Một CLI AI đã đăng nhập đề xuất cảnh, lời thoại, nhân vật và góc máy. Người dùng sửa hoặc yêu cầu viết lại từng cảnh.
3. **Chuẩn bị tiếng và hình song song.** VieNeu-TTS tạo âm thanh từng câu. Kho tài nguyên cung cấp các lớp ảnh 2D có sẵn.
4. **Chốt thời lượng.** Ứng dụng đo lời thoại, cộng khoảng nghỉ rồi đặt phụ đề và các mốc chuyển động. Nếu lời dài hơn dự kiến, người dùng duyệt lại thời lượng hoặc sửa lời.
5. **Xem và chỉnh.** Người dùng xem trước, thay lớp ảnh hoặc làm lại một cảnh. Bản xuất dùng tài nguyên đầy đủ của các phiên bản đã chọn.

Ví dụ, nếu lời cảnh 2 dài thêm nửa giây, cảnh 3 dự kiến bắt đầu ở giây 20,5. Ứng dụng phải báo phần dịch 15 khung hình trước khi áp dụng và giữ nguyên nội dung đã khóa.

### Tiêu chí nghiệm thu

- [ ] Một câu ý tưởng tạo được bản dựng ba cảnh với giọng Việt và phụ đề khớp lời.
- [ ] Sửa một câu chỉ tạo lại âm thanh của câu đó. Không cắt mất cuối câu để ép thời lượng.
- [ ] Lưu, đóng và mở lại dự án vẫn giữ đúng lớp hình, mốc thời gian và phiên bản đã duyệt.
- [ ] Hai dự án mẫu xuất được **900 khung hình** mỗi bản ở 30 fps, ngang 1920 × 1080 và dọc 1080 × 1920.
- [ ] Xem lại file đã giải mã để kiểm tra hình, tiếng và phụ đề ở đầu, giữa và cuối video.

## Kiến trúc V2

Ứng dụng chia công việc thành 13 module. Các số dưới đây khớp với [tài liệu kiến trúc](docs/Kiến%20trúc%2013%20module%20và%20vòng%20đời%20tác%20vụ%20video%20AI.md). Nhiều module có thể chạy chung một tiến trình.

```mermaid
flowchart TD
    A["01 · Lõi ứng dụng"] --> B["10 · Kịch bản và phân cảnh"]
    C["03 · Skill"] --> B
    B <--> D["02 · Quản lý CLI"]
    B --> E{"Duyệt kịch bản"}
    E -->|Sửa| B
    E -->|Duyệt| F["04 · Kho tài nguyên"]
    E -->|Duyệt| G["07 · Giọng Việt và phụ đề"]
    F --> H["10 · Chốt thời lượng cảnh"]
    G --> H
    H --> I["11 · Chuyển động và camera"]
    I --> J["06 · Trình dựng"]
    J -->|Cần tạo lại hình| K["05 · Xử lý AI tại máy"]
    K -->|Phiên bản đề xuất| J
    J -->|Bản đã chọn| L["09 · Kết xuất"]
    A -.-> M["08 · Lưu dự án và phiên bản"]
    A -.-> N["12 · Hàng đợi và khôi phục"]
    N -.-> O["13 · Mô hình và tài nguyên GPU"]
```

| Thành phần | Công nghệ dự kiến | Trách nhiệm |
| --- | --- | --- |
| Giao diện và trình dựng | C++, Qt 6, QML, MLT | Duyệt cảnh, chỉnh timeline, xem trước và hoàn tác |
| Dữ liệu | SQLite và thư mục dự án | Lưu nguồn, phiên bản, lịch sử và tiến độ tác vụ |
| Điều phối AI | Claude Code, Codex, Antigravity CLI | Đề xuất kịch bản và lệnh có cấu trúc để ứng dụng kiểm tra |
| Giọng Việt | VieNeu-TTS | Tạo WAV theo câu, đo thời lượng và đặt mốc phụ đề |
| Xử lý hình ảnh mở rộng | Python, PyTorch, SAM 2, ComfyUI, Wan VACE | Theo dõi vùng chọn và thử tạo lại hình |
| Kết xuất | MLT, FFmpeg, ffprobe | Ghép lớp, mã hóa MP4 dự kiến dùng H.264/AAC và kiểm tra thông số |

## Quy tắc chỉnh sửa và bảo vệ dữ liệu

- **Chọn cách sửa phù hợp.** Cắt clip bằng công cụ dựng. Đổi màu khăn bằng hiệu ứng trong mặt nạ để giữ nếp vải. Chỉ thử sinh lại hình khi cần thay chi tiết, chẳng hạn biến khăn thành nơ.
- **Giữ bản chỉnh tay.** Mặc định người dùng xem trước và duyệt kết quả AI. Kể cả khi bật tự động, nếu cùng đoạn đã được chỉnh tay, ứng dụng lưu kết quả AI thành phiên bản riêng.
- **Kiểm soát lệnh và dữ liệu.** CLI chỉ đề xuất lệnh. Lõi ứng dụng kiểm tra quyền và phiên bản trước khi thay timeline. Dữ liệu cần thiết của dự án có thể được gửi tới nhà cung cấp CLI. Loại trừ mật khẩu, khóa API và dữ liệu dự án khác.
- **Chuyển CLI khi hết hạn mức.** Sau khi tích hợp nhiều CLI, chỉ chuyển giữa các CLI đã đăng nhập theo thứ tự ưu tiên. Lưu tiến độ, đối chiếu mã tác vụ để tránh gửi trùng và tạm dừng khi hết lựa chọn. Không tự chuyển sang API tính phí.
- **Duyệt skill trước khi cài.** Bản đầu chỉ đọc lời nhắc, ảnh và thông số đã kiểm tra. Khi hỗ trợ GitHub, ứng dụng sẽ ghim phiên bản theo commit, trình quyền cần cấp và chờ duyệt. Skill chỉ tự thao tác trong dự án bằng công cụ đã được phép.
- **Bảo toàn kết quả.** Giữ nguồn và tệp AI đã dùng trên timeline. Khi mở lại dự án, đối chiếu tệp đầu ra với mã tác vụ trước khi chạy lại. Chỉ tự dọn bản xem nhẹ có thể tạo lại.

## Lộ trình đề xuất

| Giai đoạn | Kết quả cần đạt |
| --- | --- |
| 1. Dựng từ dữ liệu mẫu | Dùng mô tả cảnh viết tay và lớp ảnh có sẵn để xuất MP4. Có thể đối chiếu MLT XML bằng Shotcut. |
| 2. Giọng và phụ đề | Lấy thời lượng WAV làm căn cứ đặt mốc cảnh và phụ đề. |
| 3. Bản thử từ ý tưởng | Kết nối một CLI, duyệt kịch bản, xem thử và làm lại từng cảnh. Chạy bài nghiệm thu 30 giây. |
| 4. Kết nối và thư viện | Chuyển CLI, duyệt skill GitHub, phân tích video tham khảo thành nhân vật, vật thể và bối cảnh. |
| 5. Trình dựng tích hợp | Phát triển timeline đa lớp, khung khóa, hiệu ứng, mặt nạ, theo dõi chuyển động và chỉnh màu theo ba mức. |
| 6. Hình ảnh nâng cao | Bổ sung chiều sâu 2.5D, mô hình 3D, chuyển động trong Blender và tạo lại vùng bằng AI khi đạt kiểm thử. |
| 7. Đóng gói Windows | Kiểm tra cài đặt, khôi phục, hiệu năng và chất lượng cả hai cấu hình xuất. |

### Thử nghiệm GPU riêng

Máy tham chiếu dùng **RTX 5070 với 12 GB VRAM**. Chưa có số đo hiệu năng hoặc cấu hình tối thiểu đã kiểm chứng.

Đề xuất thử Wan VACE 1.3B trên clip **5 giây** có vật thể di chuyển. Đo riêng thời gian nạp và ba lượt xử lý tiếp theo, theo dõi RAM và VRAM. Mục tiêu mỗi lượt sau khi nạp là tối đa 5 phút, giữ đúng thời lượng và nền ngoài vùng sửa, không trượt biên hoặc nhấp nháy rõ rệt. Nếu chưa đạt, tiếp tục thử riêng trong khi quy trình 2D vẫn hoạt động độc lập.

## Tài liệu

- [Tổng quan ứng dụng và sơ đồ V2](docs/Ứng%20dụng%20tạo%20và%20chỉnh%20sửa%20video%20bằng%20AI.md)
- [Trách nhiệm của 13 module và vòng đời tác vụ](docs/Kiến%20trúc%2013%20module%20và%20vòng%20đời%20tác%20vụ%20video%20AI.md)
- [Thiết kế kỹ thuật V2, hợp đồng dữ liệu và tiêu chí nghiệm thu trên Pages](https://chatgpt.com/space/page_35e0260fa4e08191ac3d73658c6f02e9)
- [Các repo GitHub theo chức năng trên Pages](https://chatgpt.com/space/page_f6a45d537a908191add463fddd18b0fc)

Hai liên kết Pages cần quyền truy cập. Bản thiết kế kỹ thuật trong `docs/` còn dùng thứ tự triển khai V1. Khi đối chiếu các mốc, dùng lộ trình V2 trong README này và bản kỹ thuật trên Pages.
