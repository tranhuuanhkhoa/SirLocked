# Vệt tím trên bản in thử

Case tiếng Việt cho hai người chơi, khoảng 12 phút. Một vệt tím khiến bài in có nguy cơ bị loại. Hai thám tử kiểm quầy tuyển người dạy, bàn giao khay và phòng căn bản in để xem lọ nào đã vào bàn ép.

Case dùng tài nguyên pixel có sẵn của Hàng Đường. Có bốn chứng cứ chụp ảnh, một lượt đối chất V3 và một câu đố cân lọ mực tùy chọn.

## Kiểm định và nhập

Chạy lệnh sau từ thư mục gốc của repo.

```powershell
dotnet run --project tools/ValidateCase -- --new ai-game-docs/generated-cases/vet-tim-tren-ban-in-thu/case.json
```

Trong admin, mở **Vụ án → Nhập JSON**, dán `case.json`, để tắt ghi đè và chọn **Nhập dưới dạng bản nháp**. Xác nhận ID `case-vet-tim-tren-ban-in-thu`. JSON và các bước dưới đây có lời giải.

## Chơi thử với hai người

1. Chụp đủ bốn chứng cứ. So giấy thử màu đen lúc 13:25, giờ giao và trả khay 13:32–13:39, rồi đối chiếu vệt tím lúc 13:41.
2. Ghi câu Lâm phủ nhận giữ khay và câu ông đã đọc điều lệ. Thử ghép lời phủ nhận với phiếu xếp hạng, rồi ghép với dòng ký nhận M4. Chỉ cặp thứ hai mở lời thừa nhận.
3. Chia sáu lọ thành ba cặp. Cân hai cặp để xác định cặp chứa lọ nặng, rồi cân hai lọ của cặp đó. Kiểm tra cả hai người thấy kết quả cân. Nếu chọn sai, bắt đầu lại với vị trí mới và hai lượt cân được trả. Có thể bỏ qua câu đố trong một lượt khác.
4. Dùng phiếu xếp hạng cho động cơ, lọ tím trong ô M4 cho thủ đoạn và dòng nhận khay cho cơ hội. Cả hai xác nhận cùng một đề xuất buộc tội Đoàn Lâm.
