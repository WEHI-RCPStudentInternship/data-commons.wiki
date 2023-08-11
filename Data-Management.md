This page shall show the result of how data could be managed in Data Common by looking at Data Lakehouse concept.

***

![image](https://github.com/WEHI-ResearchComputing/data-commons/assets/44901743/aebed6a9-3b74-4ef1-a571-4566df16909d)
![image](https://github.com/WEHI-ResearchComputing/data-commons/assets/44901743/7a74ac3d-6743-4f4c-9b27-7a625607f3c8)

* The two major proponents championing the idea of a data lake house are [Databricks](https://databricks.com/) (originator and creator of their Delta Lake concept) and [AWS](https://aws.amazon.com/redshift/lake-house-architecture/).
* In general, a data lake house system will consist of five layers.
1. **Ingestion layer**: The first layer in the system takes care of pulling data from a variety of sources and delivering it to the storage layer. Unifying batch and streaming data processing capabilities, the layer may use different protocols to connect to a bunch of internal and external sources
2. **Storage layer**: The lakehouse design is supposed to allow keeping all kinds of data in low-cost object stores. The client tools then can read these objects directly from the store using open file formats. Thanks to this, multiple APIs and consumption layer components can get to and make use of the same data. The schemas of structured and semi-structured datasets are kept in the metadata layer for the components to apply them to data while reading it.
3. **Metadata layer**: The foundation of a data lake house that sets this architecture apart is the metadata layer. It’s a unified catalog that provides metadata (data giving information about other data pieces) for all objects in the lake storage and gives users the opportunity to implement management features
4. **API layer**: the layer of the architecture that hosts various APIs to enable all end users to process tasks faster and get more advanced analytics. Metadata APIs help understand what data items are required for a particular application and how to retrieve them.
5. **Consumption layer**: The consumption layer hosts various tools and apps such as Power BI, Tableau, and others

### Challenges to Data Lakehouse
1. You already use a data lake and want to complement it with SQL performance capabilities while saving money on building and maintaining the two-tier architecture with warehouses.
2. You want to get rid of data redundancy and inconsistency due to the use of multiple systems.
3. Your company looks for the versatility of data management and analytics use cases from BI to AI.
4. You want to improve data security, reliability, and compliance while still keeping big data in low-cost lake storage.

The relatively simple and fast way to implement the lake house architecture is to choose the out-of-the-box product offered by industry vendors. The product already comes with an open data-sharing protocol, open APIs, and many native connectors to different databases, applications, and tools, including Apache Spark, Hive, Athena, Snowflake, Redshift, and Kafka. That all makes it much easier for data engineering teams to build and manage data pipelines.
1. Databricks with their Delta Lake platform
2. AWS S3
3. Azure Data Lake Storage
4. Google Storage

***

## [Amazon S3](https://aws.amazon.com/s3/)
![image](https://github.com/WEHI-ResearchComputing/data-commons/assets/44901743/b03a9cf0-a822-4fb0-971f-8dc7312b3aba)
* Short introduction video: https://www.youtube.com/watch?v=e6w9LwZJFIA
* Amazon Simple Storage Service (Amazon S3) is an object storage service offering industry-leading scalability, data availability, security, and performance. 
* [How to use](https://au.astera.com/type/blog/aws-s3-data/): To store data in Amazon S3, you need to create a bucket, and you can then upload any number of objects within one bucket. Amazon is key-value storage, which means that each bucket has a globally unique name. Since all AWS accounts share the same namespace, no two buckets can have the same identity.
<img width="1209" alt="image" src="https://github.com/WEHI-ResearchComputing/data-commons/assets/44901743/f8c60c5c-0063-4059-a992-5a70bada6dea">

### [Features](https://aws.amazon.com/s3/features/)
1. Storage management and monitoring
2. Storage analytics and insights
3. Storage classes
4. Access management and security
5. Data processing
> With [S3 Object Lambda](https://aws.amazon.com/s3/features/object-lambda/) you can add your own code to S3 GET, HEAD, and LIST requests to modify and process data as it is returned to an application. 
> You can use custom code to modify the data returned by standard S3 GET requests to filter rows, dynamically resize images, redact confidential data, and much more. 
> You can also use S3 Object Lambda to modify the output of S3 LIST requests to create a custom view of objects in a bucket and S3 HEAD requests to modify object metadata like object name and size. 
6. Query in place
7. Data transfer
8. Data exchange
9. Performance

***

## Metadata
Metadata is stored as key-value pairs and can be used to store any type of information that describes the object. Some examples of metadata include the object’s creation date, size, content type, and custom user-defined metadata.

### [AWS S3 Metadata](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingMetadata.html)
There are two categories of system metadata:
1. System controlled:  Metadata such as the object-creation date is system controlled, meaning that only Amazon S3 can modify the value.
2. User controlled: Other system metadata, such as the storage class configured for the object and whether the object has server-side encryption enabled, are examples of system metadata whose values you control.

***

## [Data Lakes on AWS S3](https://aws.amazon.com/big-data/datalakes-and-analytics/datalakes/)
* Amazon S3 is the best place to build data lakes because of its unmatched durability, availability, scalability, security, compliance, and audit capabilities.
### Features
1. Seamlessly integrate and move data: You can import any amount of data, in real-time or batch, with AWS Glue. Data can be collected from multiple sources and moved into the data lake in its original format. AWS analytics services can also be used to query your data lake directly. Having data integration, discovery, preparation, and transformation tools like AWS Glue allows you to scale while saving time defining data structures, schema, and transformations.
[AWS Glue](https://aws.amazon.com/glue/) is a serverless data integration service that makes it easier to discover, prepare, move, and integrate data from multiple sources for analytics, machine learning (ML), and application development.
2. Easily enable purpose-built analytics: It’s easy for diverse users across your organization, like data scientists, data developers, and business analysts, to access data with their choice of purpose-built AWS analytics tools and frameworks. You can easily and quickly run analytics without the need to move your data to a separate analytics system.
3. Discover, catalog, and secure data: AWS Glue provides a streamlined and centralized data catalog so you can better understand the data in your data lake. AWS Lake Formation lets you centralize data governance and security so you can deploy data with confidence.
[AWS Lake Formation](https://aws.amazon.com/lake-formation/) easily creates secure data lakes, making data available for wide-ranging analytics.
![image](https://github.com/WEHI-ResearchComputing/data-commons/assets/44901743/ddfcaaec-68f7-42f9-bb40-41e558ffefd9)
4. Quickly deploy machine learning: Data lakes on AWS allow you to innovate faster with the most comprehensive set of AI and ML services.

***

## Building Data Lakes on AWS
![image](https://github.com/WEHI-ResearchComputing/data-commons/assets/44901743/f9b3117e-e1f9-433b-9ab0-37160e67df5f)
![image](https://github.com/WEHI-ResearchComputing/data-commons/assets/44901743/85452b09-f752-4436-b9dc-8eae5dcfa6d9)
![image](https://github.com/WEHI-ResearchComputing/data-commons/assets/44901743/6da71aa5-eac7-402c-b3bf-73d901db53f9)

***

## [Amazon Omics](https://aws.amazon.com/healthomics/)
* AWS HealthOmics helps healthcare and life science organizations build at-scale to store, query, and analyze genomic, transcriptomic, and other omics data. By removing the undifferentiated heavy lifting, you can generate deeper insights from omics data to improve health and advance scientific discoveries. 
* Introduction Article: https://aws.amazon.com/blogs/industries/part-1-introducing-amazon-omics-from-sequence-data-to-insights-securely-and-at-scale/

### [Features](https://aws.amazon.com/omics/features/)
1. Purpose-built storage
> AWS HealthOmics storage is compatible with bioinformatics file formats such as FASTQ, BAM, and CRAM and allows you to store, discover, and share this data efficiently and at low cost. These file formats are stored as read-set objects within a sequence store. You can also store reference genomes in the FASTA format. 
> Data is imported as immutable objects with unique identifiers to support workloads that require strict data provenance. Access to individual data objects, including references and read-set objects, can be controlled using tags and attribute-based access controls through AWS Identity and Access Management (IAM). To reduce long-term storage costs, data objects that have not been accessed within 30 days are automatically moved to an archive storage class. Archived objects can be reactivated at any time with an API call.
2. Bioinformatics workflows
> AWS HealthOmics helps you run bioinformatics workflows at scale. You can choose Ready2Run workflows or bring-your-own private workflows to process your biological data without the need to manage the underlying infrastructure.
3. Analysis at scale
4. Data collaboration and provenance
> AWS HealthOmics makes it easier for researchers to tag collaborators, set up their permissions, and share data securely with them. 
> This simplifies how you make your omics data findable, accessible, interoperable, and reusable (FAIR). With domain-specific metadata, you can link AWS HealthOmics data stores with other omics and healthcare data to facilitate multi omic and multimodal analysis.


## Reference
* https://www.altexsoft.com/blog/data-lakehouse/
* https://aws.amazon.com/blogs/big-data/build-a-lake-house-architecture-on-aws/
* https://saturncloud.io/blog/how-to-change-metadata-on-an-object-in-amazon-s3
