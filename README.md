# snowpark_packages

# Snowflake External Python Package Integration Using Snowpark & Fuzzy Logic

## Project Overview

This project demonstrates how to integrate external Python packages with Snowflake using Snowpark Python User Defined Functions (UDFs).

The project uses Python libraries to perform statistical calculations, data cleaning, string similarity, and fuzzy logic-based student performance analysis directly within Snowflake.

The project is divided into two use cases:

**Use Case 1: Python Package Integration**

- Create Snowflake database, schema, and warehouse.
- Explore Python package availability in Snowflake.
- Create Python UDFs using NumPy.
- Perform average and standard deviation calculations.
- Implement data cleaning using Python UDFs.
- Perform string similarity using FuzzyWuzzy.
- Install the external `scikit-fuzzy` package locally.
- Configure Snowflake CLI for package integration.

**Use Case 2: Fuzzy Logic Student Performance Analysis**

- Create a Snowflake stage.
- Upload the external `scikit-fuzzy` package.
- Import the package into a Snowpark Python UDF.
- Create triangular fuzzy membership functions.
- Calculate Low, Medium, and High performance membership scores.
- Classify student performance.
- Generate performance summaries and personalized recommendations.

## Project Architecture

```text
Local Python Environment
          |
          v
Install External Python Package
          |
          v
Prepare Package ZIP
          |
          v
Snowflake CLI Connection
          |
          v
Upload Package to Snowflake Stage
          |
          v
Create Snowpark Python UDF
          |
          v
Import External Python Package
          |
          v
Apply Fuzzy Logic
          |
          v
Student Performance Analysis
          |
          v
Reports & Recommendations
```

## Technologies Used

| Technology | Purpose |
|---|---|
| Snowflake | Cloud data warehouse |
| Snowpark Python | Execute Python logic inside Snowflake |
| Python | Data processing and custom functions |
| NumPy | Statistical calculations |
| SciPy | Scientific computing dependency |
| NetworkX | Package dependency |
| scikit-fuzzy | Fuzzy logic implementation |
| FuzzyWuzzy | String similarity |
| Snowflake CLI | Snowflake command-line operations |
| SQL | Database objects and data analysis |

## Project Environment

**Database:** `SNOWPARK_PACKAGE_PROJECT`

**Schema:** `PACKAGE_ANALYTICS`

**Warehouse:** `SNOWPARK_PROJECT_WH`

**Stage:** `SCIFUZZY_STAGE`

**External Package:** `scikit-fuzzy`

**Package Version:** `0.4.2`

## Use Case 1: Python Package Integration

### 1. Create Snowflake Environment

Create a database:

```sql
CREATE DATABASE SNOWPARK_PACKAGE_PROJECT;
```

Create a schema:

```sql
CREATE SCHEMA PACKAGE_ANALYTICS;
```

Create a warehouse:

```sql
CREATE WAREHOUSE SNOWPARK_PROJECT_WH
WAREHOUSE_SIZE = 'X-SMALL'
AUTO_SUSPEND = 60
AUTO_RESUME = TRUE;
```

Select the project environment:

```sql
USE DATABASE SNOWPARK_PACKAGE_PROJECT;
USE SCHEMA PACKAGE_ANALYTICS;
USE WAREHOUSE SNOWPARK_PROJECT_WH;
```

### 2. Explore Available Python Packages

Check the available Python packages in Snowflake:

```sql
SELECT
    PACKAGE_NAME,
    VERSION,
    LANGUAGE,
    RUNTIME_VERSION
FROM INFORMATION_SCHEMA.PACKAGES
WHERE LANGUAGE = 'PYTHON'
ORDER BY PACKAGE_NAME, VERSION;
```

### 3. Create Python UDFs

The project implements Python UDFs for:

- Average calculation using NumPy.
- Standard deviation calculation.
- Array-based statistical calculations.
- Data cleaning and validation.
- String similarity using FuzzyWuzzy.

### 4. Student Data Processing

Create a student scores table and insert sample records.

```sql
CREATE TABLE STUDENT_SCORES (
    STUDENT_ID INT,
    STUDENT_NAME VARCHAR(100),
    SUBJECT VARCHAR(50),
    SCORE FLOAT
);
```

The Python UDFs are applied to calculate statistics and process the student scores.

### 5. Data Cleaning

