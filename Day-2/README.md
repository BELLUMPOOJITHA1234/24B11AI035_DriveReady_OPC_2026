# 🌱 GreenMate – AI-Powered Plant Nursery Assistant

## Day 2: Building the First AI Agent

### 1. Overview

On Day 2, the basic GreenMate chatbot was upgraded into an AI agent capable of selecting and executing Python functions (tools) based on customer questions.

The agent uses an LLM through the Groq API to understand customer requirements, select suitable tools and generate helpful responses.

### 2. Objectives

- Understand the difference between chatbots and AI agents.
- Learn the concept of tool calling.
- Create Python functions as AI tools.
- Connect Python tools with the Groq API.
- Allow the LLM to select appropriate tools.
- Execute selected tools automatically.
- Send tool results back to the LLM.
- Build an interactive chatbot.
- Understand short-term conversation memory.

### 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application development |
| Google Colab | Development environment |
| Groq API | LLM integration |
| GPT-OSS 120B | Language model |
| Groq Python SDK | API communication |
| JSON | Tool arguments and results |

### 4. Tools Developed

**Tool 1: Plant Recommendation**

Function: `recommend_plants(budget)`

- Accepts the customer's budget.
- Checks the sample plant data.
- Returns plants within the budget.

**Tool 2: Plant Care Information**

Function: `get_plant_care(plant_name)`

- Accepts a plant name.
- Provides watering requirements.
- Provides sunlight information.
- Provides maintenance details.

### 5. AI Agent Implementation

The following workflow was implemented:

1. Customer enters a question.
2. LLM understands the customer's requirement.
3. LLM selects an appropriate Python tool.
4. Python extracts the tool arguments.
5. The selected function executes automatically.
6. Tool results are sent back to the LLM.
7. GreenMate generates a customer-friendly response.

### 6. Features Implemented

- Budget-based plant recommendations.
- Plant-care information.
- Automatic tool selection.
- Python function execution.
- LLM-generated final responses.
- Interactive question-and-answer interface.
- Short-term conversation memory.

### 7. Sample Testing

| Test Question | Expected Function |
|---|---|
| Suggest indoor plants under ₹500. | `recommend_plants()` |
| Suggest plants under ₹300. | `recommend_plants()` |
| How do I care for a Snake Plant? | `get_plant_care()` |
| How often should I water a Money Plant? | `get_plant_care()` |

**Conversation Memory Test:**

1. Suggest three indoor plants under ₹500.
2. Which one needs less water?
3. How much sunlight does that plant need?

Expected result: GreenMate should use previous conversation context to understand follow-up questions.

### 8. Learning Outcomes

- Understood AI agent architecture.
- Learned how LLMs use tools.
- Implemented Python functions as tools.
- Integrated Groq tool calling.
- Learned automatic function execution.
- Understood how tool results are returned to an LLM.
- Implemented basic conversation memory.

### 9. Future Enhancements

- Add more plant-care tools.
- Connect real nursery inventory.
- Add customer order management.
- Implement a plant-care knowledge base using RAG.
- Introduce multiple specialized AI agents.
- Build a web-based chatbot interface.

### 10. Conclusion

Day 2 upgraded GreenMate from a basic chatbot into a tool-using AI agent. The agent can understand customer questions, select appropriate Python functions, execute them and generate helpful responses. Basic short-term conversation memory was also introduced.

---

**Project:** GreenMate – AI-Powered Plant Nursery Assistant

**Development Environment:** Google Colab

**Day:** 02

**Focus:** AI Agents and Tool Calling
