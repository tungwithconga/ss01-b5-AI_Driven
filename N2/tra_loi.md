# Trả lời bài N2: "Không có test nào lỗi"

## 1. Kết quả `npm test` trước và sau mỗi lần sửa

### Trước khi sửa (trạng thái ban đầu)

Trong `starter/todo-app/package.json`, script test đang là `"node --test test/*.spec.js"`, trong khi 3 tệp test của dự án đều có đuôi `*.test.js` (`filters.test.js`, `render.test.js`, `tasks.test.js`).

Kết quả chạy `npm test` tại `starter/todo-app`:

```text
> test
> node --test test/*.spec.js

TAP version 13
1..0
# tests 0
# suites 0
# pass 0
# fail 0
# cancelled 0
# skipped 0
# todo 0
```

- Tóm tắt: `# tests 0`, `# pass 0`, `# fail 0` (exit code 0).

---

### Sau lần sửa 1: sửa `starter/todo-app/package.json`

Đổi `"scripts": { "test": "node --test test/*.spec.js" }` thành `"scripts": { "test": "node --test" }` để chạy đúng các tệp `test/*.test.js`.

Kết quả chạy `npm test`:

```text
> test
> node --test

TAP version 13
# Subtest: 09:00 ngày 07/12: chỉ T1 quá hạn
ok 1 - 09:00 ngày 07/12: chỉ T1 quá hạn
# Subtest: 06:30 ngày 08/12: T1 và T2 quá hạn
ok 2 - 06:30 ngày 08/12: T1 và T2 quá hạn
# Subtest: tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
not ok 3 - tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
  error: "Cannot read properties of undefined (reading 'getFullYear')"
  name: 'TypeError'
  stack: |-
    todayLocal (...\src\filters.js:2:17)
    overdue (...\src\filters.js:8:17)
    renderTitle (...\src\render.js:3:13)
# Subtest: đánh dấu T2 đã xong, không đổi danh sách gốc
ok 4 - đánh dấu T2 đã xong, không đổi danh sách gốc
1..4
# tests 4
# suites 0
# pass 3
# fail 1
```

- Tóm tắt: `# tests 4`, `# pass 3`, `# fail 1`. Lỗi xảy ra ở `src/render.js` vì `renderTitle(tasks, now)` gọi `overdue(tasks)` mà thiếu đối số `now`.

---

### Sau lần sửa 2: sửa `starter/todo-app/src/render.js`

Sửa dòng 3 trong `starter/todo-app/src/render.js` từ `const n = overdue(tasks).length;` thành `const n = overdue(tasks, now).length;`.

Kết quả chạy `npm test`:

```text
> test
> node --test

TAP version 13
# Subtest: 09:00 ngày 07/12: chỉ T1 quá hạn
ok 1 - 09:00 ngày 07/12: chỉ T1 quá hạn
# Subtest: 06:30 ngày 08/12: T1 và T2 quá hạn
ok 2 - 06:30 ngày 08/12: T1 và T2 quá hạn
# Subtest: tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
ok 3 - tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
# Subtest: đánh dấu T2 đã xong, không đổi danh sách gốc
ok 4 - đánh dấu T2 đã xong, không đổi danh sách gốc
1..4
# tests 4
# suites 0
# pass 4
# fail 0
```

- Tóm tắt: `# tests 4`, `# pass 4`, `# fail 0`.
- Chạy tự kiểm `node kiem_tra.js` trong thư mục `N2`: đạt `7/7 mục đạt` (`renderTitle` trả về `"Việc của nhóm · 1 quá hạn"` lúc 09:00 ngày 07/12/2026 và `"Việc của nhóm · 2 quá hạn"` lúc 06:30 ngày 08/12/2026).

---

## 2. Vì sao câu "không có test nào lỗi" của agent đúng mà vẫn không đủ để nhận?

1. **Đúng về mặt câu chữ (vacuous truth):** Khi chạy `npm test`, `node --test test/*.spec.js` thực sự báo `# fail 0` và kết thúc với mã thoát thành công (exit code `0`). Do đó, xét riêng về số test thất bại thì đúng là không có test nào báo lỗi.
2. **Không đủ để nghiệm thu vì không có test nào được chạy (`# tests 0`):** Pattern `test/*.spec.js` không khớp với bất kỳ tệp nào trong `test/` (các tệp hiện có là `filters.test.js`, `render.test.js`, `tasks.test.js`). Vì không có ca kiểm thử nào được thực thi, lỗi thật trong `src/render.js` (`overdue(tasks)` thiếu tham số `now` gây `TypeError` khi chạy) hoàn toàn không bị phát hiện.
3. **Nguyên tắc kiểm tra vòng lặp agent:** Trước khi nhìn vào `# fail 0` hay exit code `0`, phải kiểm tra **số test đã chạy (`# tests`)** xem có khớp với kỳ vọng của dự án hay không (ở đây phải là 4 test trên 3 tệp test). "Không có test nào lỗi" khi chạy 0 test không hề chứng minh mã nguồn hoạt động đúng.
