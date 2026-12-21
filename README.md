# UPI Transactions Analytics Dashboard

An interactive **Power BI** report analysing UPI transaction volumes, spending amounts, and remaining account balances across Indian cities, payment methods, and user demographics.

## Business Objective
To give stakeholders a quick, filterable way to track monthly UPI transaction trends and compare city-level spending against remaining balances without digging through raw spreadsheets.

## Report Pages

### 1. Transaction Trends
- **Monthly Trend Visual:** Tracks total transaction amounts (`Sum of Amount`) across 2024 using a dynamic line chart.
- **Interactive View Switcher:** Bookmark-powered buttons toggle cleanly between **Line Chart** and **Column Chart** views for both *Amount* and *Remaining Balance*.

### 2. City & Balance Breakdown
- **Regional Matrix:** Displays month-by-month `Amount` and `RemainingBalance` side by side across major cities including **Bengaluru, Delhi, Hyderabad, and Mumbai**.
- **Conditional Formatting:** Highlights high and low values instantly for faster visual comparison.

## Interactive Filters (Synced Across Pages)
Both pages share a consistent, synced slicer panel so users can slice the entire report by:
- **Banks:** `BankNameSent`, `BankNameReceived`
- **Demographics:** `Age Groups` (derived column), `Gender`, `City`
- **Transaction Details:** `MerchantName`, `Purpose`, `PaymentMethod`, `DeviceType`, `TransactionType`

## Technical Highlights
- **Tool:** Power BI Desktop (Import Mode)
- **Data Prep:** Data profiling and custom `Age Groups` segmentation
- **Interactivity:** Cross-page synced slicers, bookmark navigation, and conditional formatting

## Getting Started
1. Clone or download this repository.
2. Open `UPI Transactions Data Analysis.pbix` in **Power BI Desktop**.
3. Use the top slicer panel to filter metrics and the navigation buttons on Page 1 to switch visual states.

## Preview
| Transaction Trends | City & Balance Breakdown |
| :---: | :---: |
| ![Transaction Trends](screenshots/transaction-trends.png) | ![City & Balance Breakdown](screenshots/city-balance-breakdown.png) |
