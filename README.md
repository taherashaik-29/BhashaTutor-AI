# BhashaTutor AI

### An AI-Powered Multilingual Learning Assistant

## 1. Project Overview

BhashaTutor AI is an AI-powered learning assistant that helps students learn in multiple languages. It provides AI-generated answers, supports Hindi and Telugu conversations, generates study notes from uploaded PDF documents, and creates practice quizzes.

## 2. Objectives

- To provide AI-powered answers to students' questions.
- To support multilingual learning.
- To upload and process PDF documents.
- To generate study notes from PDF content.
- To create quizzes with answers and explanations.
- To help students manage their chat conversations.

## 3. Features

- **AI Chat:** Answers students' questions using AI.
- **Multilingual Support:** Supports conversations in English, Hindi, and Telugu.
- **PDF Upload:** Allows users to upload PDF documents.
- **Study Notes:** Generates notes from uploaded PDF content.
- **Quiz Generation:** Creates multiple-choice questions with answers and explanations.
- **Score Calculation:** Calculates the user's quiz score.
- **Chat History:** Displays previous conversations.
- **New Chat:** Allows users to start a new conversation.
- **Delete Chat:** Allows users to remove conversations.

## 4. Technologies Used

### Frontend
- React
- Vite
- JavaScript
- CSS

### Backend
- Python
- FastAPI
- Uvicorn

### AI and Libraries
- Groq API
- React Markdown
- Remark GFM
- pypdf
- python-multipart

## 5. System Architecture

1. The user interacts with the React frontend.
2. The frontend sends requests to the FastAPI backend.
3. The backend processes the requests.
4. The Groq API provides AI-generated responses when required.
5. For PDF processing, the backend extracts text from the uploaded document.
6. The generated answers, notes, and quizzes are displayed on the frontend.

