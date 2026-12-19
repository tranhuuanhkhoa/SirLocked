# Nửa tờ hẹn trên dây treo

Case tiếng Việt cho hai người chơi, khoảng 12 phút. Nhóm kể chuyện đến tập và phát hiện dòng 19:00 biến mất khỏi lịch treo. Hai thám tử kiểm quầy treo chương trình, bàn bàn giao khung và góc giữ bản lưu.

Case dùng tài nguyên pixel có sẵn của Hàng Đường. Có bốn chứng cứ chụp ảnh, một lượt đối chất V3 và một câu đố ghép giấy tùy chọn.

## Kiểm định và nhập

Chạy lệnh từ thư mục gốc của repo.

```powershell
dotnet run --project tools/ValidateCase -- --new ai-game-docs/generated-cases/nua-to-hen-tren-day-treo/case.json
```

Trong admin, mở **Vụ án → Nhập JSON**, dán `case.json`, để tắt ghi đè và chọn **Nhập dưới dạng bản nháp**. Xác nhận ID `case-nua-to-hen-tren-day-treo`. Các bước bên dưới có lời giải.

## Chơi thử với hai người

1. Chụp bốn chứng cứ. So bản lưu lúc 07:40 với dòng giao khung lúc 07:45 và lúc treo lại 07:52. Kiểm tra mẩu giấy có chữ Như khớp mép rách cạnh số 19:00.
2. Hỏi Quát và thử ghép lời phủ nhận với phiếu dự bị, rồi đổi sang dòng giao khung. Chỉ lần ghép thứ hai mở lời thừa nhận.
3. Xoay mảnh thứ hai, nhờ đồng đội đưa mảnh thứ tư, rồi ghép đủ năm mảnh để đọc lại lời hẹn. Trong một lượt khác, bỏ qua câu đố và giải án bằng chứng cứ chính.
4. Chọn phiếu dự bị cho động cơ, mép rách cho thủ đoạn và dòng giao khung cho cơ hội. Cả hai xác nhận cùng một đề xuất buộc tội Phạm Quát.
