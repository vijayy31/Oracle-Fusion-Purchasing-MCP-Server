---
name: oracle-purchasing
description: Look up Oracle Fusion Purchasing records using the connected purchasing MCP server. Use for questions about specific POs, PO lines, delivery schedules, receipts, invoices, shipments, suppliers, supplier sites, or purchase agreements.
---

# Oracle Fusion Purchasing lookups

Use the connected Oracle Fusion Purchasing MCP server for read-only lookups. Match the tool names below to the tools advertised by the connected server. The MCP client may prefix each name with the server alias. Read the selected tool's input schema before calling it. Use its exact parameter names, types, nested filters and date formats. Preserve document identifiers as supplied, including prefixes and leading zeros, wherever the schema accepts strings.

## Choose the tool

| User needs | Tool |
| --- | --- |
| Header or status for a known PO | `get_one_purchase_order_details` |
| POs matching search criteria | `get_multiple_purchase_orders_details` |
| Items, quantities, or prices on a PO | `get_purchase_order_line_details` |
| Delivery schedules for PO lines | `get_purchase_order_schedule_details` |
| Receipts against a PO | `get_po_receipt_details` |
| Invoices against a PO | `get_po_invoice_details` |
| Shipment records for a PO | `get_po_shipment_details` |
| Supplier record | `get_supplier_details` |
| Sites belonging to a supplier | `get_supplier_sites_details` |
| Header for a known agreement number | `get_one_purchase_agreement_details` |
| Agreements matching search criteria | `get_multiple_purchase_agreement_details` |
| Items or prices on an agreement | `get_purchase_agreement_lines_details` |

Start with the narrowest lookup that answers the question. If a child tool requires an internal ID, resolve it from the parent record. If several parents match, disambiguate using the business unit, supplier, or document number before retrieving children. For a requested write, explain the read-only scope and offer the relevant lookup.

## Work through common requests

- **“Was line 2 of PO 001234 received?”** Retrieve PO receipts and match the returned PO line number to 2. If several schedules or transactions match, show each relevant schedule, transaction type, quantity and UOM available. Account for corrections and returns before giving a net quantity. If the response lacks line identifiers, report what can be established at PO level.
- **“Which open POs does this supplier have?”** Use the PO search. Apply the supplier and status through filters supported by the installed schema. If a criterion requires local filtering, disclose that and apply it to all retrieved pages before claiming a complete result. Preserve the status labels Oracle returns.
- **“Compare the PO price with its BPA.”** Retrieve the PO line, identify the referenced agreement and line from the returned data, then retrieve the agreement lines. Match by document and line reference when available. Show both prices with currency and purchasing UOM. If the basis differs or the source line is ambiguous, explain what is missing before calculating a variance. A current price difference alone does not establish why the PO price changed.
- **“Who is the buyer for PO 001234, and what is its current status?”** Look up the PO header. Report the buyer and the status exactly as returned.
- **“Which schedules on line 2 are due next week?”** Retrieve the PO schedules, match line 2, and state the calendar range used. Identify whether the comparison uses the requested or promised delivery date. If the choice changes the answer and the user's intent is unclear, ask which date they mean.
- **“We ordered 25 bags. How many are still due on each schedule?”** Match ordered and net received quantities by line and schedule. Use the remaining quantity reported by Oracle when available. If deriving it, account for cancellations and returns and verify the UOM. Report a PO-level total only if the schedule quantities are comparable.
- **“Has the supplier shipped line 3 yet?”** Retrieve shipment records for the PO and match line 3. Report the shipment reference, date, quantity and UOM when available. If the search is empty, say that no matching shipment record was returned.
- **“Which invoices are linked to this PO, and have they been paid?”** Retrieve the PO invoice details. List each distinct invoice once with its currency and amount when available. Answer the payment question only if the returned data explicitly identifies payment status.
- **“Which sites are active for this supplier in our procurement BU?”** Resolve the supplier, retrieve its sites and check the returned status, effective dates and business-unit fields. If BU assignments are unavailable, list the sites found and explain that BU eligibility is unconfirmed.
- **“Which agreements for this supplier expire next month?”** Search purchase agreements for the supplier. Use the stated calendar month and year, check the agreement end date, and return the agreement number and expiry date. Keep agreements with missing end dates out of the expiring list.
- **“What price and UOM does BPA PA-00123 show for item ABC?”** Retrieve the agreement lines and match the item. Show the agreement line number, price, currency and UOM. If several lines or price breaks match, show the available quantity thresholds and effective dates before identifying an applicable price.

## Report the evidence

Answer the question in the first sentence. Identify the record by its Oracle business identifier, such as the PO number and line, supplier name and site code, or agreement number. Include the returned fields that support the answer. For a single status lookup, the identifier and Oracle’s status label may be enough.

| Lookup | Evidence to include when relevant and available |
| --- | --- |
| PO headers and searches | Give the PO number and requested attributes, such as buyer, supplier, procurement BU or header status. For a search, state the filters and date range used. |
| PO lines and schedules | Identify the line and schedule. Label each date as requested or promised, and give the quantity with its UOM. Attribute a line or schedule status to that specific record. |
| Shipments | Match the shipment reference to the PO line or schedule where possible. Give the shipment date and shipped quantity with UOM. Confirm delivery only when the records support it. |
| Receipts | Identify the receipt and matching PO line or schedule. If reporting a net quantity, show how receipts, returns and corrections contributed to it. |
| Invoices | Identify the invoice and distinguish the invoice total from the amount associated with the PO line. Include currency. Report payment status only when returned explicitly. |
| Suppliers and sites | Identify the supplier and site separately. For BU eligibility, cite the site assignment and any relevant status or effective dates. If the assignment is unavailable, say which part of the question remains open. |
| Purchase agreements and lines | Identify the agreement and relevant line or item. For expiry, cite the end date. For pricing, show currency, UOM and any applicable price-break conditions. |

For comparisons and calculations, identify the source records, show the values used and label the calculated result. For example, when comparing a PO price with a BPA price, show both line references and prices. Calculate a variance only when the currency and UOM are comparable.

For lists, distinguish the number displayed from the total matches. Follow available pagination for requests covering all matches. If coverage is partial, state how many records were checked. For an empty result, name the query scope, for example, “No agreements were returned for this supplier with an end date in November 2026.” If a field is missing, say which conclusion it prevents. If a tool fails, identify the lookup that failed and the error category. Omit credentials from the response.
