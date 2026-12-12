HƯỚNG DẪN – ESCAPE ROOM HYDROCARBON HÓA HỌC 11 (BẢN MỞ RỘNG)

GÓI NÀY CÓ GÌ?
- index.html: ứng dụng Escape Room 5 căn phòng, 20 thử thách, tổng 100 điểm.
- models/: 9 mô hình phân tử GLB dạng ball-and-stick tự dựng để xem 3D và thử AR.
- ngan_hang_20_cau_hoi.csv: ngân hàng câu hỏi và đáp án.
- docs/: hướng dẫn triển khai và ghi chú sư phạm.

CÁCH CHẠY THỬ
1. Giải nén ZIP.
2. Mở index.html trong trình duyệt để xem giao diện. Một số trình duyệt chặn tải mô hình GLB khi mở trực tiếp bằng file://.
3. Để xem mô hình 3D/AR ổn định, triển khai thư mục lên hosting HTTPS miễn phí (ví dụ GitHub Pages) rồi mở URL HTTPS.
4. Học sinh nhập mã học sinh/mã nhóm và lớp; làm lần lượt 5 phòng. Mỗi phòng có 4 câu, mỗi câu 5 điểm.
5. Điểm và tiến độ lưu trên trình duyệt thiết bị (localStorage); cuối lượt tải CSV.

LƯU Ý QUAN TRỌNG
- AR cần trang HTTPS, thiết bị và trình duyệt hỗ trợ. Android thường sử dụng Scene Viewer/ARCore; iPhone/iPad có thể sử dụng Quick Look tùy thiết bị và trình duyệt. Không đảm bảo AR hoạt động trên mọi máy.
- Thư viện model-viewer được tải từ CDN khi có Internet.
- GLB trong gói là mô hình ball-and-stick hình học minh họa được dựng để hỗ trợ nhận diện cấu trúc. Giáo viên cần rà soát hình học, độ dài liên kết và quy ước hiển thị trước khi dùng làm minh chứng khoa học chính thức.
- Ứng dụng hiện lưu kết quả trên từng thiết bị; không tự động hợp nhất kết quả nhiều học sinh vào Google Sheets. Dùng chức năng CSV hoặc tích hợp Google Forms/Sheets ở bước sau.
- Bản này chưa tự động kiểm soát thời gian, chưa có tài khoản giáo viên/học sinh, và chưa có khóa truy cập máy chủ.
- Nội dung câu hỏi cần được đối chiếu SGK, kế hoạch giáo dục và yêu cầu cần đạt mà nhà trường đang thực hiện trước khi tổ chức thực nghiệm.

CẤU TRÚC 5 PHÒNG
1. Cánh cổng Carbon: Alkane.
2. Mê cung liên kết: Alkene và Alkyne.
3. Mật mã phản ứng: thế, cộng, hydrogen hóa, trùng hợp.
4. Bí mật vòng benzene: Arene, cấu trúc và phản ứng thế.
5. Trung tâm giải cứu: vận dụng tổng hợp và an toàn hóa chất.

GỢI Ý TRIỂN KHAI HTTPS MIỄN PHÍ BẰNG GITHUB PAGES
1. Tạo tài khoản GitHub nếu chưa có.
2. Tạo repository mới, ví dụ escape-room-hydrocarbon.
3. Tải toàn bộ nội dung bên trong thư mục này lên repository (index.html và thư mục models).
4. Vào Settings > Pages, chọn Deploy from a branch, nhánh main và thư mục /(root), lưu.
5. Chờ GitHub Pages cấp URL HTTPS. Mở URL trên điện thoại để kiểm tra 3D và AR.
6. Đưa URL vào Google Sites bằng Embed hoặc nút liên kết.
Lưu ý: tên mục giao diện GitHub có thể thay đổi; kiểm tra lại trên trang cài đặt hiện hành.

ĐỀ XUẤT THU THẬP MINH CHỨNG
- Chụp ảnh màn hình từng phòng và các mô hình.
- Lưu file CSV kết quả của từng nhóm, không chỉnh sửa dữ liệu gốc.
- Tạo Google Forms riêng cho bài kiểm tra trước/sau và khảo sát học sinh.
- Ghi nhật ký chạy thử, thiết bị sử dụng, lỗi kỹ thuật và cách khắc phục.
