# Webhook Challenge - Spring Boot Application

A Spring Boot application that automatically generates a webhook, solves a SQL problem, and submits the solution using JWT authentication.

## 🎯 Overview

This Spring Boot application performs the following automated tasks on startup:

1. **Webhook Generation**: Sends a POST request to generate a webhook with registration details
2. **SQL Problem Solving**: Solves a predefined SQL query based on registration number (odd/even)
3. **Solution Submission**: Submits the SQL solution to the webhook URL using JWT authentication

## 📁 Project Structure

webhookchallenge/
├── .mvn/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── example/
│   │   │           └── webhookchallenge/
│   │   │               ├── config/
│   │   │               │   └── RestConfig.java
│   │   │               ├── model/
│   │   │               │   ├── SolutionRequest.java
│   │   │               │   ├── WebhookRequest.java
│   │   │               │   └── WebhookResponse.java
│   │   │               ├── runner/
│   │   │               │   └── ApplicationStartupRunner.java
│   │   │               ├── service/
│   │   │               │   ├── WebhookChallengeService.java
│   │   │               │   └── WebhookchallengeApplication.java
│   │   │               └── WebhookchallengeApplication.java
│   │   └── resources/
│   │       ├── static/
│   │       ├── templates/
│   │       └── application.properties
│   └── test/
├── target/
├── pom.xml
└── README.md


## 🔧 Requirements

- **Java**: 11 or higher
- **Maven**: 3.6.0 or higher
- **Spring Boot**: 2.7.x or higher
- **Internet Connection**: Required for API calls

## 🚀 Setup Instructions

