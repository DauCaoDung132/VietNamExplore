# Project Report — VietNamExplore (W07: Version Control with Git & GitHub)

## 1. Project Overview

### Project Description
**VietNamExplore** is a static travel website showcasing destinations, cuisine, cultural heritage, and travel tips across the three regions of Vietnam (North, Central, and South). The project was developed by a 6-member student team to practice version control and collaborative workflows using **Git & GitHub**.

The website consists of **06 interconnected HTML pages** built with semantic HTML5, CSS3, and vanilla JavaScript:
- `index.html` — **Home**: Features a 3-region watercolor hero slideshow, project introduction, and three highlighted content categories linking to all subpages.
- `destinations.html` — **Destinations**: Showcases notable travel spots across Vietnam with a JavaScript region filter (North – Central – South).
- `food.html` — **Cuisine**: Introduces signature regional dishes and local dining guides with an interactive region filter.
- `culture.html` — **Culture**: Highlights traditional festivals, clothing, and customs with expandable content sections.
- `tips.html` — **Travel Tips**: Provides practical advice on packing, budget, transportation, FAQs, and an interactive checklist.
- `about.html` — **About Us**: Introduces the 6 team members, project goals, and technologies used.

### Team Members
| No. | Full Name & Student ID | GitHub Account | Assigned Page & Responsibilities |
| :-: | :--- | :--- | :--- |
| 1 | `Nguyễn Nhật Thùy Khanh - 25127373` | `Yuru2812` (`Yu`) | Home page (`index.html`), shared layout & styles (`style.css`, `DESIGN_GUIDE.md`), Project Overview |
| 2 | `Đậu Cao Dũng - 25127301` | `DauCaoDung132` | Destinations page (`destinations.html`), initial repository setup, Branch & Merge Conflict tasks (Task 2, Task 4) |
| 3 | `Nguyễn Diệp Vĩnh Khang - 25127366` | `KhangNguyendotcpp` (`Khangnguyendotcpp`) | Cuisine page (`food.html`), Pull Request reviews & Merge Conflict resolution (Task 3, Task 4) |
| 4 | `Nguyễn Phi Bảo Bình - 25127020` | `npbbinh2511-arch` (`NGUYEN PHI BAO BINH`) | Culture page (`culture.html`), faulty navigation commit scenario (Task 5) |
| 5 | `Trương Cẩm Tú Nga - 25127427` | `tunnnga2605-png` | Travel Tips page (`tips.html`), `git revert` recovery & cross-page link testing (Task 5) |
| 6 | `Nguyễn Minh Huy - 25127062` | `nmhuy1211` (`Minh Huy`) | About Us page (`about.html`), `v1.0.0` release tag & GitHub Pages deployment (Task 6) |

