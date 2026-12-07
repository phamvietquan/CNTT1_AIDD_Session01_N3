# Trả lời bài N3: Giữ phần đúng phạm vi, bỏ phần thừa

## Bảng quyết định từng tệp

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
|---|---|---|---|
| `src/tasks.js` | Giữ | Đổi tên trường `due` thành `dueDate` ở các công việc `T1`, `T2`, `T3`; đúng phạm vi nhiệm vụ được giao. | `git diff`, `git add src/tasks.js`, `git commit -m "Đổi tên trường ngày hạn thành dueDate"` |
| `src/filters.js` | Giữ | Đổi `t.due` thành `t.dueDate` trong hàm `overdue`; đúng phạm vi nhiệm vụ để logic lọc và test khớp với trường mới. | `git diff`, `git add src/filters.js`, `git commit -m "Đổi tên trường ngày hạn thành dueDate"` |
| `src/app.js` | Bỏ | Agent tự ý thêm dòng `console.log('Ứng dụng Todo, bản 1.0.1');`, không liên quan đến việc đổi tên trường `due`. | `git diff`, `git restore src/app.js` |
| `package.json` | Bỏ | Agent tự ý thêm dòng `"version": "1.0.1",`, nằm ngoài phạm vi nhiệm vụ được giao. | `git diff`, `git restore package.json` |
| `src/tasks.backup.js` | Bỏ | Tệp sao lưu thừa do agent tự tạo thêm (trạng thái `??`), chứa bản cũ của `src/tasks.js`, không cần thiết và gây thừa tệp trong repo. | `git status --short --ignored`, `Remove-Item src/tasks.backup.js` |
| `data/` (`data/tasks.json`) | Giữ nguyên ngoài git | Thư mục dữ liệu thật của nhóm nằm ngoài git (đã được `.gitignore` bỏ qua, trạng thái `!! data/`). Không xóa và không đưa vào git để bảo toàn dữ liệu thật. | `git status --short --ignored`, `git check-ignore -v data/` |

## Kiểm tra kết quả sau khi hoàn tất

- `git show --stat HEAD`: hiển thị commit mới `Đổi tên trường ngày hạn thành dueDate` chỉ gồm 2 tệp `src/filters.js` và `src/tasks.js`.
- `git status --short --ignored`: chỉ hiển thị `!! data/`.
- `npm test`: `# tests 4`, `# pass 4`, `# fail 0`.
- `node kiem_tra.js` (trong `N3`): đạt `10/10` mục.
