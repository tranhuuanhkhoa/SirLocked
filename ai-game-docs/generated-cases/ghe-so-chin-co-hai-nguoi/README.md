# Ghế số chín có hai người

Case tiếng Việt cho hai người chơi, khoảng 12 phút. Hai tấm vé khác số ghi cùng một chỗ trước buổi đọc thơ. Hai thám tử kiểm tra quầy đối chiếu vé, mái hiên giữ phôi và phòng soát sơ đồ ghế.

Case dùng các tài nguyên pixel có sẵn của Hàng Đường. Có bốn chứng cứ chụp ảnh, một lượt đối chất V3 và một câu đố kiểm tra hai ô trên vé bằng hai loại đèn trong giao diện.

## Kiểm định và nhập

Chạy lệnh sau từ thư mục gốc.

```powershell
dotnet run --project tools/ValidateCase -- --new ai-game-docs/generated-cases/ghe-so-chin-co-hai-nguoi/case.json
```

Trong admin, mở **Vụ án → Nhập JSON**, dán `case.json` và chọn **Nhập dưới dạng bản nháp**. ID của case là `case-ghe-so-chin-co-hai-nguoi`. JSON chứa lời giải để kiểm định.

## Chơi thử với hai người

1. Ghé cả ba cảnh, chụp bốn giấy và so số vé, dấu duyệt, mép khuyết cùng ghi chép B-09 và C-13.
2. Thử ghép phiếu tiền công vào lời phủ nhận mượn vé bỏ rồi thử dòng 16:18. Kiểm tra chỉ lượt ghép đúng mở lời thừa nhận.
3. Trong lượt riêng, khoanh ô Hàng bằng UV và ô Ghế bằng đèn xiên. Thử khoanh bằng đèn sai trước để kiểm phản hồi. Bỏ qua câu đố trong lượt khác để xác nhận đường đi chính vẫn đủ chứng cứ.
4. Điền ba ô chứng cứ rồi để cả hai người xác nhận cùng một đề xuất.
