## 網站連結
- GitHub Pages 線上展示：https://jimmy1256.github.io/portfolio-resume/

## A/B 版本實驗說明
- **Version A**：技能區改為水平進度條呈現（保留 PR 未合併）。
- **Version B**：技能區使用 CSS Grid 標籤雲呈現（已合併至 `main`）。
- **採用與未採用原因**：最終採用標籤雲版，因為在手機版（< 600px）轉為單欄時視覺更整齊，也避免用主觀百分比數字表示尚在累積的技能，因此未合併進度條版本。

## 版本回復說明（Git Revert）
我在這次作業中使用 `git revert` 回復某個測試用的 commit，原因是該次提交僅為測試用途加入多餘內容，使用 revert 可以在不改寫既有歷史紀錄的前提下安全還原檔案狀態。
WGWRHDAHJTFSRZTJD
