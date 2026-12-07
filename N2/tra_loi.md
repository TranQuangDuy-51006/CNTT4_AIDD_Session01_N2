Trước khi sửa:
> test
> node --test test/*.spec.js

ℹ tests 0
ℹ suites 0
ℹ pass 0
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 10.1845
Sau Khi sửa:
> test
> node --test test/*.test.js

✔ 09:00 ngày 07/12: chỉ T1 quá hạn (1.6327ms)
✔ 06:30 ngày 08/12: T1 và T2 quá hạn (0.1521ms)
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (1.6084ms)
✔ đánh dấu T2 đã xong, không đổi danh sách gốc (0.9346ms)
ℹ tests 4
ℹ suites 0
ℹ pass 4
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 99.4099