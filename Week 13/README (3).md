# Hotel Booking Demand: Understanding, Cleaning & Reservation Analytics

## Project Overview

This project explores the Hotel Booking Demand dataset using Python. It focuses on understanding hotel reservation records, checking data quality, creating useful booking features, and comparing reservation patterns between City Hotel and Resort Hotel.

The project is provided as a Python script (`week 13.py`) and a Jupyter Notebook (`week 13.ipynb`).

## Objectives

- Explore the hotel booking dataset and its columns.
- Inspect reservation cancellation, repeated guest status, and lead time.
- Identify missing values and duplicate records.
- Create features describing total stay duration and total guests.
- Calculate hotel-wise cancellation percentages.
- Compare booking patterns between City Hotel and Resort Hotel.

## Technologies Used

- **Python** – programming language
- **Pandas** – data loading, cleaning, grouping, and analysis
- **NumPy** – numerical operations
- **Matplotlib** – data visualization library
- **Seaborn** – statistical data visualization

## Dataset

**File required:** `hotel_bookings.csv`

Place the dataset in the project working directory, or update the file path in the code before running it.

The script and notebook currently load the dataset using:

```python
df = pd.read_csv("/hotel_bookings.csv")
```

For a dataset stored in the same folder as the Python file or notebook, you can change this to:

```python
df = pd.read_csv("hotel_bookings.csv")
```

## Project Tasks

### Task 1: Dataset Exploration

The code:
- Displays the first and last five records.
- Displays dataset information, shape, column names, and data types.
- Generates descriptive statistics for numerical columns.
- Examines `is_repeated_guest` and `reservation_status`.
- Summarizes the `lead_time` column.

### Task 2: Data Cleaning

The current code:
- Counts missing values in each column.
- Counts duplicate records.
- Removes duplicate records using `drop_duplicates()`.
- Checks the duplicate count again after removal.

**Note:** The uploaded Python script and notebook currently do not replace missing values in `country`, `agent`, or `company`, and do not include a complete invalid-value validation step. These can be added to complete the full assignment requirements.

### Task 3: Feature Engineering

Two new columns are created:

| Feature | Calculation |
|---|---|
| `total_stay_duration` | `stays_in_weekend_nights + stays_in_week_nights` |
| `total_guests` | `adults + children + babies` |

The code displays these new features with their source columns.

### Task 4: Reservation Analytics

The current code:
- Counts canceled reservations using `is_canceled`.
- Groups reservations by `hotel`.
- Calculates total reservations and canceled reservations for each hotel.
- Calculates cancellation percentage for each hotel.
- Compares booking counts, average lead time, average stay duration, average guest count, and average ADR between hotel types.

Cancellation percentage is calculated as:

```text
(Canceled Reservations / Total Reservations) * 100
```

### Task 5: Outlier Detection

**Not yet implemented in the uploaded Python script or notebook.**

To complete this assignment task, add IQR-based outlier detection for `lead_time` and `adr`, display their lower and upper bounds, count outliers, and explain whether the outliers should be retained, capped, or removed.

## Installation

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn
```

## How to Run

### Option 1: Jupyter Notebook

1. Open `week 13.ipynb` in Jupyter Notebook or Google Colab.
2. Upload or place `hotel_bookings.csv` in the working directory.
3. Update the dataset path if needed.
4. Run the notebook cells in order.

### Option 2: Python Script

1. Place `week 13.py` and `hotel_bookings.csv` in the same folder.
2. Update the CSV path in the script if needed.
3. Run:

```bash
python "week 13.py"
```

## Project Files

```text
Hotel-Booking-Analytics/
│
├── hotel_bookings.csv
├── week 13.py
├── week 13.ipynb
└── README.md
```

## Expected Deliverables

- Dataset exploration results.
- Duplicate record check and removal.
- Engineered columns: `total_stay_duration` and `total_guests`.
- City Hotel and Resort Hotel cancellation analysis.
- Comparison of booking patterns between hotel types.
- IQR outlier analysis for `lead_time` and `adr` (to be added to the current code).
- Cleaned dataset export (to be added if required).

## Conclusion

This project uses Pandas to explore hotel booking records, remove duplicate rows, create guest and stay-duration features, and analyze cancellation percentages and booking patterns across hotel types. Completing the missing-value handling and IQR outlier detection steps will make the implementation cover all the Week 13 assignment requirements.
