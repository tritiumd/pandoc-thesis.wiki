# Lưu ý
- Do template còn đang chạy thử nên đề nghị sử dụng docker để dùng image ngocptblaplafla/pandoc-texlive-full và dùng file compile.sh để chạy
# Hướng dẫn sử dụng

Chỉ ghi những gì không có trong readme

## config.yaml

Đa phần đã được comment, mình chỉ ghi một số cái không rõ ràng

- documentclass: **KHÔNG ĐƯỢC SỬA**
- pagestyle: xem mục [Headers_and_footers - Overleaf](https://www.overleaf.com/learn/latex/Headers_and_footers#Using_the_fancyhdr_package)
- horizontal_line: viết latex cho đường kẻ dưới tên trường (tùy bìa mới có)
- header-includes: viết thêm latex vào phần trước body
- bibliography: list các file trích dẫn, đang để chỉ nhận bibtex
- link-citations: không sửa

## Trích dẫn
- Các trang có tool cite của các bài báo chọn `Export citation to BibTeX`
- Các trang không có theo hướng dẫn sau [Enter bibtex - Bibliography management with bibtex - Overleaf](https://www.overleaf.com/learn/latex/Bibliography_management_with_bibtex)
- Tập hợp và thêm vào các file bib và list các file này trong mục bibliography ở file config.yaml
- Trích dẫn như trong ví dụ ở file main.md