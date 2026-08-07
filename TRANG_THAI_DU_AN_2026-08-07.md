# TRẠNG THÁI DỰ ÁN HOTKEYVIP STUDIO

> Kiểm tra repository ngày: 2026-08-07
> Repository: `hothequangvu241091-ai/HotkeyVIP-Studio-v2`
> Branch kiểm tra: `master`

## 1. Kết luận nhanh

HotkeyVIP Studio hiện đã có một bản **Trình chạy dùng được**, không còn ở mức prototype giao diện đơn giản.

Phần lõi đã có:

- Quản lý nút chạy và nhóm.
- Thêm / sửa / xóa nút GUI mà không xóa file thật.
- Kéo thả, đổi thứ tự, chuyển nhóm.
- Nhóm ảo `★ Cần dùng`.
- Tìm kiếm launcher.
- Chạy nhiều loại file công việc.
- Log Python tập trung, lịch sử chạy và trạng thái từng lượt.
- Dừng tiến trình đang chạy từ Studio.
- Voice Control chạy ở server riêng và nhúng vào Studio.
- Cấu hình đường dẫn Voice Control từ GUI.
- Mở thư mục chứa file.
- Tìm và mở Excel trong một thư mục gốc cấu hình được.
- Mở công cụ quản lý profile Submit URL.
- Có cơ chế restart/cập nhật lại Studio từ giao diện.

Repository GitHub hiện mới có **1 commit (`Initial commit`)**, chưa có Issue và chưa có Pull Request. Vì vậy lịch sử phát triển trước khi đưa code lên repo chưa được thể hiện trong Git history.

## 2. Những gì đã xác minh trực tiếp trong code hiện tại

### Trình chạy

Code hiện có API và giao diện cho:

- Lưu launcher.
- Xóa launcher khỏi GUI.
- Thêm / xóa / đổi tên / sắp xếp nhóm.
- Đổi thứ tự launcher.
- Đánh dấu `★ Cần dùng` và sắp xếp riêng nhóm này.
- Chạy launcher.
- Theo dõi PID launcher đang chạy.
- Dừng launcher đang chạy.
- Mở thư mục chứa file.
- Mở log.
- Xem lịch sử các lượt chạy.

### Log và trạng thái tiến trình

Studio đã theo dõi các trạng thái:

- `running`
- `success`
- `error`
- `stopped`

Khi người dùng dừng tiến trình từ Studio, trạng thái log được cập nhật thành `stopped` và có ghi thời điểm kết thúc / thời lượng.

### Voice Control

Hiện đã có:

- Server Voice Control riêng ở cổng `8766`.
- Studio ở cổng `8765`.
- Khởi động Voice Control theo file `.bat/.cmd`, `.py/.pyw` hoặc executable.
- Tắt toàn bộ cây tiến trình Voice Control.
- Ẩn / hiện overlay Voice Control.
- Lưu đường dẫn launcher và URL giao diện bằng `voice_control.json`.

### Excel / Submit URL

Code hiện đã bổ sung ngoài phạm vi tài liệu bàn giao cũ:

- `EXCEL_SEARCH_ROOT` và file `excel_search_config.json` để đổi thư mục Excel cần tra cứu.
- API chọn thư mục Excel.
- API mở file Excel sau khi kiểm tra file nằm trong thư mục cho phép.
- Nút/API mở `QUAN_LY_PROFILE_SUBMIT.bat`.

### Cập nhật Studio

Frontend có nút `Cập nhật Studio` gọi `/api/restart`, chờ server chạy lại rồi tự reload giao diện.

Đây là chức năng mới đáng chú ý chưa được mô tả đầy đủ trong tài liệu bàn giao ngày 2026-07-29.

## 3. Tài liệu hiện tại đang bị lệch so với code

`BAN_GIAO_DU_AN.md` và `YEU_CAU_TRINH_CHAY.md` đều cập nhật ngày 2026-07-29.

Một số điểm trong tài liệu đã cũ hoặc chưa phản ánh hết code hiện tại, ví dụ:

