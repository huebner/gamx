# GAMX: Relative Performance Scaling Models Adjusted for Body Mass, Sex, and Age

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX) TO DO

**GAMX** (**G**eneralized **A**dditive **M**odel adjusted for se**X**) is a GAMLSS-based relative strength scoring framework used to compare performances across body mass, sex, and (where applicable) age in **Olympic-style weightlifting** and **powerlifting**.

* **Status:** Ongoing (v2.0 active)
* **Collaborators:** Tim Cole (UCL, London, UK), Rayleigh Lei (MSU, USA)
* **Interactive Web Apps:**
  * Weightlifting Total: https://huebner.shinyapps.io/GAMX
  * Weightlifting Individual Lifts (Snatch & Clean & Jerk): https://huebner.shinyapps.io/GAMX_teams

---

## Updates

* **2026-12-27:** Adding powerlifting and recalibrate weightlifting for a wider range of competition periods

* **2026-08-31:** Harmonized parameter worksheet names across Excel files (`v2`). Model parameter values are unchanged.
  * Total: `tot_sen` (Seniors), `tot_iwf` (all IWF, age-adjusted), `tot_mas` (Masters), `tot_U` (USA U17)
  * Snatch & Clean & Jerk: `sn_sen`, `sn_mas`, `cj_sen`, `cj_mas`

---

## Overview & Scoring Definitions

All GAMX scores are derived from sex-specific **Box–Cox Cole–Green (`BCCGo`)** GAMLSS models, generating unit-independent standardized quantile residuals ($z$-scores) relative to the reference population at an athlete's body mass (and age, where applicable):

$$\text{GAMX} = M + z \times SD$$

* **GAMX v2.0 (current):** M = 1000, SD = 100
* **GAMX v1.0 (legacy):** M = 350, SD = 50

### Weightlifting Scores
* **GAMX:** Two-lift total (Seniors, 15–40 yr, BW 40+ kg; IWF World Championships).
* **GAMX-M:** Total for Masters (30+ yr; adjusted for body mass, sex, and age; IMWA World Masters Championships).
* **GAMX-A:** Total for Youth, Juniors, and Seniors (13–40 yr, BW 30+ kg; adjusted for body mass and age; IWF World Championships).
* **GAMX-U:** Total for Youth (7–17 yr, BW 25+ kg; adjusted for body mass and age; USAW National Championships).
* **GAMX-S / GAMX-J:** Individual Snatch and Clean & Jerk (Seniors, 15–40 yr; IWF World Championships).
* **GAMX-S-M / GAMX-J-M:** Individual Snatch and Clean & Jerk for Masters (30+ yr; adjusted for body mass, sex, and age; IMWA World Masters Championships).
* **GAMX-PL:** Three-lift total in classic powerlifting (18–40 yr, BW 40+ kg; IPF World Championships).
* **GAMX-PL-S / GAMX-PL-B / GAMX-PL-D :** Individual Squat, Bench press and Deadlift in classic powerlifting (18–40 yr, BW 40+ kg; IPF World Championships).

### Powerlifting Scores
* Separate sex-specific `BCCGo` models for **Total**, **Squat**, **Bench Press**, and **Deadlift**, plus re-standardized equal-weight composite scores (e.g., SBD, Squat+Deadlift, Push/Pull) accounting for variance shrinkage across correlated lifts.

---

## Data Sources

### GAMX v2.0

* IWF World Championships & Olympics: 2019–2025 (stability checked 2000–2025)
* IMWA World Masters Championships: 2018–2025 (stability checked 2000–2025)
* USAW American Open & National Championships: 2018–2025
* Note: Results from athletes with known doping violations were excluded.

### GAMX v1.0 (Archived)
* IWF World Championships & Olympics: 2017–2023 (time trends checked 2000–2023, ages 14–43). Known doping violations excluded.

## References
Huebner M, Cole TJ. Ranking performances of Olympic-style weightlifters adjusted for body mass on the same scale for both sexes: A novel approach. J Sports Sci. 2024 Nov;42(22):2124–2130. https://doi.org/10.1080/02640414.2024.2423138

Huebner M, Lei R, Cole TJ. Comparing weightlifting performances of Masters athletes across age, body mass and sex from 2000 to 2025. Int J Sports Physiol Perform.  Int J Sports Physiol Perform. 2026 Apr 22;21(8):958-967.  https://doi.org/10.1123/ijspp.2025-0580

Huebner M, Lei R. A unified model to rank weightlifting performances of snatch and clean and jerk across body mass and sex. Sports (Basel). 2026 Jul 10;14(7):294. https://doi.org/10.3390/sports14070294. 

Rigby RA, Stasinopoulos DM. Generalized additive models for location, scale and shape (with discussion). Appl Statist. 2005;54(3):507–554.

## Repository Structure

```text
gamx/
├── R/                  # GAMLSS fitting
├── tables/             # Versioned competition lookup tables & calculators (.xlsx)
│   ├── GAMX_Weightlifting_v2.0.xlsx
│   └── GAMX_Powerlifting_v1.0.xlsx
├── figures/            # Conditional mean
├── LICENSE             # MIT License (code) and CC-BY 4.0
└── README.md


## License
- **Code (`R/`):** Licensed under the [MIT License](LICENSE).
- **Parameter Tables & Data (`tables/*.xlsx`):** Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
