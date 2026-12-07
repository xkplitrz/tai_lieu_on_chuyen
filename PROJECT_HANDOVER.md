# PROJECT HANDOVER — Ôn thi vào 10 chuyên Hóa

## 1. Mục tiêu
- Tài liệu LaTeX ôn tuyển sinh lớp 10 chuyên Hóa, bám YCCD KHTN/Hóa học lớp 8–9; Lâm Đồng là trục chính, đề tỉnh/trường khác để nhận diện mục tiêu và độ phân hóa.
- Lời văn học sinh: tiếng Việt tự nhiên, rõ, đúng mức lớp 9. Backward-design là logic biên soạn, không cần hiện thành thuật ngữ trong bài học.
- Ưu tiên kỹ năng hóa học, dữ kiện thực tế, thí nghiệm và bài toán nhiều bước; tránh liệt kê mẹo/dạng toán rời rạc.

## 2. Repo và trạng thái
- Repo: https://github.com/xkplitrz/tai_lieu_on_chuyen ; branch chính: main.
- HEAD lúc lập handover: ff00f44167b438186c6b0829714f9a32bc3e5216 — “Sửa để in toàn bộ chuyên đề”. Luôn fetch/refetch trước khi sửa.
- Đã có Chuyên đề 1–8; Chuyên đề 8 được bổ sung ngày 09/11/2026.
- Kế hoạch toàn khóa khoảng 50 buổi; đã chốt gần đây: Chuyên đề 5 = 8 buổi, 6 = 6 buổi, 7 = 4 buổi. Kiểm tra lịch tổng trước khi chốt lại tổng số buổi.

## 3. Cấu trúc repo
- main.tex: bìa, chọn bản học sinh, bật/tắt chuyên đề, gọi các file phần bằng input.
- preamble.tex: packages, font/kiểu trang, toggle, môi trường trình bày, macro bangmol.
- data/:
  - Chuyên đề 1: buoi01–buoi04, baitap_chuyende.
  - Chuyên đề 2: cd02_01–cd02_04, baitap_chuyende2.
  - Chuyên đề 3: cd03_01–cd03_07, cd03_bt_cungco, cd03_bt_tonghop, baitap_chuyende3.
  - Chuyên đề 4: cd04_01, cd04_02, baitap_chuyende4.
  - Chuyên đề 5: cd05_01–cd05_08, baitap_chuyende5.
  - Chuyên đề 6: cd06_01–cd06_06, baitap_chuyende6.
  - Chuyên đề 7: cd07_01–cd07_04, baitap_chuyende7.
  - data/assets/: logo và hình thí nghiệm/đồ thị. Không đổi tên hoặc xóa trước khi tìm hết tham chiếu includegraphics.
  - Các file de_nangluong_*, de_tocdo_*, loigiai_* cũng có trong repo; không xóa chỉ vì chưa thấy được gọi trực tiếp trong main.tex.
- Repo hiện theo dõi .texpadtmp/main.synctex(busy), có vẻ là file tạm. Kiểm tra trước khi dọn; không xóa nếu chưa chắc không được dùng.
- Bìa chưa khớp bản tổng: main.tex đang bật tất cả chuyên đề nhưng TenChuyenDe vẫn ghi “NĂNG LƯỢNG VÀ TỐC ĐỘ PHẢN ỨNG”. Chốt tiêu đề trước khi phát hành.
- YCCD gốc Chuong trinh Hoa hoc 8 va 9.docx chưa nằm trong cây repo được kiểm tra; lấy lại nguồn khi cần đối chiếu chi tiết.

