# Bảy phiếu dưới vách gỗ

Case tiếng Việt cho hai người chơi, khoảng 12 phút. Sổ phòng đọc ghi đã nhận 23 phiếu chọn giờ mở cửa. Bàn kiểm chỉ đếm được 16. Hai thám tử kiểm quầy kiểm phiếu, mái hiên phát phiếu và góc thử hòm.

Case dùng tài nguyên pixel có sẵn của Hàng Đường. Có bốn chứng cứ chụp ảnh, một lượt đối chất V3 và một câu đố mô hình hòm tùy chọn.

## Kiểm định và nhập

Chạy lệnh sau từ thư mục gốc của repo.

```powershell
dotnet run --project tools/ValidateCase -- --new ai-game-docs/generated-cases/bay-phieu-duoi-vach-go/case.json
```

Trong admin, mở **Vụ án → Nhập JSON**, dán `case.json`, để tắt ghi đè và chọn **Nhập dưới dạng bản nháp**. Xác nhận ID `case-bay-phieu-duoi-vach-go`. JSON và các bước sau có lời giải.

## Chơi thử với hai người

1. Chụp bốn chứng cứ. So phiếu thử 17:05 với lượt giao và nhận lại hòm lúc 17:10–17:18. Đếm 11 thẻ sáng, 5 thẻ tối ở khay và 7 thẻ tối mắc sau vách.
2. Hỏi Đinh Vân. Ghép câu phủ nhận cầm chìa với đơn giữ giờ sáng trước, rồi đổi sang dòng bàn giao. Chỉ cặp thứ hai mở lời thừa nhận.
3. Mở mô hình hòm. Cho bi qua cần gạt rồi vào ổ để lấy bản cắt. Kiểm tra khi bi rơi xuống lỗ thì nó về vị trí đầu và cửa chắn đóng lại. Trong lượt riêng, bỏ qua câu đố rồi hoàn tất bằng chứng cứ chính.
4. Chọn đơn giữ giờ sáng cho động cơ, bảy phiếu dưới vách cho thủ đoạn và dòng bàn giao cho cơ hội. Cả hai cùng xác nhận đề xuất buộc tội Đinh Vân.
