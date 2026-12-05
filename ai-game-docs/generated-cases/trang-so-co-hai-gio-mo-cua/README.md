# Trang sổ có hai giờ mở cửa

Case tiếng Việt cho hai người chơi, khoảng 12 phút. Thông báo lớp tập viết ghi một giờ khác bản người dạy đã duyệt. Hai thám tử kiểm tra quầy nhận bản in, mái hiên nhận tờ sửa và phòng soát bản.

Case dùng tài nguyên pixel sẵn có của Hàng Đường và có bốn chứng cứ chụp ảnh, một lượt đối chất V3, cùng câu đố soi giờ viết đè.

## Kiểm định và nhập

Chạy lệnh sau từ thư mục gốc.

```powershell
dotnet run --project tools/ValidateCase -- --new ai-game-docs/generated-cases/trang-so-co-hai-gio-mo-cua/case.json
```

Trong admin, mở **Vụ án → Nhập JSON**, dán `case.json` và chọn **Nhập dưới dạng bản nháp**. ID của case là `case-trang-so-co-hai-gio-mo-cua`. JSON chứa lời giải để kiểm định.

## Chơi thử với hai người

1. Ghé cả ba cảnh, chụp bốn tờ giấy và so số 07 trên cuống duyệt, tờ sửa và sổ nhận.
2. Đối chiếu lời phủ nhận giao tờ sửa với phiếu mở quầy rồi thử lại bằng dòng nhận lúc 16:46. Kiểm tra chỉ lượt ghép đúng mở lời thừa nhận.
3. Trong lượt riêng, soi dòng giờ dưới đèn xiên và xác nhận nét hằn 18:30. Kiểm tra câu đố mở manh mối và có thể bỏ qua trong lượt khác.
4. Điền ba ô chứng cứ và xác nhận cùng đề xuất trên hai phiên chơi để mở kết thúc.
