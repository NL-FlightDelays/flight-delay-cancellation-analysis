# Flight Delay and Cancellation Analysis

## 1. What problem does this solve?

Identify flights with elevated arrival-delay risk using
scheduled flight information so that travellers, airlines
and airport operations teams can prepare for potential
disruptions before departure.

The primary business KPI is the airline-month arrival
delay rate, supported by cancellation rate, delay severity
and recorded delay-cause contributions.

A flight is classified as delayed when its arrival delay
is greater than or equal to 15 minutes.

The arrival-delay rate is calculated using eligible completed
flights with known arrival outcomes. Cancelled and diverted
flights are excluded from this denominator.

## 2. What is the business impact?

At the 20% maximum-F1 warning threshold, the
model catches approximately 68.5% of delayed
flights. Based on the historical March 1–9, 2015 test
volumes scaled to 30 days and an assumed average of
100 passengers per flight, it could provide
early warning to approximately
8.4 million
correctly warned passenger-flight exposures per month.

However, approximately
16.5 million
passenger-flight exposures would receive false warnings.

| Metric | Result |
|---|---:|
| Delay detection rate (Recall) | 68.52% |
| Warning reliability (Precision) | 33.84% |
| False alarm share | 66.16% |
| Correct flight delay warnings | 25,246 |
| False flight delay warnings | 49,364 |
| Missed flight delays | 11,597 |
| Correct no-warning predictions | 49,649 |
| Total warnings generated | 74,610 |
| Test observation period (days) | 9 |
| Estimated correctly warned passenger-flight exposures per 30 days | 8,415,333 |
| Estimated falsely warned passenger-flight exposures per 30 days | 16,454,667 |

Passenger exposure estimates assume 100
passengers per flight and consistent daily flight volumes
and model performance over a 30-day period.

These estimates do not represent actual unique passengers,
prevented delays or realized financial savings.

The substantial false alarm share highlights the importance
of balancing delay detection with passenger warning reliability
before operational deployment.

## 3. What did you do?

### Data Understanding and Preparation

- Audited and integrated three raw CSV datasets.
- Assessed data quality and structural missingness.
- Validated duplicate records and reference integrity.
- Validated flight timestamps and operational outcomes.
- Standardised flight times and calendar information.
- Created analytical features for subsequent analysis.
- Maintained a structured data cleaning log.
- Developed reusable KPI calculation functions.
- Validated record retention after dataset integration.

### Exploratory and Diagnostic Analysis

- Evaluated airline-month arrival delay rates.
- Analysed airport, airline and route performance.
- Examined hourly, weekday and distance-based delay patterns.
- Investigated flight cancellation reasons.
- Analysed arrival-delay severity and recorded causes.
- Evaluated departure delay and arrival delay relationships.
- Investigated flight delay recovery patterns.
- Assessed adjusted operational risk.
- Evaluated business hypotheses using observed data.
- Assessed sensitivity to the potentially incomplete final day.

### Predictive Modelling and Evaluation

- Developed a smoothed historical risk prediction model.
- Used scheduled information available before departure.
- Applied chronological training, validation and testing.
- Selected model configurations using validation data.
- Compared baseline and blended prediction models.
- Evaluated classification and ranking performance.
- Assessed probability calibration.
- Compared alternative warning policies.
- Evaluated daily model performance stability.
- Developed a reusable individual flight prediction function.
- Exported model lookup tables and configuration settings.
- Estimated potential passenger communication impact.

### Tableau Dashboard

- Created an interactive operational performance dashboard.
- Displayed headline KPIs and high-risk routes on the first view.
- Added month, airline, origin and destination filters.
- Created a Tableau story communicating the key findings.
- Created a historical flight-level risk prediction worksheet.

## 4. What are the key findings?

### Operational Performance

| Metric | Result |
|---|---:|
| Total scheduled flights | 1,048,575 |
| Eligible completed flights | 1,005,504 |
| Delayed flights | 228,528 |
| Cancelled flights | 40,527 |
| Diverted flights | 2,544 |
| Overall arrival delay rate | 22.73% |
| Overall cancellation rate | 3.86% |
| Average delay among delayed flights | 58.42 minutes |

### Predictive Model Performance

| Metric | Result |
|---|---:|
| Accuracy | 55.13% |
| Recall | 68.52% |
| Precision | 33.84% |
| False alarm share | 66.16% |
| F1-score | 0.4530 |
| Brier score | 0.1949 |
| Hour-only baseline F1-score | 0.4397 |
| Blended risk model F1-score | 0.4530 |
| Hour-only ROC AUC | 0.5845 |
| Blended model ROC AUC | 0.6289 |
| Hour-only Average Precision | 0.3197 |
| Blended model Average Precision | 0.3640 |
| Mean predicted delay risk | 21.07% |
| Observed test delay rate | 27.12% |
| Calibration gap (percentage points) | -6.05 |

