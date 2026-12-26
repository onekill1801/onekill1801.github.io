# onekill1801.github.io

Trang cá nhân của Trần Chung, build bằng [Jekyll](https://jekyllrb.com/) và host trên GitHub Pages:
<https://onekill1801.github.io>

## Cập nhật nội dung

| Muốn sửa | File |
|---|---|
| Tên, tagline, avatar, menu | `_config.yml` |
| Danh sách dự án | `_data/projects.yml` (`featured: true` → hiện ở trang chủ) |
| Trang giới thiệu | `gioi-thieu.md` |
| Bài viết mới | `_posts/YYYY-MM-DD-ten-bai.md` |

Mẫu bài viết:

```markdown
---
title: "Tiêu đề"
layout: post
---

Đoạn mở đầu (hiện ở trang chủ).


Nội dung chính...
```

## Chạy ở máy

```bash
bundle install
bundle exec jekyll serve
```
