# Sức nặng dưới lớp lót

Case tiếng Việt cho hai người chơi, khoảng 12 phút. Thùng sách C8 đạt ở lần cân đầu nhưng vượt mức trước lúc lên xe. Hai thám tử kiểm quầy thay vải, bàn cân dưới mái hiên và góc đóng sách mẫu.

Case dùng hình và âm thanh có sẵn trong repo. Có bốn chứng cứ chụp ảnh, một lượt đối chất V3 và một câu đố cân lọ tùy chọn.

## Kiểm định và nhập

Chạy lệnh từ thư mục gốc của repo.

```powershell
dotnet run --project tools/ValidateCase -- --new ai-game-docs/generated-cases/suc-nang-duoi-lop-lot/case.json
```

Trong admin, mở **Vụ án → Nhập JSON**, dán `case.json`, để tắt ghi đè và chọn **Nhập dưới dạng bản nháp**. Xác nhận ID `case-suc-nang-duoi-lop-lot`. Các bước dưới đây có lời giải.

## Chơi thử với hai người

1. Chụp bốn chứng cứ. So bốn cân rưỡi lúc 15:05 với sáu cân lúc 15:22, rồi đối chiếu túi cát và lượt thay vải từ 15:12 đến 15:19.
2. Hỏi Vinh. Ghép câu phủ nhận giữ C8 với phiếu giữ chỗ trước rồi thử dòng ký nhận thùng. Chỉ lần ghép thứ hai mở lời thừa nhận.
3. Cân ba lọ với ba lọ và chừa một lọ ngoài. Khi lệch, cân tiếp hai lọ của nhóm nặng. Kiểm tra cả hai người thấy cùng kết quả. Nếu chỉ nhầm lọ, xác nhận bộ mẫu được đổi vị trí và trả lượt cân. Trong lượt khác, bỏ qua câu đố và giải án bằng chứng cứ chính.
4. Ghép phiếu giữ chỗ với động cơ, túi cát với thủ đoạn và dòng mượn thùng với cơ hội. Cả hai xác nhận cùng đề xuất buộc tội Đỗ Vinh.
