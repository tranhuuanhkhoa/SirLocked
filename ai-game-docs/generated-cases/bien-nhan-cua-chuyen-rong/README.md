# Biên nhận của chuyến rỗng

Case tiếng Việt cho hai người chơi, khoảng 12 phút. Quầy phụ trách cước nhận biên nhận giao ba bó sách, trong khi kho báo cả ba vẫn còn. Hai thám tử có thể chia nhau kiểm quầy tính cước, mái hiên nhận hàng và kho.

Case dùng tài nguyên pixel có sẵn của Hàng Đường. Có bốn chứng cứ chụp ảnh, một lượt đối chất V3 và một câu đố soi tài liệu tùy chọn.

## Kiểm định và nhập

Chạy từ thư mục gốc của repo.

```powershell
dotnet run --project tools/ValidateCase -- --new ai-game-docs/generated-cases/bien-nhan-cua-chuyen-rong/case.json
```

Trong admin, mở **Vụ án → Nhập JSON**, dán `case.json`, để tắt ghi đè và chọn **Nhập dưới dạng bản nháp**. Xác nhận ID `case-bien-nhan-cua-chuyen-rong`. JSON và các bước kiểm thử dưới đây có lời giải.

## Chơi thử với hai người

1. Chia nhau chụp bốn chứng cứ. So giờ niêm sách 14:35, xe đến ga 14:50, nộp giấy 15:02 và đếm lại sách 15:10. Kiểm tra cả ba mã S8, S9 và S10.
2. Hỏi Đàm Bách, lấy cả câu phủ nhận nộp biên nhận và câu về giờ xe đến. Thử đối chất bằng đơn xin cước trước, rồi đổi sang dòng nộp biên nhận lúc 15:02. Chỉ lần ghép đúng mới mở lời thừa nhận.
3. Mở hai liên biên nhận. Chiếu đèn xiên và đánh dấu ô **SỐ BÓ** để hiện số 0 bên dưới số 3. Trong một lượt riêng, bỏ qua câu đố để xác nhận chứng cứ ở ba cảnh vẫn đủ.
4. Ghép đơn xin cước với động cơ, dòng xe rỗng ở ga với thủ đoạn và dòng nộp biên nhận với cơ hội. Cả hai cùng xác nhận đề xuất Đàm Bách.
