# Program Flow from Start to Finish

## Summary
1. Download data
2. Clean and process data
3. Analyze data for trends
4. Generate pretty plots

## Downloading PurpleAir Data
In this program, Python scripts are utilized to download data. Data could have been downloaded through the PurpleAir website, but this method is highly inefficient compared to what is possible with a Python script. Both the PurpleAir website and this project's scripts both make calls to and retrieve data from Thingspeak via Rest API, but the PurpleAir website throttles its downloads.

For each day of data, PurpleAir makes one HTTP request, downloads the data, and then makes the next request. However, this process is slow since it is performed sequentially. In addition, the Thingspeak API actually allows a maximum of 8000 entries to be downloaded per HTTP request. At PurpleAir's raw data frequency of 2 minutes, this mean that a HTTP request can download slightly over 11 days worth of data at a time instead of just one day at a time. Data is then combined into one dataset, and headers are applied.

The scripts utilized in this program are more efficient since they download 11 days worth of data at a time, and the downloads are performed asynchronously (or simultaneously) with the use of AioHttps. Compared to the website tool, the asynchronous downloads takes advantage of internet bandwidth to provide a faster download.

## Cleaning and processing data

PurpleAir is generally already well-formatted in tabular format. The goal of this section is to transform the csv and some data into a serialized format like parquet, which will save time in later analysis and plot generation. Dates are also transformed into pandas datetime for more convenient processing.

## Analysis

Columns of interest include created_at, PM1, PM2.5ATM, PM10, temp, humidity

 