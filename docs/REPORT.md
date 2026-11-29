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
| 2 | `Đậu Cao Dũng - 25127301` | `DauCaoDung132` | Destinations page (`destinations.html`), initial repository setup, Branch & Merge Conflict tasks (Task 2, Task 4); release and deployment execution (Task 6) |
| 3 | `Nguyễn Diệp Vĩnh Khang - 25127366` | `KhangNguyendotcpp` (`Khangnguyendotcpp`) | Cuisine page (`food.html`), Pull Request reviews & Merge Conflict resolution (Task 3, Task 4) |
| 4 | `Nguyễn Phi Bảo Bình - 25127020` | `npbbinh2511-arch` (`NGUYEN PHI BAO BINH`) | Culture page (`culture.html`), faulty navigation commit scenario (Task 5) |
| 5 | `Trương Cẩm Tú Nga - 25127427` | `tunnnga2605-png` | Travel Tips page (`tips.html`), `git revert` recovery & cross-page link testing (Task 5) |
| 6 | `Nguyễn Minh Huy - 25127062` | `nmhuy1211` (`Minh Huy`) | About Us page (`about.html`), release preparation and documentation (Task 6) |

### Project Links
- **GitHub Repository**: [https://github.com/DauCaoDung132/VietNamExplore](https://github.com/DauCaoDung132/VietNamExplore)
- **GitHub Pages**: [https://daucaodung132.github.io/VietNamExplore/](https://daucaodung132.github.io/VietNamExplore/) — deployed successfully on 29 November 2026.
- **Release**: [VietNamExplore v1.0.0](https://github.com/DauCaoDung132/VietNamExplore/releases/tag/v1.0.0).

![VietNamExplore Home Page](images/home-page.jpg)

---

## 2. Team Contributions

| Member | Assigned Tasks | Contributions | Evidence |
| :--- | :--- | :--- | :--- |
| **Nguyễn Nhật Thùy Khanh**<br>`Yuru2812` | Task 1, Task 2, Task 3, Task 7 | Built the shared base stylesheet `assets/css/style.css` and layout documentation `docs/DESIGN_GUIDE.md`; created 3 watercolor banner illustrations and implemented the Home page (`index.html`, `assets/css/home.css`, `assets/js/home.js`) with an animated 3-slide carousel and responsive layout; initialized `docs/REPORT.md` and authored the Project Overview section. | Branch: [`feature/home`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/home)<br>Commits: [`a2aeed3`](https://github.com/DauCaoDung132/VietNamExplore/commit/a2aeed33611537636908d3b9c328fb80d8834a91), [`1e338e4`](https://github.com/DauCaoDung132/VietNamExplore/commit/1e338e4c871ce925bad995d579e2666fc870c6e7), [`d340845`](https://github.com/DauCaoDung132/VietNamExplore/commit/d340845c3e1031a780f3146f8be5493511e69334), [`aecfae2`](https://github.com/DauCaoDung132/VietNamExplore/commit/aecfae29b7880ac53465b170d94534f42c16c596), [`7de83e3`](https://github.com/DauCaoDung132/VietNamExplore/commit/7de83e3e897bd3d9d61caa8ac3886d6a351134ae)<br>PRs: [PR #2](https://github.com/DauCaoDung132/VietNamExplore/pull/2), [PR #3](https://github.com/DauCaoDung132/VietNamExplore/pull/3) |
| **Đậu Cao Dũng**<br>`DauCaoDung132` | Task 1, Task 2, Task 3, Task 4, Task 6, Task 7 | Initialized the repository, built the Destinations page with responsive layout, slideshow, regional filtering, search and location details, reviewed and merged Travel Tips PR #5, revised the English project report with 13 personal evidence images, and resolved the report merge conflict on PR #14; created and pushed the release tag, published the GitHub Release and deployed GitHub Pages. | Branches — [`feature/destinations-html`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/destinations-html), [`feature/destinations-css`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/destinations-css), [`feature/destinations-js`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/destinations-js)<br>Commits — [`56081cb`](https://github.com/DauCaoDung132/VietNamExplore/commit/56081cb7b242affd4e6a27952d9838f08aa24d4a), [`8d3b949`](https://github.com/DauCaoDung132/VietNamExplore/commit/8d3b94987d96a1ab70a7ed4dc288a6aad20f928c), [`cb345a3`](https://github.com/DauCaoDung132/VietNamExplore/commit/cb345a3cc68ad61b111f41ff00ee4739ed49afe9)<br>Documentation — [`docs/report-update`](https://github.com/DauCaoDung132/VietNamExplore/tree/docs/report-update), [`b10ca75`](https://github.com/DauCaoDung132/VietNamExplore/commit/b10ca751f4891f76ff87ec25b4bef77ff59513fe)<br>PRs — [Review and merge of PR #5](https://github.com/DauCaoDung132/VietNamExplore/pull/5), [PR #9](https://github.com/DauCaoDung132/VietNamExplore/pull/9), [PR #10](https://github.com/DauCaoDung132/VietNamExplore/pull/10), [PR #11](https://github.com/DauCaoDung132/VietNamExplore/pull/11), [PR #14](https://github.com/DauCaoDung132/VietNamExplore/pull/14)<br>Conflict resolution — [`70d955b`](https://github.com/DauCaoDung132/VietNamExplore/commit/70d955bae357b2726050f315d61dd73de5a2bf24)<br>Release and deployment — [Task 6](#task-6-preparing-a-release-and-deploying-the-website) |
| **Nguyễn Diệp Vĩnh Khang**<br>`KhangNguyendotcpp` | Task 1, Task 2, Task 3, Task 4, Task 7 | Built and tested the Cuisine page, reviewed the Home slideshow and resolved the report conflict on PR #3. | Branch — [`feature/food`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/food)<br>Commits — [`0dec74f`](https://github.com/DauCaoDung132/VietNamExplore/commit/0dec74f4350361953ba46d4710a4e68ccaf6fb42), [`0fcc56a`](https://github.com/DauCaoDung132/VietNamExplore/commit/0fcc56a7398ed4eec35b7528f4be79e5167fce0e), [`521d862`](https://github.com/DauCaoDung132/VietNamExplore/commit/521d862578287fbd16b7d42af77e028d574078e5)<br>Evidence — [PR #8](https://github.com/DauCaoDung132/VietNamExplore/pull/8), [slideshow retest](https://github.com/DauCaoDung132/VietNamExplore/pull/3#pullrequestreview-6083871232), [conflict evidence](#task-4-resolving-a-merge-conflict) |
| **Nguyễn Phi Bảo Bình**<br>`npbbinh2511-arch` | Task 1, Task 2, Task 3, Task 5, Task 7 | Developed the Culture page (`culture.html`, `assets/css/culture.css`, `assets/js/culture.js`, 3 watercolor illustrations in `assets/images/culture/`) covering festivals, traditional attire, and customs with interactive toggles; merged Khang's [PR #8](https://github.com/DauCaoDung132/VietNamExplore/pull/8) (`feature/food` → `main`); created the deliberate broken navigation link for the revert exercise | Branch: [`feature/culture`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/culture)<br>Commits: [`cd068c3`](https://github.com/DauCaoDung132/VietNamExplore/commit/cd068c338c80c728d13930938eb0bfde4762d6ff), [`0e7f3d3`](https://github.com/DauCaoDung132/VietNamExplore/commit/0e7f3d35314069105d5bbd40786742f41031a5fa), [`9e43f28`](https://github.com/DauCaoDung132/VietNamExplore/commit/9e43f287ba54dd76cb56bda31043d4720319efcf), [`b785236`](https://github.com/DauCaoDung132/VietNamExplore/commit/b7852364e34e891033cb8e41e4bb1eb47fc0fac8), [`4870437`](https://github.com/DauCaoDung132/VietNamExplore/commit/4870437167e8203e6dca54333a023dbc25466b1c), [`2bcc791`](https://github.com/DauCaoDung132/VietNamExplore/commit/2bcc791ac1858584e0f1a3ccf2cfda4102540e3c), [`d5b8265`](https://github.com/DauCaoDung132/VietNamExplore/commit/d5b82659f53006a7493a0302e40de2e502493b09)<br>PRs: [PR #4](https://github.com/DauCaoDung132/VietNamExplore/pull/4), merged [PR #8](https://github.com/DauCaoDung132/VietNamExplore/pull/8) ([`64504c5`](https://github.com/DauCaoDung132/VietNamExplore/commit/64504c590447c35781cbbff25d5a3dbd98e023fa))<br>Task 5 — [`2bcc791`](https://github.com/DauCaoDung132/VietNamExplore/commit/2bcc791ac1858584e0f1a3ccf2cfda4102540e3c) |
| **Trương Cẩm Tú Nga** (`tunnnga2605-png`, 25127427) | Tasks 1, 2, 3, 5, 7 | Built the Travel Tips page with `tips.html`, `assets/css/tips.css`, `assets/js/tips.js` and four illustrations in `assets/images/tips/`; reviewed PR #4, reverted the faulty link for Task 5, and tested features and links. | Branch [`feature/tips`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/tips); PR [#5](https://github.com/DauCaoDung132/VietNamExplore/pull/5) (commits `bb92a39`, `c1981c6`, `b3a583a`); review PR [#4](https://github.com/DauCaoDung132/VietNamExplore/pull/4); revert commit [`8fa3911`](https://github.com/DauCaoDung132/VietNamExplore/commit/8fa3911). |
| **Nguyễn Minh Huy**<br>`nmhuy1211` | Task 1, Task 2, Task 3, Task 6, Task 7 | Built the About page, prepared the release documentation and link checker, and reviewed the Destinations PRs. | Branch — [`feature/introduction`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/introduction)<br>Commits — [`cb39ba9`](https://github.com/DauCaoDung132/VietNamExplore/commit/cb39ba992880be9c8cdfa2da8b58ed28ae70af3c), [`e5d2610`](https://github.com/DauCaoDung132/VietNamExplore/commit/e5d2610), [`80d0120`](https://github.com/DauCaoDung132/VietNamExplore/commit/80d012051702b765fa537d21f2322a26f7828220)<br>Evidence — [PR #6](https://github.com/DauCaoDung132/VietNamExplore/pull/6), [Destinations review](https://github.com/DauCaoDung132/VietNamExplore/pull/11#pullrequestreview-6088776777) |

---

## 3. Implementation and Evidence

### Task 1. Setting Up the Repository and Managing Commits
- **Work completed**:
  - Created the `VietNamExplore` GitHub repository and initialized the project structure (`assets/css/`, `assets/js/`, `assets/images/`, `docs/images/`), core documentation files (`README.md`, `.gitignore`, `CHANGELOG.md`), and initial HTML files.
  - Established shared UI conventions in `assets/css/style.css` and `docs/DESIGN_GUIDE.md` so all team members could build consistent pages.
  - Configured individual Git identities (`git config user.name`, `git config user.email`) and tracked changes with `git status`, `git add`, `git commit`, `git log`, `git diff`, `git show`, and `git push`.
- **Nguyễn Phi Bảo Bình:** Made meaningful commits for the Culture page: HTML `cd068c3`, CSS `0e7f3d3`, JavaScript `9e43f28`, illustrations `b785236` and `4870437`, and interface refinements `d5b8265`.
- **Trương Cẩm Tú Nga:** Configured her Git identity, cloned the repository and implemented Travel Tips through commits `bb92a39`, `c1981c6` and `b3a583a`, followed by illustration updates in response to review feedback.
- **Evidence**:
  - Core repository files: [`README.md`](../README.md), [`.gitignore`](../.gitignore), [`CHANGELOG.md`](../CHANGELOG.md), [`docs/DESIGN_GUIDE.md`](DESIGN_GUIDE.md).
  - Full repository commit log: [Commit History — VietNamExplore](https://github.com/DauCaoDung132/VietNamExplore/commits/main).
  - Terminal output showing commit history (`git log --oneline -n 6`):
    ![Git Commit Log Output](images/task1-git-log.png)
  - Culture branch commit history:
    ![Culture branch commits](images/member4-commits.jpg)
- **Result**:
  - The repository is cleanly structured and ignores unnecessary OS/editor files via `.gitignore`. The Team Contributions table links the implementation evidence for all six members.

The three implementation commits dated 26 November 2026 cover HTML `56081cb`, CSS `8d3b949` and JavaScript `cb345a3`. A separate documentation commit, [`b10ca75`](https://github.com/DauCaoDung132/VietNamExplore/commit/b10ca751f4891f76ff87ec25b4bef77ff59513fe), was created on 28 November 2026 at 23:59:59 (UTC+07:00) and pushed successfully; see [Task 7](#task-7-writing-the-project-report) for the combined terminal evidence.

![Commit summary](images/dung-commit-summary.png)

![Html commit](images/dung-html-commit.png)

![Css commit](images/dung-css-commit.png)

![Js commit](images/dung-js-commit.png)

---

### Task 2. Working with Branches

The team used feature branches for each page and submitted changes through pull requests. The Destinations work used three branches for HTML, CSS and JavaScript.

| Work | Feature branch |
| :--- | :--- |
| Home | [`feature/home`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/home) |
| Destinations | [`feature/destinations-html`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/destinations-html), [`feature/destinations-css`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/destinations-css), [`feature/destinations-js`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/destinations-js) |
| Cuisine | [`feature/food`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/food) |
| Culture | [`feature/culture`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/culture) |
| Travel Tips | [`feature/tips`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/tips) |
| About | [`feature/introduction`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/introduction) |

The supplied repository snapshot contains eight page feature branches. A separate documentation branch, [`docs/report-update`](https://github.com/DauCaoDung132/VietNamExplore/tree/docs/report-update), was subsequently created and pushed for the report revision. Đậu Cao Dũng used separate HTML, CSS and JavaScript branches for Destinations. The later documentation branch [`docs/report-evidence`](https://github.com/DauCaoDung132/VietNamExplore/tree/docs/report-evidence) was merged through PR #15.

![Repository branch](images/dung-repository-branch.png)

Nga developed and committed the Travel Tips page on `feature/tips`.

![Travel Tips branch and commit history](images/member5-git-log.png)

---

### Task 3. Collaborating with Pull Requests

- **Page PRs.** Every member opened a PR from their feature branch. [Home #3](https://github.com/DauCaoDung132/VietNamExplore/pull/3), [Destinations #9](https://github.com/DauCaoDung132/VietNamExplore/pull/9), [Cuisine #8](https://github.com/DauCaoDung132/VietNamExplore/pull/8), [Culture #4](https://github.com/DauCaoDung132/VietNamExplore/pull/4), [Travel Tips #5](https://github.com/DauCaoDung132/VietNamExplore/pull/5), [About #6](https://github.com/DauCaoDung132/VietNamExplore/pull/6).
- **Cuisine PR.** [PR #8](https://github.com/DauCaoDung132/VietNamExplore/pull/8) replaced closed [PR #1](https://github.com/DauCaoDung132/VietNamExplore/pull/1) and merged `feature/food` into `main` at [`64504c5`](https://github.com/DauCaoDung132/VietNamExplore/commit/64504c590447c35781cbbff25d5a3dbd98e023fa). The three original implementation commits cover [HTML and content](https://github.com/DauCaoDung132/VietNamExplore/commit/0dec74f4350361953ba46d4710a4e68ccaf6fb42), [responsive CSS](https://github.com/DauCaoDung132/VietNamExplore/commit/0fcc56a7398ed4eec35b7528f4be79e5167fce0e), and the [JavaScript region filter](https://github.com/DauCaoDung132/VietNamExplore/commit/521d862578287fbd16b7d42af77e028d574078e5).
- **Review before merge.** Khang requested changes on [Khanh's PR #3](https://github.com/DauCaoDung132/VietNamExplore/pull/3#pullrequestreview-6063441754) after finding that autoplay restarted while keyboard focus was still inside the slideshow. Khanh fixed the separate hover and focus states in [`723a0e9`](https://github.com/DauCaoDung132/VietNamExplore/commit/723a0e9c633f74bbcfcf73a16111f8c59957a83c). Khang's [follow-up review](https://github.com/DauCaoDung132/VietNamExplore/pull/3#pullrequestreview-6083871232) records the passing browser retest and the report conflict found during that review.
- **Destinations reviews.** Huy approved the [HTML PR #9](https://github.com/DauCaoDung132/VietNamExplore/pull/9#pullrequestreview-6088757287), [CSS PR #10](https://github.com/DauCaoDung132/VietNamExplore/pull/10#pullrequestreview-6088767372) and [JavaScript PR #11](https://github.com/DauCaoDung132/VietNamExplore/pull/11#pullrequestreview-6088776777) before their merges.
- **Nguyễn Phi Bảo Bình:**
  - Opened [PR #4](https://github.com/DauCaoDung132/VietNamExplore/pull/4) from `feature/culture` to `main` and addressed interface feedback in `d5b8265`.
  - Checked and merged [PR #8](https://github.com/DauCaoDung132/VietNamExplore/pull/8) from Khang’s `feature/food` branch into `main` at [`64504c5`](https://github.com/DauCaoDung132/VietNamExplore/commit/64504c590447c35781cbbff25d5a3dbd98e023fa).
  ![Cuisine PR merged](images/member4-pr8-merged.jpg)
- **Trương Cẩm Tú Nga:**
  - Opened [PR #5](https://github.com/DauCaoDung132/VietNamExplore/pull/5) from `feature/tips` to `main` with an implementation description and added four illustrations in response to reviewer feedback.
  - Reviewed [PR #4](https://github.com/DauCaoDung132/VietNamExplore/pull/4), which integrated the Culture page into `main` at [`caf2cd1`](https://github.com/DauCaoDung132/VietNamExplore/commit/caf2cd1).
  ![Travel Tips pull request](images/member5-pr-created.png)
  ![Culture pull request review](images/member5-pr-review.png)

PRs #9, #10 and #11 were merged into `main` at `4af6d98`, `5b01077` and `b436b71`, respectively. Đậu Cao Dũng reviewed PR #5, requested improvements to the Travel Tips page, checked the updated work and merged it at `627150f`. The supplied screenshot documents review comments and the merge; it does not establish a separate formal approval event.

![Closed prs](images/dung-closed-prs.png)

![Pr9](images/dung-pr9.png)

![Pr10](images/dung-pr10.png)

![Pr11](images/dung-pr11.png)

![Pr5 review](images/dung-pr5-review.png)

- **Result.** As of 28 November 2026, ten PRs had merged into `main`. Five PRs had verified submitted reviews (#3, #4, #9, #10 and #11). All five of those reviewed PRs had merged. [Pull request history](https://github.com/DauCaoDung132/VietNamExplore/pulls?q=is%3Apr).
- **Documentation PR.** [PR #14](https://github.com/DauCaoDung132/VietNamExplore/pull/14) was opened for the report revision; its merge conflict was resolved and pushed (see Task 4). The contributor confirmed that PR #14 was merged into `main`. The subsequent [PR #15](https://github.com/DauCaoDung132/VietNamExplore/pull/15) added conflict evidence and refined report formatting; its merge is recorded at [`1b80a43`](https://github.com/DauCaoDung132/VietNamExplore/commit/1b80a43).
- **Slide material.** [PR and review evidence](MEMBER_3_REVIEW.html).

---

### Task 4. Resolving a Merge Conflict

- **Conflict.** [PR #3](https://github.com/DauCaoDung132/VietNamExplore/pull/3) was opened from `feature/home`. Khanh's report at [`723a0e9`](https://github.com/DauCaoDung132/VietNamExplore/commit/723a0e9c633f74bbcfcf73a16111f8c59957a83c) and the report on `main` at [`dd3b58c`](https://github.com/DauCaoDung132/VietNamExplore/commit/dd3b58c03fc6775656f15934aa943332b5492861) both changed `docs/REPORT.md`. Merging `main` into the feature branch flagged that file as the only conflict.
- **Resolution.** Kept Khanh's report structure from the current branch. Integrated Huy's Task 6 and Nga's contributions from `main`, plus Khang's Task 3 review and Cuisine checks from [PR #12](https://github.com/DauCaoDung132/VietNamExplore/pull/12). Staged the reconciled Markdown file and verified the evidence links.
- **Evidence.** These screenshots show the report diff in the resolution commit and the merged pull request. No screenshot was captured while the conflict was active. The resolution is recorded; an active-conflict screenshot for this earlier PR is unavailable. The later PR #14 provides separate active-conflict evidence below. [Resolution diff on GitHub](https://github.com/DauCaoDung132/VietNamExplore/commit/c08ce49854c3afdbbe5a479f15f6d415e3a8ef3c#diff-fdbeb41994bada20e0863ad854d8fd6ae71851a3b234ab00850f411f5cbae072) · [PR #3 on GitHub](https://github.com/DauCaoDung132/VietNamExplore/pull/3).

  ![GitHub diff for Task 4 in docs/REPORT.md at the resolution commit](images/pr3-report-diff-github.jpg)

  ![GitHub showing PR #3 merged into main](images/pr3-merged-github.jpg)

- **Result.** The six pages and 136 internal references passed the link checker on the integrated branch. PR #3 merged into `main` at [`2ad6846`](https://github.com/DauCaoDung132/VietNamExplore/commit/2ad684684e4ddcf954cd0db6c796349cc16bec3f).

- **Conflict detection:** On `docs/report-update`, `git fetch origin` followed by `git merge origin/main` produced a content conflict in `docs/REPORT.md`. VS Code displayed the Current (`HEAD`) and Incoming (`origin/main`) versions and the terminal reported `Automatic merge failed`.

![Active report merge conflict in VS Code and terminal](images/dung-report-conflict-detected.png)

- **Resolution:** After inspecting the incoming version with `git checkout --theirs -- docs/REPORT.md`, Đậu Cao Dũng selected the current report revision using `git checkout --ours -- docs/REPORT.md`, then staged the file with `git add docs/REPORT.md`. This retained the entire current report file, rather than manually combining both versions. Incoming-only report changes may therefore need separate reconciliation before final submission.
- **Result:** `git status` reported `All conflicts fixed but you are still merging`. On 29 November 2026 at 00:34:45 (UTC+07:00), the resolution was recorded in merge commit [`70d955b`](https://github.com/DauCaoDung132/VietNamExplore/commit/70d955bae357b2726050f315d61dd73de5a2bf24), with parents `ecc78f2` and `10f35a7`, and pushed to `origin/docs/report-update`. The terminal subsequently confirmed a clean working tree and an up-to-date tracking branch.

![Conflict resolution, merge commit and successful push](images/dung-report-conflict-resolved.png)

*The screenshots demonstrate both an active conflict and its local resolution and push. The contributor confirmed the merge; these screenshots alone do not independently establish that [PR #14](https://github.com/DauCaoDung132/VietNamExplore/pull/14) was merged into `main`.*

---

### Task 5. Reverting a Commit

- **Work completed**:
  - **Nguyễn Phi Bảo Bình:** Deliberately changed the navigation link on line 22 of `culture.html` from `href="tips.html"` to `href="tips-broken.html"` in commit `2bcc791` on [`feature/culture`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/culture), associated with [PR #4](https://github.com/DauCaoDung132/VietNamExplore/pull/4).
  - **Trương Cẩm Tú Nga:** Switched to `feature/culture`, inspected the faulty diff using `git show 2bcc791`, reproduced `ERR_FILE_NOT_FOUND` by opening the Travel Tips navigation link, and ran `git revert 2bcc791 --no-edit` to create recovery commit `8fa3911` without rewriting history, then pushed the change.
  - Verified recovery with `git log -n 3 --oneline` and reopened the Travel Tips link to confirm it pointed to `tips.html`.
- **Evidence**:
  - Exercise pull request: [PR #4 — feat: build culture page](https://github.com/DauCaoDung132/VietNamExplore/pull/4)
  - Faulty commit: [`2bcc791`](https://github.com/DauCaoDung132/VietNamExplore/commit/2bcc791ac1858584e0f1a3ccf2cfda4102540e3c) — *Update navigation link in culture.html*
  - Revert commit: [`8fa3911`](https://github.com/DauCaoDung132/VietNamExplore/commit/8fa3911e5d10816630f87fa16b62a9049d883b9d) — *Revert "Update navigation link in culture.html"*
  - Faulty commit diff:
    ![Faulty commit diff](images/member4-task5-faulty-commit.jpg)
  - Faulty commit inspection:
    ![Git show output](images/member5-task5-show.png)
  - Browser error before recovery:
    ![Broken navigation link](images/member5-task5-broken.png)
  - Revert command and commit history:
    ![Revert and log output](images/member5-task5-revert-log.png)
  - Recovery commit diff:
    ![Restored navigation link](images/member4-task5-revert-commit.jpg)
  - Pull request commit history:
    ![Faulty and recovery commits](images/member5-task5-github-revert.png)
- **Result**:
  - The Travel Tips navigation link in `culture.html` was restored to `tips.html`, resolving the file-not-found error.
  - Git history retains both the faulty commit `2bcc791` and the recovery commit `8fa3911`, made by two different contributors.

---

### Task 6. Preparing a Release and Deploying the Website

- **Work completed**:
  - **Nguyễn Minh Huy:** Implemented `about.html`, `assets/css/about.css`, and `assets/js/about.js` with six member profiles, project introduction, responsive layout, interactive route map, and member-detail dialog. Prepared release documentation, `tools/check_links.py` and `docs/RELEASE_DEMO.html`.
  - **Đậu Cao Dũng:** Synchronized `main`, ran `py tools/check_links.py` (6/6 pages and 136 internal references, PASS), created the annotated tag `v1.0.0`, pushed it to GitHub, published the release, and configured GitHub Pages on 29 November 2026.
- **Release commands**:

  ```bash
  git tag -a v1.0.0 -m "VietNamExplore version 1.0.0"
  git push origin v1.0.0
  git tag -n
  git show --no-patch v1.0.0
  ```

- **Evidence**:
  - Feature branch and merged PR: [`feature/introduction`](https://github.com/DauCaoDung132/VietNamExplore/tree/feature/introduction), [PR #6](https://github.com/DauCaoDung132/VietNamExplore/pull/6).
  - Tag creation, successful push and link checker result:

    ![Terminal output for annotated tag and successful verification](images/task6-git-tag-terminal.png)

  - [GitHub tag](https://github.com/DauCaoDung132/VietNamExplore/tags) `v1.0.0` points to commit [`1b80a43`](https://github.com/DauCaoDung132/VietNamExplore/commit/1b80a43).

    ![GitHub tag v1.0.0](images/task6-git-tag-github.png)

  - [GitHub Release](https://github.com/DauCaoDung132/VietNamExplore/releases/tag/v1.0.0) was published with release notes, verification results and automatically generated ZIP and TAR.GZ source archives.

    ![Published GitHub release](images/task6-github-release.png)

  - GitHub Pages was configured to deploy from `main`, `/ (root)`, with HTTPS enforced. The `pages build and deployment` workflow completed successfully (47 seconds in the supplied Actions screenshot).

    ![Successful GitHub Actions deployment](images/task6-deployment-actions.png)

    ![GitHub Pages live URL and publishing settings](images/task6-github-pages.png)

- **Result**:
  - Version `v1.0.0` was published on 29 November 2026 at release commit `1b80a43`, which includes merged PR #15.
  - The website is available at [https://daucaodung132.github.io/VietNamExplore/](https://daucaodung132.github.io/VietNamExplore/). The live homepage screenshot in Verification confirms public access.
  - The report evidence added after tagging is a documentation update; it does not change the tagged release snapshot.

---

### Task 7. Writing the Project Report

The report follows Khanh's original Project Overview, Team Contributions and Tasks 1–7 structure. The combined report brings together the group contributions and evidence in [docs/images](images/). The root [README](../README.md) links here.

Report commits include [`c73bb92`](https://github.com/DauCaoDung132/VietNamExplore/commit/c73bb92095d7d1b49b73efe5e550ef8d45c27f6c) (report overview), [`e5d2610`](https://github.com/DauCaoDung132/VietNamExplore/commit/e5d2610) (release demo materials), [`93231c5`](https://github.com/DauCaoDung132/VietNamExplore/commit/93231c529967e1003e27374a7aee18065113856d) — Travel Tips evidence, and [`bcfc068`](https://github.com/DauCaoDung132/VietNamExplore/commit/bcfc06886cbbf30af7e60550102aa3e5cfe1118b) — Cuisine evidence.

On 28 November 2026, Đậu Cao Dũng committed an English report revision and 13 additional screenshots documenting his Destinations implementation and Git workflow. This was an individual contribution to the ongoing team report, not a final team release.

| Item | Recorded evidence |
| :--- | :--- |
| Branch | [`docs/report-update`](https://github.com/DauCaoDung132/VietNamExplore/tree/docs/report-update) |
| Commit | [`b10ca75`](https://github.com/DauCaoDung132/VietNamExplore/commit/b10ca751f4891f76ff87ec25b4bef77ff59513fe) |
| Commit message | `docs: update project report and add personal contribution evidence` |
| Files changed | 14: `docs/REPORT.md` and 13 new PNG images under `docs/images/` |
| Diff summary | 85 insertions, 50 deletions |
| Push | `git push -u origin docs/report-update` completed successfully |
| Working tree | `git status` confirmed the branch was up to date with its remote tracking branch and the working tree was clean |

![Terminal evidence of the report commit and successful push](images/dung-report-commit-push.png)

*Evidence: the terminal screenshot shows the staged diff summary, commit hash and author, successful push to GitHub, and clean working tree.*

The report revision was submitted through [PR #14](https://github.com/DauCaoDung132/VietNamExplore/pull/14) from `docs/report-update` to `main`. GitHub initially reported “Can't automatically merge.” The conflict was resolved locally and pushed in merge commit [`70d955b`](https://github.com/DauCaoDung132/VietNamExplore/commit/70d955bae357b2726050f315d61dd73de5a2bf24); see [Task 4](#task-4-resolving-a-merge-conflict) for the active-conflict and resolution screenshots. The contributor confirmed that PR #14 was merged into `main`. PR #15 subsequently merged the additional conflict evidence and formatting updates, as recorded in the release-tag terminal output. The screenshot above documents the original 14-file commit; later evidence additions are separate.

---

## 4. Verification

- **Full website.** `python tools/check_links.py` checked all six pages and 136 internal references with no errors on the integrated branch. This check was rerun successfully against the supplied snapshot at `955a9bd` and again on the release commit `1b80a43` using `py tools/check_links.py`.
- **Cuisine page.** Chrome checks at 1440, 768 and 390 px verified the three-, two- and one-column layouts, seven local photos, and six navigation links pointing to repository files. Each region showed two expected dishes and updated the description and count. The “All” option restored all six dishes. Arrow-key selection worked and all six dishes remained readable with JavaScript disabled. [Desktop evidence](images/tv3-food-desktop.jpg) · [Mobile evidence](images/tv3-food-mobile.jpg).
- **Travel Tips.** [Desktop screenshot](images/member5-tips-desktop.png) · [Mobile screenshot](images/member5-tips-mobile.png).

- **Destinations page.** The supplied screenshots show the hero slideshow and the nine destination cards across the three regions.

![Destinations hero](images/dung-destinations-hero.png)

![Destinations grid top](images/dung-destinations-grid-top.png)

![Destinations grid bottom](images/dung-destinations-grid-bottom.png)

- **About Us.** Desktop screenshots show the project introduction, route map, team profiles and workflow timeline; an additional screenshot shows the open member-detail dialog. A mobile-width screenshot is not present in the supplied evidence, so mobile rendering is not independently demonstrated here.

![About Us desktop introduction](images/task6-about-desktop.png)

![About Us team profiles](images/task6-about-team.png)

![About Us workflow and release section](images/task6-about-workflow.png)

![About Us member-detail dialog](images/task6-about-dialog.png)

- **Deployment.** The public homepage loaded successfully at [https://daucaodung132.github.io/VietNamExplore/](https://daucaodung132.github.io/VietNamExplore/). The screenshot shows the public address, navigation, hero image and page content. The release snapshot passed the local link checker (6/6 pages, 136 internal references); the screenshot does not by itself establish that every live interaction was tested.

![VietNamExplore live website](images/task6-live-website.png)