## 4. Tiến độ
- 1. Công cụ định lượng trong hóa học — mol, PTHH, chất hết/dư, hiệu suất/độ tinh khiết, dung dịch.
- 2. Năng lượng và tốc độ phản ứng — nhấn mạnh năng lượng/nhiên liệu; không lặp phần năng lượng ở Chuyên đề 6.
- 3. Acid–base–pH–oxide–muối — phản ứng, chuẩn độ, chuỗi, nhận biết, định lượng.
- 4. Phân bón hóa học — dinh dưỡng N/P/K/NPK, hàm lượng, muối ammonium + base, pH đất, môi trường.
- 5. Kim loại và tài nguyên khoáng sản — tính chất/dãy hoạt động, bài toán kim loại, dữ kiện gián tiếp/hệ ẩn, quặng/luyện kim, gang–thép, đá vôi/silicate.
- 6. Carbon, hydrocarbon và nhiên liệu — CTPT/CTCT, cháy, sản phẩm cháy, xác định hydrocarbon, alkene, LPG; không lặp năng lượng của Chuyên đề 2.
- 7. Ethylic alcohol – Acetic acid – Ester — độ cồn, phản ứng acid, giấm/chuẩn độ, ester hóa và thí nghiệm. Đã thêm mục Bài tập mục tiêu với câu gắn nguồn Lâm Đồng, An Giang, Đắk Lắk, Ninh Bình, Quảng Ninh 2026; các bài phỏng theo phải ghi rõ. Kiểm tra lại nguyên văn và đáp án với ảnh đề gốc trước bản phát hành.
- Tiếp theo: Chuyên đề 9 polymer; sau đó audit và bố trí bài tích hợp/ôn tổng kết.

## 5. Backward-design — bắt buộc
1. Audit kho đề tuyển sinh trước khi lập dàn ý hoặc viết LaTeX.
2. Chọn bài tập mục tiêu nguyên văn từ đề thật trước; từ bài đó suy ra kỹ năng cần dạy.
3. Mục tiêu khoảng 5–10 bài nguyên văn/chuyên đề nếu kho có đủ. Nếu tìm được ít hơn, báo đúng số lượng/lý do; không tự chế rồi gắn nguồn giả.
4. Đọc ảnh/scan gốc bằng mắt khi có thể; OCR chỉ hỗ trợ, không thay ảnh. Lời giải chỉ giúp kiểm tra cách hiểu, không thay nguồn đề.
5. Từ bài mục tiêu suy ra kỹ năng → dàn ý → lý thuyết/ví dụ → bài củng cố → bài luyện kỹ năng → bài mục tiêu/tổng hợp.
6. Nếu ghi “Trích nguyên văn”, giữ nguyên câu chữ, số liệu, phương án, đơn vị và lệnh hỏi. Đã sửa/đơn giản hóa thì ghi “Phỏng theo”.
7. Không viết chương mới trước khi người dùng đồng ý với kết quả audit và dàn ý.

## 6. Quy tắc LaTeX
- Dùng LuaLaTeX; compile sau mỗi đợt sửa. Kiểm tra lỗi fatal, Overfull hbox, đường dẫn ảnh, tràn bảng/sơ đồ và đáp số.
- Giữ phong cách preamble.tex; không viết lại header/footer, bìa, watermark, màu, font hay môi trường dùng chung nếu chưa có lý do và kiểm tra hồi quy.
- Công thức/PTHH dùng \ce{...}; đại lượng/đơn vị dùng \SI{...}{...} theo phong cách file hiện có.
- Môi trường chính: vidu, loigiai, ghinho, notechem, tuluyen, loigiaiBT, \dapso{...}, \source{...}, tasks.
- Câu ngắn dùng tasks(2) hoặc số cột phù hợp; câu/ý dài dùng enumerate/itemize. Đừng ép đoạn văn dài vào tasks.
- Lời giải định lượng vẫn theo tư duy chung: số mol → PTHH/sơ đồ → giá trị trung gian/hệ → đại lượng hỏi. Nhưng từ Chuyên đề 4 trở đi, trong lời giải mẫu **không ghi tiêu đề “Bước 1/2/3/4”**; viết thẳng phép tính/lập luận và kết thúc bằng câu “Vậy, …”. Phần lý thuyết có thể dạy quy trình giải, không lặp nhãn bước trong mỗi lời giải.
- Bảng lượng chất dưới PTHH bắt buộc dùng macro \bangmol{n}{<dòng phương trình>}{<dòng lượng chất>} trong preamble.tex; không dùng array để đặt hệ số/số mol dưới PTHH.
  - n là số cột thật, không cố định. Mỗi chất, dấu +, và mũi tên chiếm một cột riêng; dòng lượng chất phải cùng số cột.
  - A + B -> C + D thường 7 cột; phản ứng dài tăng lên 9, 11, 13… cột theo số ô.
  - Không gộp nhiều chất trong một ô, ví dụ tránh \ce{ZnCl2 + H2} thành một ô; điều này làm lượng chất canh lệch.
  - Macro tự giảm cỡ chữ/khoảng cách khi nhiều cột; vẫn phải xem PDF. Nếu tràn, chia dòng/sơ đồ hợp lý, không khai sai số cột.
  - array/aligned vẫn có thể dùng cho hệ phương trình; “không dùng array” chỉ áp dụng cho bảng lượng chất dưới PTHH.
