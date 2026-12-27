# Deepfake documents

Test documents for the made-up companies in the `deepfake-companies` repo. Every page and sheet says "Made-up company. Test data only."

- `companies/`: the 2,000 companies in its `companies/` folder.
- `gpt-v2/`: the 2,000 companies in its `gpt-v2/` folder.

Each company has its own folder, named by its company ID. To find one, look up the name in `companies.csv` in the other repo.

| File | What it is |
|---|---|
| `invoices/*.pdf` | Up to 5 sample unpaid invoices |
| `financial-statements.pdf` | Sales, profit, and what the company has and owes |
| `loan-request.pdf` | Owners, places, loans and insurance, with the loan asked for, if any |
| `borrowing-base.pdf` | How much it could borrow, using sample rules, not any real lender's |
| `customer-aging.xlsx` | Who owes it money, how late they are, and every unpaid invoice |
| `supplier-aging.xlsx` | Who it owes |
| `machine-list.xlsx` | Machines and their values |
| `payroll-and-stock.xlsx` | Pay and stock |

To make them again, use `generator/make_documents.py` in the other repo.
