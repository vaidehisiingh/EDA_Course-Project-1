# Exploratory Data Analysis: Course Project 1

## Introduction
This assignment uses data from the [UC Irvine Machine Learning Repository](https://archive.ics.uci.edu/ml), a popular repository for machine learning datasets.  

We will use the **Individual household electric power consumption Data Set**, which contains measurements of electric power consumption in one household with a one-minute sampling rate over almost 4 years.  

The purpose of this assignment is to create exploratory plots to examine how household energy usage varies over a **2-day period in February 2007**.

---

## Dataset
- **File**: `household_power_consumption.txt` (~20Mb)
- **Observations**: 2,075,259 rows × 9 columns
- **Variables**:
  - `Date`: Date in `dd/mm/yyyy` format  
  - `Time`: Time in `hh:mm:ss` format  
  - `Global_active_power`: Household global minute-averaged active power (kilowatt)  
  - `Global_reactive_power`: Household global minute-averaged reactive power (kilowatt)  
  - `Voltage`: Minute-averaged voltage (volt)  
  - `Global_intensity`: Household global minute-averaged current intensity (ampere)  
  - `Sub_metering_1`: Energy sub-metering No. 1 (kitchen appliances)  
  - `Sub_metering_2`: Energy sub-metering No. 2 (laundry appliances)  
  - `Sub_metering_3`: Energy sub-metering No. 3 (water-heater, air-conditioner)  

 Missing values are coded as `?`.

---

## Loading the Data
- The dataset is large (~150 MB in memory).  
- Only rows from **2007-02-01** and **2007-02-02** are used.  
- Date/Time variables are converted to R date/time classes using `strptime()` or `as.Date()`.  

---

## Assignment Instructions
For each required plot:

1. Construct the plot using **base R plotting system**.  
2. Save to a PNG file with **480 × 480 pixels**.  
3. Name files exactly as `plot1.png`, `plot2.png`, `plot3.png`, and `plot4.png`.  
4. Create corresponding R scripts `plot1.R`, `plot2.R`, `plot3.R`, `plot4.R` which:  
   - Read the dataset  
   - Subset to required dates  
   - Generate the plot and save to PNG  

At the end, there should be **8 files total**:  
- `plot1.R`, `plot1.png`  
- `plot2.R`, `plot2.png`  
- `plot3.R`, `plot3.png`  
- `plot4.R`, `plot4.png`  

---

## Plots

### Plot 1
Histogram of Global Active Power.

![plot1](plot1.png)

### Plot 2
Time series of Global Active Power over the two days.

![plot2](plot2.png)

### Plot 3
Energy sub-metering time series.

![plot3](plot3.png)

### Plot 4
Multi-panel (2×2) plot showing:
1. Global Active Power  
2. Voltage  
3. Sub-metering 1–3  
4. Global Reactive Power  

![plot4](plot4.png)

