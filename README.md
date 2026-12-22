# Megersa Leliso

Computer Science student (Mathematics minor) at Vassar College. Building full-stack and systems software with an emphasis on correctness and human-in-the-loop reliability.

**Open to Summer 2027 software engineering internships**

[![Portfolio](https://img.shields.io/badge/Portfolio-Live-111827?style=flat-square)](https://megersaleliso.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-0A66C2?style=flat-square)](https://www.linkedin.com/in/megersa-leliso-a6a5923b4/)
[![Email](https://img.shields.io/badge/Email-Contact-374151?style=flat-square)](mailto:megersa.s.leliso@gmail.com)

---

## Stack
`Python` `TypeScript` `JavaScript` `Node.js` `FastAPI` `Java` `Swift` `PostgreSQL` `SQLite` `Playwright`

## Featured: [Hiko](https://github.com/MegersaLeliso/hiko)
**Applies to internships for me, and stops when it can't back up an answer.**

| 4 | 8 | 69 | 19 |
| :-: | :-: | :-: | :-: |
| job sources | portals handled | eligibility cases | offline test suites |

```text
4 sources ─► dedupe ─► eligibility filter ─► plan every answer ─► fill + verify ─► Applied
                              │                    │                    │
                              ▼                    └──────► Needs Me ◄──┘
                        rejected, with
                      the sentence quoted     (a human answers; saved as a rule)
```

`Python` `Playwright` `FastAPI` `SQLite` · [Code](https://github.com/MegersaLeliso/hiko) · [Case study](https://megersaleliso.github.io/projects/hiko/) · [Tests](https://github.com/MegersaLeliso/hiko/actions/workflows/tests.yml)

<details>
<summary><b>Receipts</b></summary>

| Claim | Proof |
| :-- | :-- |
| Rejections quote the job post | [`filter.py`](https://github.com/MegersaLeliso/hiko/blob/main/filter.py), [`test_filter.py`](https://github.com/MegersaLeliso/hiko/blob/main/tests/test_filter.py) |
| Plans the whole page before typing anything | `fill_form()` in [`ats/core.py`](https://github.com/MegersaLeliso/hiko/blob/main/ats/core.py) |
| Any run can stop and resume | 10 job states in [`db.py`](https://github.com/MegersaLeliso/hiko/blob/main/db.py) |
| Finds labels that forms hide | [`ats/formscan.js`](https://github.com/MegersaLeliso/hiko/blob/main/ats/formscan.js) |

</details>

## Selected Work

### [Smart Weather](https://github.com/MegersaLeliso/Smart-weather-app)
**Themes itself to the sky over the city you search, not the clock on your wall.**<br>
**3** sky themes · **20 min** forecast cache · **12 h** shift look-ahead · **4** optional database tables<br>
`Node.js` `Express` `PostgreSQL` `Three.js` · [Code](https://github.com/MegersaLeliso/Smart-weather-app) · [Case study](https://megersaleliso.github.io/projects/smart-weather-dashboard/) · [Demo](https://smart-weather-app-2ktj.onrender.com)

### [Who's Right?](https://github.com/MegersaLeliso/Who-is-right-)
**Settles arguments with dice you can check are fair.**<br>
**0** dependencies · **13** engine tests · **60,000** rolls in the fairness test · **2–4** players<br>
`JavaScript` `HTML` `CSS` · [Code](https://github.com/MegersaLeliso/Who-is-right-) · [Case study](https://megersaleliso.github.io/projects/who-is-right/) · [Demo](https://megersaleliso.github.io/Who-is-right-/) · [Tests](https://github.com/MegersaLeliso/Who-is-right-/actions/workflows/ci.yml)

### [Book Notes](https://github.com/MegersaLeliso/book-notes-capstone)
**A reading log that looks books up in Open Library, and still works when Open Library doesn't.**<br>
**7** routes · **6** database checks · **3** indexed sort orders · **5 s** API timeout<br>
`Node.js` `Express` `PostgreSQL` `EJS` · [Code](https://github.com/MegersaLeliso/book-notes-capstone) · [Case study](https://megersaleliso.github.io/projects/book-notes/)

### [Vehicle Rental Web App](https://github.com/MegersaLeliso/vehicle-rental-webapp)
**A rental desk on a hand-built Java server. No frameworks, only the JDK.**<br>
**0** frameworks · **5** JSON endpoints · **3** vehicle types · **8 KB** request limit<br>
`Java` `HTML` `JavaScript` · [Code](https://github.com/MegersaLeliso/vehicle-rental-webapp) · [Case study](https://megersaleliso.github.io/projects/vehicle-rental-app/)

### [StudyHourglass](https://github.com/MegersaLeliso/StudyHourglass)
**A Mac study timer that floats above everything, then won't be ignored when time is up.**<br>
**~1,000** lines of Swift in use · **200 ms** refresh · **24 h** longest session<br>
`Swift` `SwiftUI` `AppKit` · [Code](https://github.com/MegersaLeliso/StudyHourglass) · [Case study](https://megersaleliso.github.io/projects/studyhourglass/)

<details>
<summary><b>Receipts</b></summary>

| Project | Claim | Proof |
| :-- | :-- | :-- |
| Smart Weather | A database outage hides sections, not the weather | [`weather.js`](https://github.com/MegersaLeliso/Smart-weather-app/blob/main/routes/weather.js) |
| Who's Right? | Dice have no modulo bias | [`game.js`](https://github.com/MegersaLeliso/Who-is-right-/blob/main/js/game.js), [`game.test.js`](https://github.com/MegersaLeliso/Who-is-right-/blob/main/tests/game.test.js) |
| Book Notes | Bad data is rejected even if it skips the form | [`schema.sql`](https://github.com/MegersaLeliso/book-notes-capstone/blob/main/schema.sql) |
| Vehicle Rental | Each vehicle type owns its eligibility rule | [`Truck.java`](https://github.com/MegersaLeliso/vehicle-rental-webapp/blob/main/src/Truck.java), [`Car.java`](https://github.com/MegersaLeliso/vehicle-rental-webapp/blob/main/src/Car.java) |
| StudyHourglass | Time comes from the clock, so it can't drift | [`TimerModel.swift`](https://github.com/MegersaLeliso/StudyHourglass/blob/main/StudyHourglass/TimerModel.swift) |

</details>

## Outside of Code
- Chief Product Officer, Stooping Club (Addis Ababa)
- Apprentice, Vassar Office of International Services
- Languages: English, Amharic, Afan Oromo
