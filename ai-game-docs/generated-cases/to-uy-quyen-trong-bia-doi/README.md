# Tờ ủy quyền trong bìa đôi

Case tiếng Việt cho hai người chơi, khoảng 12 phút. Tờ ủy quyền bán một cuốn sổ tay biến mất trước giờ bàn giao. Hãy tìm tờ gốc ở ba cảnh và đối chiếu giờ xem sổ của những người có mặt.

Bản nháp dùng bối cảnh và sprite pixel sẵn có của Hàng Đường. Case có bốn chứng cứ chụp ảnh, một lượt đối chất V3 và một câu đố soi bản kê tùy chọn.

## Kiểm định và nhập

Chạy lệnh sau ở thư mục gốc.

```powershell
dotnet run --project tools/ValidateCase -- --new ai-game-docs/generated-cases/to-uy-quyen-trong-bia-doi/case.json
```

Trong admin, mở **Vụ án → Nhập JSON**, dán `case.json` rồi chọn **Nhập dưới dạng bản nháp**. ID của case là `case-to-uy-quyen-trong-bia-doi`. JSON chứa lời giải dùng để kiểm định.

## Chơi thử với hai người

1. Đi qua quầy bàn giao, mái hiên ghi lượt mượn và phòng vá bìa. Đối chiếu góc xé và số 06 giữa tờ giấy gập và cuống nhận.
2. Dùng đơn xin hoãn để thử bác lời phủ nhận cầm sổ. Thử lại bằng dòng ký nhận 17:24 và kiểm tra sổ chung mở lời thừa nhận.
3. Trong lượt riêng, mở bản kê và thử khoanh ô số hồ sơ bằng đèn thường. Dùng đèn xiên để hiện số 06 và xác nhận câu đố mở manh mối đối chiếu. Kiểm tra vụ án vẫn kết thúc được khi bỏ qua câu đố.
4. Điền ba chứng cứ vào cáo buộc và kiểm tra kết thúc mở sau khi cả hai người cùng xác nhận.
