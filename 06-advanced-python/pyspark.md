# Apache Spark & PySpark for Big Data Processing 🚀

Apache Spark with PySpark is a powerful combination for processing large datasets and building scalable data pipelines. This guide will teach you how to integrate Spark processing capabilities into your full-stack Python applications.

## 📚 Learning Objectives

By the end of this section, you will:
- ✅ Understand Apache Spark architecture and concepts
- ✅ Set up PySpark development environment
- ✅ Perform data processing and transformations
- ✅ Integrate Spark with web applications
- ✅ Build real-time data processing pipelines
- ✅ Optimize Spark applications for performance

## 📖 Table of Contents

1. **Spark Fundamentals**
2. **PySpark Setup & Configuration**
3. **DataFrames and SQL Operations**
4. **Data Processing Patterns**
5. **Integration with Flask APIs**
6. **Real-time Processing with Streaming**
7. **Performance Optimization**
8. **Production Deployment**

---

## 🏗️ Chapter 1: Spark Fundamentals

### 1.1 Understanding Apache Spark

**What is Apache Spark?**
- Unified analytics engine for large-scale data processing
- In-memory computing for faster data processing
- Support for batch and streaming data
- APIs in Python, Scala, Java, and R

**Key Components:**
- **Spark Core**: Basic functionality and RDD API
- **Spark SQL**: Structured data processing
- **Spark Streaming**: Real-time data processing
- **MLlib**: Machine learning library
- **GraphX**: Graph processing

### 1.2 PySpark Installation and Setup

```bash
# Install Java (required for Spark)
# Download and install Java 8 or 11 from Oracle or OpenJDK

# Install PySpark
pip install pyspark findspark pandas numpy matplotlib

# For Jupyter integration
pip install jupyter

# Verify installation
python -c "import pyspark; print(pyspark.__version__)"
```

**Environment Setup:**

```python
import os
import sys
from pyspark import SparkContext, SparkConf
from pyspark.sql import SparkSession
import findspark

# Initialize findspark (helps locate Spark installation)
findspark.init()

# Configure Spark
conf = SparkConf().setAppName("PySparkTutorial").setMaster("local[*]")
sc = SparkContext(conf=conf)

# Create Spark session (recommended for Spark 2.0+)
spark = SparkSession.builder \
    .appName("PySparkTutorial") \
    .master("local[*]") \
    .config("spark.sql.adaptive.enabled", "true") \
    .config("spark.sql.adaptive.coalescePartitions.enabled", "true") \
    .getOrCreate()

print(f"Spark version: {spark.version}")
print(f"Python version: {sys.version}")
```

### 1.3 Basic RDD Operations

```python
from pyspark import SparkContext

# Create SparkContext
sc = SparkContext("local", "RDD Tutorial")

# Create RDD from Python list
numbers = sc.parallelize([1, 2, 3, 4, 5, 6, 7, 8, 9, 10])

# Basic transformations
squared = numbers.map(lambda x: x ** 2)
evens = numbers.filter(lambda x: x % 2 == 0)
doubled = numbers.map(lambda x: x * 2)

# Actions
print("Original numbers:", numbers.collect())
print("Squared numbers:", squared.collect())
print("Even numbers:", evens.collect())
print("Sum of numbers:", numbers.sum())
print("Count:", numbers.count())

# More complex operations
text = sc.parallelize([
    "Apache Spark is a unified analytics engine",
    "for large-scale data processing",
    "Spark provides high-level APIs"
])

# Word count example
words = text.flatMap(lambda line: line.split(" "))
word_counts = words.map(lambda word: (word, 1)) \
                  .reduceByKey(lambda a, b: a + b)

print("Word counts:", word_counts.collect())

# Stop SparkContext
sc.stop()
```

---

## 📊 Chapter 2: DataFrames and Spark SQL

### 2.1 Creating and Working with DataFrames

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import *
from pyspark.sql.types import *

# Create Spark session
spark = SparkSession.builder \
    .appName("DataFrame Tutorial") \
    .master("local[*]") \
    .getOrCreate()

# Create DataFrame from Python data
data = [
    ("Alice", 25, "Engineer", 75000),
    ("Bob", 30, "Manager", 85000),
    ("Charlie", 35, "Director", 95000),
    ("Diana", 28, "Engineer", 78000),
    ("Eve", 32, "Manager", 88000)
]

schema = StructType([
    StructField("name", StringType(), True),
    StructField("age", IntegerType(), True),
    StructField("position", StringType(), True),
    StructField("salary", IntegerType(), True)
])

df = spark.createDataFrame(data, schema)

# Basic DataFrame operations
print("Schema:")
df.printSchema()

print("\nData:")
df.show()

print("\nFirst 2 rows:")
df.show(2)

print("\nColumn names:")
print(df.columns)

print("\nDataFrame count:")
print(f"Rows: {df.count()}, Columns: {len(df.columns)}")

# Select specific columns
print("\nNames and salaries:")
df.select("name", "salary").show()

# Filter data
print("\nEmployees with salary > 80000:")
df.filter(df.salary > 80000).show()

# Add new column
df_with_bonus = df.withColumn("bonus", df.salary * 0.1)
df_with_bonus.show()

# Aggregate operations
print("\nAggregations:")
df.agg(
    avg("salary").alias("avg_salary"),
    max("salary").alias("max_salary"),
    min("salary").alias("min_salary"),
    count("*").alias("total_employees")
).show()

# Group by operations
print("\nSalary by position:")
df.groupBy("position") \
  .agg(avg("salary").alias("avg_salary"), count("*").alias("count")) \
  .show()
```

### 2.2 Reading and Writing Data

```python
# Read from various sources
# CSV file
df_csv = spark.read.option("header", "true") \
                  .option("inferSchema", "true") \
                  .csv("data/employees.csv")

# JSON file
df_json = spark.read.json("data/employees.json")

