# Gáy xanh trong hộp bọc

Case tiếng Việt cho hai người chơi, khoảng 12 phút. Bìa của cuốn mẫu số 23 không còn khớp ghi chép nghiệm thu. Hai thám tử kiểm tra quầy so bìa mẫu, mái hiên ghi lượt mượn và phòng khâu gáy.

Case dùng tài nguyên pixel có sẵn của Hàng Đường. Có bốn chứng cứ chụp ảnh, một lượt đối chất V3 và một câu đố đối chiếu dấu vân tay tùy chọn.

## Kiểm định và nhập

Chạy lệnh sau từ thư mục gốc.

```powershell
dotnet run --project tools/ValidateCase -- --new ai-game-docs/generated-cases/gay-xanh-trong-hop-boc/case.json
```

Trong admin, mở **Vụ án → Nhập JSON**, dán `case.json` và chọn **Nhập dưới dạng bản nháp**. ID của case là `case-gay-xanh-trong-hop-boc`. JSON chứa lời giải để kiểm định.

## Chơi thử với hai người

1. Ghé ba cảnh, chụp bốn chứng cứ và so số cuốn, màu chỉ cùng lỗ sứt giữa hai nơi ghi nhận.
2. Ghép lời phủ nhận nhấc cuốn với phiếu tiền vải rồi thử lại bằng dòng mượn 15:18. Kiểm tra chỉ lượt ghép đúng mở lời thừa nhận.
3. Trong lượt riêng, làm rõ dấu trên nắp hộp rồi so hai thẻ có hình xoáy. Chọn thẻ có vết cắt trùng dấu và xác nhận sổ chung mở manh mối. Kiểm tra bỏ qua phần này vẫn đi đến cáo buộc được.
4. Điền ba ô chứng cứ và kiểm tra kết thúc chỉ mở sau khi cả hai người xác nhận cùng một đề xuất.
