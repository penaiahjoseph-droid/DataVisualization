# Week 14 – Hotel Booking Visualization, Revenue Management & Hospitality Insights

## Project Overview

This project analyzes hotel booking data using Python. It focuses on booking cancellations, monthly guest arrivals, Average Daily Rate (ADR), and booking lead time. The results can help hotel management understand customer booking patterns and make better pricing and reservation decisions.

## Objectives

- Compare cancellation percentages across market segments.
- Compare cancellation rates between City Hotels and Resort Hotels.
- Visualize monthly hotel arrivals and seasonal demand.
- Analyze monthly changes in Average Daily Rate (ADR).
- Compare lead time for canceled and non-canceled reservations.
- Suggest ways to reduce cancellations and improve revenue management.

## Dataset

**Dataset file:** `hotel_bookings.csv`

The dataset should contain the hotel booking information used by the project, including columns such as:

- `hotel`
- `is_canceled`
- `market_segment`
- `arrival_date_year`
- `arrival_date_month`
- `adr`
- `lead_time`

Place the CSV file in the location expected by the code, or update the `pd.read_csv()` path to match your file location.

## Technologies Used

- **Python** – programming language
- **Pandas** – loading, cleaning, grouping, and analyzing data
- **NumPy** – numerical operations
- **Matplotlib** – creating charts
- **Seaborn** – statistical data visualization
- **Google Colab / Jupyter Notebook** – running the analysis

## Tasks Performed

### 1. Data Loading and Basic Inspection

- Loads `hotel_bookings.csv`.
- Displays the first and last rows.
- Checks dataset information and column data types.
- Removes duplicate rows.

### 2. Cancellation Analysis

- Calculates total and canceled bookings for each market segment.
- Calculates cancellation percentage for each market segment.
- Creates a bar chart showing cancellation percentages across market segments.
- Compares cancellation percentages between City Hotel and Resort Hotel.

### 3. Monthly Hotel Arrivals

- Arranges arrival months in calendar order.
- Combines arrival year and month into a date field.
- Calculates monthly arrivals for each hotel type.
- Creates a line chart to compare monthly arrival trends.

### 4. Average Daily Rate (ADR) Analysis

- Visualizes monthly ADR changes by hotel type.
- Identifies the months with the highest and lowest average ADR.
- Calculates average ADR for each hotel type.
- Creates a bar chart of average ADR by month.

### 5. Lead Time and Outlier Analysis

- Groups reservations into Canceled and Not Canceled categories.
- Creates a box plot to compare lead-time distributions.
- Uses the Interquartile Range (IQR) method to identify lead-time outliers.
- Displays the lower bound, upper bound, and number of outliers.

### 6. Revenue Management Recommendations

The analysis is used to discuss possible actions, including:

- Sending reminders and improving cancellation policies.
- Adjusting room prices during high- and low-demand periods.
- Allocating rooms based on expected guest arrivals.
- Monitoring reservations made far in advance.

## How to Run

### Option 1: Google Colab

1. Open `Week 14.ipynb` in Google Colab.
2. Upload `hotel_bookings.csv` to the Colab session.
3. Check the CSV path in the `pd.read_csv()` line. For a file uploaded to the Colab session, use the matching path, for example `hotel_bookings.csv` or `/content/hotel_bookings.csv`.
4. Run the notebook cells from top to bottom.

### Option 2: Run the Python File

1. Keep `Week 14.py` and `hotel_bookings.csv` in your project folder.
2. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn
   ```

3. Update the CSV path in `pd.read_csv()` if needed.
4. Run:

   ```bash
   python "Week 14.py"
   ```

## Important Code Check Before Running

The uploaded `Week 14.py` refers to the following names before defining them in the visible script:

- `monthly_adr`
- `valid_bookings`
- `highest_segment`

Define these variables before the cells that use them. For example, after calculating `market_analysis`, define the highest-cancellation segment with:

```python
highest_segment = market_analysis['cancellation_percentage'].idxmax()
```

Before the ADR charts and calculations, create `valid_bookings` and `monthly_adr` from the dataset. One suitable approach is:

```python
valid_bookings = df[(df['adr'] >= 0) & (df['is_canceled'] == 0)]

monthly_adr = valid_bookings.groupby(
    ['arrival_year_month', 'hotel'],
    observed=True
)['adr'].mean().reset_index()
```

The ADR line chart expects `monthly_adr` to contain `arrival_year_month`, `hotel`, and `adr` columns. Run the notebook from the beginning after adding the definitions.

## Project Files

| File | Description |
|---|---|
| `Week 14.py` | Python script for hotel booking analysis |
| `Week 14.ipynb` | Jupyter / Google Colab notebook |
| `hotel_bookings.csv` | Input dataset |
| `README.md` | Project documentation |

## Expected Outputs

When all required variables are defined and the code runs successfully, the project produces:

- Cancellation percentage summary by market segment.
- City Hotel vs Resort Hotel cancellation comparison chart.
- Monthly hotel arrival trend line chart.
- Monthly ADR line chart and ADR-by-month bar chart.
- Lead-time box plot for canceled and non-canceled bookings.
- Lead-time outlier summary.
- Revenue management recommendations printed in the output.

## Conclusion

This project uses visual analytics to study hotel booking behavior. Cancellation analysis, monthly arrival trends, ADR changes, and lead-time patterns can help hotel managers make informed decisions about pricing, room allocation, and reservation management.