# Parquet file (recommended for performance)
df_parquet = spark.read.parquet("data/employees.parquet")

# Database connection
df_db = spark.read.format("jdbc") \
    .option("url", "jdbc:postgresql://localhost:5432/mydb") \
    .option("dbtable", "employees") \
    .option("user", "username") \
    .option("password", "password") \
    .option("driver", "org.postgresql.Driver") \
    .load()

# Write data to different formats
# Write to CSV
df.write.mode("overwrite") \
       .option("header", "true") \
       .csv("output/employees_output.csv")

# Write to JSON
df.write.mode("overwrite").json("output/employees_output.json")

# Write to Parquet (most efficient)
df.write.mode("overwrite").parquet("output/employees_output.parquet")

# Write to database
df.write.format("jdbc") \
    .option("url", "jdbc:postgresql://localhost:5432/mydb") \
    .option("dbtable", "employees_spark") \
    .option("user", "username") \
    .option("password", "password") \
    .option("driver", "org.postgresql.Driver") \
    .mode("overwrite") \
    .save()
```

### 2.3 Advanced DataFrame Operations

```python
from pyspark.sql.functions import *
from pyspark.sql.window import Window

# Create sample sales data
sales_data = [
    ("2023-01-01", "Electronics", "Laptop", 1200, 2),
    ("2023-01-01", "Electronics", "Phone", 800, 5),
    ("2023-01-02", "Clothing", "Shirt", 50, 10),
    ("2023-01-02", "Electronics", "Tablet", 400, 3),
    ("2023-01-03", "Clothing", "Pants", 80, 7),
    ("2023-01-03", "Electronics", "Laptop", 1200, 1),
]

sales_schema = StructType([
    StructField("date", StringType(), True),
    StructField("category", StringType(), True),
    StructField("product", StringType(), True),
    StructField("price", IntegerType(), True),
    StructField("quantity", IntegerType(), True)
])

sales_df = spark.createDataFrame(sales_data, sales_schema)

# Convert string to date
sales_df = sales_df.withColumn("date", to_date("date", "yyyy-MM-dd"))

# Add calculated columns
sales_df = sales_df.withColumn("total_amount", col("price") * col("quantity"))

# Window functions
window_spec = Window.partitionBy("category").orderBy("date")

sales_with_window = sales_df.withColumn(
    "running_total",
    sum("total_amount").over(window_spec)
).withColumn(
    "row_number",
    row_number().over(window_spec)
)

print("Sales with window functions:")
sales_with_window.show()

# Pivot operations
pivot_df = sales_df.groupBy("date") \
    .pivot("category") \
    .agg(sum("total_amount"))

print("Pivot table:")
pivot_df.show()

# Join operations (self-join example)
category_stats = sales_df.groupBy("category") \
    .agg(avg("price").alias("avg_price"))

joined_df = sales_df.join(category_stats, "category")
print("Joined with category stats:")
joined_df.show()
```

### 2.4 Spark SQL

```python
# Register DataFrame as temporary view
sales_df.createOrReplaceTempView("sales")

# Use SQL queries
sql_result = spark.sql("""
    SELECT 
        category,
        COUNT(*) as product_count,
        SUM(price * quantity) as total_revenue,
        AVG(price) as avg_price
    FROM sales 
    GROUP BY category
    ORDER BY total_revenue DESC
""")

print("SQL Query Result:")
sql_result.show()

# Complex SQL with window functions
complex_sql = spark.sql("""
    SELECT 
        *,
        SUM(price * quantity) OVER (
            PARTITION BY category 
            ORDER BY date 
            ROWS UNBOUNDED PRECEDING
        ) as running_revenue,
        RANK() OVER (
            PARTITION BY category 
            ORDER BY price DESC
        ) as price_rank
    FROM sales
    ORDER BY category, date
""")

print("Complex SQL with window functions:")
complex_sql.show()

# Create and use UDFs (User Defined Functions)
def categorize_price(price):
    if price < 100:
        return "Low"
    elif price < 500:
        return "Medium"
    else:
        return "High"

# Register UDF
categorize_price_udf = spark.udf.register("categorize_price", categorize_price, StringType())

