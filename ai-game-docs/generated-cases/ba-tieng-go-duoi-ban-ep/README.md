# Ba tiếng gõ dưới bàn ép

Case nháp tiếng Việt cho hai người chơi, khoảng 12 phút. Ba tiếng gõ phát ra từ bàn ép đang nghỉ giữa ca. Hai thám tử đi qua quầy bàn giao, mái hiên cấp vật tư và phòng bàn ép để xác định nguồn tiếng động.

Case có bốn chứng cứ chụp ảnh, một lượt đối chất V3 và một câu đố năm mảnh có chuyền mảnh giữa hai người chơi. Bản nháp dùng lại bối cảnh và sprite pixel sẵn có của Hàng Đường.

## Kiểm định và nhập

Chạy lệnh sau ở thư mục gốc của repo.

```powershell
dotnet run --project tools/ValidateCase -- --new ai-game-docs/generated-cases/ba-tieng-go-duoi-ban-ep/case.json
```

Trong admin, mở **Vụ án → Nhập JSON**, dán `case.json` rồi chọn **Nhập dưới dạng bản nháp**. Case Studio dùng ID `case-ba-tieng-go-duoi-ban-ep`. JSON chứa lời giải phục vụ kiểm định.

## Chơi thử với hai người

1. Ghé ba cảnh và thu thập bốn vật chứng. Đối chiếu mốc 17:00, 17:04, 17:07 và 17:10 từ giấy tờ với lời người trông máy.
2. Đối chất lời phủ nhận nhận dây gai. Phiếu thuê xưởng chưa đủ để bác lời khai. Dòng cấp dây có chữ ký lúc 17:07 mở lời xác nhận.
3. Thử chuyền mảnh lịch đổi ca từ người giữ sang người đang ghép rồi hoàn tất câu đố. Trong lượt khác, bỏ qua câu đố và kiểm tra ba ô cáo buộc vẫn có thể điền đủ.
4. Kiểm tra kết thúc mở sau khi cả hai người xác nhận cùng một cáo buộc.
