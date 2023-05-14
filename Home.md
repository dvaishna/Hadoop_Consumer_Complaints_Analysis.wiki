Welcome to the BigDataDriven_Consumer_Complaints_Analysis wiki!

## Introduction
All of the analysis in this repository was done using a Hadoop cluster and Hive processing. By leveraging these powerful tools, large amounts of data related to consumer complaints in the USA were efficiently processed and analyzed. The year-on-year growth analysis and California-specific complaint statistics provide valuable insights into the overall trends and patterns in consumer complaints. Additionally, sentiment analysis and Ngram Text Processing were employed to gain more in-depth insights from the complaints narrative column, helping to identify key issues and underlying causes. Overall, this repository provides a comprehensive analysis of consumer complaints, leveraging the latest in big data technologies to deliver actionable insights.

## The Dataset
DATASET Name: Consumer Financial Protection Bureau Dataset
<br>DATASET Link: [CFPB  Consumer Complaints Analysis](https://catalog.data.gov/dataset/consumer-complaint-database)

The U.S. government agency that oversees consumer protection in banks and financial institutions is an important resource for individuals seeking to safeguard their financial well-being. This agency provides a wealth of data on finance-related issues faced by consumers, including fraud, scams, and unfair business practices. The agency covers a wide range of companies, regions, and product types, ensuring that consumers across the country have access to resources and information that can help them make informed decisions about their finances. By providing information and support to consumers, this agency plays a vital role in ensuring that the financial system remains fair and accessible to all.

## Phases of Project
Following are phases of the project:

1. Data Ingestion to Hadoop File System (HDFS)
1. Hive Table creations (Hive processing)
1. Data Cleaning using HiveQL
1. ETL Processing using HiveQL
1. Data Analysis 
1. Data Visualization using Tanleau & Excel Power Map

## Data Analysis Pointers
* Sentiment analysis on "Consumer Narrative" field
* NGram Text Processing for "Consumer Narrative" field
* Overall Complaints Statistics across the country - Most affected companies & their products/services
* Year-on-Year growth in complaints - the complaints trend (for the period starting from Q1 2021 to Q1 2023)
* Complaints Statistics across California - Most affected companies & their products/services
* State wise distribution of complaints

## Documentation
Slide deck: [Consumer_Complaints_Analysis.pdf](https://github.com/dvaishna/BigDataDriven_Consumer_Complaints_Analysis/files/11471105/Consumer_Complaints_Analysis.pdf)
<br>Term Paper: [Term_Paper_Consumer_Complaints_Analysis.pdf](https://github.com/dvaishna/BigDataDriven_Consumer_Complaints_Analysis/files/11471102/Term_Paper_Consumer_Complaints_Analysis.pdf)
<br>Tutorial: [Project_Tutorial.pdf](https://github.com/dvaishna/BigDataDriven_Consumer_Complaints_Analysis/files/11471104/Project_Tutorial.pdf)
<br>Scripts: [Hadoop_Script_Consumer_Complaints_Analysis.txt](https://github.com/dvaishna/BigDataDriven_Consumer_Complaints_Analysis/files/11471106/Hadoop_Script_Consumer_Complaints_Analysis.txt)
