# Mẻ giấy chờ qua đêm

Case tiếng Việt cho hai người chơi, khoảng 12 phút. Xe tối sắp đến, nhưng phong bì để chuyển mẻ bản vẽ đã rời khỏi ngăn hẹn. Hai thám tử đi qua quầy xếp chuyến, mái hiên nhận phong bì và phòng đóng gói để tìm lời giải.

Case có bốn chứng cứ chụp ảnh, một lượt đối chất V3 và một câu đố ghép năm mảnh có chuyền mảnh. Bản nháp dùng lại các tài nguyên pixel sẵn có của Hàng Đường.

## Kiểm định và nhập

Chạy lệnh sau từ thư mục gốc.

```powershell
dotnet run --project tools/ValidateCase -- --new ai-game-docs/generated-cases/me-giay-cho-qua-dem/case.json
```

Trong admin, mở **Vụ án → Nhập JSON**, dán `case.json` và chọn **Nhập dưới dạng bản nháp**. ID của case là `case-me-giay-cho-qua-dem`. JSON chứa lời giải để kiểm định.

## Chơi thử với hai người

1. Chụp bốn chứng cứ và so đường bấm của hai giấy cùng số 14. Dùng lời của người đóng gói để xác nhận ngăn lúc xếp chuyến.
2. Dùng đơn xin hong để thử lời phủ nhận giao lại phong bì. Sau phản hồi sai, dùng phiếu có giờ 16:52 để mở lời thừa nhận.
3. Trong lượt thử riêng, chuyền mảnh giấy rồi ghép lời dặn hong giấy. Thử bỏ qua câu đố trong lượt khác để xác nhận câu đố không chặn đường đi chính.
4. Điền đủ ba ô chứng cứ và để hai người xác nhận cùng một cáo buộc.