The blended risk model improves F1-score compared with the hour-only baseline.

The calibration gap is calculated as mean predicted risk
minus the observed delay rate. A negative value indicates
overall underestimation of arrival-delay risk.

### Warning Policy Comparison

| Metric | Maximum F1 | Conservative |
|---|---:|---:|
| Classification threshold | 0.20 | 0.25 |
| Correct warnings | 25,246 | 11,657 |
| False warnings | 49,364 | 17,884 |
| Missed delays | 11,597 | 25,186 |
| Recall | 68.52% | 31.64% |
| Precision | 33.84% | 39.46% |
| Warning rate | 54.92% | 21.74% |

The conservative warning policy illustrates the operational
trade-off between reducing unnecessary passenger warnings
and maintaining sufficient delay detection.

The conservative 25% classification threshold was selected
using the 25% validation warning-rate cap. Its observed
test warning rate was 21.74%, but the cap is not guaranteed
to hold in future datasets.

### Key Analytical Insights

- Evening flights recorded a delay rate of 28.57%, compared
  with 16.60% for morning flights.

- Late aircraft and airline-related causes accounted for
  70.40% of recorded delay minutes.

- Weather accounted for 69.73% of cancellations.

- Frontier and American Eagle remained 12.00 and 7.21
  percentage points above expected delay rates after
  adjustment, respectively.

- Chicago O'Hare recorded the highest number of delayed
  flights among origin airports (17,148).

- MCO–TTN recorded the highest arrival delay rate (64.86%),
  followed by ORD–CHO (63.56%), among routes with at least
  100 eligible completed flights.

- 80.79% of flights departing at least 15 minutes late
  also arrived late, making advance warning important.

- The blended risk model achieved a ROC AUC of
  0.629, compared with 0.585
  for the hour-only baseline.

- Substantial false warnings and imperfect probability
  calibration limit readiness for operational deployment.

## 5. What should someone do about it?

| Priority | Recommended Action | Success Measurement |
|---|---|---|
| 1 | Investigate aircraft rotation and turnaround efficiency. | Airline-month delay rate and late-aircraft delay minutes. |
| 2 | Investigate high-risk routes, prioritising routes with high delayed-flight volume. | Delayed-flight volume and arrival delay rate. |
| 3 | Review scheduling during high-risk departure periods. | Hourly delay rate and evening-to-morning delay gap. |
| 4 | Improve weather-related disruption contingency planning. | Cancellation rate and weather-related cancellation count. |
| 5 | Pilot the conservative warning policy before broad passenger alerts. | Precision, recall, false alarm share and customer feedback. |
| 6 | Obtain recent full-year flight and operational data. | Out-of-time model performance and calibration. |
| 7 | Incorporate live weather and inbound aircraft status into the model. | Out-of-time ranking performance and calibration. |

## Interactive Tableau Dashboard

The dashboard provides airline operators and business
stakeholders with an interactive view of flight performance.

### Dashboard Features

- Four headline KPIs: total scheduled flights, arrival
  delay rate, cancellation rate and average delay among
  delayed flights.
- Top 10 high-risk routes.
- Arrival delay rates by airline.
- Monthly airline delay trends.
- Hourly arrival delay patterns.
- Weekday-hour delay heatmap.
- Top 10 origin airports by delayed flights.
- Contribution of recorded delay causes.
- Cancellation reason distribution.

### Interactive Filters

- Month
- Airline
- Origin Airport
- Destination Airport

The headline findings refer to the overall unfiltered
dataset. The route ranking and weekday-hour heatmap
include only groups with at least 100 eligible completed
flights. March 2015 contains partial-month data (1–10 March).

[View Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/sinchana.k7399/viz/Book1_17984706411180/FlightDelayandCancellationDashboard)

## Project Limitations

### Data Limitations

- The dataset covers January 1 to March 10, 2015.
- March 10 may be incomplete and is excluded from model testing.
- The observation period does not capture full-year seasonality.
- Historical patterns may not represent current airline operations.
- Actual passenger occupancy, airport capacity and real-time
  operational information are unavailable.
- Scheduled flight volume is an indirect indicator of
  operational workload rather than actual airport congestion.
- Recorded delay causes and statistical associations do not
  establish causal relationships.

### Model Limitations

- Predictions rely on historical flight patterns rather than
  real-time operational information.
