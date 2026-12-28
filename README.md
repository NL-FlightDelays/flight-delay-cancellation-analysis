# Flight Delay and Cancellation Analysis

## 1. What problem does this solve?

This analysis identifies which flights are most likely to arrive 15 or more minutes late before they depart, so operations teams can warn travellers and airline partners in advance.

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

I audited, cleaned and combined three flight datasets in Python, keeping a cleaning log, and analysed where, when and why flights are delayed or cancelled. I then built a historical delay-risk model that uses only information known before departure, trained it on January, tuned it on February and tested it on March 1–9. The findings are shared through an interactive Tableau dashboard.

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

- The blended risk model ranks flights better than the
  hour-only baseline (ROC AUC 0.629 versus 0.585), but about
  two in three of its warnings are false alarms.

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

## Model Performance

The blended risk model improves F1-score (0.4530 versus 0.4397) and ROC AUC compared with the hour-only baseline, although it catches fewer delays (recall 68.52% versus 80.05%).

### Predictive Model Performance (test period, 1–9 March 2015)

| Metric | Hour-only baseline | Blended risk model |
|---|---:|---:|
| Accuracy | 44.67% | 55.13% |
| Recall | 80.05% | 68.52% |
| Precision | 30.31% | 33.84% |
| False alarm share | 69.69% | 66.16% |
| F1-score | 0.4397 | 0.4530 |
| ROC AUC | 0.5845 | 0.6289 |
| Average Precision | 0.3197 | 0.3640 |
| Brier score | 0.1979 | 0.1949 |

### Probability Calibration (blended risk model)

| Metric | Result |
|---|---:|
| Mean predicted delay risk | 21.07% |
| Observed test delay rate | 27.12% |
| Calibration gap (percentage points) | -6.05 |

The calibration gap is calculated as mean predicted risk minus the observed delay rate. A negative value indicates overall underestimation of arrival-delay risk.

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

The conservative warning policy illustrates the operational trade-off between reducing unnecessary passenger warnings and maintaining sufficient delay detection. The conservative 25% classification threshold was selected using the 25% validation warning-rate cap. Its observed test warning rate was 21.74%, but the cap is not guaranteed to hold in future datasets.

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

## Definitions and Metrics

- **Delayed flight:** arrival delay of 15 minutes or more.
- **Eligible completed flights:** flights that were not cancelled or diverted and have a known arrival outcome. This is the denominator of the arrival delay rate.
- **Primary KPI:** the airline-month arrival delay rate.
- **Supporting KPIs:** cancellation rate (cancelled flights ÷ all scheduled flights), average delay of delayed flights, and delay-cause share.

## Dataset Information

The project uses three CSV datasets containing historical
flight operations and airline and airport reference information.

| Dataset | Description |
|---|---|
| flights.csv | Historical flight schedules, actual operations, arrival delays, cancellations and recorded delay causes. |
| airlines1.csv | Airline IATA reference codes and corresponding airline names. |
| airports1.csv | Airport IATA reference codes, airport names and geographical attributes. |

[Download the Original Flight Dataset](https://github.com/NL-FlightDelays/flight-delay-cancellation-analysis/releases/download/v1.0/flights.csv)

### Dataset Coverage

- Total flight records: 1,048,575
- Start date: 01 January 2015
- End date: 10 March 2015
- Unique airlines: 14
- Airport reference records: 322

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
