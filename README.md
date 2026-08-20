# Smart Health Insights

A simple fitness and health data analysis project built using **Python, Pandas, NumPy, Matplotlib, and Tkinter**.

The project uses Fitbit fitness-tracker datasets to analyze daily activity, steps, calories, sleep, and activity intensity.

## Features

* Displays total steps for the selected 7-day period
* Calculates total calories burned
* Calculates average sleep duration
* Calculates average active minutes
* Shows daily steps in a bar chart
* Shows sleep duration in a line graph
* Shows hourly steps
* Shows hourly calories burned
* Handles missing values using mean imputation
* Combines data from multiple CSV files

## Dataset

The project uses Fitbit data containing:

* `dailyActivity_merged.csv`
* `sleepDay_merged.csv`
* `hourlySteps_merged.csv`
* `hourlyCalories_merged.csv`
* `hourlyIntensities_merged.csv`

All CSV files should be placed in the **same folder as the Jupyter Notebook**.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Tkinter
* Jupyter Notebook

## How to Run

1. Install Python and Jupyter Notebook.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib
```

3. Make sure all five CSV files are in the same folder as the notebook.
4. Open the `.ipynb` file in Jupyter Notebook.
5. Run the code cell.
6. The **Smart Health Insights** dashboard will open.

## Project Structure

```text
Smart Health Insights/
│
├── Smart_Health.ipynb
├── dailyActivity_merged.csv
├── sleepDay_merged.csv
├── hourlySteps_merged.csv
├── hourlyCalories_merged.csv
├── hourlyIntensities_merged.csv
└── README.md
```

## Data Processing

The project performs basic data preprocessing before creating the dashboard:

1. Loads the five CSV datasets.
2. Converts date and time columns into a consistent format.
3. Combines daily activity and sleep data.
4. Converts sleep duration from minutes to hours.
5. Handles missing values using column means.
6. Calculates active minutes and other fitness insights.
7. Selects the latest seven available days for the dashboard.

## Output

The application displays:

* Fitness summary information
* A daily health-data table
* Daily steps visualization
* Sleep-duration visualization
* Hourly steps visualization
* Hourly calorie-burn visualization

## Purpose

The purpose of this project is to demonstrate how **Python can be used for data cleaning, data integration, analysis, and visualization** using real-world fitness-tracker data.

## Dataset Source

Fitbit fitness-tracker data obtained from Kaggle.

---

**Note:** I made this program as a project and is not for medical or diagnostic purposes.