- Không chèn Markdown/HTML vào .tex; chỉ LaTeX.
- BanHocSinh: hiện lời giải ví dụ, ẩn nguồn/đáp số/lời giải bài tự luyện. BanGiaoVien: hiện đủ nguồn, đáp số, lời giải bài tập. Biết rõ đang compile chế độ nào.
- Toggle hiện có ChiChuyenDe{1}…ChiChuyenDe{8}, TatTatCaChuyenDe, BatChuyenDe{n}, TatCaChuyenDe. Khi test riêng, hoàn nguyên lựa chọn trước commit nếu không định đổi mặc định.

## 7. Quy tắc bài tập và lời giải
- Bài tập mục tiêu tuyển sinh là đích cuối của mỗi chuyên đề, không phải phần trang trí. Bài tập tự tạo không được thay thế toàn bộ câu đích.
- Tổ chức tự nhiên theo Củng cố → Bài tập tổng hợp/kỹ năng → Bài tập mục tiêu.
- Tôn trọng YCCD/lớp 9. Đề ngoài tỉnh có thể vượt phạm vi; chỉ lấy phần phù hợp làm lõi hoặc ghi rõ mở rộng.
- Dùng đơn vị lớn (kg, tấn, L, m³…) trong bối cảnh sản xuất/thực tế khi phù hợp; không hạ mọi bài thành số nhỏ.
- Giữ nhất quán phương pháp định lượng; không tự tạo “phương pháp dạng toán” mới nếu chỉ cần dùng kỹ năng đã học.
- Kiểm tra độc lập đáp số, hệ số PTHH, hệ phương trình, hiệu suất/độ tinh khiết và chiều sai số thực nghiệm.

## 8. Python và công cụ
- Cây repo hiện **không có file .py hoặc script Python**; dự án hiện là tài liệu LaTeX. Không tự ý thêm Python/dependency hoặc đổi pipeline nếu chưa có yêu cầu.
- Nếu thật sự cần Python sau này, tách vào thư mục riêng (ví dụ scripts/), ghi rõ cách chạy/dependency, không để file sinh ra/cache trong data/, và trao đổi trước khi đổi kiến trúc.

## 9. Git và an toàn chỉnh sửa
- Commit message luôn bằng tiếng Việt, mô tả đúng thay đổi.
- Fetch và kiểm tra HEAD trước mỗi lần ghi; không dùng SHA/parent cũ.
- Trước thao tác local: git status; git fetch origin; git log --oneline --left-right --graph main...origin/main.
- Nếu branch diverge, không cố git pull --ff-only; xác định commit local/remote rồi mới rebase hoặc giữ thay đổi. Không dùng reset --hard/restore/xóa file khi chưa xác minh thay đổi local có cần giữ.
- Sau sửa: compile chuyên đề bị ảnh hưởng; xem diff; kiểm tra mọi file input/ảnh; commit gọn, không đưa file tạm vào commit.
- Không xóa/đổi tên file cũ, tái cấu trúc thư mục hoặc thay macro chung khi chưa tìm hết tham chiếu và compile hồi quy.

## 10. Ưu tiên tiếp theo
- Chuyên đề 8: tiếp tục biên soạn theo dàn ý sáu buổi 32–37 đã được người dùng duyệt; không thay đổi thời lượng.
- Mapping mới đã xử lý: Cần Thơ 4.2c (nguyên văn, đã đối chiếu ảnh scan) và Lâm Đồng 5.1b (phỏng theo, bản chữ từ tài liệu tập hợp; chưa đối chiếu trực tiếp scan gốc). Cần Thơ 4.2d là phép thử iodine/tinh bột, dành cho Buổi 34.
- WU8.6 đã hoàn thành Buổi 37; tiếp theo là WU8.7 audit toàn chuyên đề, phân bổ lại bài mục tiêu, rà lỗi và compile. Lâm Đồng 3.1/3.2 vẫn cần xác minh scan gốc. Lâm Đồng 5.1a đã được đưa vào dạng phỏng theo.
- Compile Chuyên đề 8 và kiểm tra hồi quy Chuyên đề 7 sau khi hoàn thành các file, kiểm tra nguồn/đáp số trước phát hành.
- Quay lại audit Chuyên đề 1–6 để bổ sung bài mục tiêu từ đề thật; rà soát các câu “Trích nguyên văn” trong Chuyên đề 7 bằng ảnh gốc; chốt tiêu đề bìa trước khi phát hành bản tổng.

