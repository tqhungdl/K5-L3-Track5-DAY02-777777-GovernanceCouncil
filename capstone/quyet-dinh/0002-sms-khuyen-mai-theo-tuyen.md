# 0002 · Dùng dữ liệu chuyến đi cho SMS khuyến mãi

- Hồ sơ: MKT-07 · Phần A
- Ngày họp: 2026-12-01
- Tầng: Owner
- Kết quả: Chấp thuận
- Quyết định: Chấp thuận gửi SMS khuyến mãi cho hành khách đi tuyến lặp lại, theo các điều kiện bên dưới. Triển khai từ 15/12/2026.
- A (người ký, một chức danh): Trưởng khối Vận hành
- C: DPO (nhân sự bảo vệ dữ liệu cá nhân); Trưởng Data Engineering
- I: Chủ tịch hội đồng dữ liệu
- Căn cứ pháp lý: Điều 9 Luật 91/2025 (sự đồng ý chỉ có hiệu lực khi khách biết rõ loại dữ liệu, mục đích và bên xử lý).
- Ngày xem lại: 2027-01-15

## Vì sao ở tầng này

Có thể mang rủi ro pháp lý theo Nghị định 356/2025

## Điều kiện

1. Chỉ gửi cho khách đã đồng ý nhận khuyến mãi; mỗi tin có cách từ chối. Người làm: Trưởng Data Engineering lọc danh sách từ chối trước mỗi đợt gửi. Thước đo: 0 tin gửi tới số đã từ chối. Hạn: có bộ lọc trước 15/12/2026.
2. Lưu log mỗi đợt gửi (số tin, số bị loại, số từ chối mới). Người làm: Trưởng Data Engineering. Thước đo: log đủ 100% đợt gửi. Hạn: từ đợt gửi đầu tiên.
3. Chất lượng số điện thoại. Người làm: Steward dữ liệu chuyến đi. Thước đo: tỷ lệ số sai định dạng dưới 2% trước mỗi đợt gửi (ngưỡng đề xuất, nhóm có thể chỉnh). Hạn: kiểm trước mỗi đợt gửi.
4. Đo hiệu quả. Người làm: Trưởng Marketing báo cáo Trưởng khối Vận hành. Thước đo: chuyến lặp lại tăng 10% so với quý IV/2026. Hạn: hết quý I/2027; xem lại tiến độ ngày 2027-01-15.

## Bối cảnh

Trưởng Marketing đề xuất gửi SMS khuyến mãi cho hành khách đi một tuyến lặp lại (ví dụ từ nhà đến công ty), dùng điểm đón, điểm trả, giờ đi và số điện thoại. Mục tiêu tăng 10% chuyến lặp lại trong quý I/2027. Dữ liệu chỉ dùng trong CaseCo, không chuyển ra ngoài. Cần ghi lại vì việc dùng số điện thoại và lịch sử chuyến đi của hành khách cho mục đích mới phải có điều kiện rõ.

**Bằng chứng:** Hồ sơ MKT-07; ghi chép phiên họp trong ngay-02/lab-hoi-dong.md
