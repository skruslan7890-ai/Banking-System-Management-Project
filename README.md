# Banking-System-Management-Project
I developed a Banking System Management Project using SQL Server that automates the account creation process and maintains real-time transaction updates.

# The system simulates a real-world banking workflow, including:
  1. Account opening requests
  2. KYC approval process
  3. Automatic account creation
  4. Credit and debit transaction handling
  5. Real-time balance updates
  6. Monthly transaction history tracking

# Database Structure

# The project consists of four main tables:

1️⃣ account_opening_form
 . Stores customer application details.
 . Default KYC_Status is set to 'Pending'.
 . Contains customer information and opening balance.

2️⃣ bank
 . Main account table.
 . AccountNumber is auto-generated using IDENTITY.
 . Maintains CurrentBalance.

3️⃣ AccountHolderDetail
 . Stores detailed personal information of the account holder.

4️⃣ TransactionDetail
 . Stores all credit and debit transactions.
 . Default transaction date is set using GETDATE().
Automation Using Triggers

# Trigger 1: Account Creation After KYC Approval

When the KYC_Status is updated to 'Approved':
 . A new record is automatically inserted into the bank table.
 . Customer details are inserted into AccountHolderDetail.
 . This removes the need for manual account creation.

# Trigger 2: Real-Time Balance Update

When a new transaction is inserted:
 . If PaymentType = 'credit' → Balance increases.
 . If PaymentType = 'debit' → Balance decreases.
 . This ensures automatic balance maintenance.

# System Workflow

 . Customer submits account opening form.
 . KYC status remains Pending initially.
 . Admin updates KYC to Approved.
 . Trigger automatically creates the account.
 . Transactions automatically update the account balance.

 <img width="337" height="186" alt="1-9" src="https://github.com/user-attachments/assets/eaa8c93c-fb61-4c15-b99b-37b3aa701cc3" />


