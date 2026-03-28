# Board Games Data Visualization

This repository contains three interactive visualizations for board games data. Each visualization explores different aspects of board game ratings and relationships.

## Projects

### 1. Force-Directed Graph Layout
**Directory:** `Force-directed-graph-layout/`

A network visualization that displays board games as nodes connected by edges based on similarity or relationships. The force-directed layout algorithm positions games to minimize overlap and show clusters of related games.

**Files:**
- `force-directed-graph-layout.html` - Interactive HTML visualization
- `board_games.csv` - Dataset containing board game information

**How to Use:**
1. Open `force-directed-graph-layout.html` in a web browser
2. Click and drag nodes to explore the network
3. Hover over nodes to see game details

---

### 2. Interactive Visualization
**Directory:** `Interactive-Visualization/`

An interactive dashboard displaying average ratings of board games. This visualization allows you to explore rating distributions and filter games by various criteria.

**Files:**
- `interactive-visualization.html` - Interactive HTML dashboard
- `average-rating.csv` - Dataset with average rating metrics

**How to Use:**
1. Open `interactive-visualization.html` in a web browser
2. Interact with filters and controls to explore different aspects of game ratings
3. Use the visualization to identify top-rated games and rating trends

---

### 3. Line Charts
**Directory:** `Line-Charts/`

Time-series visualization showing board game ratings trends over time. This chart helps identify how game ratings have evolved and what factors influence rating changes.

**Files:**
- `line-charts.html` - Interactive HTML chart
- `boardgame_ratings.csv` - Dataset with ratings over time

**How to Use:**
1. Open `line-charts.html` in a web browser
2. Observe the rating trends for different games
3. Compare multiple games by their rating trajectories

---

## Getting Started

### To View Locally:
1. Clone or download this repository
2. Navigate to any of the visualization folders
3. Open the `.html` file in your web browser

### To Use in GitHub:
Each visualization is self-contained with its HTML and corresponding CSV data file. You can:
- Deploy the HTML files directly to GitHub Pages
- Share individual visualization folders
- Integrate the data and visualizations into other projects

## Technologies Used

- **HTML5** - Page structure and interactivity
- **D3.js** - Data-driven visualization library
- **CSV** - Data format for storing game information

## Data

The visualizations use board game datasets in CSV format. Each dataset contains different metrics:
- Board game names, ratings, and metadata
- Average rating statistics
- Historical rating trends

---

For questions or improvements, feel free to submit issues or pull requests.
