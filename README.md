# onekill1801.github.io

Trang cá nhân của Trần Chung, build bằng [Jekyll](https://jekyllrb.com/) và host trên GitHub Pages:
<https://onekill1801.github.io>

## Cập nhật nội dung

| Muốn sửa | File |
|---|---|
| Nội dung trang chủ + CV (case study, kinh nghiệm, giải thưởng, email) | `_data/cv.yml` |
| Bố cục trang chủ / CV | `index.html`, `cv.html` |
| Danh sách dự án (/projects/) | `_data/projects.yml` |
| Menu, mô tả SEO | `_config.yml` |
| Giao diện | `assets/css/site.scss`, `_layouts/default.html` |
| Bài viết mới | `_posts/YYYY-MM-DD-ten-bai.md` |

Trang công khai: không ghi số điện thoại; tên sản phẩm nội bộ FPT IS được khái quát hoá.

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