# Use UDF in SQL
spark.sql("""
    SELECT 
        product,
        price,
        categorize_price(price) as price_category
    FROM sales
""").show()
```

---

## 🔄 Chapter 3: Data Processing Patterns

### 3.1 ETL Pipeline Example

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import *
from pyspark.sql.types import *
import logging

class DataProcessor:
    """ETL pipeline for processing e-commerce data"""
    
    def __init__(self, spark_session):
        self.spark = spark_session
        self.logger = logging.getLogger(__name__)
    
    def extract_data(self, source_path):
        """Extract data from various sources"""
        try:
            # Read raw transaction data
            transactions = self.spark.read.option("header", "true") \
                                        .option("inferSchema", "true") \
                                        .csv(f"{source_path}/transactions.csv")
            
            # Read customer data
            customers = self.spark.read.json(f"{source_path}/customers.json")
            
            # Read product catalog
            products = self.spark.read.parquet(f"{source_path}/products.parquet")
            
            self.logger.info("Data extraction completed successfully")
            return transactions, customers, products
        
        except Exception as e:
            self.logger.error(f"Data extraction failed: {str(e)}")
            raise
    
    def transform_data(self, transactions, customers, products):
        """Transform and enrich data"""
        try:
            # Clean transactions data
            clean_transactions = transactions.filter(
                (col("transaction_id").isNotNull()) &
                (col("amount") > 0) &
                (col("customer_id").isNotNull())
            )
            
            # Add derived columns
            enhanced_transactions = clean_transactions.withColumn(
                "transaction_date", to_date("date", "yyyy-MM-dd")
            ).withColumn(
                "year", year("transaction_date")
            ).withColumn(
                "month", month("transaction_date")
            ).withColumn(
                "day_of_week", dayofweek("transaction_date")
            )
            
            # Join with customer data
            customer_transactions = enhanced_transactions.join(
                customers, "customer_id", "left"
            )
            
            # Join with product data
            enriched_data = customer_transactions.join(
                products, "product_id", "left"
            )
            
            # Calculate customer metrics
            customer_metrics = enriched_data.groupBy("customer_id") \
                .agg(
                    count("*").alias("total_transactions"),
                    sum("amount").alias("total_spent"),
                    avg("amount").alias("avg_transaction_amount"),
                    max("transaction_date").alias("last_transaction_date")
                )
            
            # Calculate product metrics
            product_metrics = enriched_data.groupBy("product_id", "product_name") \
                .agg(
                    count("*").alias("times_purchased"),
                    sum("amount").alias("total_revenue"),
                    countDistinct("customer_id").alias("unique_customers")
                )
            
            self.logger.info("Data transformation completed successfully")
            return enriched_data, customer_metrics, product_metrics
        
        except Exception as e:
            self.logger.error(f"Data transformation failed: {str(e)}")
            raise
    
    def load_data(self, enriched_data, customer_metrics, product_metrics, output_path):
        """Load processed data to output destination"""
        try:
            # Write enriched transactions
            enriched_data.write.mode("overwrite") \
                               .partitionBy("year", "month") \
                               .parquet(f"{output_path}/enriched_transactions")
            
            # Write customer metrics
            customer_metrics.write.mode("overwrite") \
                                  .parquet(f"{output_path}/customer_metrics")
            
            # Write product metrics
            product_metrics.write.mode("overwrite") \
                                 .parquet(f"{output_path}/product_metrics")
            
            # Write summary report
            summary = enriched_data.agg(
                count("*").alias("total_transactions"),
                sum("amount").alias("total_revenue"),
                countDistinct("customer_id").alias("unique_customers"),
                countDistinct("product_id").alias("unique_products")
            )
            
            summary.write.mode("overwrite").json(f"{output_path}/summary")
            
            self.logger.info("Data loading completed successfully")
            return True
        
        except Exception as e:
            self.logger.error(f"Data loading failed: {str(e)}")
            raise
    
    def run_pipeline(self, source_path, output_path):
        """Run the complete ETL pipeline"""
        try:
            # Extract
            transactions, customers, products = self.extract_data(source_path)
            
            # Transform
            enriched_data, customer_metrics, product_metrics = self.transform_data(
                transactions, customers, products
            )
            
            # Load
            self.load_data(enriched_data, customer_metrics, product_metrics, output_path)
            
            self.logger.info("ETL pipeline completed successfully")
            return True
        
        except Exception as e:
            self.logger.error(f"ETL pipeline failed: {str(e)}")
            return False

# Usage example
spark = SparkSession.builder \
    .appName("ETL Pipeline") \
    .master("local[*]") \
    .getOrCreate()

processor = DataProcessor(spark)
success = processor.run_pipeline("input_data", "output_data")

if success:
    print("ETL pipeline completed successfully")
else:
    print("ETL pipeline failed")
```

### 3.2 Real-time Analytics with Structured Streaming

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import *
from pyspark.sql.types import *

# Create Spark session with streaming capabilities
spark = SparkSession.builder \
    .appName("Real-time Analytics") \
    .master("local[*]") \
    .config("spark.sql.streaming.checkpointLocation", "/tmp/checkpoint") \
    .getOrCreate()

# Define schema for incoming JSON data
json_schema = StructType([
    StructField("timestamp", TimestampType(), True),
    StructField("user_id", StringType(), True),
    StructField("product_id", StringType(), True),
    StructField("action", StringType(), True),  # view, click, purchase
    StructField("amount", DoubleType(), True),
    StructField("category", StringType(), True)
])

# Read streaming data from Kafka
streaming_df = spark \
    .readStream \
    .format("kafka") \
    .option("kafka.bootstrap.servers", "localhost:9092") \
    .option("subscribe", "user-events") \
    .load()

# Parse JSON data
parsed_df = streaming_df.select(
    from_json(col("value").cast("string"), json_schema).alias("data")
).select("data.*")

# Add processing timestamp and window
windowed_df = parsed_df \
    .withColumn("processing_time", current_timestamp()) \
    .withWatermark("timestamp", "10 minutes")

# Real-time aggregations
# 1. Purchases by category in 5-minute windows
purchases_by_category = windowed_df \
    .filter(col("action") == "purchase") \
    .groupBy(
        window("timestamp", "5 minutes"),
        "category"
    ) \
    .agg(
        count("*").alias("purchase_count"),
        sum("amount").alias("total_revenue")
    )

# 2. Top products by views in 10-minute windows
top_products = windowed_df \
    .filter(col("action") == "view") \
    .groupBy(
        window("timestamp", "10 minutes"),
        "product_id"
    ) \
    .count() \
    .withColumnRenamed("count", "view_count")

# 3. User activity summary
user_activity = windowed_df \
    .groupBy(
        window("timestamp", "15 minutes"),
        "user_id"
    ) \
    .agg(
        countDistinct("action").alias("unique_actions"),
        sum(when(col("action") == "purchase", col("amount")).otherwise(0)).alias("total_spent")
    )

# Output streams
# Console output for debugging
console_query = purchases_by_category.writeStream \
    .outputMode("update") \
    .format("console") \
    .trigger(processingTime="30 seconds") \
    .start()

# Write to Parquet for further analysis
parquet_query = top_products.writeStream \
    .outputMode("append") \
    .format("parquet") \
    .option("path", "/tmp/streaming_output/top_products") \
    .trigger(processingTime="1 minute") \
    .start()

# Memory sink for interactive queries
memory_query = user_activity.writeStream \
    .outputMode("update") \
    .format("memory") \
    .queryName("user_activity_table") \
    .trigger(processingTime="30 seconds") \
    .start()

