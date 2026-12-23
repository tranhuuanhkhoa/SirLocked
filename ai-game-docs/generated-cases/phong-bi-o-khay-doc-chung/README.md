# Phong bì ở khay đọc chung

Case tiếng Việt cho hai người chơi, khoảng 12 phút. Lá thư D12 còn nguyên niêm nhưng nằm sai khay trước cuộc họp. Hai thám tử kiểm quầy phân thư, bàn ghi lượt chuyển và góc giữ liên lưu.

Case dùng hình và âm thanh có sẵn trong repo. Có bốn chứng cứ chụp ảnh, một lượt đối chất V3 và một câu đố soi tài liệu tùy chọn.

## Kiểm định và nhập

Chạy lệnh từ thư mục gốc của repo.

```powershell
dotnet run --project tools/ValidateCase -- --new ai-game-docs/generated-cases/phong-bi-o-khay-doc-chung/case.json
```

Trong admin, mở **Vụ án → Nhập JSON**, dán `case.json`, để tắt ghi đè và chọn **Nhập dưới dạng bản nháp**. Xác nhận ID `case-phong-bi-o-khay-doc-chung`. Các bước dưới đây có lời giải.

## Chơi thử với hai người

1. Chụp bốn chứng cứ. So liên lưu lúc 16:10 với lượt giao D12 lúc 16:18 và lúc khay về 16:24. Kiểm tra phong bì vẫn nguyên niêm.
2. Hỏi Vũ. Ghép câu phủ nhận cầm liên chuyển với đề nghị đọc thư, rồi đổi sang dòng giao thư và phiếu. Chỉ lần ghép thứ hai mở lời thừa nhận.
3. Trên khay soi, đánh dấu **ĐƯỜNG CHUYỂN** bằng đèn xiên và **XÁC NHẬN** bằng đèn tím. Thử đổi hai nguồn sáng để kiểm tra lần đánh dấu sai. Trong lượt khác, bỏ qua câu đố và giải án bằng chứng cứ chính.
4. Ghép đề nghị đọc thư với động cơ, phiếu ở khay đọc chung với thủ đoạn và dòng giao D12 với cơ hội. Cả hai xác nhận cùng đề xuất buộc tội Hà Vũ.
