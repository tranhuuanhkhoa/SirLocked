# Gáy chàm dưới nhãn trắng

Case tiếng Việt cho hai người chơi, khoảng 12 phút. Ngay trước giờ mở cửa triển lãm đóng sách, một mẫu gáy chàm xuất hiện dưới nhãn của mẫu đã được duyệt. Hai thám tử kiểm tra quầy trưng mẫu, mái hiên bàn giao chìa và phòng tập đóng.

Case dùng tài nguyên pixel có sẵn của Hàng Đường. Có bốn chứng cứ chụp ảnh, một lượt đối chất V3 và một câu đố ghép giấy tùy chọn.

## Kiểm định và nhập

Chạy từ thư mục gốc của repo.

```powershell
dotnet run --project tools/ValidateCase -- --new ai-game-docs/generated-cases/gay-cham-duoi-nhan-trang/case.json
```

Trong admin, mở **Vụ án → Nhập JSON**, dán `case.json`, để tắt ghi đè và chọn **Nhập dưới dạng bản nháp**. Xác nhận ID `case-gay-cham-duoi-nhan-trang`. JSON và kịch bản bên dưới có lời giải.

## Chơi thử với hai người

1. Chia nhau xem ba cảnh và chụp bốn chứng cứ. Cùng đối chiếu giờ chọn mẫu 14:20, giờ giao chìa 14:26 và giờ dừng bàn giao 14:35.
2. Hỏi Vi Khang. Thử ghép câu phủ nhận cầm chìa với đơn xin xét lại, rồi đổi sang dòng nhận chìa 14:26. Kiểm tra lần ghép đầu không mở lời thừa nhận và lần sau có.
3. Mở bản in thử. Nhờ đồng đội gửi mảnh thứ năm, xoay mảnh thứ hai và đặt đủ năm mảnh. Kiểm tra phần thưởng xác nhận màu gáy của N4. Trong lượt riêng, bỏ qua bản in thử để xác nhận chứng cứ chính vẫn đủ.
4. Ghép phiếu xin xét lại với động cơ, nhãn N4 trên cuốn N7 với thủ đoạn và dòng nhận chìa với cơ hội. Cả hai cùng xác nhận đề xuất Vi Khang.