- Tài liệu nói ưu tiên ban đầu chỉ tập trung Trình chạy, nhưng code đã có thêm Excel search, Submit profile manager và restart Studio.
- `YEU_CAU_TRINH_CHAY.md` nói phiên bản hiện tại hỗ trợ `.py/.pyw`, trong khi code hiện cho phép thêm launcher `.py`, `.pyw`, `.ahk`, `.ini`, `.xlsx`, `.xlsm`, `.xls`, `.docx`, `.doc`.
- Code hiện đã có chức năng dừng tiến trình launcher và trạng thái `stopped`.

Nên cập nhật lại tài liệu bàn giao sau khi chốt hướng phát triển tiếp theo.

## 4. Những phần vẫn chưa thấy hoàn chỉnh

### 4.1. Chạy cả flow / chạy tuần tự theo nhóm

Chưa thấy cơ chế chính thức để:

1. Bấm một lần chạy toàn bộ launcher trong nhóm.
2. Đợi bước hiện tại chạy xong mới chạy bước kế tiếp.
3. Dừng flow khi một bước lỗi.
4. Tiếp tục lại từ bước lỗi.
5. Hiển thị tiến độ tổng của flow.

Đây vẫn là phần thiếu lớn nhất nếu mục tiêu của Studio là điều khiển toàn bộ quy trình Content SEO/Automation.

### 4.2. Đường dẫn gốc dùng chung

Code còn nhiều đường dẫn tuyệt đối, ví dụ:

- `D:\CodexProjects\Hotkeyvip`
- đường dẫn Voice Control mặc định
- đường dẫn `QUAN_LY_PROFILE_SUBMIT.bat`
- đường dẫn Google Drive dùng để tìm Excel

Điều này khiến việc chuyển máy / chuyển ổ / đổi thư mục vẫn phải chỉnh cấu hình hoặc code ở nhiều chỗ.

Nên có một file cấu hình trung tâm, ví dụ:

```json
{
  "hotkeyvip_root": "D:\\CodexProjects\\Hotkeyvip",
  "voice_control_root": "D:\\CodexProjects\\VoiceControlV3_HoanChinh",
  "seo_excel_root": "G:\\...\\1.New-Content_Kênh SEO"
}
```

Sau đó launcher có thể lưu đường dẫn tương đối khi phù hợp.

### 4.3. Mở code bằng editor

Tài liệu bàn giao đã đề xuất nhưng code kiểm tra chưa cho thấy một chức năng chuẩn trên mỗi launcher để:

- Mở bằng VS Code.
- Mở bằng Notepad/editor khác.

Nên thêm menu thao tác nhanh trên launcher thay vì đưa quá nhiều nút ra hàng chính.

### 4.4. Xóa log từ GUI

Chưa thấy chức năng xóa log theo launcher hoặc xóa lịch sử có xác nhận.

Nên có ít nhất:

- Xóa log của một launcher.
- Xóa log cũ hơn N ngày.
- Xác nhận trước khi xóa.

### 4.5. Test tự động

Repo chưa thấy bộ test rõ ràng cho API/logic chính.

Hiện có `kiem_tra_nut_chay.py` rất nhỏ, nhưng chưa đủ để chống regression khi Studio ngày càng có nhiều chức năng.

Nên bổ sung test cho:

- load/save launcher JSON.
- reorder group/launcher.
- favorite order.
- trạng thái log.
- path validation.
- flow tuần tự khi được xây dựng.

## 5. Rủi ro kỹ thuật nên xử lý

### Hard-code đường dẫn

Đây là rủi ro lớn nhất hiện tại vì app phụ thuộc môi trường Windows cụ thể của máy đang dùng.

### `app.py` đang lớn

`app.py` khoảng 59 KB và đang chứa nhiều trách nhiệm:

- HTTP server.
- launcher.
- process management.
- Voice Control.
- Excel search.
- repository index.
- file dialog.
- Windows shell integration.

Nếu tiếp tục thêm flow runner vào cùng file sẽ khó bảo trì.

Nên dần tách thành các module, ví dụ:

