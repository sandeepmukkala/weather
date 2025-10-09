# Weather Project

> This project compares and analyzes precipitation data of Seattle and New York cities recorded at sepcific stations from 2018 to 2022.

---

## Project Overview

- **Objective:** This project compares and analyzes precipitation data of Seattle and New York cities recorded at sepcific stations from 2018 to 2022. Here we are comparing the rainfall patterns of coastal city Seattle and interior city New York using daily rainfall data by analysing how frequently or how consistantly rainfall is received through out the year 
- **Domain:** Weather analysis
- **Key Techniques:** 
    - Exploratory Data Analysis and Visualization like line plots and bar plots using Seaborn and Matplotlib. 
    - Statistical Hypothesis Testing Welch t-test and Two-proportion z-test.

---

## Project Structure

```
├── data/                 # Raw and processed data
├── code/                 # Jupyter notebooks and Python scripts
├── reports/              # Generated reports and visualizations
├── requirements.txt      # Dependencies
└── README.md             # Project documentation
```

---

## Data

- **Source:** 
    - [Seattle precipitation data](https://raw.githubusercontent.com/brian-fischer/DATA-5100/refs/heads/main/weather/seattle_rain.csv)
    - [New York precipitaion data](https://www.ncei.noaa.gov/cdo-web/orders?id=4133181&email=smukkala@seattleu.edu)
- **Description:**
    - Seattle Rain dataset: Contains 1,658 rows and 10 features (STATION, NAME, DATE, DAPR, MDPR, PRCP, SNOW, SNWD, WESD, WESF) in CSV format.
    - Stone Ridge, NY Rain dataset: Contains 1,200 rows and 7 features (STATION, NAME, DATE, DAPR, MDPR, PRCP, SNOW) 
- **License:** (if applicable)

---

## Requirements
See `requirements.txt`. 

## Analysis

Describe the notebooks and/or scripts used to perform the analysis. Specify the order in which the code should be run to reproduce the results.

    - Loading Data:
        - Loaded the `seattle_rain.csv` and `ny_rain.csv` using Pandas library into DataFrames.
    - Preprocessing:
        - Cleaning: 
            - 1. Parsed DATE to datetime
            - 2. Handled missing values of precipitation with mean of the day and mean of the month.
        - Feature Engineering:
            - Merged Seattle rain DataFrame with New York rain DataFrame on DATE
            - Converted the resultant DataFrame that is obtained after merging to tidy format with columns as DATE, city, precipitaion
            - Added new columns `day_of_year`, `month` and `any_precipitation` to the tidy DataFrame(`seattle_newyork_rain`)
    - Exploratory Data Analysis:
        - Lineplots of daily precipitaion for Seattle and New York.
        - Boxplots of precipitation by month for Seattle and New York.
        - Barplots of mean monthly precipitation for Seattle and New York.
        - Barplots of monthly proportion of rainy days for Seattle and New York. 
        - Statistical tests:
            - Welch's t-test per month for comparing mean daily precipitation between Seattle and New York.
            - Two-proportion z-test per month for comparing rainy days between Seattle and New York. 
    - Analysis Code, Datasets and Clean Data files:
        - Analysis code is located in code/Weather_Data.ipynb
        - Datasets are located in data/seattle_rain.csv and data/ny_rain.csv
        - Clean Data is saved in data/clean_seattle_newyork_rain.csv         


---

## Results
- Lineplots, Boxplot and Barplots for both mean monthly precipitation and monthly poportion of rainy days shows that
    - Seattle has high rain fall in fall and winter months and has low rainfall in summer months with dry summer.
    - New York has low rainfall winter and Spring months compared to Seattle but more rainfall in summer months and with occasional heavy rains.
- Welch's t-tests per month:
    - Significant difference is shown in the months of February, April, May, July, August, September. Where Seattle is higher in February and New York is higher in April, May, July, August, September.
- Two-proportion z-tests per month:
    - Significant difference for Seattle in Febraury, November, December
    - Significant differnce for New York in March, July, August.
    - Which indicates that Seattle has much rainy days in late fall and winter while New York have higher rain days in Spring and Summer months.  
- Therefore the visualization plots and statistical tests strongly tells that Seattle has more rainfall in fall and winter months where as New York has more rain in Summer with occasional intense rainfall.  
     
---

## Authors

- Raja Sandeep Mukkala - [@sandeepmukkala](https://github.com/sandeepmukkala)

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Acknowledgements

- Tools/libraries used
    - numpy
    -pandas
    -matplotlib
    -seaborn
    -VS Code
