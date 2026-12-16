# Tên mất ở mép bìa

Case tiếng Việt cho hai người chơi, khoảng 12 phút. Bìa tập truyện mất một dòng tên sau khi xén. Hai thám tử kiểm quầy xem bìa, bàn giao bản duyệt và góc giữ bản thử trước khi xưởng đóng cả lô.

Case dùng tài nguyên pixel có sẵn của Hàng Đường. Có bốn chứng cứ chụp ảnh, một lượt đối chất V3 và một câu đố ghép giấy tùy chọn.

## Kiểm định và nhập

Chạy lệnh sau từ thư mục gốc của repo.

```powershell
dotnet run --project tools/ValidateCase -- --new ai-game-docs/generated-cases/ten-mat-o-mep-bia/case.json
```

Trong admin, mở **Vụ án → Nhập JSON**, dán `case.json`, để tắt ghi đè và chọn **Nhập dưới dạng bản nháp**. Xác nhận ID `case-ten-mat-o-mep-bia`. JSON và các bước dưới đây có lời giải.

## Chơi thử với hai người

1. Chụp bốn chứng cứ. So bản duyệt lúc 10:05 với dòng mượn và trả lúc 10:12–10:20. Đối chiếu vạch xanh, vạch chì và tên trên dải giấy vừa xén bỏ.
2. Hỏi Mai Nghi. Ghép câu phủ nhận mượn bản với đơn đứng tên riêng, rồi thử lại với dòng ký mượn. Chỉ lần ghép thứ hai mở lời thừa nhận.
3. Ghép năm mảnh bản thử. Thử đặt mảnh thứ ba khi còn ngược, xoay lại và nhờ đồng đội gửi mảnh thứ năm. Kiểm tra hai tên xuất hiện dưới hình. Trong lượt riêng, bỏ qua câu đố để kiểm đường đi chính.
4. Ghép đơn đứng tên riêng với động cơ, vạch xén với thủ đoạn và dòng ký mượn với cơ hội. Cả hai xác nhận cùng một đề xuất buộc tội Mai Nghi.
