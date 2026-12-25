# Vạch sơn trên quả cân

Case tiếng Việt cho hai thám tử ở Hàng Đường. Một lô giấy làm vở đã qua cân ở quầy nhưng phép cân thử cho thấy mỗi gói thiếu 50 gam. Người chơi tìm hiểu chuyện xảy ra giữa lần thử cân đầu buổi và lúc phát hiện gói thiếu.

## Kiểm định và nhập bản nháp

Chạy từ thư mục gốc của repo.

```powershell
dotnet run --project tools/ValidateCase -- --new ai-game-docs/generated-cases/vach-son-tren-qua-can/case.json
```

Mở **Vụ án → Nhập JSON** trong admin, dán `case.json`, để tắt ghi đè và chọn **Nhập dưới dạng bản nháp**. Xác nhận ID `case-vach-son-tren-qua-can`. Các bước sau có lời giải.

## Chơi thử với hai người

1. Chụp bốn chứng cứ ở ba cảnh. So phiếu thử lúc 09:05 với quả cân đang dùng. So các mốc mượn lúc 09:12 và trả lúc 09:16 với lần phát hiện gói thiếu lúc 09:19.
2. Đối chất Hiếu bằng lời phủ nhận mượn quả số 500. Thử chọn phiếu trả tiền rồi đổi sang sổ mượn quả số 500. Sổ mở lời thừa nhận, còn phiếu trả tiền chỉ giải thích động cơ.
3. Ghép liên lưu năm mảnh. Xoay hai mảnh số 2 và 5 rồi nhờ đồng đội chuyển mảnh số 4. Trong một lượt chơi khác, bỏ qua liên lưu và kiểm tra có thể giải án bằng chứng cứ chính.
4. Dùng phiếu lô 12 cho động cơ nhận đủ tiền, quả cân nhẹ cho thủ đoạn tráo quả và sổ mượn cho cơ hội. Cả hai xác nhận buộc tội Phạm Hiếu.
