# log --oneline --graph --all
*   617b3ff (HEAD -> main) merge feature/menu to main
|\  
| * 98122a9 (feature/menu) refactor: update menu using ul/li
|/  
* d8c22da init: legacy code
* 6067dd0 init: README.md

# Discussion
1. Tại sao phải commit code cũ vào main trước khi tạo nhánh feature?
Để tạo một phiên bản gốc (baseline) cho dự án, giúp các nhánh feature có cùng điểm xuất phát, dễ dàng so sánh thay đổi, kiểm thử và merge code.

2. Sự khác biệt giữa <ol> và <ul> là gì?
<ol> là danh sách có thứ tự, còn <ul> là danh sách không có thứ tự. Ví dụ sử dụng <ol> cho menu điều hướng: Giỏ hàng → Giao hàng → Thanh toán → Xác nhận đơn hàng.

3. Lệnh git checkout main thực hiện điều gì với các file trên ổ cứng?
Git chuyển HEAD sang nhánh main và cập nhật các file được Git theo dõi trong Working Directory theo trạng thái của nhánh main. Những thay đổi chưa commit có thể được giữ lại hoặc khiến Git từ chối chuyển nhánh nếu có nguy cơ bị ghi đè.