- Arrival-delay predictions are conditional on eligible
  flight completion.
- Cancellation and diversion risks are not predicted separately.
- The short chronological test period limits conclusions
  about long-term model stability.
- March data was previously examined during an earlier
  model iteration and is not a completely untouched benchmark.
- Probability calibration and warning reliability require
  further improvement before operational deployment.
- Previously unseen feature combinations rely on the
  training-period baseline probability.
- Individual flight risk estimates are illustrative and
  do not represent live flight forecasts.

### Business Assumptions

- The candidate model configurations, classification threshold
  grid and 25% validation warning cap are analyst-defined.
- Passenger exposure estimates assume 100
  passengers per flight.
- Monthly estimates assume consistent daily flight volumes
  and predictive performance.
- Estimated exposures do not represent unique passengers,
  avoided disruptions or realized financial savings.

## Dataset Information

The project uses three CSV datasets containing historical
flight operations and airline and airport reference information.

| Dataset | Description |
|---|---|
| flights.csv | Historical flight schedules, actual operations, arrival delays, cancellations and recorded delay causes. |
| airlines1.csv | Airline IATA reference codes and corresponding airline names. |
| airports1.csv | Airport IATA reference codes, airport names and geographical attributes. |

Source dataset download link to be added.

### Dataset Coverage

- Total flight records: 1,048,575
- Start date: 01 January 2015
- End date: 10 March 2015
- Unique airlines: 14
- Airport reference records: 322
- Airport reference codes: 322

### Chronological Model Development

| Dataset | Start Date | End Date | Flight Records |
|---|---|---|---:|
| Training | 01 Jan 2015 | 31 Jan 2015 | 457,013 |
| Validation | 01 Feb 2015 | 28 Feb 2015 | 407,663 |
| Testing | 01 Mar 2015 | 09 Mar 2015 | 135,856 |

Model configurations and classification thresholds were
selected using validation data. The selected configuration
was evaluated on the subsequent chronological test period.

## Project Deliverables

- [Jupyter Notebook](NL_FlightDelays.ipynb)
- [Final PDF Report](NL_FlightDelays.pdf)
- [Interactive Tableau Dashboard](https://public.tableau.com/app/profile/sinchana.k7399/viz/Book1_17984706411180/FlightDelayandCancellationDashboard)
- [Original Flight Dataset](https://github.com/NL-FlightDelays/flight-delay-cancellation-analysis/releases/download/v1.0/flights.csv)
- [Cleaned Flight Dataset](https://github.com/NL-FlightDelays/flight-delay-cancellation-analysis/releases/download/v1.0/enhanced_cleaned_flights.csv)
- [Tableau Dashboard Dataset](https://github.com/NL-FlightDelays/flight-delay-cancellation-analysis/releases/download/v1.0/Tableau_Flight_Dashboard.csv)
- [Data Cleaning Log](enhanced_cleaning_log.csv)
- [Historical Flight Risk Predictions](Tableau_Flight_Risk_Predictions.csv)

## How to Run This Project

1. Clone the GitHub repository:

   ```bash
   git clone https://github.com/NL-FlightDelays/flight-delay-cancellation-analysis.git
   cd flight-delay-cancellation-analysis
   ```

2. Download [flights.csv](https://github.com/NL-FlightDelays/flight-delay-cancellation-analysis/releases/download/v1.0/flights.csv).

3. Place it in the same folder as [NL_FlightDelays.ipynb](NL_FlightDelays.ipynb), [airlines1.csv](airlines1.csv) and [airports1.csv](airports1.csv).

4. Install the required Python libraries:

   ```bash
   pip install -r requirements.txt
   ```

5. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

6. Open [NL_FlightDelays.ipynb](NL_FlightDelays.ipynb).

7. Restart the kernel and run all cells sequentially.

## Tools and Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook
- Tableau Public

## Overall Conclusion

This project provides a structured, data-driven approach
to understanding flight delays and cancellations.

The exploratory and diagnostic analyses identify operational
patterns and areas requiring further investigation.

The predictive model demonstrates how historical scheduled
flight characteristics can support advance arrival-delay
risk assessment.

The blended risk model achieves a recall of 68.52%,
precision of 33.84% and an ROC AUC of
0.6289 on the chronological evaluation dataset.

Alternative warning policies highlight the trade-off between
identifying delayed flights and minimizing unnecessary
passenger alerts.

The findings provide a foundation for operational prioritization,
passenger communication and disruption monitoring. However,
recent operational data, additional predictive features,
improved probability calibration and independent out-of-time
validation are required before real-world deployment.
