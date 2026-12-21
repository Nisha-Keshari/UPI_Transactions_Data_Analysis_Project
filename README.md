# UPI Transactions Data Analysis (Power BI)

An interactive **Power BI Desktop** reporting project analysing UPI transaction amounts and remaining balances across cities, months, user segments, and payment attributes[span_8](start_span)[span_8](end_span)[span_9](start_span)[span_9](end_span)[span_10](start_span)[span_10](end_span)[span_11](start_span)[span_11](end_span).

## Dashboard Overview

- **Page 1 — Trend & View Switcher (`Line Chart`):** Tracks `Sum of Amount` by month (`Transactions by Month [Line]2024`) with quick navigation buttons for switching between Amount and Remaining Balance views (line and column chart states)[span_12](start_span)[span_12](end_span).
- **Page 2 — Breakdown Matrix:** Compares `Amount` and `RemainingBalance` across months and cities (including Bengaluru, Delhi, Hyderabad, and Mumbai) with conditional formatting and synced slicers[span_13](start_span)[span_13](end_span)[span_14](start_span)[span_14](end_span).
- **Interactive Slicers:** Filter dynamically by:
  - `BankNameSent` and `BankNameReceived`[span_15](start_span)[span_15](end_span)[span_16](start_span)[span_16](end_span)
  - `Age Groups` and `Gender`[span_17](start_span)[span_17](end_span)[span_18](start_span)[span_18](end_span)
  - `MerchantName` and `Purpose`[span_19](start_span)[span_19](end_span)[span_20](start_span)[span_20](end_span)
  - `PaymentMethod` and `DeviceType`[span_21](start_span)[span_21](end_span)[span_22](start_span)[span_22](end_span)
  - `City` and `TransactionType`[span_23](start_span)[span_23](end_span)[span_24](start_span)[span_24](end_span)

## Data & Workflow Implemented

Built using the **Import** storage mode on the `UPI Transactions` table, covering the end-to-end workflow from Section 25 (*Power BI Project 3: UPI Transactions Data Analysis*)[span_25](start_span)[span_25](end_span)[span_26](start_span)[span_26](end_span)[span_27](start_span)[span_27](end_span)[span_28](start_span)[span_28](end_span):

1. Loaded raw data into Power BI Desktop and ran **data profiling**[span_29](start_span)[span_29](end_span)[span_30](start_span)[span_30](end_span)[span_31](start_span)[span_31](end_span)[span_32](start_span)[span_32](end_span).
2. Added a report page and engineered an **Age Group** column[span_33](start_span)[span_33](end_span)[span_34](start_span)[span_34](end_span)[span_35](start_span)[span_35](end_span)[span_36](start_span)[span_36](end_span).
3. Sized, positioned, formatted, and **synced slicers** across pages[span_37](start_span)[span_37](end_span)[span_38](start_span)[span_38](end_span)[span_39](start_span)[span_39](end_span)[span_40](start_span)[span_40](end_span).
4. Created **Line Chart** and **Matrix** visuals with **conditional formatting**[span_41](start_span)[span_41](end_span)[span_42](start_span)[span_42](end_span)[span_43](start_span)[span_43](end_span)[span_44](start_span)[span_44](end_span).
5. Configured **bookmarks** to toggle between Transactions (Amount) and Remaining Balance views[span_45](start_span)[span_45](end_span)[span_46](start_span)[span_46](end_span)[span_47](start_span)[span_47](end_span).

## Repository Structure

```text
├── UPI Transactions Data Analysis.pbix   # Power BI report file
├── screenshots/
│   ├── page1-trend-view.png
│   └── page2-matrix-view.png
└── README.md
```

## How to View

1. Download or clone the repository.
2. Open the `.pbix` file in **Power BI Desktop**.
3. Click **Refresh** if you connect an updated source file (note: local file paths may need remapping on another machine).

## Notes & Next Improvements

- Add a brief **Data Dictionary** section (currency, date coverage, and source caveats).
- Verify any custom DAX measures or calculated columns in a dedicated **Key Takeaways** table once finalised.
-
