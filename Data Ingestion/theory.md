Data Ingestion on AWS using Kinesis:

In AWS, Data ingestion and real-time processing can be implemented using AWS Kinesis service. AWS Kinesis can implement data ingestion through Kinesis streams and Kinesis Firehose whereas Kinesis analytics can do real-time analytics.

AWS Kinesis agents which is configured on servers can be used to monitor real-time logs on a directory. Whenever a log arrives it pushes the real-time data to Amazon Kinesis streams(streaming component of Kinesis) to achieve real-time data streaming. Further Kinesis analytics can be used to perform analytics against the data in Kinesis streams. 

Example - Sales data from the e-commerce platform gets ingested into Amazon S3 for batch processing, while social media feeds are ingested in real-time using Amazon Kinesis.

Note : AWS Glue is another service which can be used to automate the ETL (Extract, Transform, Load) processes connecting to AWS Kinesis part of data engineering pipeline.

Let us understand about how to read data from batch and streaming data sources in AWS next
