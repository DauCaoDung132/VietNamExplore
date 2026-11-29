# Changelog

Ghi nhận các thay đổi đáng chú ý của VietNamExplore theo [Keep a Changelog](https://keepachangelog.com/vi/1.1.0/).

## [Unreleased]

### Changed
- Bổ sung minh chứng Git Tag, GitHub Release, GitHub Pages và giao diện About Us vào `docs/REPORT.md` (commit `1e27d7c`).
- Đồng bộ README, changelog và cách diễn đạt trong báo cáo với trạng thái phát hành thực tế.

## [v1.0.0] - 2026-11-29

### Added
- Website du lịch tĩnh gồm sáu trang: Trang chủ, Địa điểm, Ẩm thực, Văn hóa, Kinh nghiệm và Giới thiệu.
- Trình chiếu ảnh, bộ lọc vùng miền, nội dung văn hóa mở rộng, checklist du lịch và hộp thoại chi tiết thành viên.
- Trang `about.html` giới thiệu dự án, sáu vai trò thành viên và quy trình làm việc; hỗ trợ điều hướng chi tiết thành viên và mở trực tiếp bằng `#thanh-vien-N`.
- `assets/css/about.css` và giao diện responsive sử dụng quy ước giao diện chung.
- `tools/check_links.py`, báo cáo Markdown, tài liệu hướng dẫn và slide demo `docs/RELEASE_DEMO.html`.

### Fixed
- Khôi phục liên kết điều hướng Travel Tips trong `culture.html` bằng `git revert` (commit `8fa3911`).
- Cải thiện điều hướng bàn phím và quản lý focus trong hộp thoại thành viên.

### Release
- Tag `v1.0.0` trỏ tới commit `1b80a43`; GitHub Release được công bố ngày 29/11/2026.
- GitHub Pages triển khai từ `main` tại https://daucaodung132.github.io/VietNamExplore/.
- Kiểm tra liên kết cục bộ tại commit phát hành: PASS, 6/6 trang và 136 tham chiếu nội bộ.

[Unreleased]: https://github.com/DauCaoDung132/VietNamExplore/compare/v1.0.0...main
[v1.0.0]: https://github.com/DauCaoDung132/VietNamExplore/releases/tag/v1.0.0