## 11. Trạng thái Chuyên đề 8 — cập nhật 10/11/2026
- Dàn ý hiện hành gồm sáu buổi:
  - Buổi 32: Chất béo và phản ứng xà phòng hóa.
  - Buổi 33: Glucose và saccharose.
  - Buổi 34: Tinh bột và cellulose.
  - Buổi 35: Bài toán carbohydrate và ứng dụng.
  - Buổi 36: Protein.
  - Buổi 37: Tổng hợp lipid – carbohydrate – protein.
- Dàn ý này thay thế cách chia buổi cũ ghi ở PROJECT_LOG mục 15. Giữ lại các bài mục tiêu đã có nhưng cần phân bổ lại theo nội dung và kiểm tra trùng lặp.
- WU8.1 đã cập nhật hai file hiện có thành một Buổi 32 logic: \`cd08_01.tex\` (lipid/chất béo) và \`cd08_02.tex\` (xà phòng hóa/sản xuất xà phòng/bài toán). Hai file nối tiếp nhau trong cấu trúc section/subsection.
- Câu 6 Cần Thơ (đề tuyển sinh THPT năm học 2026–2027, môn KHTN chuyên Hóa) được giữ làm bài mục tiêu Buổi 32; đáp số đã chuẩn hóa thành khoảng 370,83 kg.
- Nội dung Buổi 32 bám YCCD KHTN 8–9: khái niệm/cấu tạo khái quát, trạng thái tự nhiên, tính chất vật lí, phản ứng xà phòng hóa, vai trò và sử dụng phù hợp. Chỉ số acid/ester hóa được đánh dấu là mở rộng.
- Các bài mục tiêu hiện có trong \`baitap_chuyende8.tex\`: Buổi 32 — Cần Thơ 2026–2027 Câu 6; Buổi 33 — Cần Thơ 4.2c và Lâm Đồng 5.1b (phỏng theo); Buổi 34 — Cần Thơ 4.2d và Lâm Đồng Câu 16; Buổi 35 — Lâm Đồng 5.1a (phỏng theo) và Ninh Bình 2026–2027 Câu 5.2; Buổi 36 — bài tự biên soạn; Buổi 37 — bài tích hợp tự biên soạn và Thái Nguyên 2026 Câu 1. Phú Thọ 2026 Câu 5.2 là bài chỉ số acid/ester hóa mở rộng của Buổi 32.
- Protein không có câu tuyển sinh trực tiếp phù hợp đã xác minh trong kho đề; WU8.5 đã bổ sung câu tự biên soạn trong \`baitap_chuyende8.tex\`, không gắn nguồn đề.
- \`main.tex\` hiện input \`cd08_01\`–\`cd08_04\`, \`cd08_baitoan\` (Buổi 35), \`cd08_05\` (Buổi 36) và \`baitap_chuyende8\`. Chưa có nội dung riêng cho Buổi 37.
- Toggle \`\\ChiChuyenDe{8}\` đã có trong preamble/main.tex. WU8.1–WU8.4 đã cập nhật trên nhánh \`main\`. Kiểm tra LuaLaTeX tối giản cho đơn vị/công thức/bảng đã thành công; chưa compile toàn bộ Chuyên đề 8.

- WU8.2 đã hoàn thiện Buổi 33: glucose/saccharose, phản ứng Tollens, lên men, thủy phân, phân biệt hai chất. Bài mục tiêu Cần Thơ 4.2c được chép từ ảnh scan trang 3; bài toán gương Lâm Đồng 5.1b được ghi “phỏng theo” do chưa so trực tiếp scan gốc; kết quả tối đa 1593 gương.
- WU8.3 đã hoàn thiện Buổi 34: tinh bột/cellulose, nhận biết bằng iodine, thủy phân, ứng dụng. Cần Thơ 4.2d được chép nguyên văn từ ảnh scan trang 3; thêm hai bài tự biên soạn. Tại thời điểm WU8.3, Lâm Đồng 5.1a chưa xác minh được scan.
- WU8.3 đã cập nhật \`cd08_04.tex\` và thêm Cần Thơ 4.2d cùng hai bài tự biên soạn trong \`baitap_chuyende8.tex\`. LuaLaTeX tối giản cho phần lý thuyết và bài tập mới đã thành công; chưa compile toàn bộ chuyên đề. Vấn đề Lâm Đồng 5.1a được xử lí tiếp trong WU8.4 bằng nhãn “phỏng theo”.
- WU8.4 đã thêm \`cd08_baitoan.tex\` cho Buổi 35, cập nhật thứ tự input trong main.tex và bổ sung bài Lâm Đồng 5.1a (phỏng theo), bài toán nhiều công đoạn, bài tính ngược và lời giải đồ thị Ninh Bình 2026–2027. Các giá trị đọc đồ thị đã được đối chiếu: glucose giảm 40 g/L trong 60 h; ethanol cực đại 17,8 g/L. Đồng thời sửa lỗi cấu trúc bài tập từ WU8.2 và gỡ bài G-5 bị trùng khỏi Chuyên đề 1; hiện chỉ còn một bản ở Buổi 35.
- WU8.5 đã hoàn thiện \`cd08_05.tex\` và bổ sung các câu tự biên soạn về cấu tạo/vai trò, thủy phân, đông tụ/biến tính, phân hủy mạnh, phân biệt len/tơ tằm với nylon. Câu hỏi protein cũ chưa có lời giải đã được thay bằng bộ tình huống có đáp án. \`main.tex\` đã input file này; chưa cần sửa thứ tự.
- WU8.6 đã tạo \`data/cd08_tonghop.tex\`, bổ sung ba bài tập tổng hợp tự biên soạn, cập nhật input trong \`main.tex\`. Nội dung đã đủ sáu buổi 32–37; kiểm tra môi trường LaTeX cân bằng và LuaLaTeX tối giản cho bảng/đơn vị/công thức đã đạt. Chưa compile toàn bộ Chuyên đề 8.


## 12. WU8.7 — cập nhật 07/12/2026

- Nhánh hoàn thiện: \`wu8-finalize-2026-12-07\`, tạo từ \`main\` HEAD \`6bdf98b\`; các thay đổi chưa ghi đè \`main\`.
- Đã bổ sung dữ liệu mùi/khối lượng riêng của glucose và saccharose trong \`data/cd08_03.tex\`; giá trị khối lượng riêng là gần đúng và có ghi nguồn PubChem.
- Đã bổ sung bài mục tiêu Lâm Đồng 2026 Câu 3.2 (sản xuất glycerol từ chất béo chứa triolein) trong \`data/baitap_chuyende8.tex\`; đáp số độc lập khoảng 161,49 tấn.
- Đã kiểm tra ảnh đề gốc cho Cần Thơ 4.2c/4.2d, Phú Thọ 5.2, Lâm Đồng 3.2, 5.1a/5.1b và Câu 16. Các câu đã biên tập vẫn giữ nhãn “Phỏng theo”; không nâng thành “Trích nguyên văn”.
- Đã sửa tiêu đề bìa \`main.tex\` thành “TÀI LIỆU ÔN TẬP TỔNG HỢP”.
- Kiểm tra tĩnh: đủ input sáu buổi, tất cả input tồn tại, môi trường LaTeX cân bằng. Smoke test LuaLaTeX cho các công thức/đơn vị mới đạt.
- Còn điều kiện đóng WU8.7: (1) compile LuaLaTeX toàn bộ Chuyên đề 8 từ checkout đầy đủ, xem PDF và log; (2) compile hồi quy Chuyên đề 7; (3) đối chiếu cuối với YCCD gốc khi có file \`Chuong trinh Hoa hoc 8 va 9.docx\`. Chưa phát hành/merge khi các điều kiện này chưa được xác nhận.
