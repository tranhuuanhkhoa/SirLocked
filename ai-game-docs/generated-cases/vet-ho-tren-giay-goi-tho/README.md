# Vết hồ trên giấy gọi thợ

Case tiếng Việt cho hai người chơi. Tại xưởng đóng bìa Hàng Đường, giấy gọi thử việc số 07 ghi giờ khác với sổ. Hai thám tử kiểm lại giờ hẹn và lượt bàn giao bảng trước khi xưởng gọi người dự bị.

## Kiểm định và nhập

Chạy từ thư mục gốc của repo.

```powershell
dotnet run --project tools/ValidateCase -- --new ai-game-docs/generated-cases/vet-ho-tren-giay-goi-tho/case.json
```

Trong admin, mở **Vụ án → Nhập JSON**, dán `case.json`, để tắt ghi đè và chọn **Nhập dưới dạng bản nháp**. Kiểm tra ID `case-vet-ho-tren-giay-goi-tho`. Các bước sau có lời giải.

## Chơi thử với hai người

1. Chụp đủ bốn chứng cứ. So giờ 10:30 còn dưới dải giấy với giờ 11:30 trên dải. Kiểm tra các mốc 09:40, 09:46, 09:53 và 09:55 trong hai sổ.
2. Hỏi Tân về việc giữ bảng. Thử ghép lời phủ nhận với điều kiện gọi dự bị rồi đổi sang sổ bàn giao bảng. Lượt thứ hai mở lời thừa nhận.
3. Thử ghép cuống giấy số 07 bằng cách xoay mảnh 1 và 4, rồi nhờ đồng đội chuyển mảnh 5. Trong lượt khác, bỏ qua cuống và kiểm tra vẫn có thể giải án.
4. Ghép điều kiện gọi dự bị với động cơ, mép giấy dán đè với thủ đoạn và sổ bàn giao bảng với cơ hội. Cả hai xác nhận buộc tội Hứa Tân.
