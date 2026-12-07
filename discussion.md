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

# Terminal log
silaspham@Silass-Pro-14 html-practices-7 % git init
Initialized empty Git repository in /Users/silaspham/CodeGym/html-practices-7/.git/
silaspham@Silass-Pro-14 html-practices-7 % git remote add origin https://github.com/hieupdm-cyber/html-practices-7.git
silaspham@Silass-Pro-14 html-practices-7 % git add README.md
silaspham@Silass-Pro-14 html-practices-7 % git commit -m "init: README.md"
[main (root-commit) 6067dd0] init: README.md
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 README.md
silaspham@Silass-Pro-14 html-practices-7 % git add index.html
silaspham@Silass-Pro-14 html-practices-7 % git commit -m "init: legacy code"
[main d8c22da] init: legacy code
 1 file changed, 26 insertions(+)
 create mode 100644 index.html
silaspham@Silass-Pro-14 html-practices-7 % git switch -c feature/menu
Switched to a new branch 'feature/menu'
silaspham@Silass-Pro-14 html-practices-7 % git switch main
M       index.html
Switched to branch 'main'
silaspham@Silass-Pro-14 html-practices-7 % git switch feature/menu
M       index.html
Switched to branch 'feature/menu'
silaspham@Silass-Pro-14 html-practices-7 % git add index.html
silaspham@Silass-Pro-14 html-practices-7 % git commit -m "refactor: update menu using ul/li"
[feature/menu 98122a9] refactor: update menu using ul/li
 1 file changed, 6 insertions(+), 4 deletions(-)
silaspham@Silass-Pro-14 html-practices-7 % git switch main
Switched to branch 'main'
silaspham@Silass-Pro-14 html-practices-7 % git merge --no-ff feature/menu -m "merge feature/menu to main"
Merge made by the 'ort' strategy.
 index.html | 10 ++++++----
 1 file changed, 6 insertions(+), 4 deletions(-)
silaspham@Silass-Pro-14 html-practices-7 % git log --oneline --graph --all
*   617b3ff (HEAD -> main) merge feature/menu to main
|\  
| * 98122a9 (feature/menu) refactor: update menu using ul/li
|/  
* d8c22da init: legacy code
* 6067dd0 init: README.md
silaspham@Silass-Pro-14 html-practices-7 % git add discussion.md ai_prompt_log.md
silaspham@Silass-Pro-14 html-practices-7 % git commit -m "add: discussion.md & ai_prompt_log.md"
[main 41f2110] add: discussion.md & ai_prompt_log.md
 2 files changed, 14 insertions(+)
 create mode 100644 ai_prompt_log.md
 create mode 100644 discussion.md
silaspham@Silass-Pro-14 html-practices-7 % git push origin main
Enumerating objects: 13, done.
Counting objects: 100% (13/13), done.
Delta compression using up to 12 threads
Compressing objects: 100% (11/11), done.
Writing objects: 100% (13/13), 2.01 KiB | 2.01 MiB/s, done.
Total 13 (delta 2), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (2/2), done.
To https://github.com/hieupdm-cyber/html-practices-7.git
 * [new branch]      main -> main

 