Welcome to the green-turtle wiki!

# System Design Document for .NET Core 9 Web API Project: Pension Contribution Management System

## 1. Introduction

### 1.1 Purpose
This document outlines the system design for a **Pension Contribution Management System** built using **.NET Core 9 Web API**, **Entity Framework Core**, and **SQL Server**. The system is designed to manage member registrations, contributions, and benefit eligibility while enforcing business rules and ensuring data integrity.

### 1.2 Scope
The system will include the following features:
- **Member Management**: Register, update, retrieve, and soft-delete members.
- **Contribution Processing**: Handle monthly and voluntary contributions, calculate totals, generate statements, and enforce business rules.
- **Background Jobs**: Use **Hangfire** for asynchronous tasks like contribution validation, benefit eligibility updates, and interest calculations.
- **Data Validation**: Validate member details, contributions, and employer registrations.

---

## 2. Architecture

### 2.1 Overview
The system follows a **layered architecture** with the following layers:
1. **Presentation Layer**: Handles HTTP requests and responses.
2. **Application Layer**: Implements business logic and services.
3. **Data Access Layer**: Manages data operations using Entity Framework Core.
4. **Database Layer**: SQL Server for data storage.

### 2.2 Components
- **Controllers**: Handle HTTP requests and responses.
- **Services**: Implement business logic (e.g., contribution processing, eligibility checks).
- **Repositories**: Abstract data access operations.
- **DbContext**: Manages entity objects and database interactions.
- **Hangfire**: Handles background jobs (e.g., validation, notifications).
- **Models**: Represent data structures (e.g., Member, Contribution, Employer).

---

## 3. Data Model

### 3.1 Entity-Relationship Diagram (ERD)
[Include an ERD diagram here if available]

### 3.2 Entities
1. **Member**
   - `Id` (Primary Key)
   - `Name`
   - `DateOfBirth`
   - `Email`
   - `Phone`
   - `IsDeleted` (Soft Delete Flag)
   - `CreatedAt`
   - `UpdatedAt`

2. **Contribution**
   - `Id` (Primary Key)
   - `MemberId` (Foreign Key)
   - `Amount`
   - `ContributionDate`
   - `Type` (Monthly or Voluntary)
   - `IsValidated` (Flag for validation status)

3. **Employer**
   - `Id` (Primary Key)
   - `CompanyName`
   - `RegistrationNumber`
   - `IsActive` (Flag for active status)

4. **BenefitEligibility**
   - `Id` (Primary Key)
   - `MemberId` (Foreign Key)
   - `IsEligible` (Flag for eligibility status)
   - `EligibilityDate`

5. **InterestCalculation**
   - `Id` (Primary Key)
   - `MemberId` (Foreign Key)
   - `InterestAmount`
   - `CalculationDate`

### 3.3 Relationships
- **Member** has many **Contributions**.
- **Member** has one **BenefitEligibility**.
- **Member** has many **InterestCalculations**.
- **Employer** is associated with **Members** (optional, if needed).

---

## 4. API Design

### 4.1 Endpoints

#### A. Member Management
- **POST /api/members**: Register a new member.
- **PUT /api/members/{id}**: Update member details.
- **GET /api/members/{id}**: Retrieve a member by ID.
- **DELETE /api/members/{id}**: Soft-delete a member.

#### B. Contribution Processing
- **POST /api/contributions**: Add a new contribution (monthly or voluntary).
- **GET /api/contributions/member/{memberId}**: Retrieve all contributions for a member.
- **GET /api/contributions/statements/{memberId}**: Generate a contribution statement.
- **POST /api/contributions/validate**: Validate contributions (background job).

#### C. Employer Management
- **POST /api/employers**: Register a new employer.
- **PUT /api/employers/{id}**: Update employer details.
- **GET /api/employers/{id}**: Retrieve an employer by ID.

### 4.2 Request/Response Examples

#### Register a Member
- **Request**:
  ```json
  {
    "name": "John Doe",
    "dateOfBirth": "1980-01-01",
    "email": "john.doe@example.com",
    "phone": "1234567890"
  }
  ```
- **Response**:
  ```json
  {
    "id": 1,
    "name": "John Doe",
    "dateOfBirth": "1980-01-01",
    "email": "john.doe@example.com",
    "phone": "1234567890",
    "createdAt": "2025-03-24T10:00:00Z"
  }
  ```

#### Add a Contribution
- **Request**:
  ```json
  {
    "memberId": 1,
    "amount": 500.00,
    "contributionDate": "2025-03-24",
    "type": "Monthly"
  }
  ```
- **Response**:
  ```json
  {
    "id": 1,
    "memberId": 1,
    "amount": 500.00,
    "contributionDate": "2025-03-24",
    "type": "Monthly",
    "isValidated": false
  }
  ```

---

## 5. Background Jobs (Hangfire)

### 5.1 Tasks
1. **Contribution Validation**:
   - Validate contributions (e.g., amount > 0, valid date).
   - Mark contributions as valid or invalid.

2. **Benefit Eligibility Updates**:
   - Check if a member has met the minimum contribution period.
   - Update the `BenefitEligibility` table.

3. **Interest Calculations**:
   - Calculate interest on contributions periodically.
   - Store results in the `InterestCalculation` table.

4. **Failed Transaction Handling**:
   - Retry failed transactions or send notifications.

### 5.2 Implementation
- Use **Hangfire** to schedule and execute background jobs.
- Configure recurring jobs for tasks like interest calculations.

---

## 6. Data Validation

### 6.1 Member Validation
- **Name**: Required, max length 100.
- **Date of Birth**: Must be between 18 and 70 years old.
- **Email**: Valid email format.
- **Phone**: Valid phone number format.

### 6.2 Contribution Validation
- **Amount**: Must be greater than 0.
- **Contribution Date**: Must be a valid date and within the current month (for monthly contributions).

### 6.3 Employer Validation
- **Company Name**: Required, max length 200.
- **Registration Number**: Valid registration format.
- **IsActive**: Must be true for active employers.

---

## 7. Security Considerations

### 7.1 Authentication
- Use **JWT (JSON Web Tokens)** for authentication.
- Implement role-based access control (e.g., Admin, Member, Employer).

### 7.2 Authorization
- Restrict access to sensitive endpoints (e.g., contribution processing, benefit eligibility).

### 7.3 Data Protection
- Encrypt sensitive data (e.g., member details, contributions).
- Use HTTPS for secure communication.

---

## 8. Deployment Strategy

### 8.1 Environments
- **Development**: Local SQL Server instance.
- **Staging**: Dedicated SQL Server instance with test data.
- **Production**: High-availability SQL Server cluster.

### 8.2 CI/CD Pipeline
- Use **Azure DevOps** or **GitHub Actions** for automated builds, testing, and deployments.

### 8.3 Monitoring and Logging
- Use **Serilog** for logging.
- Integrate **Application Insights** for monitoring and diagnostics.

---

## 9. Conclusion

This document provides a detailed system design for the **Pension Contribution Management System**. By following this design, the system will be scalable, maintainable, and secure, meeting the needs of members, employers, and administrateorcs.