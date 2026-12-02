# Bài làm DevOps – ShopLite

Họ tên:
Mã sinh viên:
Lớp:
Repository:

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [ ] 4.1.1 Git  - [ ] 4.1.2 Nginx  - [ ] 4.1.3 PostgreSQL
- [ ] 4.2.1 Dockerfile  - [ ] 4.2.2 docker-compose  - [ ] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 |  |  |  |  |
| 2 |  |  |  |  |

### Pipeline phát hành (release.yml): lỗi đã sửa

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 |  |  |  |


git clone shoplite.bundle shoplite
cd shoplite
git branch...
git remote set-url origin ....
git push origin main


git checkout main
git merge --no-ff feature/bao-cao

git add CHANGELOG.md
git commit --no-edit

git log --oneline --grep="...."
git revert --no-edit <code>

git rm --cached .env
git add .gitignore

git commit -m "........."

git tag -a v1.0.0 -m "...."

git push origin main

git push origin v1.0.0