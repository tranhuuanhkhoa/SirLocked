# Kim lùi trước hồi chuông

Case tiếng Việt cho hai người chơi, khoảng 12 phút. Khi tổ trực nghiệm thu đồng hồ cho phòng đọc, kim chạy lùi. Hai thám tử có thể chia nhau kiểm quầy nghiệm thu, bàn bàn giao máy và phòng thử bộ máy.

Case dùng tài nguyên pixel có sẵn của Hàng Đường, với bốn chứng cứ chụp ảnh, một lượt đối chất V3 và một câu đố bánh răng tùy chọn.

## Kiểm định và nhập

Chạy lệnh sau từ thư mục gốc của repo.

```powershell
dotnet run --project tools/ValidateCase -- --new ai-game-docs/generated-cases/kim-lui-truoc-hoi-chuong/case.json
```

Trong admin, mở **Vụ án → Nhập JSON**, dán `case.json`, để tắt ghi đè và chọn **Nhập dưới dạng bản nháp**. Xác nhận ID `case-kim-lui-truoc-hoi-chuong`. JSON và các bước dưới đây có lời giải.

## Chơi thử với hai người

1. Chụp đủ bốn chứng cứ. Đối chiếu bản thử 15:30, giờ mượn và trả chìa 15:42–15:48, rồi so với lần nghiệm thu 15:50.
2. Hỏi Trần Nhân, ghi câu phủ nhận mượn chìa và câu chào giá. Thử ghép lời phủ nhận với phiếu chào bán, rồi đổi sang dòng ký mượn chìa. Chỉ cặp thứ hai mở lời thừa nhận.
3. Trong câu đố, đặt bánh 16 răng ở A và bánh 24 răng ở C để tái hiện kim chạy lùi. Lắp lại bánh 16 răng ở A và B, bánh 24 răng ở D, rồi quay để kim tiến đến 4 giờ và mở biên bản thử lại. Trong lượt khác, bỏ qua câu đố và kiểm rằng vẫn có thể kết án bằng ba chứng cứ chính.
4. Dùng phiếu chào bán cho động cơ, hai trục vừa siết lại cho thủ đoạn và dòng nhận chìa cho cơ hội. Cả hai xác nhận cùng một đề xuất buộc tội Trần Nhân.