### 1. Clone the Repository
```bash
git clone <repository-url>
cd webhookchallenge

2. Build the Project
bashmvn clean install
3. Run the Application
bashmvn spring-boot:run
Or run the JAR file:
bashjava -jar target/webhookchallenge-0.0.1-SNAPSHOT.jar
⚙️ How It Works
Startup Flow

Application Startup: ApplicationStartupRunner executes automatically
Webhook Generation: POST request sent to generate webhook endpoint
Response Processing: Extract webhook URL and access token
SQL Solution: Solve the SQL problem based on registration number (REG12347 - odd)
Solution Submission: POST the SQL query to webhook URL with JWT authentication

Registration Logic

Registration Number: REG12347 (ends in 47 - odd)
Question Type: Odd → Question 1 (Highest salary not on 1st day of month)

🌐 API Endpoints
1. Generate Webhook
httpPOST https://bfhldevapigw.healthrx.co.in/hiring/generateWebhook/JAVA
Content-Type: application/json

{
  "name": "John Doe",
  "regNo": "REG12347",
  "email": "john@example.com"
}
2. Submit Solution
httpPOST https://bfhldevapigw.healthrx.co.in/hiring/testWebhook/JAVA
Authorization: <accessToken>
Content-Type: application/json

{
  "finalQuery": "YOUR_SQL_QUERY_HERE"
}
🗄️ SQL Problem Statement
Database Schema
DEPARTMENT Table
ColumnTypeDescriptionDEPARTMENT_IDINTPrimary KeyDEPARTMENT_NAMEVARCHARDepartment Name
EMPLOYEE Table
ColumnTypeDescriptionEMP_IDINTPrimary KeyFIRST_NAMEVARCHAREmployee First NameLAST_NAMEVARCHAREmployee Last NameDOBDATEDate of BirthGENDERVARCHARGenderDEPARTMENTINTForeign Key to DEPARTMENT_ID
PAYMENTS Table
ColumnTypeDescriptionPAYMENT_IDINTPrimary KeyEMP_IDINTForeign Key to EMP_IDAMOUNTDECIMALSalary AmountPAYMENT_TIMETIMESTAMPPayment Date & Time
Sample Data
DEPARTMENT
DEPARTMENT_IDDEPARTMENT_NAME1HR2Finance3Engineering4Sales5Marketing6IT
EMPLOYEE
EMP_IDFIRST_NAMELAST_NAMEDOBGENDERDEPARTMENT1JohnWilliams1980-05-15Male32SarahJohnson1990-07-20Female23MichaelSmith1985-02-10Male34EmilyBrown1992-11-30Female45DavidJones1988-09-05Male56OliviaDavis1995-04-12Female17JamesWilson1983-03-25Male68SophiaAnderson1991-08-17Female49LiamMiller1979-12-01Male110EmmaTaylor1993-06-28Female5
PAYMENTS
PAYMENT_IDEMP_IDAMOUNTPAYMENT_TIME1265784.002025-01-01 13:44:12.8242462736.002025-01-06 18:36:37.8923169437.002025-01-01 10:19:21.5634367183.002025-01-02 17:21:57.3415266273.002025-02-01 11:49:15.7646571475.002025-01-01 07:24:14.4537170837.002025-02-03 19:11:31.5538669628.002025-01-02 10:41:15.1139471876.002025-02-01 12:16:47.80710370098.002025-02-03 10:11:17.34111667827.002025-02-02 19:21:27.75312569871.002025-02-05 17:54:17.45313272984.002025-03-05 09:37:35.97414167982.002025-03-01 06:09:51.98315670198.002025-03-02 10:34:35.75316474998.002025-03-02 09:27:26.162
Problem Requirements
Find the highest salary that was credited to an employee, but only for transactions that were NOT made on the 1st day of any month. Extract:

SALARY: Highest salary amount
NAME: Combined first and last name (FIRST_NAME + ' ' + LAST_NAME)
AGE: Employee age (calculated from DOB)
DEPARTMENT_NAME: Department name

Constraints

Exclude payments made on the 1st day of any month
Return only the employee with the highest qualifying salary
Combine first name and last name with a space in between
Calculate age based on current date

📊 Expected Output
The SQL query should return one row with columns:

SALARY - The highest salary amount not paid on 1st of month
NAME - Full name in format "FirstName LastName"
AGE - Employee's age
DEPARTMENT_NAME - Department name

Example output format:
SALARY    | NAME        | AGE | DEPARTMENT_NAME
----------|-------------|-----|----------------
74998.00  | Emily Brown | 32  | Sales
🛠️ Technologies Used

Spring Boot 2.7.x: Main framework
RestTemplate: HTTP client for API calls
Maven: Dependency management
SLF4J: Logging framework
Jackson: JSON processing

📝 Logging
The application includes comprehensive logging for:

Application startup events
API request/response details
SQL query execution
Error handling and debugging

Log levels can be configured in application.properties:
propertieslogging.level.com.example.webhookchallenge=DEBUG
logging.level.org.springframework.web.client=DEBUG
Sample log output:
2025-01-15 10:30:15.123 INFO  --- Starting webhook generation...
2025-01-15 10:30:16.456 DEBUG --- POST Request: https://bfhldevapigw.healthrx.co.in/hiring/generateWebhook/JAVA
2025-01-15 10:30:17.789 INFO  --- Received webhook URL and access token
2025-01-15 10:30:18.012 INFO  --- Submitting SQL solution...
2025-01-15 10:30:19.234 INFO  --- Solution submitted successfully
🔍 Troubleshooting
Common Issues

Connection Timeout

Check internet connectivity
Verify API endpoints are accessible
Check firewall settings


Authentication Errors

Ensure JWT token is correctly formatted
Check Authorization header format: Authorization: <accessToken>
Verify token hasn't expired


JSON Parsing Errors

Verify request body format matches expected structure
Check Content-Type headers are set correctly
Ensure special characters are properly escaped


SQL Query Issues

Verify SQL syntax is correct
Test query logic with sample data
Check date filtering conditions



Debug Mode
Enable debug logging to see detailed request/response information:
propertieslogging.level.root=DEBUG
logging.level.org.springframework.web=DEBUG
HTTP Response Codes

200 OK: Request successful
400 Bad Request: Invalid request format
401 Unauthorized: Invalid or missing JWT token
500 Internal Server Error: Server-side error

🔐 Security Notes

JWT tokens are used for authentication
Tokens are received from the webhook generation API
No hardcoded credentials in the application
All API communications use HTTPS

📞 Support
For issues or questions, please check:

Application logs for error details
API response messages and status codes
Network connectivity and DNS resolution
JSON request/response formatting

🚀 Future Enhancements
Potential improvements for this application:

Database integration for storing results
Web interface for monitoring execution
Configuration externalization
Retry mechanism for failed requests
Health check endpoints


Note: This application runs automatically on startup with no manual intervention required. The entire workflow is executed programmatically using the configured registration details (REG187 - odd question type).
