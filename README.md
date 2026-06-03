# 💰 Cash Flow Minimizer System

## 📌 Overview
This project implements a **Cash Flow Minimizer System** in C++.  
The goal is to **reduce the number of financial transactions** required to settle debts among multiple banks while respecting the **available payment modes**.  

If two banks do not share a common payment mode, the system routes their settlement through a **World Bank** (which supports all modes).

---

## ⚙️ Features
- Accepts details of multiple banks:
  - Bank name
  - Supported payment modes
- Accepts multiple transactions (debtor → creditor with an amount).
- Computes **net amount owed** by each bank.
- Minimizes transactions by:
  - Matching banks with overlapping payment modes.
  - Using the World Bank as an intermediary when needed.
- Prints the **optimized transaction list** (who pays whom, how much, and via which mode).

## 🏦 Example Flow
Input:
Number of banks: 3

World Bank : WB 3 UPI NEFT SWIFT
Bank 1 : B1 2 UPI NEFT
Bank 2 : B2 1 SWIFT

Number of transactions: 2
0 th transaction : B1 B2 100
1 th transaction : B2 B1 50

makefile
Copy code

Output:
The transactions for minimum cash flow are as follows :

B1 pays Rs 50 to B2 via UPI

---

## 🖥️ How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/cash-flow-minimizer.git
   cd cash-flow-minimizer

   g++ -std=c++17 -O2 cash_flow.cpp -o cash_flow

   ./cash_flow

