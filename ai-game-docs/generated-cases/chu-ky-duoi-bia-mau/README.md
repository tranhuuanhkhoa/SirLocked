# Chữ ký dưới bìa mẫu

Bản nháp tiếng Việt cho hai người chơi, khoảng 12 phút. Hội đọc phố Hàng Đường chấm kín theo số bìa. Khi mẫu 12 thắng, hai thẻ ở góc bìa ghi hai tác giả khác nhau.

Vụ án có ba cảnh, ba nhân vật, bốn chứng cứ chụp ảnh, một lượt đối chất V3 và một câu đố ghép thể lệ năm mảnh. Bản nháp dùng các bối cảnh và sprite pixel sẵn có của Hàng Đường.

## Kiểm định và nhập

Chạy lệnh sau ở thư mục gốc của repo.

```powershell
dotnet run --project tools/ValidateCase -- --new ai-game-docs/generated-cases/chu-ky-duoi-bia-mau/case.json
```

Trong admin, mở **Vụ án → Nhập JSON**, dán `case.json` rồi chọn **Nhập dưới dạng bản nháp**. Case Studio dùng ID `case-chu-ky-duoi-bia-mau`. JSON chứa lời giải dùng cho kiểm định.

## Chơi thử với hai người

1. Đi từ quầy công bố qua mái hiên đăng ký tới phòng buộc mẫu rồi quay về. Chụp các giấy tờ và hỏi người thợ về chỉ xanh ở lưng bìa.
2. Thử dùng phiếu nhận việc để đối chất lời phủ nhận đã nhận thẻ. Sau khi ghép sai, thử lại bằng liên cấp lại lúc 18:04 và kiểm tra sổ mở lời thừa nhận.
3. Bỏ qua câu đố ở một lượt để kiểm tra nhóm vẫn tìm được cả ba vật chứng cần cho lời buộc tội. Trong một lượt khác, ghép năm mảnh để kiểm tra thể lệ được ghi vào sổ chung.
4. Kiểm tra hai người phải xác nhận cùng đề xuất để mở kết thúc.
