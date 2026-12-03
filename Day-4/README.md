# 🌱 GreenMate – Day 4
## Google Sheets Inventory Integration

### Objective
To connect GreenMate with a Google Sheets nursery inventory and retrieve plant prices and stock availability.

### Technologies Used
- Python
- Google Colab
- Google Sheets
- gspread
- Pandas
- Groq API
- GPT-OSS 120B

### Implementation

**1. Google Sheets Integration**
- Created a nursery inventory spreadsheet.
- Connected Google Sheets with Python.
- Retrieved inventory records.

**2. Inventory Management**
- Searched plants by name.
- Filtered indoor and outdoor plants.
- Checked stock availability.
- Excluded unavailable plants.

**3. Budget Recommendations**
- Recommended plants based on customer budgets.
- Filtered inventory using plant prices.

**4. AI Integration**
- Connected inventory information with Groq.
- Extracted budget and category from natural-language questions.
- Generated plant recommendations.

**5. Interactive Chatbot**
- Built a conversational nursery assistant.
- Added inventory refresh functionality.
- Tested stock updates.

### Workflow

Customer Question → Question Understanding → Google Sheets Inventory → Stock and Budget Filtering → Groq AI → Plant Recommendation

### Learning Outcomes
- Learned Google Sheets integration.
- Used gspread and Pandas.
- Built inventory search functions.
- Implemented budget-based filtering.
- Connected external data with an LLM.
- Built an interactive inventory chatbot.

### Future Enhancements
- Customer order management.
- Automatic stock deduction after purchases.
- Delivery tracking.
- Worker inventory dashboard.
- Payment integration.

### Conclusion
Developed a basic AI-powered nursery assistant that retrieves plant information, checks inventory availability and recommends plants based on customer requirements.