# Wait for termination
console_query.awaitTermination()
```

---

## 🌐 Chapter 4: Integration with Flask APIs

### 4.1 Flask-Spark Integration

```python
from flask import Flask, request, jsonify, Response
from pyspark.sql import SparkSession
from pyspark.sql.functions import *
import json
import threading
import time

class SparkAnalyticsService:
    """Service class for Spark analytics operations"""
    
    def __init__(self):
        self.spark = SparkSession.builder \
            .appName("Flask-Spark Integration") \
            .master("local[*]") \
            .config("spark.sql.adaptive.enabled", "true") \
            .getOrCreate()
        
        # Cache commonly used datasets
        self.cached_data = {}
        self.load_datasets()
    
    def load_datasets(self):
        """Load and cache datasets"""
        try:
            # Load sales data
            self.sales_df = self.spark.read.parquet("data/sales.parquet")
            self.sales_df.cache()
            
            # Load customer data
            self.customers_df = self.spark.read.parquet("data/customers.parquet")
            self.customers_df.cache()
            
            print("Datasets loaded and cached successfully")
        except Exception as e:
            print(f"Error loading datasets: {str(e)}")
    
    def get_sales_summary(self, start_date=None, end_date=None, category=None):
        """Get sales summary with optional filters"""
        df = self.sales_df
        
        # Apply filters
        if start_date:
            df = df.filter(col("date") >= start_date)
        if end_date:
            df = df.filter(col("date") <= end_date)
        if category:
            df = df.filter(col("category") == category)
        
        # Calculate metrics
        summary = df.agg(
            count("*").alias("total_transactions"),
            sum("amount").alias("total_revenue"),
            avg("amount").alias("avg_transaction_amount"),
            countDistinct("customer_id").alias("unique_customers")
        ).collect()[0]
        
        return {
            "total_transactions": summary["total_transactions"],
            "total_revenue": float(summary["total_revenue"]) if summary["total_revenue"] else 0,
            "avg_transaction_amount": float(summary["avg_transaction_amount"]) if summary["avg_transaction_amount"] else 0,
            "unique_customers": summary["unique_customers"]
        }
    
    def get_top_products(self, limit=10, date_range=None):
        """Get top-selling products"""
        df = self.sales_df
        
        if date_range:
            df = df.filter(
                (col("date") >= date_range["start"]) &
                (col("date") <= date_range["end"])
            )
        
        top_products = df.groupBy("product_id", "product_name") \
            .agg(
                sum("quantity").alias("total_quantity"),
                sum("amount").alias("total_revenue"),
                count("*").alias("transaction_count")
            ) \
            .orderBy(col("total_revenue").desc()) \
            .limit(limit) \
            .collect()
        
        return [
            {
                "product_id": row["product_id"],
                "product_name": row["product_name"],
                "total_quantity": row["total_quantity"],
                "total_revenue": float(row["total_revenue"]),
                "transaction_count": row["transaction_count"]
            }
            for row in top_products
        ]
    
    def get_customer_analytics(self, customer_id=None):
        """Get customer analytics"""
        if customer_id:
            # Individual customer analytics
            customer_data = self.sales_df.filter(col("customer_id") == customer_id) \
                .agg(
                    count("*").alias("total_purchases"),
                    sum("amount").alias("total_spent"),
                    avg("amount").alias("avg_purchase_amount"),
                    max("date").alias("last_purchase_date"),
                    countDistinct("product_id").alias("unique_products_purchased")
                ).collect()
            
            if customer_data:
                row = customer_data[0]
                return {
                    "customer_id": customer_id,
                    "total_purchases": row["total_purchases"],
                    "total_spent": float(row["total_spent"]) if row["total_spent"] else 0,
                    "avg_purchase_amount": float(row["avg_purchase_amount"]) if row["avg_purchase_amount"] else 0,
                    "last_purchase_date": row["last_purchase_date"].strftime("%Y-%m-%d") if row["last_purchase_date"] else None,
                    "unique_products_purchased": row["unique_products_purchased"]
                }
            else:
                return None
        else:
            # Overall customer analytics
            customer_segments = self.sales_df.groupBy("customer_id") \
                .agg(sum("amount").alias("total_spent")) \
                .withColumn(
                    "segment",
                    when(col("total_spent") > 1000, "High Value")
                    .when(col("total_spent") > 500, "Medium Value")
                    .otherwise("Low Value")
                ) \
                .groupBy("segment") \
                .count() \
                .collect()
            
            return {
                "customer_segments": [
                    {"segment": row["segment"], "count": row["count"]}
                    for row in customer_segments
                ]
            }
    
    def process_batch_data(self, data):
        """Process batch data upload"""
        try:
            # Convert input data to DataFrame
            df = self.spark.createDataFrame(data)
            
            # Perform processing
            processed_df = df.withColumn("processed_timestamp", current_timestamp())
            
            # Save results
            output_path = f"output/batch_processing_{int(time.time())}"
            processed_df.write.mode("overwrite").parquet(output_path)
            
            return {
                "status": "success",
                "records_processed": df.count(),
                "output_path": output_path
            }
        
        except Exception as e:
            return {
                "status": "error",
                "error_message": str(e)
            }

# Flask application
app = Flask(__name__)
analytics_service = SparkAnalyticsService()

@app.route('/api/analytics/sales/summary', methods=['GET'])
def get_sales_summary():
    """Get sales summary endpoint"""
    try:
        start_date = request.args.get('start_date')
        end_date = request.args.get('end_date')
        category = request.args.get('category')
        
        summary = analytics_service.get_sales_summary(start_date, end_date, category)
        
        return jsonify({
            "status": "success",
            "data": summary
        })
    
    except Exception as e:
        return jsonify({
            "status": "error",
            "error": str(e)
        }), 500

