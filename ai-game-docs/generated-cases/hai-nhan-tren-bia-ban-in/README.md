# Hai nhãn trên bìa bản in

Bản nháp tiếng Việt cho hai người chơi, khoảng 12 phút, lấy bối cảnh phố Hàng Đường năm 1913. Một bìa bản in dành cho buổi khai mạc bị dán nhãn trả kho. Hai thám tử có thể kiểm tra quầy đóng gói, bàn phát nhãn dưới mái hiên và phòng ép bìa trước khi kết luận.

Vụ án có ba nhân vật, bốn chứng cứ chụp ảnh, một lượt đối chất V3 và một câu đố ghép lịch xe tùy chọn. Bản dựng dùng tài nguyên pixel có sẵn của Hàng Đường.

## Kiểm định và nhập

Chạy lệnh sau từ thư mục gốc của repo.

```powershell
dotnet run --project tools/ValidateCase -- --new ai-game-docs/generated-cases/hai-nhan-tren-bia-ban-in/case.json
```

Trong trang **Vụ án → Nhập JSON** của admin, dán nội dung `case.json` và chọn **Nhập dưới dạng bản nháp**. Case Studio dùng ID `case-hai-nhan-tren-bia-ban-in`. Tệp JSON chứa lời giải phục vụ kiểm định.

## Chơi thử với hai người

1. Mở phòng thử. Kiểm tra đường qua lại giữa ba cảnh và thu thập bốn chứng cứ từ góc bìa, đầu quầy, sổ giao và bàn dưới mái hiên.
2. Ghép câu phủ nhận đã nhận nhãn sau 17:40 với phiếu phòng trưng bày. Kiểm tra lượt ghép sai chưa mở lời thừa nhận. Thử lại bằng dòng phát nhãn lúc 17:43.
3. Bỏ qua câu đố ghép giấy trong một lượt và kiểm tra nhóm vẫn đủ chứng cứ để kết luận. Trong lượt riêng, giải câu đố để xem lịch xe về kho trong sổ chung.
4. Gắn đủ ba vật chứng vào cáo buộc và để hai người xác nhận cùng một đề xuất. Kiểm tra kết thúc chỉ mở sau lượt xác nhận thứ hai.
