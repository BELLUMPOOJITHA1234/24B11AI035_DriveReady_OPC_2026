# Day 6 – GreenMate Automatic Stock Management

## Objective
To develop an automatic inventory management system that updates plant stock when customer orders are confirmed.

## Technologies Used
- Python
- Google Colab
- Google Sheets
- Pandas
- Gspread

## Features Implemented
1. Connected inventory and orders sheets.
2. Automatic stock deduction for confirmed orders.
3. Stock availability validation.
4. Duplicate stock deduction prevention.
5. Pending order protection.
6. Stock deduction tracking.
7. Updated inventory verification.

## Working Process
1. Customer places an order.
2. Nursery staff confirms the order.
3. GreenMate checks the order status.
4. Available plant stock is verified.
5. Ordered quantity is deducted from inventory.
6. The Stock_Deducted column is updated to YES.
7. Duplicate stock deductions are prevented.

## Example
- Plant: Money Plant
- Previous Stock: 25
- Ordered Quantity: 2
- Remaining Stock: 23
- Order Status: Confirmed
- Stock Deducted: YES

## Learning Outcomes
- Learned inventory automation using Python.
- Integrated Google Sheets with Python.
- Implemented stock validation.
- Prevented duplicate stock deductions.
- Connected order management with inventory management.

## Future Enhancements
- Low-stock alerts.
- Automatic order notifications.
- Sales and inventory reports.
- Supplier management.
- Worker dashboard.

## Conclusion
GreenMate now supports automatic stock deduction for confirmed customer orders. This helps nursery staff maintain updated inventory records and manage plant availability efficiently.
