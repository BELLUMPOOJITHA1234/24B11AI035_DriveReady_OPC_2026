# Day 6 – Campus Print Shop Workflow with LangGraph



## What does the workflow do?

A customer asks, “How much does colour printing cost?” The shop can answer
immediately. Another customer says, “I need two copies.” Before calculating
that bill, the shop needs to know how many pages to print, whether they are
colour or black-and-white, and whether the customer wants binding.

This project uses LangGraph to guide each request through the right steps.

## How it works

1. **Store the request.** `PrintShopState` is a `TypedDict` that holds the
   customer’s message, intent, order details, total price, and reply.
2. **Choose a path.** A keyword classifier returns one of three `Literal`
   values: `price`, `order`, or `pickup`. A conditional edge sends the
   request to the corresponding node.
3. **Check the order.** If details are missing, the workflow asks for them
   and checks the updated order again. Once the details are complete, it
   calculates the bill.
4. **Save and confirm.** The workflow saves the order in the `Orders` tab
   of the Campus Print Orders Google Sheet. After the save succeeds, it
   returns the total to the customer.

## The two decisions in the diagram

| Decision | Where the arrows lead |
|---|---|
| What does the customer need? | Price list, order check, or pickup response |
| Are all order details available? | Missing details → ask and check again. Complete details → calculate, save, and confirm. |

For pickup requests, the workflow directs the customer to the shop owner,
who can confirm the collection time.

## Test every path

The notebook uses `workflow.stream(..., stream_mode="updates")` to print
each node’s output. The table shows what to check in the saved output.

| Test | Customer request | Expected result |
|---|---|---|
| Price | “How much does colour printing cost?” | Shows the shop rates, including ₹10 per colour side. |
| Pickup | “Can I collect my order at 4 PM?” | Asks the customer to confirm the time with the owner. |
| Complete order | Two copies of 10 black-and-white pages, without binding | Calculates ₹40, saves the order, and confirms the total. |
| Missing details | “I need two copies.” Then enter 5 pages, colour, and no binding. | Asks for the missing details, checks again, and calculates ₹100. |

The order tests supply the known quantities in the starting state. For the
incomplete order, Colab prompts for the remaining details.

## How to run

Open `Campus_Print_Shop_Workflow_Day6.ipynb` in Google Colab and run the
cells in order. For the Google Sheets connection, use an account with edit
access and enter the spreadsheet link when prompted. Each order test adds
one row to the sheet.

## What I learned

The most useful part of the graph is the arrow that loops back after a
customer provides missing details. Both a complete order and an incomplete
order can use the same billing and saving steps.
