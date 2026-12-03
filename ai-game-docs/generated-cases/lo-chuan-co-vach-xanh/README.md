# Lọ chuẩn có vạch xanh

Case tiếng Việt cho hai người chơi, khoảng 12 phút. Một gói giấy nguyên niêm bị ghi cân hụt. Hai thám tử đi qua quầy nhận giấy, mái hiên bàn cân và phòng gấp giấy để đối chiếu hai lần cân.

Case dùng các tài nguyên pixel có sẵn của Hàng Đường. Có bốn chứng cứ chụp ảnh, một lượt đối chất V3 và một câu đố cân sáu lọ với hai lượt cân.

## Kiểm định và nhập

Chạy lệnh sau từ thư mục gốc.

```powershell
dotnet run --project tools/ValidateCase -- --new ai-game-docs/generated-cases/lo-chuan-co-vach-xanh/case.json
```

Trong admin, mở **Vụ án → Nhập JSON**, dán `case.json` và chọn **Nhập dưới dạng bản nháp**. ID của case là `case-lo-chuan-co-vach-xanh`. JSON chứa lời giải dùng để kiểm định.

## Chơi thử với hai người

1. Ghé ba cảnh, chụp bốn chứng cứ và kiểm tra số gói 04 cùng dấu niêm ở cả hai lần cân.
2. Ghép lời phủ nhận với phiếu mua giấy để thử phản hồi sai. Dùng phiếu 16:14 để xác nhận lời khai được mở.
3. Trong lượt thử riêng, cân sáu lọ theo ba cặp. Dùng lượt cân thứ hai trong cặp nghi vấn và kiểm tra sổ chung mở manh mối về lọ sai chuẩn. Lặp lại bằng cách bỏ qua câu đố để kiểm tra đường đi chính vẫn giải được.
4. Điền ba ô chứng cứ vào cáo buộc. Kiểm tra kết thúc mở sau khi cả hai cùng xác nhận.
