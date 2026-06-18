1. Đáp án lựa chọn
Phương án B

2. Phân tích lập luận (Lý do chọn)
Tiêu chuẩn kỹ thuật thực tế: Trong tài chính, việc dùng double/float gây sai số làm tròn do cách biểu diễn nhị phân. Bắt buộc phải dùng BigDecimal kèm RoundingMode để đảm bảo tính chính xác tuyệt đối đến từng đồng.

Trách nhiệm người học: Thể hiện đúng năng lực "kiểm duyệt viên". Không phụ thuộc mù quáng vào AI mà biết tự tra cứu tài liệu, tối ưu lại prompt và tự viết mã kiểm thử (Unit Test) để xác minh kết quả.

3. Nhược điểm của các phương án còn lại
Phương án A: Vi phạm liêm chính học thuật và thiếu trách nhiệm. Việc copy nguyên văn mã lỗi của AI chỉ vì đối phó với hệ thống chấm điểm tự động sẽ tạo ra thói quen cẩu thả, gây rủi ro lớn khi làm dự án thực tế.

Phương án C: Sai lầm về mặt kỹ thuật. Thay double bằng float không giải quyết được gốc rễ vấn đề sai số dấu phẩy động, thậm chí còn làm tăng mức độ sai số do float có độ chính xác thấp hơn.