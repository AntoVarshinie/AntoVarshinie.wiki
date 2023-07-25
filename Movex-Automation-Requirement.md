**Project Name :** Movex Automation Requirement

**Project Title :** New initiative 

**Project Start Date :** 

**Project End Date :**

**Project Manager / Dept :** 

**Project Scope:** 

* The initial task involves extracting relevant information from invoices, identifying specific values and data's.

* Once extracted, the values are converted into Comma Separated Value[CSV] format for easy processing and storage.

* The CSV files are then kept in a closed status in the AMX database in a daily basis. 


The process involves extracting values from invoices, converting them into comma-separated values(CSV), and then storing the CSV file in a closed status in the AMX database on a daily base

**Scope:**

**1.Activities in scope:-**
* Invoice data needs to be converted into CSV file for closed status in AMX data base on daily basis.
* Create output CSV for each invoices.
* Output CSV should have both header and line item data of an invoice.
* Output CSV format has been given.
* Output CSV File Name should be in the format - DDMMYYYY(Current Date)_Invoice Number
* Fields like Invoice number, Supplier ID, WHID, POID, Invoice Date need to be replicated for all line items in the output.
* Invoice date field in the output csv should be in the format - YYYYMMDD
* Supplier ID field should have only the numeric and no other description like supplier name.
* WHID field should have only numeric and no other description like warehouse outlet name.
* If the invoice header data has Freight value it needs to be captured in the last row of the line items.
* GST from header field needs to be captured in the last row of the line items after Freight.
* If we have GST in line item, then the Net line total should be excluded by GST. 
* Divide the Net line total by 1.1 for the vendors highlighted in the Vendor Details sheet.
* Converted output CSVs should be placed in common share path


**2.Activties out scope :-**

Unit vendors need to handle manually by client 

**Process Flow :-**

![Movex Flow Chart](https://github.com/AntoVarshinie/AntoVarshinie/assets/138988177/402b6d34-ef69-4087-8db5-c2eb7aa665ad)


**Assumption dependencies :-** 

**Project Plan :-**
     