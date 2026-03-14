# Aadhaar Coverage Gap Index (ACGI)

This project was developed as part of a data analysis exercise to understand gaps in Aadhaar enrolment across different districts.

While Aadhaar enrolment numbers at the national level look strong, district-level data can sometimes reveal disparities. The goal of this project is to create a simple metric called the Aadhaar Coverage Gap Index (ACGI) that helps identify districts where enrolment gaps may exist.

## Objective

The main objective of this project is to analyse Aadhaar enrolment data and highlight regions that may require more attention in terms of enrolment coverage.

## Tools and Libraries Used

- Python  
- Pandas  
- NumPy  
- Matplotlib  

## Dataset

The dataset used in this project was sourced from UIDAI through data.gov.in.  
It contains Aadhaar enrolment information including:

- Date of enrolment  
- State  
- District  
- Pincode  
- Enrolment numbers for different age groups (0–5, 5–17, 18+)  

## Approach

The project follows a simple data analysis workflow:

1. Load and inspect the dataset using Pandas.
2. Perform basic data cleaning and formatting.
3. Calculate total enrolment values for each record.
4. Aggregate enrolment data at the district level.
5. Create the Aadhaar Coverage Gap Index (ACGI) using weighted values for different age groups.
6. Classify districts into **High**, **Medium**, and **Low** risk categories.
7. Visualise the results using Matplotlib.

## Key Observations

- Some districts show noticeably higher Aadhaar enrolment gaps.
- Child enrolment (age 0–5) plays a significant role in identifying high-risk areas.
- District-level analysis provides better insight compared to state-level averages.

## Project Files
Aadhaar_Coverage_Gap_Index_ACGI_Kumar_Abhishek.pdf

## Future Improvements

Some improvements that could be added in future versions of this project:

- Using a larger nationwide dataset  
- Building predictive models using machine learning  
- Creating interactive visualisations or dashboards  

## Author

Kumar Abhishek  
B.Tech CSE Student  
Interested in Python, data analysis, and backend development.

GitHub: https://github.com/kumarabhishek24-cpu
