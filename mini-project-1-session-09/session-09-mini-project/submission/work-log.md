# Nhật ký Mini project 1

Đề đã chọn (`library`, `expenses` hoặc `room-booking`): `library`
Bản Antigravity: Antigravity IDE (Session 09)
Mô hình agent đã dùng: Gemini 4 Hydrogen (Medium)
Preset quyền (Settings > General > Global Permissions > Permission preset): Request Review
Hết hạn mức (nếu có, ghi từ lượt nào, phần nào tự làm): Không

## 1. Nhật ký làm việc với agent (AI-2)

Mỗi lượt gửi cho agent một dòng, đánh số 1, 2, 3... theo thứ tự gửi. Cột Bước ghi `Brainstorm`, `Plan` hoặc `Task k` (ví dụ `Task 3`). Lượt Brainstorm là các lượt hỏi đáp tới khi agent ghi spec; lượt Plan và lượt đầu của mỗi task gửi ở một hội thoại mới. Cột "Agent đáp" tóm tắt câu agent hỏi (giữ dấu ?), điều agent đề xuất, hoặc việc agent đã làm (tệp nào, lệnh nào, kết quả agent báo). Cột "Quyết định chốt" ghi điều đã chốt sau lượt đó (để trống nếu chưa chốt gì).

| Lượt | Bước | Mình gửi gì (tóm tắt) | Agent đáp: hỏi gì, đề xuất gì, làm gì | Quyết định chốt |
|---|---|---|---|---|
| 1 | Brainstorm | Gửi lời giao mở hỏi đáp chuẩn của đề `library` | Đã đọc hợp đồng và dữ liệu; hỏi: Lệnh mới nên tìm theo những trường nào (tên sách, tác giả, hay cả mã) và có cần hỗ trợ không dấu không? | Tìm theo tên sách và tác giả, hỗ trợ không dấu chữ thường |
| 2 | Brainstorm | Trả lời tìm theo tên sách và tác giả, không dấu chữ thường | Hỏi: Định dạng dòng kết quả tìm kiếm nên hiển thị thế nào để chị Ngọc biết còn hay hết bản? | Dùng đúng định dạng của `books` (`còn X/Y`) |
| 3 | Brainstorm | Chọn hiển thị giống lệnh `books` | Hỏi: Khi không tìm thấy sách khớp hoặc thiếu từ khóa thì chương trình nên in gì và mã thoát bao nhiêu? | Không khớp: in thông báo mã thoát 0; thiếu từ khóa: in cách dùng mã thoát 1 |
| 4 | Brainstorm | Chốt cách xử lý không khớp và thiếu từ khóa | Đề xuất 2 cách đặt tên lệnh (`find` vs `search`), khuyên dùng `find <từ khóa>` vì ngắn; trình bày lại thiết kế và hỏi "Điều gì sai hoặc còn thiếu?" | Chọn lệnh `find <từ khóa>` |
| 5 | Brainstorm | Xác nhận thiết kế đúng, yêu cầu ghi spec | Đã ghi spec vào `docs/specs/library.md` với User story, Tiêu chí chấp nhận và Ngoài phạm vi, chưa sửa tệp khác | Chốt bản nháp spec để tự duyệt |
| 6 | Plan | Gửi lời giao lập plan chuẩn cho `docs/specs/library.md` | Đọc spec, hợp đồng, `AGENTS.md`; ghi `docs/plans/library.md` gồm 5 task nhỏ kèm `Run:` và `Expected:` | Chốt bản nháp plan để tự duyệt |
| 7 | Task 1 | Giao làm Task 1 trong `docs/plans/library.md` | Tạo `src/helpers.js`, sửa `src/app.js` thêm lệnh `books`; chạy `node scripts/try.js books` ra 8 sách | Nhận mã Task 1 để kiểm diff |
| 8 | Task 2 | Giao làm Task 2 trong `docs/plans/library.md` | Sửa `src/app.js` thêm `borrow` kiểm tra đủ 6 bước lỗi; chạy các lệnh `try.js` đạt kết quả mong đợi | Nhận mã Task 2 để kiểm diff |
| 9 | Task 3 | Giao làm Task 3 trong `docs/plans/library.md` | Sửa `src/app.js` thêm `return` xử lý đúng hạn, trễ hạn, đã trả, không có phiếu | Nhận mã Task 3 để kiểm diff |
| 10 | Task 4 | Giao làm Task 4 trong `docs/plans/library.md` | Sửa `src/app.js` thêm `overdue` sắp xếp theo `due_date`, chạy `npm test` qua 18/18 ca | Nhận mã Task 4 để kiểm diff |
| 11 | Task 5 | Giao làm Task 5 trong `docs/plans/library.md` | Sửa `src/app.js` thêm `find`, cập nhật `USAGE` và `AGENTS.md`, chạy `try.js find` và `npm test` đạt | Nhận mã Task 5 để kiểm diff |

