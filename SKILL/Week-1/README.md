# Week 1 – Introduction to Large Language Models (LLMs) Using Google Gemini

## 1. Project Overview

This project demonstrates the basic implementation of a Large Language Model (LLM) using the Google Gemini API and Python.

The main objective of Week 1 is to understand how to connect a Python application to an AI model, send a prompt, receive an AI-generated response, and display the output.

## 2. Objectives

- Understand the fundamentals of Artificial Intelligence.
- Learn the basics of Large Language Models (LLMs).
- Set up the Google Gemini API.
- Securely manage API keys using environment variables.
- Connect Python with the Gemini API.
- Generate AI responses using text prompts.

## 3. Technologies Used

- **Programming Language:** Python
- **AI Model:** Google Gemini
- **API Library:** Google GenAI SDK
- **Environment Management:** Python Dotenv
- **Testing Framework:** Pytest

## 4. Project Structure

```text
Week-1/
│
├── main.py
├── requirements.txt
├── .env
├── .gitignore
└── README.md
```

## 5. Implementation Details

The project follows these steps:

1. Import the required Python libraries.
2. Load environment variables using `python-dotenv`.
3. Retrieve the Gemini API key from the `.env` file.
4. Initialize the Google Gemini client.
5. Send a prompt to the Gemini model.
6. Receive the generated response.
7. Display the AI-generated output in the terminal.

## 6. Installation and Setup

### Step 1: Install Python

Install Python on your system and verify the installation:

```bash
python --version
```

### Step 2: Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the virtual environment.

**Windows:**
```bash
.venv\Scripts\activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure API Key

Create a `.env` file in the project directory and add your Gemini API key:

```env
GEMINI_API_KEY=your_gemini_api_key
```

Do not upload your actual API key to GitHub or share it publicly.

## 7. Execution

Run the Python application using:

```bash
python main.py
```

The program sends the following prompt to the Gemini model:

"What is Artificial Intelligence? Explain in simple words."

The generated response is displayed in the terminal.

## 8. Expected Output

```text
LLM Response:

Artificial Intelligence (AI) is a technology
that enables computers and machines to perform
tasks that normally require human intelligence.
```

*The actual response may vary depending on the Gemini model.*

## 9. Learning Outcomes

After completing Week 1, the following concepts were understood:

- Basic concepts of Artificial Intelligence.
- Introduction to Large Language Models.
- Working with Google Gemini API.
- Sending prompts to an AI model.
- Receiving and displaying AI-generated responses.
- Managing API keys securely using environment variables.

## 10. Conclusion

Week 1 provided a practical introduction to Large Language Models and AI integration using Python. By connecting the Google Gemini API with a Python application, a basic understanding of prompt submission, model initialization, and AI-generated responses was achieved. This implementation establishes a foundation for developing more advanced AI-based applications in the upcoming weeks.
