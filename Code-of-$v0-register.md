http://courses.missouristate.edu/kenvollmar/mars/help/syscallhelp.html

| Mã $v0 | Thao tác | Yêu cầu | Kết quả |
| --- | --- |--- |--- |
| 1 | xuất số nguyên | $a0 chứa giá trị cần in |    |
| 2 | xuất số thực | $f12 chứa giá trị cần in |    |
| 3 | xuất số thực độ chính xác kép | $a0 chứa giá trị cần in |    |
| 4 | xuất chuỗi kí tự | $a0 chứa địa chỉ bắt đầu của chuỗi.<br>Chuỗi kết thúc khi gặp kí tự mã NULL. |    |
| 5 | nhập số nguyên |  | giá trị nhập vào nằm trong thanh ghi $v0 sau khi gọi syscall |
| 6 | nhập số thực |  | giá trị nhập vào nằm trong thanh ghi $f0 say khi gọi syscall |
| 10 | kết thúc chương trình |  |  |