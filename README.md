# Risk & Insurance Consultants - AI Survey Dashboard

Interactive dashboard displaying AI readiness and adoption survey results for Risk & Insurance Consultants.

## 📊 Dashboard Overview

- **Total Responses**: 40 survey responses
- **Departments**: Leadership (8), Production/Sales (5), Support/Account Management (27)
- **Survey Period**: November 2025

## 🚀 Quick Start

### View Locally

1. **Simply double-click `index.html`** to open in your default browser
2. That's it! All data is embedded directly in the HTML file - no server required
3. Click "View Key Insights" to see strategic analysis and recommendations

### Deploy to GitHub Pages

1. Create a new GitHub repository
2. Upload all files maintaining the directory structure:
   ```
   risk-insurance-dashboard/
   ├── index.html
   ├── data/
   │   └── data-combined.json
   └── assets/
       └── images/
           └── logo.png
   ```
3. Go to repository Settings → Pages
4. Select branch (usually `main`) and root folder
5. Save and wait for deployment
6. Your dashboard will be live at: `https://[username].github.io/[repo-name]/`

## 📁 Directory Structure

```
risk-insurance-dashboard/
├── index.html                 # Main dashboard with charts
├── insights.html              # Key insights & strategic analysis
├── survey-data-combined.csv   # Downloadable survey data
├── data/
│   └── data-combined.json     # Combined survey data (40 responses)
├── assets/
│   ├── images/
│   │   └── logo.png          # Risk & Insurance logo
│   ├── css/                  # (Reserved for future use)
│   └── js/                   # (Reserved for future use)
└── README.md                 # This file
```

## 🎨 Features

### Interactive Dashboard (index.html)
- **Department Filter**: View all departments or drill down into specific teams
- **Key Metrics**: Total responses, average comfort level, daily/weekly usage statistics
- **Smart Chart Display**: Charts automatically hide/show based on filter selection

### Visualizations (11 Interactive Charts)
1. **AI Usage Frequency** - How often team members use AI
2. **Organizational AI Usage Status** - Current adoption state
3. **Frequency of Use by Department** - Usage patterns by team
4. **Frequency of Use by Age Group** - Generational usage patterns
5. **Most Used AI Tools** - Tool adoption across organization
6. **Department Distribution** - Responses by department
7. **Age Range Distribution** - Demographics of respondents
8. **Comfort Levels** - Self-reported comfort with digital tools
9. **Top 60-Day AI Priorities** - Implementation priorities
10. **Top Concerns About AI** - Barriers to adoption
11. **Insurance-Specific Use Case Themes** - Industry applications

### Key Insights Page (insights.html)
Strategic analysis and recommendations including:
- Overall readiness assessment
- Department-specific patterns and opportunities
- Informal adoption opportunities to scale
- Risk mitigation strategies for top concerns
- Clear priorities for immediate implementation
- Insurance-specific application opportunities
- Recommended next steps and action items

**Why It Matters**: The insights page answers "So what?" by providing context, interpretation, and strategic recommendations based on the survey data.

## 🎨 Design

- **Primary Color**: `#2B4C7E` (Professional Blue)
- **Font**: System fonts for optimal performance
- **Charts**: Chart.js for interactive visualizations
- **Responsive**: Mobile-friendly design

## 📊 Data Source

Survey data collected via Typeform in November 2025, covering:
- AI tool familiarity and usage patterns
- Comfort levels with digital tools
- Organizational AI adoption status
- Concerns and priorities
- Industry-specific use cases

## 🛠 Technology Stack

- HTML5
- CSS3
- JavaScript (Vanilla)
- Chart.js v4.4.0 (CDN)

## 📝 Notes

- **All survey data is embedded directly in the HTML** - no external files needed
- Dashboard is completely self-contained (except Chart.js CDN for charts)
- Works offline after initial Chart.js library load
- No backend or web server required
- Privacy-friendly - no tracking or analytics
- Easy to share - just send the single index.html file

## 🔄 Updates

To update the dashboard with new data:
1. Place new survey CSV files in the `00-data/` folder
2. Run the hardcode script: `python hardcode_dashboard.py` (see tools folder)
3. The script will regenerate the HTML with updated embedded data
4. Open the updated index.html in your browser

## 📧 Contact

For questions or support, contact Risk & Insurance Consultants.
