# Bốn nốt đổi lượt

Case tiếng Việt cho hai người chơi, khoảng 12 phút. Hộp nhạc báo lượt phát sai điệu ngay sau lúc hội đọc chốt danh sách. Hai thám tử kiểm tra quầy hộp nhạc, mái hiên phát cuộn thử và phòng tập hiệu lệnh.

Case dùng tài nguyên pixel có sẵn của Hàng Đường. Có bốn chứng cứ chụp ảnh, một lượt đối chất V3 và một câu đố hộp nhạc bốn nhịp tùy chọn.

## Kiểm định và nhập

Chạy lệnh sau từ thư mục gốc.

```powershell
dotnet run --project tools/ValidateCase -- --new ai-game-docs/generated-cases/bon-not-doi-luot/case.json
```

Trong admin, mở **Vụ án → Nhập JSON**, dán `case.json` và chọn **Nhập dưới dạng bản nháp**. ID của case là `case-bon-not-doi-luot`. JSON chứa lời giải để kiểm định.

## Chơi thử với hai người

1. Đi ba cảnh, chụp bốn chứng cứ và đối chiếu mã cuộn, giờ chốt danh sách và giờ nhận chìa nắp.
2. Ghép lời phủ nhận nhận cuộn thử với đơn xin vào lượt rồi thử dòng mượn 16:46. Kiểm tra chỉ lần ghép đúng mở lời thừa nhận.
3. Trong lượt riêng, cài sai một nốt bị nhòe để kiểm hộp báo sai nhịp, rồi cài La, Mi, Son, Đồ và mở ngăn thẻ CH. Bỏ qua câu đố trong lượt khác để kiểm đường đi chính vẫn đủ chứng cứ.
4. Điền ba ô chứng cứ rồi để cả hai người xác nhận cùng một đề xuất.
