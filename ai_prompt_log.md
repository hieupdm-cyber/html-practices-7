# Fast-forward merge trong Git là gì? Khi nào Git thực hiện fast-forward merge và tại sao không cần tạo merge commit?

## Response
Fast-forward merge xảy ra khi commit hiện tại của nhánh đích là tổ tiên của commit đầu nhánh cần merge. Git chỉ di chuyển con trỏ nhánh đích tới commit đầu nhánh được merge mà không tạo merge commit mới (theo hành vi fast-forward mặc định).
Trước khi merge
A --- B --- C --- D (feature/nav-menu)
      ^
      main
Thực hiện merge
git checkout main
git merge feature/nav-menu
Sau khi merge
A --- B --- C --- D (main, feature/nav-menu)
Nếu hai nhánh đã phân kỳ, Git không thể fast-forward và có thể thực hiện three-way merge. Nếu muốn tạo merge commit ngay cả khi có thể fast-forward, sử dụng git merge --no-ff feature/nav-menu trong trường hợp có commit mới cần merge.