The `CLEAN_SCORE` Python UDF validates student scores.

It checks for:

- NULL values.
- Negative scores.
- Scores greater than 100.
- Valid scores within the 0–100 range.

The function returns NULL for invalid scores and retains valid scores.

## Use Case 2: External Python Package and Fuzzy Logic

### 1. Install External Python Package

Install scikit-fuzzy in the local Python environment:

```bash
python -m pip install scikit-fuzzy==0.4.2
```

Verify installation:

```bash
python -m pip show scikit-fuzzy
```

### 2. Configure Snowflake CLI

Install Snowflake CLI:

```bash
python -m pip install snowflake-cli
```

Check the installed version:

```bash
snow --version
```

Add a Snowflake connection:

```bash
snow connection add
```

Test the connection:

```bash
snow connection test
```

Configure the account, username, role, warehouse, database, and schema as required by your Snowflake environment.

### 3. Create Snowflake Stage

```sql
CREATE STAGE SCIFUZZY_STAGE;
```

Verify the stage:

```sql
SHOW STAGES;
```

### 4. Upload External Package

Prepare the `scikit_fuzzy.zip` archive from the locally installed external package.

Use Snowflake CLI to upload the ZIP package to:

```text
@SCIFUZZY_STAGE
```

Verify the uploaded file:

```sql
LIST @SCIFUZZY_STAGE;
```

### 5. Create Fuzzy Membership Python UDF

Create a Python UDF named:

```text
FUZZY_TRIANGLE_MEMBERSHIP
```

The function accepts:

- Input value
- Starting point
- Peak point
- Ending point

It uses the triangular membership function from `scikit-fuzzy` to calculate the membership value.

The external ZIP package is imported through the Snowflake UDF `IMPORTS` configuration.

### 6. Test Fuzzy Membership

The function calculates membership values between 0 and 1.

Example test cases:

| Input | Expected Membership |
|---:|---:|
| 0 | 0 |
| 20 | 0.4 |
| 50 | 1 |
| 100 | 0 |

These values demonstrate how membership changes across a triangular fuzzy function with suitable points.

### 7. Student Performance Analysis

Create a student performance table:

```sql
CREATE TABLE STUDENT_PERFORMANCE (
    STUDENT_ID INT,
    STUDENT_NAME VARCHAR(100),
    MARKS FLOAT
);
```

Insert sample student records and calculate three membership scores:

- Low Performance
- Medium Performance
- High Performance

Use the fuzzy membership results to classify students based on their highest membership score.

### 8. Final Performance Report

Generate a report containing:

- Student ID
- Student Name
- Marks
- Low Membership Score
- Medium Membership Score
- High Membership Score
- Final Performance Category
- Personalized Recommendation

The project also calculates:

- Total number of students.
- Average marks.
- Highest marks.
- Lowest marks.
- Number of students in each performance category.

### 9. Personalized Recommendations

| Performance Category | Recommendation |
|---|---|
| Low | Additional coaching and foundational practice |
| Medium | Regular practice and improvement |
| High | Advanced learning opportunities |

A reusable view named `STUDENT_RECOMMENDATIONS` is created for student-level recommendations.

## Key Learning Outcomes

After completing this project, we understand:

1. How to integrate external Python packages with Snowflake.
2. How to use Snowpark Python UDFs.
3. How to check Python package availability.
4. How to use Snowflake CLI.
5. How to upload external packages to Snowflake stages.
6. How to implement fuzzy membership functions.
7. How to perform student performance classification.
8. How to generate analytical reports and recommendations.

## Project Use Cases

- External Python package integration with Snowflake.
- Statistical data processing.
- Data quality validation.
- Text similarity calculations.
- Fuzzy logic-based classification.
- Student performance analytics.
- Personalized recommendation generation.

## Conclusion

This project demonstrates how Snowflake and Snowpark Python can be combined with external Python libraries to perform advanced data processing and analytics.

By integrating `scikit-fuzzy` with Snowflake, we implement fuzzy logic-based student performance classification and generate meaningful recommendations.

The project provides practical experience in Snowflake, Python UDFs, external package integration, Snowflake CLI, and analytical processing.

---

**Project:** Snowflake External Python Package Integration Using Snowpark & Fuzzy Logic

**Domain:** Data Engineering and Analytics