### Project Links
- **GitHub Repository**: [https://github.com/DauCaoDung132/VietNamExplore](https://github.com/DauCaoDung132/VietNamExplore)
- **GitHub Pages** — Deployment pending. The [planned site URL](https://daucaodung132.github.io/VietNamExplore/) is listed for release verification.

![VietNamExplore Home Page](images/home-page.jpg)

---

## 2. Team Contributions

| Member | Assigned Tasks | Contributions | Evidence |
| :--- | :--- | :--- | :--- |
| **Nguyễn Nhật Thùy Khanh**<br>(`Yuru2812` / `Yu`) | Task 1, Task 2, Task 3, Task 7 | Built the shared base stylesheet `assets/css/style.css` and layout documentation `docs/DESIGN_GUIDE.md`; created 3 watercolor banner illustrations and implemented the Home page (`index.html`, `assets/css/home.css`, `assets/js/home.js`) with an animated 3-slide carousel and responsive layout; initialized `docs/REPORT.md` and authored the Project Overview section. | Branch: [`feature/home`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/home)<br>Commits: [`a2aeed3`](https://github.com/DauCaoDung132/VietNamExplore/commit/a2aeed33611537636908d3b9c328fb80d8834a91), [`1e338e4`](https://github.com/DauCaoDung132/VietNamExplore/commit/1e338e4c871ce925bad995d579e2666fc870c6e7), [`d340845`](https://github.com/DauCaoDung132/VietNamExplore/commit/d340845c3e1031a780f3146f8be5493511e69334), [`aecfae2`](https://github.com/DauCaoDung132/VietNamExplore/commit/aecfae29b7880ac53465b170d94534f42c16c596), [`7de83e3`](https://github.com/DauCaoDung132/VietNamExplore/commit/7de83e3e897bd3d9d61caa8ac3886d6a351134ae)<br>PRs: [PR #2](https://github.com/DauCaoDung132/VietNamExplore/pull/2), [PR #3](https://github.com/DauCaoDung132/VietNamExplore/pull/3) |
| **Đậu Cao Dũng**<br>(`DauCaoDung132`) | Task 1, Task 2, Task 3, Task 4, Task 7 | Initialized the repository and built the Destinations page, including its responsive layout, slideshow, regional filtering, search and location details. | Branches — [`feature/destinations-html`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/destinations-html), [`feature/destinations-css`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/destinations-css), [`feature/destinations-js`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/destinations-js)<br>Commits — [`56081cb`](https://github.com/DauCaoDung132/VietNamExplore/commit/56081cb7b242affd4e6a27952d9838f08aa24d4a), [`8d3b949`](https://github.com/DauCaoDung132/VietNamExplore/commit/8d3b94987d96a1ab70a7ed4dc288a6aad20f928c), [`cb345a3`](https://github.com/DauCaoDung132/VietNamExplore/commit/cb345a3cc68ad61b111f41ff00ee4739ed49afe9)<br>PRs — [PR #9](https://github.com/DauCaoDung132/VietNamExplore/pull/9), [PR #10](https://github.com/DauCaoDung132/VietNamExplore/pull/10), [PR #11](https://github.com/DauCaoDung132/VietNamExplore/pull/11) |
| **Nguyễn Diệp Vĩnh Khang**<br>(`KhangNguyendotcpp`) | Task 1, Task 2, Task 3, Task 4, Task 7 | Built and tested the Cuisine page, reviewed the Home slideshow and resolved the report conflict on PR #3. | Branch — [`feature/food`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/food)<br>Commits — [`0dec74f`](https://github.com/DauCaoDung132/VietNamExplore/commit/0dec74f4350361953ba46d4710a4e68ccaf6fb42), [`0fcc56a`](https://github.com/DauCaoDung132/VietNamExplore/commit/0fcc56a7398ed4eec35b7528f4be79e5167fce0e), [`521d862`](https://github.com/DauCaoDung132/VietNamExplore/commit/521d862578287fbd16b7d42af77e028d574078e5)<br>Evidence — [PR #8](https://github.com/DauCaoDung132/VietNamExplore/pull/8), [slideshow retest](https://github.com/DauCaoDung132/VietNamExplore/pull/3#pullrequestreview-6083871232), [conflict evidence](#task-4-resolving-a-merge-conflict) |
| **Nguyễn Phi Bảo Bình**<br>(`npbbinh2511-arch` / `NGUYEN PHI BAO BINH`) | Task 1, Task 2, Task 3, Task 5, Task 7 | Developed the Culture page (`culture.html`, `assets/css/culture.css`, `assets/js/culture.js`, 3 watercolor illustrations in `assets/images/culture/`) covering festivals, traditional attire, and customs with interactive toggles; merged Khang's [PR #8](https://github.com/DauCaoDung132/VietNamExplore/pull/8) (`feature/food` → `main`); created the deliberate broken navigation link for the revert exercise | Branch: [`feature/culture`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/culture)<br>Commits: [`cd068c3`](https://github.com/DauCaoDung132/VietNamExplore/commit/cd068c338c80c728d13930938eb0bfde4762d6ff), [`0e7f3d3`](https://github.com/DauCaoDung132/VietNamExplore/commit/0e7f3d35314069105d5bbd40786742f41031a5fa), [`9e43f28`](https://github.com/DauCaoDung132/VietNamExplore/commit/9e43f287ba54dd76cb56bda31043d4720319efcf), [`b785236`](https://github.com/DauCaoDung132/VietNamExplore/commit/b7852364e34e891033cb8e41e4bb1eb47fc0fac8), [`4870437`](https://github.com/DauCaoDung132/VietNamExplore/commit/4870437167e8203e6dca54333a023dbc25466b1c), [`2bcc791`](https://github.com/DauCaoDung132/VietNamExplore/commit/2bcc791ac1858584e0f1a3ccf2cfda4102540e3c), [`d5b8265`](https://github.com/DauCaoDung132/VietNamExplore/commit/d5b82659f53006a7493a0302e40de2e502493b09)<br>PRs: [PR #4](https://github.com/DauCaoDung132/VietNamExplore/pull/4), merged [PR #8](https://github.com/DauCaoDung132/VietNamExplore/pull/8) ([`64504c5`](https://github.com/DauCaoDung132/VietNamExplore/commit/64504c590447c35781cbbff25d5a3dbd98e023fa))<br>Task 5 — [`2bcc791`](https://github.com/DauCaoDung132/VietNamExplore/commit/2bcc791ac1858584e0f1a3ccf2cfda4102540e3c) |
| **Trương Cẩm Tú Nga** (`tunnnga2605-png`, 25127427) | Tasks 1, Task 2, Task 3, Task 5, Task 7 | Xây dựng trang Kinh nghiệm du lịch (`tips.html`, `assets/css/tips.css`, `assets/js/tips.js`, 4 ảnh minh họa trong `assets/images/tips/`); review code PR #4; thực hiện `git revert` khôi phục liên kết lỗi cho Task 5; kiểm thử chức năng và liên kết. | Branch [`feature/tips`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/tips); PR [#5](https://github.com/DauCaoDung132/VietNamExplore/pull/5) (commits `bb92a39`, `c1981c6`, `b3a583a`); review PR [#4](https://github.com/DauCaoDung132/VietNamExplore/pull/4); revert commit [`8fa3911`](https://github.com/DauCaoDung132/VietNamExplore/commit/8fa3911). |
| **Nguyễn Minh Huy**<br>(`nmhuy1211`) | Task 1, Task 2, Task 3, Task 6, Task 7 | Built the About page, prepared the release documentation and link checker, and reviewed the Destinations PRs. | Branch — [`feature/introduction`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/introduction)<br>Commits — [`cb39ba9`](https://github.com/DauCaoDung132/VietNamExplore/commit/cb39ba992880be9c8cdfa2da8b58ed28ae70af3c), [`e5d2610`](https://github.com/DauCaoDung132/VietNamExplore/commit/e5d2610), [`80d0120`](https://github.com/DauCaoDung132/VietNamExplore/commit/80d012051702b765fa537d21f2322a26f7828220)<br>Evidence — [PR #6](https://github.com/DauCaoDung132/VietNamExplore/pull/6), [Destinations review](https://github.com/DauCaoDung132/VietNamExplore/pull/11#pullrequestreview-6088776777) |

---

## 3. Implementation and Evidence

### Task 1. Setting Up the Repository and Managing Commits
- **Work completed**:
  - Created the `VietNamExplore` GitHub repository and initialized the project structure (`assets/css/`, `assets/js/`, `assets/images/`, `docs/images/`), core documentation files (`README.md`, `.gitignore`, `CHANGELOG.md`), and initial HTML files.
  - Established shared UI conventions in `assets/css/style.css` and `docs/DESIGN_GUIDE.md` so all team members could build consistent pages.
  - Configured individual Git identities (`git config user.name`, `git config user.email`) and tracked changes with `git status`, `git add`, `git commit`, `git log`, `git diff`, `git show`, and `git push`.
- **Thành viên 4 — Nguyễn Phi Bảo Bình (`npbbinh2511-arch`):** Thực hiện các meaningful commits xây dựng trang Văn hóa (`culture.html` — `cd068c3`, `assets/css/culture.css` — `0e7f3d3`, `assets/js/culture.js` — `9e43f28`, bổ sung ảnh minh họa — `b785236`, `4870437`, và tinh chỉnh giao diện — `d5b8265`).
- **Thành viên 5 — Trương Cẩm Tú Nga (`tunnnga2605-png`):** Đã cấu hình Git identity cá nhân, clone repository và thực hiện các meaningful commits xây dựng trang `tips.html` (`bb92a39`), `assets/css/tips.css` (`c1981c6`), `assets/js/tips.js` (`b3a583a`) cùng các commit bổ sung ảnh minh họa theo góp ý review.
- **Evidence**:
  - Core repository files: [`README.md`](../README.md), [`.gitignore`](../.gitignore), [`CHANGELOG.md`](../CHANGELOG.md), [`docs/DESIGN_GUIDE.md`](DESIGN_GUIDE.md).
  - Full repository commit log: [Commit History — VietNamExplore](https://github.com/DauCaoDung132/VietNamExplore/commits/main).
  - Terminal output showing commit history (`git log --oneline -n 6`):
    ![Git Commit Log Output](images/task1-git-log.png)
  - Lịch sử commit trên nhánh `feature/culture` của Thành viên 4:
    ![Danh sách commit trên nhánh feature/culture của Thành viên 4](images/member4-commits.jpg)
- **Result**:
  - The repository is cleanly structured and ignores unnecessary OS/editor files via `.gitignore`. The Team Contributions table links the implementation evidence for all six members.

---

### Task 2. Working with Branches
*(Responsible member: **Member 2 — Đậu Cao Dũng**)*

The team used feature branches for each page and submitted changes through pull requests. The Destinations work used three branches for HTML, CSS and JavaScript.

| Work | Feature branch |
| :--- | :--- |
| Home | [`feature/home`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/home) |
| Destinations | [`feature/destinations-html`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/destinations-html), [`feature/destinations-css`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/destinations-css), [`feature/destinations-js`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/destinations-js) |
| Cuisine | [`feature/food`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/food) |
| Culture | [`feature/culture`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/culture) |
| Travel Tips | [`feature/tips`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/tips) |
| About | [`feature/introduction`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/introduction) |

Nga developed and committed the Travel Tips page on `feature/tips`.

![Travel Tips branch and commit history](images/member5-git-log.png)

---

### Task 3. Collaborating with Pull Requests
*(Responsible member: **Member 3 — Nguyễn Diệp Vĩnh Khang**)*

- **Page PRs.** Every member opened a PR from their feature branch. [Home #3](https://github.com/DauCaoDung132/VietNamExplore/pull/3), [Destinations #9](https://github.com/DauCaoDung132/VietNamExplore/pull/9), [Cuisine #8](https://github.com/DauCaoDung132/VietNamExplore/pull/8), [Culture #4](https://github.com/DauCaoDung132/VietNamExplore/pull/4), [Travel Tips #5](https://github.com/DauCaoDung132/VietNamExplore/pull/5), [About #6](https://github.com/DauCaoDung132/VietNamExplore/pull/6).
- **Cuisine PR.** [PR #8](https://github.com/DauCaoDung132/VietNamExplore/pull/8) replaced closed [PR #1](https://github.com/DauCaoDung132/VietNamExplore/pull/1) and merged `feature/food` into `main` at [`64504c5`](https://github.com/DauCaoDung132/VietNamExplore/commit/64504c590447c35781cbbff25d5a3dbd98e023fa). The three original implementation commits cover [HTML and content](https://github.com/DauCaoDung132/VietNamExplore/commit/0dec74f4350361953ba46d4710a4e68ccaf6fb42), [responsive CSS](https://github.com/DauCaoDung132/VietNamExplore/commit/0fcc56a7398ed4eec35b7528f4be79e5167fce0e), and the [JavaScript region filter](https://github.com/DauCaoDung132/VietNamExplore/commit/521d862578287fbd16b7d42af77e028d574078e5).
- **Review before merge.** Khang requested changes on [Khanh's PR #3](https://github.com/DauCaoDung132/VietNamExplore/pull/3#pullrequestreview-6063441754) after finding that autoplay restarted while keyboard focus was still inside the slideshow. Khanh fixed the separate hover and focus states in [`723a0e9`](https://github.com/DauCaoDung132/VietNamExplore/commit/723a0e9c633f74bbcfcf73a16111f8c59957a83c). Khang's [follow-up review](https://github.com/DauCaoDung132/VietNamExplore/pull/3#pullrequestreview-6083871232) records the passing browser retest and the report conflict found during that review.
- **Destinations reviews.** Huy approved the [HTML PR #9](https://github.com/DauCaoDung132/VietNamExplore/pull/9#pullrequestreview-6088757287), [CSS PR #10](https://github.com/DauCaoDung132/VietNamExplore/pull/10#pullrequestreview-6088767372) and [JavaScript PR #11](https://github.com/DauCaoDung132/VietNamExplore/pull/11#pullrequestreview-6088776777) before their merges.
- **Thành viên 4 — Nguyễn Phi Bảo Bình (`npbbinh2511-arch`):**
  - Tạo [PR #4](https://github.com/DauCaoDung132/VietNamExplore/pull/4) (`feature/culture` → `main`) và hoàn thiện các góp ý tinh chỉnh giao diện (`d5b8265`).
  - Kiểm tra và merge [PR #8](https://github.com/DauCaoDung132/VietNamExplore/pull/8) (`feature/food` → `main` của Thành viên 3 — `KhangNguyendotcpp`) vào nhánh `main` tại merge commit [`64504c5`](https://github.com/DauCaoDung132/VietNamExplore/commit/64504c590447c35781cbbff25d5a3dbd98e023fa).
  ![Minh chứng Thành viên 4 merge PR #8 (feature/food) vào main](images/member4-pr8-merged.jpg)
- **Thành viên 5 — Trương Cẩm Tú Nga (`tunnnga2605-png`):**
  - Tạo [PR #5](https://github.com/DauCaoDung132/VietNamExplore/pull/5) (`feature/tips` → `main`) có tiêu đề, mô tả triển khai và tiếp thu góp ý reviewer để bổ sung 4 ảnh minh họa cho trang `tips.html`.
  - Tham gia review code và xác nhận gộp [PR #4](https://github.com/DauCaoDung132/VietNamExplore/pull/4) (`culture.html`, `assets/css/culture.css`, `assets/js/culture.js`) vào nhánh `main` bằng merge commit [`caf2cd1`](https://github.com/DauCaoDung132/VietNamExplore/commit/caf2cd1).
  ![Pull Request #5 của Thành viên 5](images/member5-pr-created.png)
  ![Minh chứng review PR #4 của Thành viên 5](images/member5-pr-review.png)
- **Result.** As of 28 November 2026, nine PRs had merged into `main`. Five PRs had verified submitted reviews (#3, #4, #9, #10 and #11). Four of those reviewed PRs had already merged. [Pull request history](https://github.com/DauCaoDung132/VietNamExplore/pulls?q=is%3Apr).
- **Slide material.** [PR and review evidence](MEMBER_3_REVIEW.html).

---

### Task 4. Resolving a Merge Conflict
*(PR author: **Nguyễn Nhật Thùy Khanh** · Reviewer and conflict resolution: **Nguyễn Diệp Vĩnh Khang**)*

- **Conflict.** [PR #3](https://github.com/DauCaoDung132/VietNamExplore/pull/3) was opened from `feature/home`. Khanh's report at [`723a0e9`](https://github.com/DauCaoDung132/VietNamExplore/commit/723a0e9c633f74bbcfcf73a16111f8c59957a83c) and the report on `main` at [`dd3b58c`](https://github.com/DauCaoDung132/VietNamExplore/commit/dd3b58c03fc6775656f15934aa943332b5492861) both changed `docs/REPORT.md`. Merging `main` into the feature branch flagged that file as the only conflict.
- **Resolution.** Kept Khanh's report structure from the current branch. Integrated Huy's Task 6 and Nga's contributions from `main`, plus Khang's Task 3 review and Cuisine checks from [PR #12](https://github.com/DauCaoDung132/VietNamExplore/pull/12). Staged the reconciled Markdown file and verified the evidence links.
- **Evidence.** These screenshots show the report diff in the resolution commit and the merged pull request. No screenshot was captured while the conflict was active. [Resolution diff on GitHub](https://github.com/DauCaoDung132/VietNamExplore/commit/c08ce49854c3afdbbe5a479f15f6d415e3a8ef3c#diff-fdbeb41994bada20e0863ad854d8fd6ae71851a3b234ab00850f411f5cbae072) · [PR #3 on GitHub](https://github.com/DauCaoDung132/VietNamExplore/pull/3).

  ![GitHub diff for Task 4 in docs/REPORT.md at the resolution commit](images/pr3-report-diff-github.jpg)

  ![GitHub showing PR #3 merged into main](images/pr3-merged-github.jpg)

- **Result.** The six pages and 136 internal references passed the link checker on the integrated branch. PR #3 merged into `main` at [`2ad6846`](https://github.com/DauCaoDung132/VietNamExplore/commit/2ad684684e4ddcf954cd0db6c796349cc16bec3f).

---

### Task 5. Reverting a Commit
*(Responsible members: **Member 4 — Nguyễn Phi Bảo Bình** & **Member 5 — Trương Cẩm Tú Nga**)*

- **Work completed**:
  - **Tạo commit gây lỗi (Thành viên 4 — `npbbinh2511-arch`):** Trên nhánh [`feature/culture`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/culture) thuộc [PR #4](https://github.com/DauCaoDung132/VietNamExplore/pull/4), cố ý sửa liên kết điều hướng tại dòng 22 của `culture.html` từ `href="tips.html"` sang `href="tips-broken.html"` (commit `2bcc791`).
  - **Xác định lỗi và hoàn tác (Thành viên 5 — `tunnnga2605-png`):** Chuyển sang nhánh `feature/culture`, dùng `git show 2bcc791` kiểm tra chính xác diff gây lỗi, mở `culture.html` tái hiện lỗi `ERR_FILE_NOT_FOUND` khi bấm mục **Kinh nghiệm**, sau đó chạy lệnh `git revert 2bcc791 --no-edit` để tạo commit hoàn tác an toàn `8fa3911` mà không ghi đè hay xóa lịch sử Git, rồi push lên GitHub.
  - **Xác minh sau hoàn tác:** Kiểm tra lại bằng `git log -n 3 --oneline` và bấm lại mục **Kinh nghiệm** trên `culture.html` để xác nhận liên kết đã trỏ lại đúng `tips.html`.
- **Evidence**:
  - Pull Request thực hành: [PR #4 — feat: build culture page](https://github.com/DauCaoDung132/VietNamExplore/pull/4)
  - Faulty commit (Thành viên 4): [`2bcc791`](https://github.com/DauCaoDung132/VietNamExplore/commit/2bcc791ac1858584e0f1a3ccf2cfda4102540e3c) — *Update navigation link in culture.html*
  - Revert commit (Thành viên 5): [`8fa3911`](https://github.com/DauCaoDung132/VietNamExplore/commit/8fa3911e5d10816630f87fa16b62a9049d883b9d) — *Revert "Update navigation link in culture.html"*
  - Ảnh diff commit gây lỗi `2bcc791` trên GitHub (Thành viên 4):
    ![Diff commit lỗi 2bcc791 trên GitHub](images/member4-task5-faulty-commit.jpg)
  - Ảnh kiểm tra commit lỗi (`git show 2bcc791`):
    ![Kiểm tra commit lỗi 2bcc791 bằng git show](images/member5-task5-show.png)
  - Ảnh trình duyệt báo lỗi trước khi revert (`tips-broken.html` — `ERR_FILE_NOT_FOUND`):
    ![Lỗi File not found khi bấm liên kết hỏng trước khi revert](images/member5-task5-broken.png)
  - Ảnh thực thi lệnh `git revert` và lịch sử `git log`:
    ![Thực hiện lệnh git revert và kiểm tra lịch sử commit](images/member5-task5-revert-log.png)
  - Ảnh diff commit hoàn tác `8fa3911` trên GitHub xác nhận liên kết đã được sửa:
    ![Diff commit revert 8fa3911 xác nhận lỗi đã được sửa](images/member4-task5-revert-commit.jpg)
  - Ảnh lịch sử commit trên GitHub PR #4 ghi nhận đủ cả commit lỗi và commit hoàn tác:
    ![Lịch sử faulty commit và revert commit trên GitHub PR #4](images/member5-task5-github-revert.png)
- **Result**:
  - Liên kết điều hướng mục **Kinh nghiệm** trong `culture.html` đã được khôi phục về `tips.html`, không còn lỗi `ERR_FILE_NOT_FOUND`.
  - Lịch sử Git giữ nguyên vẹn cả commit gây lỗi (`2bcc791`) lẫn commit hoàn tác (`8fa3911`) từ hai tài khoản GitHub khác nhau theo đúng yêu cầu Task 5.

---

### Task 6. Preparing a Release and Deploying the Website
*(Responsible member: **Member 6 — Nguyễn Minh Huy**)*

- **Work completed**:
  - Implemented `about.html`, `assets/css/about.css`, and `assets/js/about.js` with six member profiles, project/technology introduction, responsive layout, an interactive route map, and member-detail dialog with keyboard navigation.
  - Updated `README.md` and `CHANGELOG.md`; added `tools/check_links.py` and the release/demo slides at `docs/RELEASE_DEMO.html`.
  - Improved dialog accessibility by preserving focus when navigation reaches a disabled boundary button; non-HTML files in the dialog are shown as code labels rather than links.
- **Evidence**:
  - Feature branch and merged PR: [`feature/introduction`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/introduction), [PR #6](https://github.com/DauCaoDung132/VietNamExplore/pull/6).
  - Local checks: `node --check assets/js/about.js` and `git diff --check`.
  - Browser check: focus remains inside the dialog at both navigation boundaries, Escape closes it, and only the HTML file is a link; CSS/JS files render as code.
  - Screenshots for desktop/mobile and the open dialog still need to be added to `docs/images/`.
- **Release status**:
  - PR #6 has merged into `main`. As of 28 November 2026, no release tag `v1.0.0` was listed and GitHub Pages deployment was pending.
  - The integrated branch passed the six-page local link check. Release and public URL evidence can be added after deployment.

---

### Task 7. Writing the Project Report

The report follows Khanh's original Project Overview, Team Contributions and Tasks 1–7 structure. The combined report brings together the group contributions and evidence in [docs/images](images/). The root [README](../README.md) links here.

Report commits include [`c73bb92`](https://github.com/DauCaoDung132/VietNamExplore/commit/c73bb92095d7d1b49b73efe5e550ef8d45c27f6c) (report overview), [`e5d2610`](https://github.com/DauCaoDung132/VietNamExplore/commit/e5d2610) (release demo materials), [`93231c5`](https://github.com/DauCaoDung132/VietNamExplore/commit/93231c529967e1003e27374a7aee18065113856d) (Member 5 evidence), and [`bcfc068`](https://github.com/DauCaoDung132/VietNamExplore/commit/bcfc06886cbbf30af7e60550102aa3e5cfe1118b) (Member 3 evidence).

---

## 4. Verification

- **Full website.** `python tools/check_links.py` checked all six pages and 136 internal references with no errors on the integrated branch.
- **Cuisine page (Member 3).** Chrome checks at 1440, 768 and 390 px verified the three-, two- and one-column layouts, seven local photos, and six navigation links pointing to repository files. Each region showed two expected dishes and updated the description and count. The “Tất cả” option restored all six dishes. Arrow-key selection worked and all six dishes remained readable with JavaScript disabled. [Desktop evidence](images/tv3-food-desktop.jpg) · [Mobile evidence](images/tv3-food-mobile.jpg).
- **Travel Tips (Member 5).** [Desktop screenshot](images/member5-tips-desktop.png) · [Mobile screenshot](images/member5-tips-mobile.png).
- **Deployment.** Public link verification remains pending until GitHub Pages is available.
