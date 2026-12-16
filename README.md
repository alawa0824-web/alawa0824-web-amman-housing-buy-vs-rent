# Amman Residential Market Analysis: Buy vs. Rent Comparison Across Six Districts

Exploratory analysis of apartment asking sale prices, monthly asking rents, floor areas, and furnishing mix across six sampled Amman districts (**Abdoun, Khalda, Tla al Ali, Jubaiha, Shafa Badran, and Tabarboor**) based on cleaned OpenSooq asking listings (`148` rental listings; `155` sale listings).

## Key Findings
- **Top & Bottom Benchmarks:** Abdoun leads both segments at `7.11 JOD/sqm` (median rent) and `893.13 JOD/sqm` (median sale), while Tabarboor ranks sixth in both (`2.28 JOD/sqm` and `399.43 JOD/sqm`).
- **Mid-Market Rank Shifts:** Tla al Ali ranks third in median sale asking rate (`578.31 JOD/sqm`) but drops to fifth in median rental asking rate (`3.12 JOD/sqm`), whereas Jubaiha (`3.66 JOD/sqm`) and Shafa Badran (`3.20 JOD/sqm`) rank third and fourth in rent.
- **Furnishing Mix Effect:** Furnished rentals have a higher median asking rate than unfurnished rentals (`4.37` vs. `2.17 JOD/sqm`), partly reflecting neighborhood composition and smaller typical rental floor areas.

## Methodology & Metric Notes
- Per-square-meter asking rates (`JOD/sqm`) and medians (`50%`) alongside means, standard deviations, and interquartile ranges (`IQR`) are used to compare properties across varying sizes and skewed distributions.
- Indicative asking yield is computed on a rough diagnostic basis using district-level medians:
  `Diagnostic Asking Yield = (Median Rent per sqm × 12) / Median Sale Price per sqm`

## Scope & Limitations
- Based on sampled OpenSooq asking listings across six districts (`23–28` rental listings and `25–26` sale listings per district), not closed transaction prices or a full market census.
- Small per-district sample sizes, property heterogeneity (area, building age, finishing, roof/floor attributes), and furnishing mix differences across neighborhoods make price-to-rent and yield comparisons indicative rather than exact.

## Deliverable
- Full report document: `apartments_study_report.docx`
