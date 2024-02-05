# Welcome to the multinational-retail-data-centralisation wiki!

The project, aimed at extracting data from various sources, commenced by setting up environments such as `GitHub` and `VSCode`, along with configuring a PostgreSQL database for data storage. Following an ETL (Extract, Transform, Load) pipeline architecture, three classes were initialized within separate scripts to fulfill specific purposes. The classes: **DataExtractor** (responsible for data extraction), **DataCleaning **(for data transformation), and **DataConnector **(handling data loading to the database) were created inside the files data_extraction.py, data_cleaning.py, and database_utils.py, respectively.

### Extract and Clean User Data:

A YAML file named **db_creds.yaml** containing database credentials was created and added to the **.gitignore** to prevent tracking sensitive information.
Methods `read_db_creds` and `init_db_engine` were created to read the YAML file and initialize an `SQLAlchemy` engine, respectively.
In the **DataExtractor **class, a method `list_db_tables` utilized the initialized database engine to read data from the RDS database.
Another method, `read_rds_table`, was created in the DataExtractor class to extract user data from the specified table and return it as a Pandas DataFrame.
The **DataCleaning** class featured a new method, `clean_user_data`, designed to clean user data by removing null values, incorrectly typed values, and rows with incorrect information.
The **DatabaseConnector** class included a method, `upload_user_data`, to store the cleaned data in the `dim_users` table within the **sales_data **database.
###  Extract and Clean Card Data:

Card data, stored in PDF format, was extracted using the **tabula-py** Python package.
A method, `retrieve_pdf_data`, was created in the **DataExtractor **class to extract content from the provided link and return a Pandas DataFrame.
The extracted DataFrame underwent cleaning, with the method `clean_card_data` in the **DataCleaning** class handling the removal of NULL and erroneous values.
The cleaned table was uploaded to the database using the `upload_card_data` method, stored in a table named `dim_card_details`.
Extract and Clean Store Details:

Store data extraction utilized an API with two GET methods, one for obtaining the total number of stores and another for retrieving details based on a specific store number.
In the **DataExtractor **class, methods `list_number_of_stores` and `retrieve_store_data` were created to determine the number of stores to extract and extract all stores from the API, respectively.
The **DataCleaning **class featured a method, `clean_store_data`, to clean the data retrieved from the API.
Data was uploaded to the database using the `upload_store_data` method within the **DatabaseConnector** class, stored in a table named `dim_store_details`.
###  Extract and Clean Product Data:

Product data stored in an AWS S3 bucket was retrieved using the boto3 Python package.
The `extract_from_s3` method was created in the **DataExtractor** class to extract information, returning a Pandas DataFrame.
A method, `convert_product_weight`, in the **DataCleaning **class standardized the weight to kilograms.
Another method, `clean_product_data`, removed erroneous values.
The cleaned data was uploaded to the database using the `upload_product` method, stored in a table named `dim_products`.
###  Retrieve and Clean Orders Table:

The order table, serving as the single source of truth for previous orders, was stored in the AWS RDS.
The `list_db_tables` method was used to list all tables containing information about product orders.
The `read_rds_table` method extracted the order table, returning a Pandas DataFrame.
The `clean_orders_data` method cleaned the data, and it was uploaded to the **orders_table **in the **sales_data **database using the `upload_orders_data` method.
Retrieve and Clean Date Event Data:

The final data source, a JSON file with information about the timing of each sale, was stored in S3.
The `extract_date_data` method was created to extract data from the JSON file.
The extracted data was uploaded to the database using the `upload_date_data` method.






