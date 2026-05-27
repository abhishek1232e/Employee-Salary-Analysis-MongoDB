Day 8 Employee Salary Analysis (MongoDB Compass)

Project Overview
Created an employee salary database using MongoDB Compass. Used aggregation pipelines to analyze salary distribution across departments and designations.

Database Setup

Database Name: employee_db
Collection Name: employees

Documents Structure
{
  emp_id: Integer,
  emp_name: String,
  department: String,
  designation: String,
  salary: Integer,
  joining_date: String,
  experience_years: Integer
}

Sample Data
15 employees across 5 departments (IT, HR, Sales, Finance, Marketing)

Aggregation Queries and Results

Query 1: All Employees
db.employees.find({})
Result: 15 employees listed with complete details

Query 2: Average Salary by Department
db.employees.aggregate([
  { $group: { _id: "$department", avg_salary: { $avg: "$salary" } } }
])

Results:
IT Department: 80,000
Finance Department: 67,000
Sales Department: 70,000
HR Department: 64,000
Marketing Department: 67,000

Query 3: Highest Paid Employees (Top 5)
db.employees.aggregate([
  { $sort: { salary: -1 } },
  { $limit: 5 }
])

Results:
Rajesh (IT): 95,000
Vikram (Sales): 90,000
Sneha (Finance): 88,000
Amit (HR): 85,000
Pooja (Marketing): 82,000

Query 4: Salary by Designation
db.employees.aggregate([
  { $group: { _id: "$designation", avg_salary: { $avg: "$salary" } } }
])

Results:
Manager: 88,000
Developer: 75,000
Executive: 55,000

Query 5: Department Salary Summary
db.employees.aggregate([
  { 
    $group: { 
      _id: "$department",
      emp_count: { $sum: 1 },
      min_salary: { $min: "$salary" },
      max_salary: { $max: "$salary" },
      avg_salary: { $avg: "$salary" }
    }
  }
])

Results:
IT: 4 employees, Min 72,000, Max 95,000, Avg 80,000
Finance: 3 employees, Min 56,000, Max 88,000, Avg 67,000
Sales: 3 employees, Min 58,000, Max 90,000, Avg 70,000
HR: 3 employees, Min 53,000, Max 85,000, Avg 64,000
Marketing: 2 employees, Min 52,000, Max 82,000, Avg 67,000

Skills Demonstrated
- MongoDB database creation
- Collection creation
- Document insertion
- Aggregation pipelines
- $group stage for grouping
- $sort stage for sorting
- $limit stage for limiting results
- $avg, $sum, $min, $max operators

Files Included
- employee_queries.json: Complete MongoDB aggregation queries
- Screenshots folder: All query results

Created
May 2024

Author
Abhishek C D
