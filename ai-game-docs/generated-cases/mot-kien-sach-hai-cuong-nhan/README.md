# Một kiện sách, hai cuống nhận

Case tiếng Việt cho hai người chơi, khoảng 12 phút. Hội đọc thấy hai dòng cùng số 11 trên bảng góp sách. Hai thám tử kiểm tra quầy cộng số, mái hiên nhận liên và phòng kiểm kiện.

Case dùng tài nguyên pixel có sẵn của Hàng Đường. Có bốn chứng cứ chụp ảnh, một lượt đối chất V3 và một câu đố ghép nội quy tùy chọn.

## Kiểm định và nhập

Chạy lệnh sau từ thư mục gốc.

```powershell
dotnet run --project tools/ValidateCase -- --new ai-game-docs/generated-cases/mot-kien-sach-hai-cuong-nhan/case.json
```

Trong admin, mở **Vụ án → Nhập JSON**, dán `case.json` và chọn **Nhập dưới dạng bản nháp**. ID của case là `case-mot-kien-sach-hai-cuong-nhan`. JSON chứa lời giải để kiểm định.

## Chơi thử với hai người

1. Ghé cả ba cảnh và chụp bốn giấy. Đối chiếu mã 11, dây xanh và số cuốn trên sổ kiểm với hai cuống tổng kết.
2. Thử ghép phiếu đề danh vào lời phủ nhận nộp thêm liên rồi thử bản ghi 14:32. Kiểm tra chỉ lượt ghép đúng mở lời thừa nhận.
3. Trong lượt riêng, ghép bốn mảnh để mở quy tắc đếm kiện trong sổ chung. Bỏ qua câu đố trong lượt kế tiếp để kiểm tra đường tới cáo buộc vẫn đủ chứng cứ.
4. Điền ba ô chứng cứ và xác nhận cùng đề xuất trên hai phiên chơi để mở kết thúc.
