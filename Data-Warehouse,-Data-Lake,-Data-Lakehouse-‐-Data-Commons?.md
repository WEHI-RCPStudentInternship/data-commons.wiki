Understanding the differences between data warehouse, data lake, data lakehouse, and data commons can indeed be confusing. These terms represent different approaches to data management and collaboration within organizations. This page will clarify these term and show their differences.

***

<img width="776" alt="image" src="https://github.com/WEHI-ResearchComputing/data-commons/assets/44901743/9b685ab6-2c12-43b4-8fca-f4f003bd41a1">

This picture shows an overview of each term on this page. 

## Data Warehouse
It is a central repository of business **data stored in a structured format** to help organizations gain insights. It is optimized for processing and storage (fast query). The data is aggregated from different sources (many databases = data warehouse).
> Use this when you have structured data and require good performance in querying

### Remarks
* Schema is set
* Data is formatted before loading in the warehouse, so the data cannot be too complex
* It is designed for business analysts or less tech-savvy users
* May be smaller datasets on average?
* Use cases: batch reports, BI dashboards, and visualizations

| **Advantages**                          	| **Disadvantages**                                                                                          	|
|-----------------------------------------	|------------------------------------------------------------------------------------------------------------	|
| Faster and more efficient data analysis 	| Costly setup and maintenance: <br>It is expensive to maintain a warehouse with an ever-growing amount of data. 	|
| Better decision-making                  	| Limited flexibility: It cannot handle raw or unstructured data                                             	|
| Improved data quality                   	| Data silos                                                                                                 	|
| Increased data accessibility            	| Data latency                                                                                               	|
| Cost savings                            	| Data security                                                                                              	|
|                                         	| It is not the best solution for complex data processing ex MLs                                             	|                                           	|

### Example
[Google Big Query](https://cloud.google.com/bigquery), [Amazon Redshift](https://aws.amazon.com/redshift/), [Azure SQL Data warehouse](https://azure.microsoft.com/en-gb/services/synapse-analytics/?ef_id=CjwKCAiAzrWOBhBjEiwAq85QZxvBXYskUZOcvJk7hdCbCaZKbmvSyQEEytHGgJNYpt-LTwKDonxm9RoCtFYQAvD_BwE%3AG%3As&OCID=AID2200261_SEM_CjwKCAiAzrWOBhBjEiwAq85QZxvBXYskUZOcvJk7hdCbCaZKbmvSyQEEytHGgJNYpt-LTwKDonxm9RoCtFYQAvD_BwE%3AG%3As&gclid=CjwKCAiAzrWOBhBjEiwAq85QZxvBXYskUZOcvJk7hdCbCaZKbmvSyQEEytHGgJNYpt-LTwKDonxm9RoCtFYQAvD_BwE), and [Snowflake](https://www.snowflake.com/).

## Data Lake
It has a **separate storage and processing layer** compared to a legacy data warehouse, where a single tool is responsible for both storage and processing
> Use this when you have a wide variety of raw and unprocessed data

### Remarks
* The schema of the data is not known as it is a schema-on-read
* It can store structured, semi-structured, and raw data. 
* It is suitable for a data scientist who can process the raw data

| **Advantages**                                                                     	| **Disadvantages**                                                                                            	|
|------------------------------------------------------------------------------------	|--------------------------------------------------------------------------------------------------------------	|
| Volume and Variety: it can keep these factors of "Big Data"                        	| Poor Data Quality                                                                                            	|
| Speed: schema-on-read means delaying data processing until it is actually required 	| Query performance isn’t efficient + requires additional tools to run SQL queries                             	|
| Lower cost                                                                         	| Data Stagnation if it is not organized well (When data grows too large than plan becoming complex to access) 	|
| Accessibility                                                                      	|                                                                                                              	|
| Advanced Processing: can use MLs                                                   	|                                                                                                              	

### Example
A data lake stores data on an object store such as [Amazon S3](https://aws.amazon.com/s3/), [Google Cloud Storage](https://cloud.google.com/storage/), or [Azure Data Lake Storage](https://docs.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-introduction). It is generally processed with tools such as Spark or Athena. [Azure Data lake](https://azure.microsoft.com/en-us/solutions/data-lake/) is such an offering from Microsoft.

## Data Lake vs Data Warehouse
![image](https://github.com/WEHI-ResearchComputing/data-commons/assets/44901743/42e91639-05cf-40ed-85dc-eaac080c2dc3)

***

## Data Lakehouse (Data Warehouse + Data Lake)
It is a relatively new architecture and it is combining the best of both worlds — data warehouses and data lakes.

### Remarks
* It can store structured, semi-structured, and raw data.
* It has data management features such as ACID transactions (warehouse) and low-cost storage (lake).
* It has performance optimizations such as indexing, and data compactions help to achieve faster query results (warehouse). 
* It also supports streaming data so it can update the reporting dashboards in real-time.
* It improved data reliability by _reducing the ETL data transfers_ but _offering raw data storage_

## Data Commons
Data Lakehouse and Data Commons seem to be similar to each other, but looking at the definitions data lakehouse seems to focus on a single organization. However, data commons support collaboration between organizations.

## Reference
* https://medium.com/big-data-processing/data-warehouse-vs-data-lake-vs-data-lakehouse-bde5676282e4
* https://www.qubole.com/data-lakes-vs-data-warehouses-the-co-existence-argument
* https://aspiringyouths.com/advantages-disadvantages/data-warehouses/
* https://www.analyticssteps.com/blogs/data-lakes-definition-benefits-and-challenges
* https://betanews.com/2019/11/22/data-stagnation-digital-transformation/
* https://www.databricks.com/blog/2020/01/30/what-is-a-data-lakehouse.html