```text
app.py
services/
  launcher_service.py
  log_service.py
  process_service.py
  voice_service.py
  excel_service.py
  config_service.py
```

Không cần refactor toàn bộ ngay; tách khi bắt đầu sửa lớn từng khu.

### Git history chưa có giá trị theo dõi tiến độ

Repo mới có một commit duy nhất nên hiện không thể nhìn Git history để biết từng chức năng được thêm khi nào.

Từ bây giờ nên commit theo từng thay đổi nhỏ, ví dụ:

- `feat: add sequential group runner`
- `feat: centralize root path config`
- `fix: keep launcher state after restart`
- `docs: update project handoff`

## 6. Thứ tự nên làm tiếp

### P0 — Nên làm trước

1. **Tạo cấu hình đường dẫn gốc dùng chung.**
2. **Làm chức năng chạy tuần tự cả nhóm.**
3. **Dừng flow khi bước lỗi và cho phép chạy tiếp từ bước lỗi.**
4. **Hiển thị trạng thái flow tổng trên GUI.**

Đây là nhóm chức năng biến Studio từ “bảng nút chạy” thành “bộ điều khiển quy trình”.

### P1 — Làm sau khi flow ổn

5. Menu thao tác launcher: `Chạy/Mở`, `Mở code`, `Mở thư mục`, `Sửa nút`, `Lịch sử`.
6. Xóa log có xác nhận.
7. Cập nhật `BAN_GIAO_DU_AN.md` và `README.md` cho đúng code hiện tại.
8. Thêm test cơ bản cho launcher/config/log.

### P2 — Chưa cần ưu tiên

9. Bật lại toàn bộ các khu Tổng quan / Công việc / Tra cứu kho / Cập nhật / Chuyển máy / Dọn kho.
10. Đóng gói EXE.
11. Mở rộng thêm các tính năng không phục vụ trực tiếp flow Content SEO/Automation.

Không nên làm P2 trước khi P0 hoạt động ổn định.

## 7. Đề xuất milestone tiếp theo

### Milestone: Flow Runner v1

Mục tiêu:

- Chọn một nhóm launcher.
- Bấm `Chạy cả nhóm`.
- Chạy lần lượt từ trên xuống.
- Python phải kết thúc mới chạy bước tiếp.
- File mở bằng Word/Excel/AHK cần quy tắc riêng, không được mặc định chờ vô hạn.
- Nếu Python trả exit code khác 0: dừng flow.
- GUI hiển thị bước hiện tại, số bước hoàn thành và bước lỗi.
- Có nút `Dừng flow`.
- Có nút `Chạy tiếp từ bước lỗi`.
- Ghi một flow log tổng liên kết với log từng launcher.

Đây nên là tính năng lớn tiếp theo.

## 8. Trạng thái GitHub tại thời điểm kiểm tra

- Default branch: `master`.
- Repository public.
- Có quyền admin/push trên repo.
- Commit gần nhất: `e846a71faa751c3cb5dac4e0a9486399f8190e49` — `Initial commit`.
- Chưa có Issue.
- Chưa có Pull Request.

## 9. Gợi ý cách làm việc từ lần sau

Mỗi lần hoàn thành một tính năng:

1. Cập nhật code.
2. Test đúng chức năng đó.
3. Commit riêng.
4. Cập nhật file trạng thái/bàn giao nếu thay đổi kiến trúc hoặc workflow.

Như vậy lần sau chỉ cần đọc commit mới + file trạng thái là biết ngay dự án đang ở đâu.

---

## Kết luận

Dự án hiện đã có nền khá tốt cho **launcher cá nhân + log + process control + Voice Control**.

Phần đáng làm tiếp nhất không phải thêm nhiều màn hình mới, mà là:

**cấu hình đường dẫn gốc → chạy flow tuần tự → xử lý lỗi/tiếp tục flow → chuẩn hóa tài liệu/test.**

Khi bốn phần này ổn, HotkeyVIP Studio mới thực sự trở thành trung tâm điều khiển workflow thay vì chỉ là bảng nút mở công cụ.
