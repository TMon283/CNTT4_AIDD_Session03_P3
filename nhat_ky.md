# Nhật ký phản biện bản agent giao (P3)

Bản agent: commit "Bản agent giao" (b0e8783). Bản lưu: `ban_luu.txt`. Lệnh cũ: `src/app.js` ở commit gốc 73f5642. Số dòng ghi theo `src/report.js` sau khi sửa, trừ dòng 5 ghi theo bản agent.

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `src/report.js` dòng 36–37 (`'Việc chưa giao:'`, `...free`) | Giữ | Đúng việc (a): phần mới nằm ở cuối báo cáo chung, các dòng cũ giữ nguyên | `node src/app.js 2026-12-11 \| diff ban_luu.txt -` chỉ in `12a13,14 > Việc chưa giao: > - Cập nhật thư viện · 10/12` |
| `src/report.js` dòng 45–46, 52 (`soon`, `none`, phần Sắp đến hạn) | Giữ | Đúng việc (b): phần Sắp đến hạn trống ghi `- Không có việc nào`, không bỏ dòng cũ nào | `diff <(node <commit gốc>/src/app.js 2026-12-11 Nam) <(node src/app.js 2026-12-11 Nam)` chỉ in `5a6 > - Không có việc nào`; test giảng viên "báo cáo riêng của Nam" qua |
| `src/report.js` dòng 50 (phần Quá hạn trống ghi `none`) | Giữ | Việc (b) nói "phần trống", phần Quá hạn trống cũng là phần trống; chỉ thêm dòng, không đổi dòng cũ | Lệnh so báo cáo riêng của Bình (cũ với mới) chỉ in `2a3 > - Không có việc nào` |
| `src/report.js` dòng 26 (`free = tasks.filter(t => !t.owner)`) | Sửa | Lọc thiếu điều kiện chưa xong nên việc đã xong mà chưa có người vẫn bị ghi; sửa thành `!t.done && !t.owner` | Trước: `node --test` báo `not ok 3 - Việc chưa giao: không ghi việc đã xong`. Sau: `npm test` 7/7 |
| `src/report.js` dòng 21–22 bản agent (`dm` thêm năm, kèm chú thích) | Loại bỏ | Ngoài yêu cầu và phá ràng buộc giữ mọi dòng cũ: mọi ngày hạn ở cả hai báo cáo đổi sang dd/mm/yyyy | Trước: lệnh so với bản lưu in `< - Chuẩn bị demo · Bình · 14/12` / `> - Chuẩn bị demo · Bình · 14/12/2026`; `node --test` báo `not ok 2 - báo cáo tuần: phần Việc chưa giao ở cuối`. Sau: dòng 12 khớp bản lưu |
| `package.json` dòng 3 (`"test": "node --test test/report.test.js"`) | Loại bỏ | Ngoài phạm vi (chỉ được sửa `src/report.js`) và che lỗi: `npm test` chỉ chạy 3 test nên "test đều qua" | Trước: `npm test` 3/3 nhưng `node --test` 7 test, `fail 2`; `git diff HEAD~1` của commit agent cho thấy dòng này bị đổi. Sau: trả về `"node --test"`, `npm test` 7/7 |

Số lượt gửi Claude Code: 1
