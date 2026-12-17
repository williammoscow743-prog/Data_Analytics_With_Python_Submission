# Retail Sales AI Data Agent

## Project Objective
This project builds a working AI Data Agent on Databricks for a retail sales dataset. The agent was connected to the dataset, given a set of original instructions defining its role and behaviour, and then tested with ten business questions covering revenue, product performance, customer demographics, and monthly trends. Three of its answers were independently validated using SQL to confirm the agent could be trusted.

## Tools Used
- Databricks (notebooks, Spark DataFrames, Genie AI Data Agent, SQL Editor)
- Spark SQL
- Microsoft Word (write-up document)

## Dataset Overview
The dataset used is `retail_sales_dataset`, containing 1,000 retail sales transactions with the following columns:

| Column | Description |
|---|---|
| Transaction ID | Unique ID for each transaction |
| Date | Date of the transaction |
| Customer ID | Unique ID for the customer |
| Gender | Customer's gender |
| Age | Customer's age |
| Product Category | Category of the product bought (Beauty, Clothing, Electronics) |
| Quantity | Number of items bought |
| Price per Unit | Price of a single unit |
| Total Amount | Total value of the transaction |

## Steps Followed
1. Uploaded the retail sales dataset into Databricks and loaded it into a Spark DataFrame.
2. Reviewed the dataset using `df.printSchema()` and `df.describe()` to confirm column types and check summary statistics.
3. Registered the dataset as a table (`retail_sales_dataset`) for the agent to query.
4. Created a Genie Agent (Retail Sales Data Agent) and connected it to the table.
5. Wrote and entered original agent instructions defining its role, users, and behaviour.
6. Asked the agent ten business questions and recorded its answers.
7. Validated three of the answers using hand-written SQL queries.
8. Documented the full process, insights, and recommendations in a Word report.

## Agent Instructions
The agent was configured with the following original instructions:

> **Role:** This agent analyzes retail sales transactions to help with business decision-making. It gives insight into the data and can make business recommendations. Because it only has access to the retail sales transaction data (retail_sales_dataset), any recommendation it gives is flagged as being based only on this sales data — not on the full picture of the business (costs, stock, competitors, etc.).
>
> **Users:** Store owners and managers. Both can ask it questions or ask for advice on next steps.
>
> **Dataset:** The agent works only from the retail_sales_dataset table (Transaction ID, Date, Customer ID, Gender, Age, Product Category, Quantity, Price per Unit, Total Amount).
>
> **Question types it should expect:** Sales trends, product performance, customer demographics, and recommendations.
>
> **How it answers:** It explains the answer first, then shows the supporting number or table.
>
> **When it can't explain something:** It separates "what happened" from "why it happened." It will always try to show what happened if the data supports it. If asked why something happened and the data doesn't contain a reason (e.g. no marketing calendar, no competitor data), it admits it can't explain the cause, says why, and still shows the results it can produce.
>
> **Missing data / unanswerable questions:** If a question asks about something the dataset doesn't track (e.g. customer loyalty, categories that don't exist), it responds with "I don't have that column/data" rather than guessing or inventing an answer.
>
> **Handling vague questions:** If a question is unclear or too broad (e.g. "how are we doing?"), the agent asks a clarifying question first instead of guessing what the person means.

## Sample Questions Tested
1. What is the total sales revenue recorded in the dataset?
2. Which product category generated the highest total sales?
3. Which product category sold the highest quantity of products?
4. What is the average age of customers in the dataset?
5. Which gender generated the highest total sales revenue?
6. Which month recorded the highest sales revenue?
7. What is the average transaction value?
8. Which age group spends the most money?
9. What are the five largest transactions by total amount?
10. How do monthly sales trends change throughout the year?

Full questions, agent answers, and screenshots are in the write-up document.

## Key Insights
- Total sales revenue across the dataset is 456,000, from 1,000 transactions, giving an average transaction value of 456.
- Electronics is the strongest product category by revenue (156,905), while Clothing sells the highest number of individual units (894).
- Female customers generated more total revenue (232,840) than male customers.
- The average customer is about 41 years old, and customers aged 50+ spend the most overall (143,155).
- Sales fluctuate through the year: May 2023 was the strongest month (53,150) and September 2023 the weakest (23,620).
- The five largest individual transactions were all worth exactly 2,000, spread across different customers and months.

## Conclusion
This project successfully built and tested a working AI Data Agent on Databricks, guided by original instructions written specifically for this dataset. Validating the agent's answers with SQL confirmed its accuracy and reinforced why AI-generated results should always be checked before being used to make business decisions.

## Contents of This Repository
- `Retail_Sales_AI_Data_Agent_Report.docx` — full write-up document (title page, dataset description, screenshots, agent instructions, all 10 Q&As, 3 validations, insights, recommendations, conclusion)
- `README.md` — this file

## Author
William Moscow Lesiba Mathekuana
