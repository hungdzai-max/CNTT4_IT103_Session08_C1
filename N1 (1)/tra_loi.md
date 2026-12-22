# Trả lời bài N1

## Bảng đo ở chế độ thiết bị 390 px

| Đo | Trước khi sửa | Sau khi sửa |
|---|---:|---:|
| Bề rộng `main` | 960 px | 351 px |
| Bề rộng khung đặt lịch tính đến viền | 1.012 px | 351 px |
| Mép phải khung đặt lịch so với mép màn hình 390 px | 1.012 px (vượt 622 px) | 370,5 px (còn cách mép phải 19,5 px) |
| Có phải kéo ngang mới đọc hết trang | Có | Không |
| `font-size` của `h1` ở cỡ Trung bình / cỡ Lớn | 30 px / 30 px | 30 px / 37,5 px* |

*Ở cỡ Lớn, giả sử cỡ chữ gốc của trình duyệt là 20 px.*

## Câu hỏi

**1. Vì sao khung đặt lịch rộng 100% mà vẫn tràn?**

Vì mặc định `box-sizing: content-box`, `width: 100%` chỉ tính phần nội dung. Khung còn có padding hai bên là 48 px và viền hai bên là 4 px nên tổng chiều rộng thành 1.012 px, lớn hơn phần tử cha.

**2. Vì sao đệm, viền giữ `px` vẫn ổn khi chữ lớn theo cài đặt?**

Vì cỡ chữ dùng `rem` nên chữ có thể thay đổi theo cài đặt của trình duyệt. Padding và viền dùng `px` vẫn giữ khoảng cách cố định, còn `box-sizing: border-box` giúp chúng không làm phần tử rộng thêm.