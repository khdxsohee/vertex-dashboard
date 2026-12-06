
# Vertex CRM Dashboard

A clean, modern, and responsive CRM dashboard built with vanilla HTML, CSS, and JavaScript. Designed to avoid the "generic AI-generated" look by using a professional SaaS color palette, realistic data, and subtle UI details.

<img width="1352" height="768" alt="image" src="https://github.com/user-attachments/assets/0e9c62b5-75e1-4cd2-91c4-2bdacd3ae87d" />


## ✨ Features

- **Modern SaaS Design:** Clean typography (Inter font), subtle shadows, and a professional Navy/Blue/Teal color palette.
- **Fully Responsive:** Adapts seamlessly from desktop (4-column KPIs) to tablet (2-column) and mobile (1-column) layouts.
- **Interactive Charts:** Powered by [Chart.js](https://www.chartjs.org/):
  - **Revenue vs. Target:** Dual-line chart with custom tooltips and currency formatting.
  - **Pipeline Breakdown:** Doughnut chart with a centered total value.
- **Realistic Data:** Uses real-world company names (Acme Corp, Globex, Initech) and realistic deal values instead of generic placeholders.
- **Conversion Funnel:** Pure CSS horizontal bar chart for visualizing lead-to-deal conversion.
- **Zero Build Tools:** No npm, webpack, or frameworks required. Just open the file in a browser.

## 🚀 Quick Start

1. **Download or Clone** this repository.
2. Open the `index.html` file in any modern web browser (Chrome, Firefox, Safari, Edge).
3. That's it! No installation or local server required.

```bash
# Optional: If you want to serve it locally
npx serve .
# or
python -m http.server
```

## 📁 Project Structure

```
vertex-crm-dashboard/
│
├── index.html          # Complete dashboard (HTML + CSS + JS)
└── README.md           # Project documentation
```

> **Note:** The CSS and JavaScript are intentionally kept inline within `index.html` for easy portability. For a production build, it is recommended to split them into `styles.css` and `app.js`.

## 🎨 Design System

| Token | Value | Usage |
|-------|-------|-------|
| `--bg-color` | `#F4F7F9` | Page background |
| `--card-bg` | `#FFFFFF` | Card surfaces |
| `--text-main` | `#1E293B` | Headings & primary text |
| `--text-muted` | `#64748B` | Secondary text & labels |
| `--primary-navy` | `#1E293B` | Brand color, buttons, primary chart lines |
| `--primary-blue` | `#3B82F6` | Accent color, funnel leads |
| `--accent-teal` | `#14B8A6` | Pipeline negotiation segment |
| `--accent-red` | `#F87171` | Negative trends / losses |
| `--radius-md` | `12px` | Card border radius |

**Typography:** [Inter](https://fonts.google.com/specimen/Inter) (Google Fonts) — weights 400, 500, 600, 700.

## 🛠️ Tech Stack

- **HTML5** — Semantic markup
- **CSS3** — CSS Variables, Flexbox, CSS Grid, Media Queries
- **JavaScript (ES6)** — Chart.js configuration and data rendering
- **Chart.js v4** — Via CDN (`https://cdn.jsdelivr.net/npm/chart.js`)

## 📊 Data Customization

To update the dashboard data, edit the following sections inside `index.html`:

### KPI Cards
Search for `<div class="kpi-card">` and update the `.kpi-value` and `.kpi-trend` text.

### Charts
Locate the `<script>` tag at the bottom of the file:

```javascript
// Revenue Line Chart
data: [420000, 480000, 460000, 590000, 620000, 750000],

// Pipeline Donut Chart
data: [35, 25, 20, 20], // Percentages
```

### Recent Deals Table
Update the `<tbody>` rows inside the `.table-card` section.

## 📱 Browser Support

| Browser | Version |
|---------|---------|
| Chrome | 90+ |
| Firefox | 88+ |
| Safari | 14+ |
| Edge | 90+ |

## 🤝 Contributing

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

## 📄 License

This project is open-source and available under the [MIT License](https://opensource.org/licenses/MIT).

## 🙏 Acknowledgements

- [Chart.js](https://www.chartjs.org/) for the lightweight charting library.
- [Google Fonts](https://fonts.google.com/) for the Inter typeface.
- Inspired by modern SaaS dashboards like Linear, Vercel, and Stripe.

---

**Built with ❤️ for clean, professional UI design.**
