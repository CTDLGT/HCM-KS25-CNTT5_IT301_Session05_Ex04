# Bài 4 · Lịch trực tài xế GrabBike

Bản tham khảo có hỗ trợ AI dành cho việc ôn tập. Đề yêu cầu bài nộp ở mức AI-0.

## 1. Sơ đồ tham chiếu của lịch cũ

```text
board[0] ─┐
board[1] ─┼─> []
board[2] ─┘
```

`[[]] * 3` tạo ba ô ở list ngoài và cả ba cùng trỏ vào một list con. Chạy thử cho `board[0] is board[1]` bằng `True`. Khi xếp An vào một ngày, cả ba ô cùng nhìn thấy An và phép đếm cho ra ba ca.

## 2. Tạo mỗi ngày một list riêng

`[[] for _ in range(days)]` tạo một list con mới ở mỗi lượt. Với ba ngày, `board[0] is board[1]` trả `False`. Chạy ví dụ xếp An vào ngày 0 và Bình vào ngày 1 cho lịch `[['An'], ['Bình'], []]` và An có đúng một ca.

## 3. Chạy tay cách xóa cũ

| Lượt | Chỉ số | Đang xét | List sau lượt |
|---|---:|---|---|
| 1 | 0 | An | An, Bình, Chi, Dũng, Em |
| 2 | 1 | Bình | An, Chi, Dũng, Em |
| 3 | 2 | Dũng | An, Chi, Dũng, Em |
| 4 | 3 | Em | An, Chi, Dũng, Em |

Khi xóa Bình, Chi dồn vào ô 1 vừa xét. Vòng lặp tiếp tục từ ô 2 và bỏ sót Chi.

## 4. Danh sách trùng tên

Với `['An', 'An', 'Bình', 'An']` và vắng An, mã cũ xóa An đầu tiên rồi xét Bình ở ô 1. Khi xét An cuối cùng, `remove('An')` xóa An đầu tiên còn lại. Kết quả thực tế của mã cũ là `['Bình', 'An']`.

## 5. Lọc và sửa đúng list ban đầu

Chuyển danh sách vắng thành `set`, duyệt tài xế theo thứ tự gốc và giữ người có mặt. Gán kết quả qua `drivers[:]` để sửa chính list được màn hình điều phối dùng chung. Trong cả bốn ca bên dưới, `alias is drivers` giữ giá trị `True` trước và sau khi gọi. Hàm trả về `None`.

Với `n` tài xế đang trực và `m` tên báo vắng, thời gian trung bình là O(n + m), bộ nhớ tạm tối đa O(n + m). Tạo lịch `days` ngày mất O(days) thời gian và bộ nhớ.

## 6. Kiểm thử

| Tài xế đang trực | Danh sách vắng | Mong đợi | Chạy thực tế |
|---|---|---|---|
| An, Bình, Chi, Dũng, Em | Bình, Chi | An, Dũng, Em | An, Dũng, Em |
| An, An, Bình, An | An | Bình | Bình |
| An, Bình | Rỗng | An, Bình | An, Bình |
| An, Bình | An, Bình | Rỗng | Rỗng |

- `python -B lich_truc.py` in lịch ba ngày, một ca của An và danh sách còn trực `['An', 'Dũng', 'Em']`.
- `python -B -m pytest -q -p no:cacheprovider` đạt 4/4 test của giảng viên.
