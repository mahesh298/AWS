Data Ingestion on AWS using Kinesis:

In AWS, Data ingestion and real-time processing can be implemented using AWS Kinesis service. AWS Kinesis can implement data ingestion through Kinesis streams and Kinesis Firehose whereas Kinesis analytics can do real-time analytics.

AWS Kinesis agents which is configured on servers can be used to monitor real-time logs on a directory. Whenever a log arrives it pushes the real-time data to Amazon Kinesis streams(streaming component of Kinesis) to achieve real-time data streaming. Further Kinesis analytics can be used to perform analytics against the data in Kinesis streams. 

Example - Sales data from the e-commerce platform gets ingested into Amazon S3 for batch processing, while social media feeds are ingested in real-time using Amazon Kinesis.

Note : AWS Glue is another service which can be used to automate the ETL (Extract, Transform, Load) processes connecting to AWS Kinesis part of data engineering pipeline.

Let us understand about how to read data from batch and streaming data sources in AWS next


Data Engineering on AWS - Course Notes

# Course Summary

This course covers
1. Perform Data Ingestion
2. Transform and Process Data
3. Orchestrate Data Pipelines
4. Programming Concepts
5. Choose the Right Data Store
6. Understand Data Cataloging Systems
7. Manage the Data Lifecycle
8. Design Data Models and Schema Evolution
9. Automate Data Processing
10. Analyze Data
11. Maintain and Monitor Data Pipelines
12. Ensure Data Quality
13. Apply Authentication Mechanisms
14. Apply Authorization Mechanisms
15. Ensure Data Encryption and Masking
16. Prepare Logs for Auditing
17. Understand Data Privacy and Governance
18. Additional AWS Tools for Data Engineers