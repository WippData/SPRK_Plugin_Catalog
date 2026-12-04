# Inventory Count & Close

Value a physical inventory count and prepare its period-end adjustment. Use one
stock location, one unit of measure per item, and the company's base currency.
Each count date supports up to 500 lines.

## Import your count

1. Open **Inventory Counts** and choose **Import count**. Enter the physical count date.
2. Upload a CSV or XLSX with **SKU** and **Quantity**. Download the workflow template or
   use [the example CSV](templates/inventory-count.csv). Keep leading-zero SKUs as text.
3. Review the matched items, then choose **Calculate selected** to save the rows. SPRK copies the item's positive **Buy price**
   when available and otherwise uses its positive **Unit price**. These are current item
   values at import, so review them for the count date. Confirm the cost basis with your
   accountant where needed.
4. For a different cost, supply **Unit Cost Override** in the file or edit the saved
   count line. An explicit zero is a valid override. A blank override uses the saved item
   cost. If the item supplies neither price, enter a supported override before closing.

Use one row per active item and count date. The lookup uses the current company's SKU,
ignoring case and surrounding spaces. Use the line drawer to resolve a changed quantity
or cost for a previously saved item. The import reports conflicting copies so your
saved edits are preserved.

## Review and close

1. Run **Review and close** for that count date. Choose the Inventory asset account and the
   adjustment expense or Cost of Goods Sold account. Use a complete count covering that asset
   account.
2. Run the Trial Balance through the count date and enter the selected Inventory account's
   signed balance. Review all count lines and their applied costs. Keep all lines selected and choose **Calculate selected**.
3. Review and explicitly confirm the journal. SPRK checks the entered balance against the
   ledger and checks it again during posting. If the balance has changed, use a fresh
   Trial Balance and begin a new review.

The journal links to the reviewed count evidence, including the quantity, imported cost,
override, and extended value. If a posted count needs correction, use the existing journal
reversal or adjustment workflow and keep the original evidence with it.

The worksheet tracks dated physical counts. Use a separate stock system for sales,
receipts, or on-hand quantities between counts.
