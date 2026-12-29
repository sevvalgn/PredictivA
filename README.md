# PredictivA

### Turn data into insights. Explore what comes next.

PredictivA is a web application for **data analysis and time-series forecasting**, developed with Python and Flask. It allows users to upload their own datasets, explore historical data, and generate forecasts using different statistical methods.

The project began as my **final project for Harvard University's CS50x: Introduction to Computer Science**. It brought together many of the concepts I learned throughout the course, while giving me the opportunity to explore data analysis and forecasting in greater depth.

PredictivA is an ongoing project, and I plan to continue developing it by improving its existing functionality and exploring new possibilities.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Forecasting Methods](#forecasting-methods)
- [How It Works](#how-it-works)
- [Technologies Used](#technologies-used)
- [Project Structure](#project-structure)
- [Installation and Setup](#installation-and-setup)
- [Future Development](#future-development)

---

## Overview

PredictivA provides a way to work with datasets and explore possible future trends without requiring users to write code themselves.

Users can upload CSV files, select the data they want to analyze, choose a forecasting method, and generate visual representations of historical and forecasted values.

The application supports both datasets containing date information and datasets where observations are represented by their row positions.

Each user has an account, allowing their uploaded datasets and generated forecasts to be stored and accessed separately.

## Key Features

### User Accounts and Authentication

- User registration and login.
- Password hashing for safer credential storage.
- Session-based authentication.
- User-specific datasets and forecasting history.

### Dataset Management

- Upload datasets in CSV format.
- Preview uploaded data in a table.
- View previously uploaded datasets.
- Delete datasets when they are no longer needed.

### Flexible Data Selection

PredictivA allows users to customize the data used for forecasting:

- Select one or more numerical columns.
- Choose a date column when available.
- Work with datasets without date information.
- Select a specific range of dates or rows, or use the entire dataset.
- Configure the forecast horizon.

When date information is available, the application attempts to interpret the date format and determine the frequency of observations. If necessary, users can specify the date format themselves.

### Forecast Generation and Visualization

- Generate forecasts using different statistical methods.
- Compare historical values with forecasted values.
- Visualize multiple selected variables.
- Give forecasts individual names.

### Dashboard and Forecast History

The dashboard provides an overview of the user's activity, including uploaded datasets and generated forecasts.

Previously generated forecasts can be revisited through the results section, where users can review and delete saved forecasts.

---

## Forecasting Methods

PredictivA currently includes three forecasting approaches:

### 1. Moving Average

The Moving Average method calculates forecasts using the average of a selected number of recent observations.

Users can configure the moving window, allowing them to control how many previous values contribute to each forecast.

The formula is:

\[
\hat{y}_{t+1} = \frac{1}{k}\sum_{i=0}^{k-1} y_{t-i}
\]

Where:
- \(\hat{y}_{t+1}\): predicted next value
- \(k\): window size
- \(y_{t-i}\): previous observations included in the window

Implementation: PredictivA calculates the average of the selected window and appends the result to the series. For multi-step forecasts, subsequent predictions use the newly calculated forecast values as part of the next window.

This creates a rolling forecasting process.

### 2. Linear Regression

Linear Regression estimates the relationship between the observations and their position in time.

\[
\hat{y} = ax + b
\]
Where:

(\hat{y}) = predicted value.

(x) = time or observation index.

(a) = slope of the regression line.

(b) = intercept.

To calculate the slope, I implemented the ordinary least squares formula:

\[
a =
\frac{\sum_{i=1}^{n}(x_i-\bar{x})(y_i-\bar{y})}
{\sum_{i=1}^{n}(x_i-\bar{x})^2}
\]

The intercept is calculated as:

\[
b = \bar{y} - a\bar{x}
\]

Where:

(n) = number of observations.

(\bar{x}) = mean of the time values.

(\bar{y}) = mean of the observed values.

After calculating the slope and intercept, PredictivA applies the regression equation to future time values to generate predictions.

When a date column is available, the application converts dates into elapsed days from the first observation. Otherwise, it uses sequential observation numbers.

### 3. Exponential Smoothing

Exponential Smoothing produces forecasts by assigning different weights to observations, giving more recent values greater influence.

Users can adjust the smoothing factor, which controls how strongly new observations affect the smoothed values.

The formula is:

\[
S_t = \alpha y_t + (1-\alpha)S_{t-1}
\]

Where:

- \(S_t\): smoothed value at time \(t\)
- \(y_t\): current observation
- \(S_{t-1}\): previous smoothed value
- \(\alpha\): smoothing factor between 0 and 1

A higher value of (\alpha) gives more weight to recent observations, while a lower value produces a smoother series.

In my implementation, the first observation initializes the smoothed value. The formula is then applied to each subsequent observation. The final smoothed value is used as the prediction for each future period.

---
## Why I Implemented the Forecasting Algorithms Myself

I deliberately chose not to use a specialized forecasting library for these three calculations.

My intention was not simply to make the application generate predictions. I wanted to understand how the forecasting methods work mathematically and how their formulas translate into code.

Implementing the calculations myself gave me the opportunity to work with:

Mathematical formulas and statistical concepts.

Iteration and numerical calculations in Python.

The relationship between historical observations and future predictions.

Different approaches to smoothing and modelling data.

The practical challenges of turning mathematical ideas into working software.

I still use libraries where they are useful for tasks such as reading CSV files, handling tabular data, and displaying charts. However, the core forecasting calculations are my own implementations.

---

## How It Works

The general workflow is:

1. **Create an account** or log in.
2. **Upload a CSV dataset** containing the data you want to analyze.
3. **Select your dataset** and identify the relevant columns.
4. **Configure the data range**, including date information or row positions.
5. **Choose a forecasting method** and configure its parameters.
6. **Set the forecast horizon** and provide a name for your forecast.
7. **Generate and visualize the results.**
8. **Save and revisit your forecasts** through the dashboard and forecast history.

The application processes the uploaded data using Python and Pandas, performs the selected forecasting calculations, and passes the results to the visualization layer.

---

## Technologies Used

PredictivA combines backend development, database management, data processing, and frontend technologies.

| Technology | Purpose |
|---|---|
| Python | Main programming language and application logic |
| Flask | Web framework, routing, and request handling |
| Pandas | CSV processing, data manipulation, and date handling |
| SQLite | Persistent storage for users, datasets, and forecasts |
| CS50 SQL Library | Database interaction |
| Flask-Session | Server-side session management |
| Werkzeug | Password hashing and secure file handling |
| HTML5 | Application structure and forms |
| CSS3 | Custom styling and layout |
| Bootstrap 5 | Responsive interface components |
| Bootstrap Icons | Interface icons |
| JavaScript | Frontend interactions |
| Chart.js | Historical data and forecast visualizations |
| Jinja | Dynamic HTML templates |

### Technical Concepts

During development, I worked with several concepts, including:

- Flask routes and HTTP GET/POST requests.
- User authentication and session management.
- Relational database design and SQL queries.
- CSV file handling and data validation.
- Data manipulation with Pandas DataFrames.
- Date parsing and frequency inference.
- Statistical calculations and forecasting algorithms.
- Dynamic chart generation and frontend integration.
- File uploads and server-side file management.

---

## Project Structure

```text
PredictivA/
│
├── app.py                  # Main Flask application and forecasting logic
├── predictiva.db           # SQLite database
│
├── static/
│   ├── images/             # Application images
│   └── styles.css          # Custom stylesheet
│
├── templates/
│   ├── layout.html         # Base page layout
│   ├── login.html
│   ├── register.html
│   ├── dashboard.html
│   ├── datasets.html
│   ├── forecast.html
│   ├── generate.html
│   ├── forecast_result.html
│   ├── result.html
│   └── ...                 # Additional templates
│
├── uploads/                # Uploaded CSV datasets
│
└── README.md
```


## Future Development

PredictivA is a project I intend to continue developing beyond CS50x.

Some areas I would like to explore include:

- Adding more forecasting algorithms and statistical models.
- Improving forecast accuracy and evaluation.
- Expanding data visualization and comparison options.
- Improving the user experience and interface.
- Supporting additional data formats and more flexible data processing.
- Adding more analytical tools to help users understand their datasets.

This is an evolving project, and its functionality will continue to grow as I explore new ideas and technologies.

---

*PredictivA — a project that started with learning, grew through experimentation, and continues with curiosity.*