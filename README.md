# Pickleball Equity Project — Great Seattle Youth

An interactive dashboard analyzing youth pickleball accessibility across 31 Seattle-area zip codes. Built by the Pickleball Forward Foundation.

**Live Dashboard:** [https://pickleballforwardfoundation.github.io/pickleball-equity-project/index_v4.html](https://pickleballforwardfoundation.github.io/pickleball-equity-project/index_v4.html)

**Embedded on:** [letsplayseattle.org](https://letsplayseattle.org) (Pickleball Equity Project page)

---

## Project Overview

The Pickleball Equity Project measures how accessible youth pickleball programs are across the greater Seattle area. It answers four key questions:

1. What is the current state of coverage? Is household income correlated with access?
2. Which zip codes have more access and which have less?
3. What is the headroom (how many underserved youth remain)?
4. How does coverage break down by age group (elementary, middle, high school)?

The dashboard visualizes coverage scores on an interactive Google Map with zip code boundaries, program location pins, and three scatter plots for strategic analysis.

---

## Tech Stack

| Component | Technology |
|---|---|
| Dashboard | HTML, CSS, JavaScript (single file: index_v4.html) |
| Map | Google Maps JavaScript API |
| Data Source | Google Sheets (published as CSV) |
| CSV Parsing | Papa Parse (loaded from CDN) |
| Zip Code Boundaries | GeoJSON from seattleio/seattle-boundaries-data |
| Hosting | GitHub Pages |
| Website | Squarespace (letsplayseattle.org) — embeds dashboard via iframe |
| Fonts | Google Fonts (DM Sans, Fraunces) |

---

## How The Data Flows

```
Google Sheets (spreadsheet)
    ↓ published as CSV
Dashboard (index_v4.html)
    ↓ reads CSV via Papa Parse
Google Maps + Info Panel + Scatter Plots
    ↓ hosted on
GitHub Pages → embedded in Squarespace via iframe
```

When you update data in the Google Sheet, the dashboard automatically reflects those changes (within a few minutes of the sheet being republished). No code changes needed for data updates.

---

## Google Sheets Structure

The spreadsheet has the following tabs:

### ZipCodeAnalysis (main analysis tab)
Contains 31 rows (one per zip code) with these column groups:
- **Demographics:** Zip code, neighborhood, region, youth population by age group (PreK, Elementary, Middle, High)
- **Income/Affordability:** Median household income, % low income, HUD income category
- **Programs:** Total youth PB programs, providers, coverage category
- **School Enrollment:** Elementary/Middle/High enrollment, PB school enrollment, coverage percentages
- **Coverage Scores (9 individual):** 3 age groups × 3 program types (After-School, Summer Camp, League Play)
- **Coverage Totals (3):** Elementary Total, Middle Total, High Total (each uses 30% after-school + 20% summer camp + 50% league play weighting)
- **Total Coverage Score:** Population-weighted average of the three age-group totals
- **Headroom (4):** Elementary, Middle, High, and Total underserved youth estimates
- **Drive Times:** Nearest summer camp, nearest league play (by age group) with location names and drive times

### ProgramLocations
Contains all 31 program locations with:
- Provider name, location, address, zip code, city/area
- Program type (After-School, Summer Camp, League Play)
- Age flags: Serves_Elementary, Serves_Middle, Serves_High
- Seasonal availability: Spring, Summer, Winter, Fall (with exceptions noted)
- Ages served and notes

### SchoolEnrollment
School-level enrollment data from SPS P223 February 2026 report.

### Documentation
Methodology notes and data source references.

### Raw Data Tabs
- Raw - ACS B09001 (youth population by age)
- Raw - ACS B19013 (median household income)
- Raw - ACS B19001 (income distribution brackets)

---

## CSV URLs

The dashboard reads from two published CSV URLs:

**ZipCodeAnalysis:**
```
https://docs.google.com/spreadsheets/d/e/2PACX-1vTw1QbkQmEZ4dcG1qmKYASxSW6SPL3WXyhlIc26qU9NaQXxpHxdYu1W0xQBj248-g/pub?gid=902651100&single=true&output=csv
```

**ProgramLocations:**
```
https://docs.google.com/spreadsheets/d/e/2PACX-1vSZ7nXEUTnZ4pIBKSkrwOmDDJ1n5BQdvskQ5CKemxDuonzGQGeiwbDQ9l-d73Dzfg/pub?gid=1491717735&single=true&output=csv
```

**Important:** If you create a new Google Sheet (e.g., for a new school year), you'll need to update these URLs in the `index_v4.html` file. Search for `SHEET_URL` and `PROGRAMS_URL` at the top of the JavaScript section.

---

## How To Update Data

### Adding a new program location
1. Open the Google Sheet → ProgramLocations tab
2. Add a new row with all fields (provider, location, address, zip, program type, age flags, seasons)
3. The dashboard will automatically pick up the new location within a few minutes

### Updating enrollment numbers (new school year)
1. Download the latest SPS P223 report
2. Update the SchoolEnrollment tab with new numbers
3. Update the enrollment columns in ZipCodeAnalysis (columns W-AB)
4. Coverage scores will auto-recalculate via formulas

### Adding a new zip code
1. Add a new row to ZipCodeAnalysis with all demographic data from ACS Census
2. Collect drive times from Google Maps (3:30 PM Wednesday for after-school, 9 AM weekday for summer camp, Sunday 10 AM for league play)
3. Add the zip code center coordinates to the `ZIP_CENTERS` object in index_v4.html
4. Copy formulas from an existing row for all calculated columns

### Changing coverage score weights
The current weighting is 30% After-School, 20% Summer Camp, 50% League Play. To change this:
1. Update the formulas in columns BI, BJ, BK (Elementary/Middle/High Total Score)
2. The formula structure is: `=(AfterSchool × 0.3) + (SummerCamp × 0.2) + (LeaguePlay × 0.5)`
3. Change the decimal weights as needed (must sum to 1.0)

### Important: Number formatting
When updating numeric columns in Google Sheets, make sure numbers do NOT have comma separators (e.g., use 5154 not 5,154). Commas break the CSV parsing. To fix: select the column → Format → Number → Custom number format → type `0` → Apply.

After making data changes, if the published CSV doesn't update automatically:
1. File → Share → Publish to web
2. Click "Published content & settings"
3. Click "Republish"

---

## How To Deploy Code Changes

### Prerequisites
- Git installed on your computer
- GitHub Personal Access Token for the pickleballforwardfoundation account

### Steps
1. Edit `index_v4.html` in any text editor (VS Code recommended)
2. Save the file
3. Test locally:
   ```
   cd /path/to/pickleball-equity-project
   python3 -m http.server 8000
   ```
   Open `http://localhost:8000/index_v4.html` in your browser
4. Push to GitHub:
   ```
   git add .
   git commit -m "Description of what you changed"
   git push
   ```
5. Wait 2-3 minutes for GitHub Pages to update
6. If the Squarespace page doesn't update, add or increment the version number in the iframe URL (e.g., `?v=4` to `?v=5`)

---

## Account Access

| Account | Purpose | URL |
|---|---|---|
| GitHub (pickleballforwardfoundation) | Hosts dashboard code | github.com/pickleballforwardfoundation |
| Google Cloud (My First Project) | Google Maps API key | console.cloud.google.com |
| Google Sheets | Data source | Shared with Dr. Shih as Owner |
| Squarespace | Website hosting | dragonfly-gerbil-jwdb.squarespace.com |

### Google Maps API Key
The API key is in the `index_v4.html` file. It is restricted to only work on these domains:
- `http://localhost:8000/*` (local development)
- `https://sagar073.github.io/*` (original developer)
- `https://sagarmittal.me/*` (original developer)
- `https://pickleballforwardfoundation.github.io/*` (PFF GitHub Pages)
- `https://letsplayseattle.org/*` (PFF website)

To add a new domain: Google Cloud Console → APIs & Services → Credentials → click the API key → add the new domain under Website restrictions.

### Squarespace Embed
The dashboard is embedded on the "Pickleball Equity Project" page using this iframe code:
```html
<iframe src="https://pickleballforwardfoundation.github.io/pickleball-equity-project/index_v4.html?v=1" width="100%" height="3000" style="border:none; border-radius:8px;" loading="lazy"></iframe>
```

---

## Methodology

### Coverage Score (per age group)
Each age group (Elementary, Middle, High) gets a total score from 0-100 combining three program types:
- **After-School (30% weight):** Enrollment-based — percentage of students at schools with pickleball programs, adjusted by months of operation
- **Summer Camp (20% weight):** Proximity-based — drive time to nearest summer camp serving that age group
- **League Play (50% weight):** Proximity-based — drive time to nearest league serving that age group

### Proximity Scoring Tiers
| Drive Time | Score |
|---|---|
| 0-20 minutes | 100 |
| 20-30 minutes | 75 |
| 30-40 minutes | 50 |
| 40+ minutes | 0 |

### Total Coverage Score
Population-weighted average of the three age-group scores:
```
= ((Elem Score × Elem Pop) + (Middle Score × Middle Pop) + (High Score × High Pop)) / (Elem Pop + Middle Pop + High Pop)
```

### Headroom (Underserved Youth)
Estimated number of underserved youth per age group:
```
= ((100 - Age Group Score) / 100) × Age Group Population
```

### Well-Served Threshold
A score of 70 or above indicates a zip code is "well-served." This threshold was set by PFF leadership.

### Drive Time Measurement Conditions
- After-school: Wednesday 3:30 PM (typical after-school pickup time)
- Summer camp: Weekday 9:00 AM
- League play: Sunday 10:00 AM

---

## Data Sources

| Source | Data | Year |
|---|---|---|
| US Census ACS (Table B09001) | Youth population by age group | 2019-2023 5-year estimates |
| US Census ACS (Table B19013) | Median household income | 2019-2023 5-year estimates |
| US Census ACS (Table B19001) | Income distribution brackets | 2019-2023 5-year estimates |
| HUD FY2024 | Area Median Income categories for King County | 2024 |
| Seattle Public Schools P223 | School enrollment by grade | February 2026 |
| Google Maps | Drive times between zip codes and program locations | Measured March-April 2026 |
| seattleio/seattle-boundaries-data | Zip code boundary GeoJSON | 2010 Census ZCTA |

---

## Key Findings

- 17 of 31 zip codes have zero after-school pickleball programs
- 0% middle and high school after-school coverage citywide across all providers
- Coverage drops by age: Avg Elementary ~63.9, Middle ~58.8, High ~39.5
- 98118 (Rainier Valley) is the largest gap with 4,277 elementary students and 0% after-school coverage
- South Seattle zip codes have better league play access; North Seattle has better after-school access

---

## Future Improvements

- Add 98155 (Shoreline/Lake Forest Park) to the analysis — has significant youth population
- Enable Google Cloud billing to access Data-driven Styling for cleaner zip code boundaries (no water overlap)
- Add middle and high school after-school programs as PFF expands
- Update to 2024 ACS data when available
- Add seasonal timeline visualization showing coverage by month

---

## Credits

**Analysis & Development:** Sagar Mittal, Business Intelligence Intern (January - April 2026)

**Supervision:** Dr. Ta-Ming Shih, Director, Pickleball Forward Foundation

**Contact:** hello@letsplayseattle.org
