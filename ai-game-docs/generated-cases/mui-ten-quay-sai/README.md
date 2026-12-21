# Mũi tên quay sai

Case tiếng Việt cho hai người chơi, khoảng 12 phút. Nhóm khách đầu đến xem sách đóng tay đi nhầm sang quầy nhận đơn. Hai thám tử kiểm quầy trái, mái hiên đón khách và phòng thử bên phải.

Case dùng hình và âm thanh có sẵn trong repo. Có bốn chứng cứ chụp ảnh, một lượt đối chất V3 và một câu đố đối chiếu dấu tay tùy chọn.

## Kiểm định và nhập

Chạy lệnh từ thư mục gốc của repo.

```powershell
dotnet run --project tools/ValidateCase -- --new ai-game-docs/generated-cases/mui-ten-quay-sai/case.json
```

Trong admin, mở **Vụ án → Nhập JSON**, dán `case.json`, để tắt ghi đè và chọn **Nhập dưới dạng bản nháp**. Xác nhận ID `case-mui-ten-quay-sai`. Các bước dưới đây có lời giải.

## Chơi thử với hai người

1. Chụp bốn chứng cứ. So hướng trên sơ đồ 09:05 với vạch phấn và mũi tên, rồi kiểm dòng giao bảng đi lau lúc 09:12 và trả lại lúc 09:18.
2. Hỏi Cẩn. Thử ghép câu phủ nhận giữ bảng với phiếu thưởng, rồi đổi sang dòng giao bảng đi lau. Chỉ lần ghép thứ hai mở lời thừa nhận.
3. Làm hiện dấu tay trên nẹp và thử thẻ Khiết trước khi chọn thẻ Hạ. Đối chiếu phần thưởng với lời Hạ về lần dựng bảng. Trong lượt khác, bỏ qua câu đố và giải án bằng chứng cứ chính.
4. Ghép phiếu thưởng với động cơ, vết phấn và vết vít với thủ đoạn, dòng giao bảng với cơ hội. Cả hai xác nhận cùng một đề xuất buộc tội Nguyễn Cẩn.