@app.route('/api/analytics/products/top', methods=['GET'])
def get_top_products():
    """Get top products endpoint"""
    try:
        limit = request.args.get('limit', 10, type=int)
        start_date = request.args.get('start_date')
        end_date = request.args.get('end_date')
        
        date_range = None
        if start_date and end_date:
            date_range = {"start": start_date, "end": end_date}
        
        top_products = analytics_service.get_top_products(limit, date_range)
        
        return jsonify({
            "status": "success",
            "data": top_products
        })
    
    except Exception as e:
        return jsonify({
            "status": "error",
            "error": str(e)
        }), 500

@app.route('/api/analytics/customers/<customer_id>', methods=['GET'])
def get_customer_analytics(customer_id):
    """Get individual customer analytics"""
    try:
        analytics = analytics_service.get_customer_analytics(customer_id)
        
        if analytics:
            return jsonify({
                "status": "success",
                "data": analytics
            })
        else:
            return jsonify({
                "status": "error",
                "error": "Customer not found"
            }), 404
    
    except Exception as e:
        return jsonify({
            "status": "error",
            "error": str(e)
        }), 500

@app.route('/api/analytics/customers', methods=['GET'])
def get_all_customers_analytics():
    """Get overall customer analytics"""
    try:
        analytics = analytics_service.get_customer_analytics()
        
        return jsonify({
            "status": "success",
            "data": analytics
        })
    
    except Exception as e:
        return jsonify({
            "status": "error",
            "error": str(e)
        }), 500

@app.route('/api/analytics/process-batch', methods=['POST'])
def process_batch_data():
    """Process batch data endpoint"""
    try:
        data = request.json.get('data', [])
        
        if not data:
            return jsonify({
                "status": "error",
                "error": "No data provided"
            }), 400
        
        result = analytics_service.process_batch_data(data)
        
        return jsonify(result)
    
    except Exception as e:
        return jsonify({
            "status": "error",
            "error": str(e)
        }), 500

@app.route('/api/health', methods=['GET'])
def health_check():
    """Health check endpoint"""
    try:
        # Test Spark connection
        test_df = analytics_service.spark.range(1)
        test_df.count()
        
        return jsonify({
            "status": "healthy",
            "spark_version": analytics_service.spark.version,
            "timestamp": time.time()
        })
    
    except Exception as e:
        return jsonify({
            "status": "unhealthy",
            "error": str(e)
        }), 500

if __name__ == '__main__':
    app.run(debug=True, host='0.0.0.0', port=5000)
```

### 4.2 Asynchronous Processing with Celery

```python
from celery import Celery
from flask import Flask, request, jsonify
from pyspark.sql import SparkSession
import time
import os

# Celery configuration
app = Flask(__name__)
app.config['CELERY_BROKER_URL'] = 'redis://localhost:6379/0'
app.config['CELERY_RESULT_BACKEND'] = 'redis://localhost:6379/0'

celery = Celery(app.name, broker=app.config['CELERY_BROKER_URL'])
celery.conf.update(app.config)

@celery.task(bind=True)
def process_large_dataset(self, data_path, output_path, processing_options):
    """Celery task for processing large datasets"""
    try:
        # Update task status
        self.update_state(state='PROCESSING', meta={'status': 'Initializing Spark session'})
        
        # Create Spark session
        spark = SparkSession.builder \
            .appName(f"LargeDataProcessing-{self.request.id}") \
            .master("local[*]") \
            .getOrCreate()
        
        # Update status
        self.update_state(state='PROCESSING', meta={'status': 'Loading data'})
        
        # Load data
        df = spark.read.option("header", "true") \
                      .option("inferSchema", "true") \
                      .csv(data_path)
        
        total_records = df.count()
        
        # Update status
        self.update_state(
            state='PROCESSING', 
            meta={'status': 'Processing data', 'total_records': total_records}
        )
        
        # Apply transformations based on options
        if processing_options.get('remove_duplicates'):
            df = df.dropDuplicates()
        
        if processing_options.get('filter_conditions'):
            for condition in processing_options['filter_conditions']:
                df = df.filter(condition)
        
        if processing_options.get('aggregations'):
            # Perform aggregations
            agg_df = df.groupBy(*processing_options['aggregations']['group_by']) \
                       .agg(*processing_options['aggregations']['functions'])
            df = agg_df
        
        # Update status
        processed_records = df.count()
        self.update_state(
            state='PROCESSING', 
            meta={
                'status': 'Saving results',
                'processed_records': processed_records
            }
        )
        
        # Save results
        df.write.mode("overwrite").parquet(output_path)
        
        # Clean up
        spark.stop()
        
        return {
            'status': 'completed',
            'total_records': total_records,
            'processed_records': processed_records,
            'output_path': output_path
        }
    
    except Exception as e:
        return {
            'status': 'failed',
            'error': str(e)
        }

@app.route('/api/process/start', methods=['POST'])
def start_processing():
    """Start asynchronous data processing"""
    try:
        data = request.json
        data_path = data.get('data_path')
        output_path = data.get('output_path')
        processing_options = data.get('processing_options', {})
        
        if not data_path or not output_path:
            return jsonify({
                'error': 'data_path and output_path are required'
            }), 400
        
        # Start Celery task
        task = process_large_dataset.delay(data_path, output_path, processing_options)
        
        return jsonify({
            'task_id': task.id,
            'status': 'started',
            'message': 'Processing started successfully'
        })
    
    except Exception as e:
        return jsonify({'error': str(e)}), 500

