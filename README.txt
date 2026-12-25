JEE MAIN PERCENTILE CALCULATOR
==============================

FILES
- index.html: complete standalone app (no external libraries or server required).

HOW TO USE
1. Open index.html in a modern browser, or upload it to a GitHub repository and enable GitHub Pages.
2. Enter raw marks, choose a reference year, and select normal / harder / easier shift.
3. The difficulty adjustment is an editable heuristic in equivalent marks. Default is 5 marks for harder/easier shifts and 0 for normal.
4. Use Target -> Marks to estimate the raw marks needed for a target percentile.
5. Import your own CSV for more relevant shift-specific observations.

CSV FORMAT
Required columns: year,marks,percentile
Optional columns: shift,difficulty,source
Allowed years: 2024, 2025, 2026
Marks: 0–300. Percentile: 0–100.

IMPORTANT ACCURACY NOTE
NTA calculates percentile separately for each shift. The built-in 2024–2026 anchor points are indicative historical trend estimates, not official NTA marks-to-percentile conversion tables. The app's hard/easy shift correction is a user-editable heuristic, not an official NTA normalization formula. Actual percentile depends on the performance distribution in the candidate's shift. Use reliable shift-specific imported data for better estimates.

DATA ANCHORS (indicative marks)
2024: 90=77, 95=104, 97=128, 98=148, 99=170, 99.5=189, 99.9=219
2025: 90=81, 95=119, 97=141, 98=160, 99=180, 99.5=190, 99.9=222
2026: 90=79, 95=110, 97=130, 98=144, 99=167, 99.5=188, 99.9=230

The app works offline after the page has loaded once. Imported data is stored in this browser's local storage.