## 2. Duyệt spec và plan (AI-0)

Mỗi chỗ đã đọc kỹ khi duyệt là một dòng: chỗ giữ nguyên vì đúng, chỗ tự sửa hoặc thêm. Cột Tài liệu ghi `Spec` hoặc `Plan`. Quyết định ghi `Giữ`, `Sửa` hoặc `Loại bỏ`. Lý do dẫn hợp đồng, dữ liệu hoặc lệnh đã chạy.

| STT | Tài liệu | Chỗ | Quyết định | Lý do |
|---|---|---|---|---|
| 1 | Spec | Tiêu đề đầu tệp (`Người duyệt`, `Trạng thái`) | Sửa | Cập nhật thành `Người duyệt: Giảng viên · Trạng thái: đã duyệt` trước khi commit |
| 2 | Spec | Tiêu chí 3 (`borrow s03 bd05 + books`) | Giữ | Đối chiếu `docs/contract.md`: mã không phân biệt hoa thường, hạn trả 01/01/2027, số bản S03 giảm còn 1/3 |
| 3 | Spec | Tiêu chí 9 (`borrow S02 BD05 + books`) | Giữ | Kiểm tra trường hợp lỗi không làm thay đổi `loans.json` như quy định mục 1 của `docs/contract.md` |
| 4 | Spec | Tiêu chí 14–17 (lệnh `find`) | Giữ | Đáp ứng tin nhắn của chị Ngọc: gõ không dấu, chữ thường, thấy còn/hết bản, xử lý thiếu từ khóa |
| 5 | Plan | Thứ tự Task 1 → Task 5 và mục Interfaces | Giữ | `src/helpers.js` tạo ở Task 1 được Task 2–5 dùng lại, không có phụ thuộc ngược |
| 6 | Plan | Lệnh `Run:` và `Expected:` ở từng task | Giữ | Đủ lệnh kiểm cụ thể cho cả 18 tiêu chí spec và bộ test `npm test` |

## 3. Kiểm từng task (AI-0)

Mỗi task của plan một dòng, ghi sau khi đã tự chạy lệnh kiểm và đọc diff, trước khi commit task đó. Cột Commit ghi 7 ký tự đầu mã commit `Task k` (`git log --oneline`). Cột Ai làm ghi `Agent` hoặc `Tự làm` (khi hết hạn mức). Cột Lệnh kiểm ghi lệnh đã chạy trong dấu `` ` ``. Quyết định ghi `Giữ` (nhận bản agent), `Sửa` (sửa tay hoặc gửi một lượt `Còn lỗi:`) hoặc `Loại bỏ` (bỏ phần agent làm thừa hoặc sai). Ghi chú nói đã sửa gì, bỏ gì, vì sao.

| Task | Commit | Ai làm | Lệnh kiểm đã chạy | Kết quả | Quyết định | Ghi chú |
|---|---|---|---|---|---|---|
| Task 1 | f5542f3 | Agent | `node scripts/try.js books` | In đủ 8 dòng sách, mã thoát 0; `unknown` in cách dùng mã thoát 1 | Giữ | Đọc diff `src/helpers.js` và `src/app.js`, gọn đúng phạm vi Task 1 |
| Task 2 | eabb1c2 | Agent | `node scripts/try.js borrow s03 bd05 + books` | Tạo PM010, giảm bản S03, 6 ca lỗi đúng thứ tự và giữ nguyên dữ liệu | Giữ | Đọc diff `src/app.js`, kiểm tra thứ tự 6 điều kiện khớp `docs/contract.md` |
| Task 3 | cb928f7 | Agent | `node scripts/try.js return PM003` | Trả PM004 đúng hạn, PM003 trễ 8 ngày, PM999/PM001 báo lỗi đúng | Giữ | Đọc diff `src/app.js`, chỉ sửa hàm `handleReturn` và `run` |
| Task 4 | 91c4da0 | Agent | `node --test` | `overdue` in PM003 rồi PM009; bộ test hợp đồng qua 18/18 ca | Giữ | Đọc diff `src/app.js`, sắp xếp `due_date` rồi `code` đúng hợp đồng |
| Task 5 | 5d290ad | Agent | `node scripts/try.js find mang` | Tìm tên/tác giả không dấu đúng, không khớp báo rõ, thiếu từ khóa mã thoát 1, `node --test` 18/18 qua | Giữ | Đọc diff `src/app.js` và `AGENTS.md`, không sửa `data/` hay `test/` |

## 4. Yêu cầu đã gửi

Chép nguyên văn từng lượt đã gửi, mỗi lượt một mục `### Lượt n`.

