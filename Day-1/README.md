# 🌱 GreenMate – AI-Powered Plant Nursery Assistant

## 📌 Day 1: Introduction to LLMs and Basic AI Chatbot

### 1. Project Overview
GreenMate is an AI-powered plant nursery assistant designed to help customers choose plants and understand basic plant care.

It provides simple answers to questions about indoor plants, outdoor plants, watering, sunlight, soil requirements, and plant maintenance.

The main goal of this project is to develop an intelligent assistant that can support customers in a plant nursery.

### 2. Day 1 Objectives
- Understand the basics of Large Language Models (LLMs).
- Learn how to connect an LLM using the Groq API.
- Understand System, User, and Assistant message roles.
- Create a basic AI chatbot using Python.
- Learn prompt engineering.
- Experiment with different system prompts.
- Understand the concept of temperature in LLMs.

### 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Google Colab | Development environment |
| Groq API | Access to the language model |
| GPT-OSS 120B | AI language model |
| Groq Python SDK | Connect Python with Groq |

### 4. Implementation

**Step 1: Environment Setup**

Installed the required Python packages in Google Colab.

```python
!pip install groq python-dotenv
```

**Step 2: API Configuration**

Created a Groq API key and securely stored it using Google Colab Secrets.

**Step 3: LLM Connection**

Connected the Python application to the Groq API using the `openai/gpt-oss-120b` model.

**Step 4: Basic AI Chatbot**

Developed a chatbot that answers plant-related questions using a system prompt.

**Step 5: Prompt Engineering**

Tested three different system prompts:

1. General Instructions
2. Detailed Instructions
3. Friendly Conversation

Compared the responses to understand how prompts influence AI-generated answers.

**Step 6: Temperature Concept**

Studied how temperature can influence the creativity and consistency of LLM responses. Custom temperature settings were considered subject to model support.

### 5. Features Implemented
- Answers basic gardening questions.
- Suggests indoor plants for beginners.
- Explains watering and sunlight requirements.
- Provides simple plant-care guidance.
- Maintains conversation context during the active chatbot session.
- Uses a friendly and beginner-friendly response style.

### 6. Sample Questions Tested
- Suggest three indoor plants for beginners.
- How often should I water a money plant?
- Which plants need less sunlight?
- What is the best soil for a rose plant?
- Suggest plants for a small balcony.
- How can I take care of a snake plant?

### 7. Learning Outcomes
- Understood the fundamentals of LLMs.
- Learned how to use the Groq API with Python.
- Understood different message roles.
- Built a basic AI-powered chatbot.
- Learned how system prompts influence model responses.
- Understood the basics of temperature and prompt experimentation.

### 8. Future Enhancements
- Recommend plants based on customer budget and preferences.
- Add a plant-care knowledge base.
- Connect nursery inventory and pricing information.
- Introduce AI agents for handling different tasks.
- Add customer order management.
- Build a user-friendly chatbot interface.

### 9. Conclusion
Day 1 successfully established the foundation for GreenMate by connecting an LLM through the Groq API and developing a basic plant nursery chatbot using Python. This forms the starting point for building a more intelligent AI-powered nursery assistant in the upcoming stages.

---

**Project:** GreenMate – AI-Powered Plant Nursery Assistant  
**Development Environment:** Google Colab  
**Day:** 01  
**Status:** Basic LLM integration and chatbot implementation
