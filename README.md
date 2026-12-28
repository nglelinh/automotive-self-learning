# Automotive Self-Learning

Kho khóa học tự học kỹ thuật ô tô song ngữ Việt – Anh xây dựng trên nền tảng **Jekyll + MathJax**, tuân theo cùng cấu trúc sư phạm **8 bước – bài tập 5 bậc** với các kho tự học khác trong tài khoản `nglelinh`.

Case study thực hành xuyên suốt khóa học là **Mazda CX-5 đời 2018 (động cơ Skyactiv-G, ~85.000 km)** với bộ **10 ảnh khoang động cơ & khung gầm thực tế** (gồm cả bản đã đánh dấu số thứ tự và bản gốc đối chiếu).

## Cấu trúc thư mục

```text
automotive-self-learning/
├── _config.yml                         # Cấu hình Jekyll, kramdown + MathJax, danh sách chương
├── Gemfile                             # github-pages & webrick
├── index.md                            # Trang chủ tiếng Việt (tổng quan & lộ trình 12 tuần)
├── en/index.md                         # Trang chủ tiếng Anh
├── _layouts/                           # default.html, lesson.html
├── _includes/                          # head, sidebar, footer, lang-switch, interactive-frame, reel
├── public/css/ & public/js/            # style.css, textbook.css, course.js (lightbox zoom ảnh)
├── contents/
│   ├── vi/chapter00..06/_posts/        # 11 bài giảng tiếng Việt (8 bước + 5 bậc bài tập)
│   └── en/chapter00..06/_posts/        # 11 bài giảng tiếng Anh đồng bộ song ngữ
├── labs/cx5-2018-gallery.md            # Thư viện nhanh 10 ảnh thực hành CX-5 (VI)
├── en/labs/cx5-2018-gallery.md         # Thư viện nhanh 10 ảnh thực hành CX-5 (EN)
├── assets/images/labs/cx5-2018/
│   ├── annotated/                      # 10 ảnh đã đánh dấu vòng tròn đỏ (fig01..fig10)
│   └── original/                       # 10 ảnh gốc đối chiếu (fig01..fig10)
├── automotive_lab/                     # Checklist tự bảo dưỡng, bảng OBD-II, CSV nhật ký xe
├── tools/
│   ├── check_latex.py                  # Kiểm tra quy tắc MathJax/kramdown trước khi push
│   └── verify_repo.py                  # Kiểm tra liên kết ảnh, frontmatter, cặp VI/EN
└── .github/workflows/pages.yml         # Tự động build & deploy GitHub Pages
```

## Chạy thử local (Jekyll port 4000)

```bash
cd /Users/nguyenlelinh/teaching/automotive-self-learning
bundle install
bundle exec jekyll serve --port 4000 --livereload
```

Mở trình duyệt tại `http://localhost:4000/automotive-self-learning/`.

## Kiểm tra trước khi commit/push

```bash
python3 tools/check_latex.py --root . --quiet
python3 tools/verify_repo.py
```

## Đưa lên GitHub (`nglelinh/automotive-self-learning`)

```bash
git init -b main
git add .
git commit -m "chore: scaffold bilingual automotive self-learning course with CX-5 photo labs"
gh repo create nglelinh/automotive-self-learning --public --source=. --remote=origin --push
```

Sau khi push, vào **Settings → Pages → Source: GitHub Actions** để bật triển khai tự động qua `.github/workflows/pages.yml`.
