# MEN Project Kickoff

## 1. Brainstorm Project Ideas

- Loan Management System
- Payment Reconciliation System
- Banking Incident Management System

## 2. Choose a Project

**Project Name:** LoanOps

**What is your application about?**

A loan management system where users can manage customers, create loans and track installment payments.

**Who would use your application?**

Loan officers and employees who manage customer loans.

**What problem does your application solve?**

It helps users manage loans, calculate installments and keep track of payments and remaining balances in one place.

**What are three things users should be able to do?**

- Add and manage customers.
- Create loans and generate installment schedules.
- Record payments and check remaining loan balances.

## 3. Brainstorm Your Data

### First Schema — Customer

- fullName — String
- email — String
- phoneNumber — String
- customerReference — String
- owner — ObjectId

### Second Schema — Loan

- customer — ObjectId
- owner — ObjectId
- principal — Number
- duration — Number
- firstDueDate — Date
- repaymentDates — Array of Dates
- status — String (Draft, Active, Completed)

## 4. User Schema

**Additional fields:** None.

**User roles:** No, all users will have the same permissions and manage their own customers and loans.

## 5. Relationships

The Customer and Loan schemas will be related to the User schema.

Each user can have multiple customers, and each customer can have multiple loans.

## 6. Functionality and Permissions

The Customer model will have full CRUD functionality. Users can create, view, edit and delete customers who have no loans.

Users must be signed in to:

- View the dashboard.
- Manage customers.
- Manage loans.
- Record installment payments.

Users can only access their own customers and loans.

## 7. Visual Theme

**Style:** Simple, modern and professional.

**Colors:** Navy blue, white, light grey and green.

**Inspiration:** Banking applications.

## 8. Stretch Goals

- Add interest calculations.
- Highlight overdue installments.

These features will help users track loans and repayments more easily.

## 9. User Stories

1. As a loan officer, I want to add and manage customers so that I can keep track of their information.

2. As a loan officer, I want to create loans and automatically calculate installments so that I don't have to calculate them manually.

3. As a loan officer, I want to record installment payments so that I can track the remaining loan balance.