@app.route('/api/process/status/<task_id>', methods=['GET'])
def get_processing_status(task_id):
    """Get processing task status"""
    try:
        task = process_large_dataset.AsyncResult(task_id)
        
        if task.state == 'PENDING':
            response = {
                'task_id': task_id,
                'state': task.state,
                'status': 'Task is waiting to be processed'
            }
        elif task.state == 'PROCESSING':
            response = {
                'task_id': task_id,
                'state': task.state,
                'status': task.info.get('status', ''),
                'total_records': task.info.get('total_records'),
                'processed_records': task.info.get('processed_records')
            }
        elif task.state == 'SUCCESS':
            response = {
                'task_id': task_id,
                'state': task.state,
                'result': task.result
            }
        else:  # FAILURE
            response = {
                'task_id': task_id,
                'state': task.state,
                'error': str(task.info)
            }
        
        return jsonify(response)
    
    except Exception as e:
        return jsonify({'error': str(e)}), 500

if __name__ == '__main__':
    app.run(debug=True)
```

---

## ⚡ Chapter 5: Performance Optimization

### 5.1 Spark Configuration and Tuning

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import *
import time

class SparkOptimizer:
    """Class for Spark performance optimization techniques"""
    
    def __init__(self):
        self.spark = self.create_optimized_session()
    
    def create_optimized_session(self):
        """Create Spark session with optimized configurations"""
        return SparkSession.builder \
            .appName("OptimizedSparkApp") \
            .master("local[*]") \
            .config("spark.sql.adaptive.enabled", "true") \
            .config("spark.sql.adaptive.coalescePartitions.enabled", "true") \
            .config("spark.sql.adaptive.skewJoin.enabled", "true") \
            .config("spark.sql.cbo.enabled", "true") \
            .config("spark.sql.statistics.histogram.enabled", "true") \
            .config("spark.serializer", "org.apache.spark.serializer.KryoSerializer") \
            .config("spark.sql.execution.arrow.pyspark.enabled", "true") \
            .getOrCreate()
    
    def optimize_dataframe_operations(self, df):
        """Demonstrate DataFrame optimization techniques"""
        
        # 1. Caching frequently used DataFrames
        print("1. Caching DataFrame...")
        cached_df = df.cache()
        
        # Force caching by triggering an action
        start_time = time.time()
        count1 = cached_df.count()
        first_count_time = time.time() - start_time
        
        start_time = time.time()
        count2 = cached_df.count()  # This should be faster due to caching
        second_count_time = time.time() - start_time
        
        print(f"First count: {first_count_time:.3f}s")
        print(f"Second count (cached): {second_count_time:.3f}s")
        print(f"Speedup: {first_count_time/second_count_time:.2f}x")
        
        # 2. Partitioning optimization
        print("\n2. Partitioning optimization...")
        print(f"Original partitions: {df.rdd.getNumPartitions()}")
        
        # Repartition for better parallelism
        optimal_partitions = self.spark.sparkContext.defaultParallelism * 2
        repartitioned_df = df.repartition(optimal_partitions)
        print(f"Optimized partitions: {repartitioned_df.rdd.getNumPartitions()}")
        
        # 3. Column pruning and predicate pushdown
        print("\n3. Column pruning and predicate pushdown...")
        # Only select needed columns early
        pruned_df = df.select("id", "category", "amount", "date") \
                      .filter(col("amount") > 100)  # Push filter down
        
        # 4. Broadcast joins for small tables
        print("\n4. Broadcast join optimization...")
        small_df = self.spark.range(1000).select(col("id").alias("category_id"))
        
        # Force broadcast join
        broadcasted_join = df.join(broadcast(small_df), 
                                 df.category == small_df.category_id, 
                                 "inner")
        
        return cached_df
    
    def demonstrate_partitioning_strategies(self, df):
        """Demonstrate different partitioning strategies"""
        
        print("Partitioning Strategies:")
        
        # 1. Hash partitioning
        print("\n1. Hash partitioning by category:")
        hash_partitioned = df.repartition(4, "category")
        print(f"Partitions: {hash_partitioned.rdd.getNumPartitions()}")
        
        # Show partition distribution
        partition_counts = hash_partitioned.rdd.mapPartitionsWithIndex(
            lambda i, iterator: [(i, sum(1 for _ in iterator))]
        ).collect()
        print("Partition distribution:", partition_counts)
        
        # 2. Range partitioning (for ordered data)
        print("\n2. Range partitioning by amount:")
        if "amount" in df.columns:
            range_partitioned = df.repartitionByRange(4, "amount")
            print(f"Range partitions: {range_partitioned.rdd.getNumPartitions()}")
        
        # 3. Coalescing (reducing partitions)
        print("\n3. Coalescing partitions:")
        coalesced = df.coalesce(2)
        print(f"Coalesced partitions: {coalesced.rdd.getNumPartitions()}")
    
    def optimize_joins(self, large_df, small_df):
        """Demonstrate join optimization techniques"""
        
        print("Join Optimization Techniques:")
        
        # 1. Broadcast Hash Join (for small tables)
        print("\n1. Broadcast Hash Join:")
        start_time = time.time()
        broadcast_join = large_df.join(broadcast(small_df), "id", "inner")
        broadcast_result = broadcast_join.count()
        broadcast_time = time.time() - start_time
        print(f"Broadcast join time: {broadcast_time:.3f}s")
        
        # 2. Bucketed Join (for large tables with same bucketing)
        print("\n2. Bucketed tables:")
        # Save as bucketed tables
        large_df.write.mode("overwrite") \
               .bucketBy(4, "id") \
               .saveAsTable("large_bucketed")
        
        small_df.write.mode("overwrite") \
               .bucketBy(4, "id") \
               .saveAsTable("small_bucketed")
        
        # Join bucketed tables (more efficient)
        bucketed_large = self.spark.table("large_bucketed")
        bucketed_small = self.spark.table("small_bucketed")
        
        start_time = time.time()
        bucketed_join = bucketed_large.join(bucketed_small, "id", "inner")
        bucketed_result = bucketed_join.count()
        bucketed_time = time.time() - start_time
        print(f"Bucketed join time: {bucketed_time:.3f}s")
        
        # 3. Sort-Merge Join optimization
        print("\n3. Sort-Merge Join with pre-sorting:")
        sorted_large = large_df.sortWithinPartitions("id")
        sorted_small = small_df.sortWithinPartitions("id")
        
        start_time = time.time()
        sorted_join = sorted_large.join(sorted_small, "id", "inner")
        sorted_result = sorted_join.count()
        sorted_time = time.time() - start_time
        print(f"Sorted join time: {sorted_time:.3f}s")
    
    def memory_and_storage_optimization(self, df):
        """Demonstrate memory and storage optimization"""
        
        print("Memory and Storage Optimization:")
        
        # 1. Storage levels
        print("\n1. Different storage levels:")
        from pyspark import StorageLevel
        
        # Memory only
        df.persist(StorageLevel.MEMORY_ONLY)
        print("Cached in memory only")
        
        # Memory and disk
        df.persist(StorageLevel.MEMORY_AND_DISK)
        print("Cached in memory and disk")
        
        # Serialized memory (saves space)
        df.persist(StorageLevel.MEMORY_ONLY_SER)
        print("Cached in serialized memory")
        
        # 2. Column compression
        print("\n2. Optimized file formats:")
        
        # Write as Parquet (column-oriented, compressed)
        df.write.mode("overwrite") \
          .option("compression", "snappy") \
          .parquet("optimized_data.parquet")
        
        # Write as Delta (versioned, ACID transactions)
        # Requires delta-spark package
        # df.write.mode("overwrite").format("delta").save("delta_table")
        
        # 3. Data skipping with Z-ordering (Delta Lake)
        print("\n3. Data layout optimization:")
        # This requires Delta Lake
        # spark.sql("OPTIMIZE delta_table ZORDER BY (category, date)")
    
    def monitoring_and_debugging(self, df):
        """Demonstrate monitoring and debugging techniques"""
        
        print("Monitoring and Debugging:")
        
        # 1. Execution plan analysis
        print("\n1. Query execution plan:")
        df.filter(col("amount") > 1000).explain(True)
        
        # 2. Statistics collection
        print("\n2. Table statistics:")
        df.createOrReplaceTempView("temp_table")
        self.spark.sql("ANALYZE TABLE temp_table COMPUTE STATISTICS")
        
        # 3. Custom metrics
        print("\n3. Custom accumulator for monitoring:")
        from pyspark.util import AccumulatorParam
        
        # Create custom accumulator
        processed_records = self.spark.sparkContext.accumulator(0)
        
        def process_with_monitoring(row):
            processed_records.add(1)
            return row
        
        # Use in transformation
        monitored_df = df.rdd.map(process_with_monitoring).toDF(df.schema)
        monitored_df.count()
        
        print(f"Processed records: {processed_records.value}")

# Usage example
def main():
    optimizer = SparkOptimizer()
    
    # Create sample data
    large_df = optimizer.spark.range(1000000).select(
        col("id"),
        (col("id") % 10).alias("category"),
        (rand() * 1000).alias("amount"),
        current_date().alias("date")
    )
    
    small_df = optimizer.spark.range(10).select(
        col("id"),
        concat(lit("category_"), col("id")).alias("name")
    )
    
    # Run optimization demonstrations
    optimizer.optimize_dataframe_operations(large_df)
    optimizer.demonstrate_partitioning_strategies(large_df)
    optimizer.optimize_joins(large_df, small_df)
    optimizer.memory_and_storage_optimization(large_df)
    optimizer.monitoring_and_debugging(large_df)
    
    optimizer.spark.stop()

if __name__ == "__main__":
    main()
```

