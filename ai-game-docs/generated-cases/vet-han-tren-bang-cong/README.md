# Vết hằn trên bảng công

Case tiếng Việt cho hai người chơi, khoảng 12 phút. Phong bì của một thợ gấp sách thiếu hai hào. Hai thám tử kiểm tra quầy phát tiền công, bàn trực cửa và góc gấp sách trước khi xưởng khóa sổ.

Case dùng tài nguyên pixel có sẵn của Hàng Đường. Có bốn chứng cứ chụp ảnh, một lượt đối chất V3 và một câu đố soi tài liệu tùy chọn.

## Kiểm định và nhập

Chạy lệnh từ thư mục gốc của repo.

```powershell
dotnet run --project tools/ValidateCase -- --new ai-game-docs/generated-cases/vet-han-tren-bang-cong/case.json
```

Trong admin, mở **Vụ án → Nhập JSON**, dán `case.json`, để tắt ghi đè và chọn **Nhập dưới dạng bản nháp**. Xác nhận ID `case-vet-han-tren-bang-cong`. JSON và các bước sau có lời giải.

## Chơi thử với hai người

1. Chụp bốn chứng cứ. Đối chiếu tám giờ trên liên cửa lúc 17:04, dòng giao lúc 17:10 và phong bì sáu hào lúc 17:18.
2. Hỏi Võ Luân. Thử ghép câu phủ nhận giữ liên chi với biên nhận tạm ứng, rồi chuyển sang dòng giao liên có chữ ký. Chỉ lần ghép thứ hai mở lời thừa nhận.
3. Mở khay soi giấy. Thử đánh dấu ô **GIỜ LÀM** dưới đèn sai, rồi dùng đèn xiên để thấy số 8 bên dưới số 6. Chơi một lượt khác bỏ qua câu đố để kiểm đường đi chính.
4. Ghép biên nhận tạm ứng với động cơ, ô giờ có vết hằn với thủ đoạn và dòng giao liên chi với cơ hội. Cả hai xác nhận cùng một đề xuất buộc tội Võ Luân.