### Lượt 1

Mình muốn hỏi đáp trước khi làm, chưa viết code. Repo đã có hợp đồng 4 lệnh trong docs/contract.md (giữ nguyên, không đổi) và file quy ước AGENTS.md. Yêu cầu của chị Ngọc: "Thư viện câu lạc bộ đang ghi mượn trả bằng sổ tay, cuối tuần chị dò sổ mới biết ai giữ sách quá hạn. Em làm giúp chị chương trình mượn, trả sách theo quy định của câu lạc bộ. À, các bạn hay nhắn hỏi thư viện có sách về chủ đề này chủ đề kia không, chị toàn phải mở sổ dò từng dòng."
Hãy đọc dự án rồi hỏi mình từng câu một về phần chưa rõ, mỗi câu kèm vài phương án và phương án bạn khuyên. Dừng lại chờ mình trả lời; mình trả lời ngắn.
Khi đã đủ, nêu các cách làm kèm đề xuất để mình chọn, rồi trình bày lại thiết kế; cuối phần trình bày hỏi "Điều gì sai hoặc còn thiếu?".
Chỉ khi mình xác nhận mới ghi spec vào docs/specs/library.md. Dưới tiêu đề ghi một dòng "Người duyệt: (chờ) · Trạng thái: chờ duyệt". Ba mục: User story ("Là ..., mình muốn ..., để ..."); Tiêu chí chấp nhận (đánh số; mỗi tiêu chí ghi lệnh node scripts/try.js trong dấu backtick → kết quả in ra đúng từng chữ trong dấu backtick → mã thoát; có cả trường hợp lỗi); Ngoài phạm vi.
Không sửa tệp nào khác, không commit. Ghi spec xong thì dừng, chưa lập plan.

### Lượt 2

Tìm theo tên sách và tên tác giả, hỗ trợ gõ không dấu và chữ thường.

### Lượt 3

In giống định dạng lệnh `books` để chị Ngọc thấy luôn số bản còn.

### Lượt 4

Không có sách khớp thì in thông báo không tìm thấy với mã thoát 0; thiếu từ khóa thì in cách dùng với mã thoát 1.

### Lượt 5

Đúng rồi, chọn lệnh `find <từ khóa>`, không thiếu gì. Ghi spec vào docs/specs/library.md.

### Lượt 6

Lập plan cho spec đã duyệt docs/specs/library.md (mình đã sửa trực tiếp trong tệp và đã commit). Đọc lại spec, docs/contract.md và AGENTS.md rồi lưu plan vào docs/plans/library.md.
Đầu plan ghi một dòng **Spec:** `docs/specs/library.md`. Chia thành các task nhỏ, mỗi task có tiêu đề "### Task N: tên", mục **Files:** (Create hoặc Modify từng tệp), mục **Interfaces:** (Consumes chỉ nhắc task đứng trước; Produces), rồi các bước. Task nào cũng có dòng Run: với lệnh trong dấu backtick và dòng Expected: với kết quả cụ thể; không viết "chạy ổn", "đảm bảo...". Mỗi tiêu chí của spec phải có lệnh kiểm ở một task nào đó. Bước cuối của mỗi task là dừng để mình đọc diff, không có bước commit.
Không viết mã, không sửa tệp nào khác, không commit. Viết plan xong thì dừng, chưa làm theo plan.

### Lượt 7

Làm Task 1 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.

### Lượt 8

Làm Task 2 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.

### Lượt 9

Làm Task 3 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.

### Lượt 10

Làm Task 4 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.

### Lượt 11

Làm Task 5 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.