---

## 🚀 Chapter 6: Production Deployment

### 6.1 Production Configuration

```python
import os
from pyspark.sql import SparkSession
from pyspark.conf import SparkConf
import logging

class ProductionSparkConfig:
    """Production Spark configuration management"""
    
    def __init__(self, environment="production"):
        self.environment = environment
        self.config = self.get_spark_config()
    
    def get_spark_config(self):
        """Get Spark configuration for production"""
        conf = SparkConf()
        
        if self.environment == "production":
            return self.production_config(conf)
        elif self.environment == "staging":
            return self.staging_config(conf)
        else:
            return self.development_config(conf)
    
    def production_config(self, conf):
        """Production Spark configuration"""
        return conf.setAll([
            # Application settings
            ("spark.app.name", os.getenv("SPARK_APP_NAME", "ProductionSparkApp")),
            ("spark.master", os.getenv("SPARK_MASTER", "yarn")),
            
            # Resource allocation
            ("spark.executor.instances", os.getenv("SPARK_EXECUTOR_INSTANCES", "10")),
            ("spark.executor.cores", os.getenv("SPARK_EXECUTOR_CORES", "4")),
            ("spark.executor.memory", os.getenv("SPARK_EXECUTOR_MEMORY", "8g")),
            ("spark.executor.memoryFraction", "0.8"),
            ("spark.driver.memory", os.getenv("SPARK_DRIVER_MEMORY", "4g")),
            ("spark.driver.cores", os.getenv("SPARK_DRIVER_CORES", "2")),
            
            # Performance optimization
            ("spark.sql.adaptive.enabled", "true"),
            ("spark.sql.adaptive.coalescePartitions.enabled", "true"),
            ("spark.sql.adaptive.skewJoin.enabled", "true"),
            ("spark.sql.cbo.enabled", "true"),
            ("spark.serializer", "org.apache.spark.serializer.KryoSerializer"),
            
            # Memory management
            ("spark.sql.execution.arrow.pyspark.enabled", "true"),
            ("spark.sql.execution.arrow.maxRecordsPerBatch", "10000"),
            
            # Shuffle optimization
            ("spark.sql.shuffle.partitions", "200"),
            ("spark.shuffle.service.enabled", "true"),
            
            # Security
            ("spark.authenticate", "true"),
            ("spark.network.crypto.enabled", "true"),
            ("spark.sql.execution.arrow.pyspark.enabled", "true"),
            
            # Monitoring and logging
            ("spark.eventLog.enabled", "true"),
            ("spark.eventLog.dir", os.getenv("SPARK_EVENTLOG_DIR", "hdfs://namenode:port/spark-logs")),
            ("spark.history.fs.logDirectory", os.getenv("SPARK_HISTORY_DIR", "hdfs://namenode:port/spark-logs")),
            
            # Dynamic allocation
            ("spark.dynamicAllocation.enabled", "true"),
            ("spark.dynamicAllocation.minExecutors", "2"),
            ("spark.dynamicAllocation.maxExecutors", "20"),
            ("spark.dynamicAllocation.initialExecutors", "5"),
        ])
    
    def create_spark_session(self):
        """Create Spark session with production configuration"""
        return SparkSession.builder \
            .config(conf=self.config) \
            .enableHiveSupport() \
            .getOrCreate()

# Production monitoring
class SparkMonitoring:
    """Production monitoring and alerting"""
    
    def __init__(self, spark_session):
        self.spark = spark_session
        self.logger = self.setup_logging()
    
    def setup_logging(self):
        """Setup production logging"""
        logging.basicConfig(
            level=logging.INFO,
            format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
            handlers=[
                logging.FileHandler('/var/log/spark/application.log'),
                logging.StreamHandler()
            ]
        )
        return logging.getLogger(__name__)
    
    def log_job_metrics(self, job_name, start_time, end_time, records_processed, status):
        """Log job execution metrics"""
        duration = end_time - start_time
        
        metrics = {
            "job_name": job_name,
            "start_time": start_time,
            "end_time": end_time,
            "duration_seconds": duration,
            "records_processed": records_processed,
            "records_per_second": records_processed / duration if duration > 0 else 0,
            "status": status
        }
        
        self.logger.info(f"Job metrics: {metrics}")
        
        # Send to monitoring system (Prometheus, CloudWatch, etc.)
        # self.send_metrics_to_prometheus(metrics)
    
    def check_data_quality(self, df, table_name):
        """Check data quality and log issues"""
        quality_checks = {
            "total_records": df.count(),
            "null_count": df.filter(col("id").isNull()).count(),
            "duplicate_count": df.count() - df.dropDuplicates().count()
        }
        
        # Log quality metrics
        self.logger.info(f"Data quality for {table_name}: {quality_checks}")
        
        # Alert if quality issues found
        if quality_checks["null_count"] > 0:
            self.logger.warning(f"Found {quality_checks['null_count']} null records in {table_name}")
        
        if quality_checks["duplicate_count"] > 0:
            self.logger.warning(f"Found {quality_checks['duplicate_count']} duplicate records in {table_name}")
        
        return quality_checks

# Production deployment script
class ProductionETL:
    """Production ETL pipeline"""
    
    def __init__(self):
        config = ProductionSparkConfig("production")
        self.spark = config.create_spark_session()
        self.monitoring = SparkMonitoring(self.spark)
    
    def run_daily_etl(self, date):
        """Run daily ETL pipeline"""
        job_name = f"daily_etl_{date}"
        start_time = time.time()
        
        try:
            self.monitoring.logger.info(f"Starting {job_name}")
            
            # Extract
            raw_data = self.extract_daily_data(date)
            
            # Transform
            processed_data = self.transform_data(raw_data)
            
            # Quality checks
            quality_metrics = self.monitoring.check_data_quality(processed_data, "daily_processed")
            
            # Load
            self.load_data(processed_data, date)
            
            end_time = time.time()
            
            # Log success metrics
            self.monitoring.log_job_metrics(
                job_name, start_time, end_time, 
                quality_metrics["total_records"], "SUCCESS"
            )
            
            return True
        
        except Exception as e:
            end_time = time.time()
            self.monitoring.logger.error(f"Job {job_name} failed: {str(e)}")
            
            # Log failure metrics
            self.monitoring.log_job_metrics(
                job_name, start_time, end_time, 0, "FAILED"
            )
            
            # Send alert
            self.send_failure_alert(job_name, str(e))
            
            return False
    
    def extract_daily_data(self, date):
        """Extract daily data from various sources"""
        # Implementation depends on data sources
        pass
    
    def transform_data(self, raw_data):
        """Transform data with error handling"""
        # Implementation with transformations
        pass
    
    def load_data(self, processed_data, date):
        """Load data to target systems"""
        # Implementation for loading
        pass
    
    def send_failure_alert(self, job_name, error_message):
        """Send failure alert to monitoring systems"""
        # Implementation for alerting (Slack, email, PagerDuty, etc.)
        pass
```

This comprehensive PySpark tutorial covers everything from basic concepts to production deployment. You now have the knowledge to process large datasets efficiently and integrate Spark capabilities into your full-stack Python applications.

---

## 🎯 Key Takeaways

1. **Spark Architecture**: Understanding RDDs, DataFrames, and distributed computing
2. **Performance Optimization**: Caching, partitioning, and join strategies
3. **Production Readiness**: Monitoring, logging, and error handling
4. **Integration**: Seamless integration with Flask APIs and web applications
5. **Real-time Processing**: Structured streaming for real-time analytics

## 🚀 Next Steps

Continue your journey with:
- **[Testing Spark Applications](../07-testing/README.md)**
- **[Deployment and DevOps](../08-deployment/README.md)**
- **[Complete Projects](../09-projects/README.md)**

**Practice Projects:**
1. Build a real-time analytics dashboard with Spark Streaming
2. Create a data lakehouse with Delta Lake
3. Implement a machine learning pipeline with MLlib

You're now equipped to handle big data processing in your full-stack applications! 🎉