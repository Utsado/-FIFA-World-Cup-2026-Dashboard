 /># 🏆 FIFA World Cup 2026 — Power BI Dashboard

> A two-page interactive Power BI dashboard analyzing all 48 teams, 104 fixtures, 16 venues, and match schedules for the 2026 FIFA World Cup hosted across the USA, Mexico, and Canada.

## 📊 Dashboard Pages

### Page 1 — Teams Dashboard
Explores team distribution, FIFA rankings, confederation breakdown, coaching data, and World Cup history across all 48 qualified nations.
<img width="4150" height="2400" alt="Teams_Dashboard" src="https://github.com/user-attachments/assets/ca1d2973-d969-498a-a0c7-a405e97aa907" />


### Page 2 — Fixture Dashboard
Covers the full match schedule: total matches by host country, matches by stage, venue load, and match frequency by date — including the June 28 simultaneous kickoff spike.
<img width="4150" height="2400" alt="Fixture_Dashboard" src="https://github.com/user-attachments/assets/ca6e57cd-6c63-4d8e-8b47-2e01767ba01c" />



---

## 🔍 Key Insights

- **48 teams** across **12 groups** with an average FIFA ranking of **34.06**
- **Group G** is the toughest group — highest average FIFA rank of **39**
- **UEFA** leads confederation representation with ~16 teams; **OFC** has the fewest
- **USA** hosts **80 of 104 matches** — far ahead of Mexico (15) and Canada (9)
- **AT&T Stadium** is the busiest venue with **16 matches**
- **June 28** spikes to **8 matches** due to FIFA's simultaneous group-stage kickoff rule
- **UEFA** also leads in coaching representation with **16 coaches** at the tournament
- There are **7 tournament stages**: Group Stage → Round of 32 → Round of 16 → Quarter-finals → Semi-finals → 3rd Place Match → Final

---

Tools & Technologies

| Tool | Usage |
|------|-------|
| **Power BI Desktop** | Dashboard design, data modeling, DAX measures |
| **Microsoft Excel / CSV** | Raw data source |
| **DAX** | Calculated columns, measures, KPIs |
| **Power Query (M)** | Data cleaning and transformation |

📁 Project Structure

fifa-world-cup-2026-dashboard/
│
├── FIFA_WC2026_Dashboard.pbix     # Main Power BI file
├── data/
│   ├── teams.csv                  # Team data (FIFA rank, confederation, debut, etc.)
│   └── fixtures.csv               # Fixture data (venue, date, stage, country)
├── screenshots/
│   ├── teams_dashboard.png        # Preview of Teams Dashboard
│   └── fixture_dashboard.png     # Preview of Fixture Dashboard
└── README.md
```

---

📸 Dashboard Preview

Teams Dashboard
![Teams Dashboard](screenshots/teams_dashboard.png)

Fixture Dashboard
![Fixture Dashboard](screenshots/fixture_dashboard.png)

What I Learned

- Designing multi-page dashboards with consistent visual language in Power BI
- Using DAX to calculate average rankings, group-level aggregations, and debut flags
- Telling a data story — not just displaying numbers, but surfacing insights like the June 28 anomaly and Group G's difficulty
- Balancing visual clarity with data density across multiple chart types

How to Open

1. Download and install [Power BI Desktop](https://powerbi.microsoft.com/desktop) (free)
2. Clone or download this repository
3. Open `FIFA_WC2026_Dashboard.pbix` in Power BI Desktop
4. Interact with slicers (team, debut status, country, stage, venue) to explore the data

🌍Data Source

Kaggle

Connect With Me

If you're a recruiter, hiring manager, or fellow data enthusiast — let's connect!

LinkedIn www.linkedin.com/in/usmantsado1
utsado@gmail.com


📝 Notes

> 🦅 Nigeria (Super Eagles) did not qualify for 2026 — but they'll be back by 2030. 

---

*Built with curiosity, caffeine, and a deep love for football data. ⚽*
