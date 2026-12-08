# Corporate Data Analyzer (Report + Chart + Export) Using Python

## Project Overview
A desktop GUI application developed using Python and Tkinter to analyze CSV and Excel data. Users can build group-wise summary reports, preview them as tables and charts, and export the results without writing any code.

## Features
- Select and read CSV or Excel files (.csv, .xlsx, .xls)
- Display file information (total rows, columns, and column headings)
- Automatically detect text columns and numeric columns
- Handle numeric values stored as text (for example, "12,000")
- Build reports using Group By and Aggregation (Sum, Mean, Average, Max, Min, Count, Median)
- Clean group names automatically (remove extra spaces and convert to Title Case)
- Preview the report in a table, sorted from highest to lowest value
- Export the report as Excel (.xlsx) or CSV (.csv)
- Create charts: Bar, Column, Pie, and Line
- Export the chart as a PNG image

## How It Works
1. Select a CSV or Excel file and click **Read**.
2. Choose the **Group By** column, the **Aggregation**, and the **Value** column.
3. Click **Preview Report** to see the summary table.
4. Choose a chart type and click **Preview Chart**.
5. Export the report and chart. Files are saved in the same folder as the input file.

## Technologies Used
- Python
- Tkinter
- Pandas
- Matplotlib
- OpenPyXL

## Installation

Install the required libraries:

pip install pandas openpyxl matplotlib

To read old .xls files, also install:

pip install xlrd

Note: Tkinter comes built-in with Python.

## How to Run

python corporate_data_analyzer.py

## Output Files
## |                   File                 |        Description      |
   | report_output.xlsx / report_output.csv | Exported summary report |
   |            chart_output.png            |   Exported chart image  |

## Notes
- Bar, Column, and Line charts show the top 10 groups.
- Pie charts show the top 6 groups.

## Application Screenshot
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/2c3f1c13-9be1-4066-86d1-1752e6708d25" />

## Purpose
This project demonstrates Python GUI development, data analysis with Pandas, report generation, data visualization, and Excel/CSV export automation.
