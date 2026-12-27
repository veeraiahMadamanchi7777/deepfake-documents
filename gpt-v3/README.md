# GPT v3 company documents

**Made-up company. Test data only.** These are synthetic business records for software testing. No payment is due. All amounts are in US dollars.

The 2,000 company folders cover the connected GPT v2 population. Each folder is named with the company ID, from `co-0000001` through `co-0002000`. For example, open [Foster Family Inn](co-0000001/) to see a complete packet. There are eight page designs, each shared by 250 companies. One company's pages and spreadsheet colors follow the same design throughout its folder.

## Files in each folder

| File | What it contains | Total files |
|---|---|---:|
| invoice-01.pdf through invoice-05.pdf | Five open sales invoices | 10,000 |
| bill-01.pdf through bill-03.pdf | Three open supplier bills | 6,000 |
| order-01.pdf and order-02.pdf | Orders for the first and second bills | 4,000 |
| delivery-01.pdf and delivery-02.pdf | Delivery or service notes matching those orders | 4,000 |
| bank-statement.pdf | December 2025 activity and closing cash | 2,000 |
| financials.pdf and financials.xlsx | Annual results and December 31 balance sheets for 2023, 2024 and 2025 | 4,000 |
| company-profile.pdf | Business history, products, working owners, management and site | 2,000 |
| employees.xlsx | Individual pay, roles and years with the company | 2,000 |
| equipment.xlsx | Machine and vehicle groups, quantities, book and quick-sale values | 2,000 |
| stock.xlsx | Inventory and value, only for companies with stock | 1,437 |
| customers.xlsx | Business accounts, sales, terms and amounts due | 2,000 |
| suppliers.xlsx | Suppliers, purchases, terms and unpaid balances | 2,000 |

There are **30,000 one-page PDFs and 11,437 Excel workbooks**, or 41,437 documents. The 563 companies with no stock have 20 files each. The remaining 1,437 have 21 each. The documents occupy 150,396,820 bytes (150.40 MB) in total. The largest file is 10,393 bytes. These totals exclude this README.

## How to reconcile the packet

Start with the [generator, source supplements and checks](https://github.com/veeraiahMadamanchi7777/deepfake-companies/tree/58614550abc99583a73c954d016bb8d5544d9b8d/gpt-v3). The [original profiles](https://github.com/veeraiahMadamanchi7777/deepfake-companies/tree/58614550abc99583a73c954d016bb8d5544d9b8d/gpt-v2/dataset/companies) are unchanged. The supplemental JSON for each ID points to its source and records the chosen invoices, the design and the simulated fields.

- PDF filenames give the position within a sample. Use the document number printed inside for matching. For 3,261 internal sales, both parties have copies with identical invoice numbers, issue dates, due dates and amounts. The remaining 6,739 sales go to outside customer accounts. The 2,739 external bills allocate existing third-party payables to simulated suppliers. These samples do not cover all outstanding items. The full customer and supplier worksheets reconcile to the balance sheet.
- Order and delivery 01 correspond to bill 01. Order and delivery 02 correspond to bill 02. One lot represents the entire recorded service or shipment. The supplementary order dates precede the delivery dates. The delivery date is the invoice issue date.
- Annual results and 2025 closing balances come from the company files. Only one balance sheet was available. The earlier two are estimates based on the sales ratio, with equity calculated from assets less liabilities. The bank activity is simulated from annual expenses and reconciles to closing cash. All accounts start with TEST and bank names are invented.
- The checker ran before generation. The five-company pilot was rendered for visual review. Each output was reopened, including extraction and rasterization for every PDF and cell comparisons for every workbook. The independent audit checks the two copies of internal trades and totals against source records.

See the [tools, fonts and license inventory](https://github.com/veeraiahMadamanchi7777/deepfake-companies/blob/58614550abc99583a73c954d016bb8d5544d9b8d/gpt-v3/LICENSES.md). The files were published to this branch in eight batches of 250 company folders.
