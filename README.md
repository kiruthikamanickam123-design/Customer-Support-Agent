 Customer Support AI Automation using n8n

## 📌 Project Overview

This repository contains two AI-powered customer support automation workflows built using **n8n, Google Gemini, Gmail, and Google Sheets**.

The main objective is to automate customer queries, provide FAQ-based responses, and forward complicated customer issues to a human support team.

## 🚀 Projects Included

### 1. Customer Support AI Agent

An AI-powered workflow that prepares company FAQ data for intelligent searching.

**Features:**
- Uses Google Gemini for text embeddings.
- Stores FAQ information in an in-memory vector store.
- Uses a text splitter to divide FAQ content into smaller chunks.
- Organizes company information for retrieval by the chatbot.

**Technologies:**
- n8n
- Google Gemini Embeddings
- Simple Vector Store
- Default Data Loader
- Recursive Character Text Splitter

### 2. Customer Support Chatbot

An AI chatbot that interacts with customers and provides answers using company FAQ information.

**Features:**
- Welcomes customers and understands their questions.
- Searches the company FAQ before responding.
- Provides answers based on available company information.
- Avoids inventing company policies.
- Escalates serious complaints, payment issues, and refund disputes to human support.
- Sends escalation emails using Gmail.
- Stores customer questions and AI responses in Google Sheets.

**Technologies:**
- n8n
- Google Gemini Chat Model
- AI Agent
- Simple Vector Store
- Gmail Integration
- Google Sheets Integration

## 🔄 Workflow Process

1. Customer sends a message to the chatbot.
2. AI Agent receives and understands the question.
3. The chatbot searches the company FAQ using the vector store.
4. Google Gemini generates an appropriate response.
5. If human assistance is required, an email is sent to the support team.
6. Customer questions and AI responses are recorded in Google Sheets.

## 🛠️ Requirements

- n8n account (Cloud or Self-hosted)
- Google Gemini API key
- Gmail account
- Google account with Google Sheets access

## ⚙️ Setup Instructions

1. Download the two `.json` workflow files from this repository.
2. Open your n8n workspace.
3. Import each JSON file into n8n.
4. Configure Google Gemini credentials.
5. Configure Gmail OAuth2 credentials.
6. Connect your Google Sheets account.
7. Update the company FAQ information in the **Edit Fields** node.
8. Configure the vector store with the same memory key: `abc_faq`.
9. Execute the Customer Support AI Agent workflow to prepare the FAQ data.
10. Test the Customer Support Chatbot by sending customer questions.

## 🧪 Sample Test Questions

- What are your working hours?
- What is your refund policy?
- I have a problem with my payment. Can I speak to a human?
- I want to raise a serious complaint.

## 📊 Expected Results

| Customer Query | Expected Behaviour |
|---|---|
| Working hours | Provides FAQ-based answer |
| Refund policy | Explains refund processing time |
| Payment issue | Escalates to human support |
| Serious complaint | Sends an email to support |
| Unknown question | Avoids guessing and requests human assistance |

## 🎯 Project Objective

To build an intelligent customer support automation system that reduces manual support work, improves response efficiency, and ensures that complicated customer issues are forwarded to human agents.

## 🔮 Future Enhancements

- Integrate WhatsApp and website chat.
- Add customer feedback collection.
- Implement ticket tracking.
- Add more company FAQs.
- Generate customer support analytics.

## 👩‍💻 Built With

**n8n | Google Gemini | Gmail | Google Sheets | AI Agents | Vector Database**

---

**Note:** This project is developed for learning and practical implementation of Agentic AI, workflow automation, and external tool integration.
