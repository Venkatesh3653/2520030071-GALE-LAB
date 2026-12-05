# Week 2 – Multi-Provider LLM Integration Using Python

## 1. Project Overview

This project demonstrates the implementation of a multi-provider Large Language Model (LLM) client using Python.

The application supports two different LLM providers:

- **Google Gemini:** Cloud-based AI model.
- **Ollama:** Locally hosted AI model using Llama 3.2.

The main objective is to create a common interface that allows users to interact with different AI providers through a single client application.

## 2. Objectives

- Understand LLM provider architecture.
- Implement abstraction using Python's Abstract Base Class (ABC).
- Integrate Google Gemini API.
- Connect to locally hosted Ollama models.
- Implement a common LLM client.
- Understand provider switching.
- Perform unit testing using Python's unittest framework.

## 3. Technologies Used

- Python
- Google Gemini API
- Ollama
- Llama 3.2
- Requests
- Python Dotenv
- Unittest

## 4. Project Structure

```text
Week-2/
│
├── main.py
├── llm_client.py
├── test_client.py
├── requirements.txt
├── .env
├── .gitignore
└── README.md
```

## 5. Implementation Details

### A. LLMProvider

An abstract base class that defines a common interface for all LLM providers.

It contains the abstract method:

```python
generate(self, prompt)
```

### B. GeminiProvider

Implements the LLMProvider interface using the Google Gemini API.

- Initializes the Gemini client using an API key.
- Sends prompts to the Gemini model.
- Returns AI-generated text.

### C. OllamaProvider

Implements the LLMProvider interface using Ollama.

- Connects to the local Ollama API.
- Uses the Llama 3.2 model.
- Sends prompts through an HTTP POST request.
- Returns the generated response.

### D. LLMClient

Acts as a common client for different LLM providers.

It accepts a provider object and calls its generate method, allowing the application to switch between providers without changing the client implementation.

## 6. Installation and Setup

### Step 1: Install Python

Verify Python installation:

```bash
python --version
```

### Step 2: Create Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure Gemini API Key

Create a `.env` file:

```env
GEMINI_API_KEY=your_gemini_api_key
```

### Step 5: Setup Ollama (Optional)

Install Ollama and download the Llama 3.2 model:

```bash
ollama pull llama3.2
```

Make sure the Ollama service is running before selecting the Ollama provider.

## 7. Execution

Run the application:

```bash
python main.py
```

Select the required provider:

```text
Choose provider (gemini/ollama):
```

Enter either:

- `gemini` – To use Google Gemini.
- `ollama` – To use the locally hosted Llama 3.2 model.

Then enter your question:

```text
Enter your question: What is Artificial Intelligence?
```

## 8. Expected Output

Example:

```text
Choose provider (gemini/ollama): ollama

Enter your question: Explain AI

LLM Response:
Artificial Intelligence is a field of computer science
that focuses on creating machines capable of performing
tasks that typically require human intelligence.
```

*The actual response depends on the selected provider and model.*

## 9. Unit Testing

The project includes a unit test using Python's unittest framework.

The test uses a FakeProvider to verify that the LLMClient correctly passes prompts to a provider and returns its response.

Run the test using:

```bash
python -m unittest test_client.py
```

Expected result:

```text
Ran 1 test

OK
```

## 10. Learning Outcomes

After completing Week 2, the following concepts were learned:

- Understanding multi-provider LLM architecture.
- Implementing abstraction using ABC.
- Integrating cloud-based and locally hosted AI models.
- Working with Google Gemini and Ollama.
- Understanding HTTP requests and API communication.
- Implementing reusable Python classes.
- Performing unit testing using unittest.
- Understanding provider-independent application design.

## 11. Conclusion

Week 2 focused on developing a multi-provider LLM application using Python. By implementing a common interface and integrating Google Gemini and Ollama, the application can switch between cloud-based and locally hosted AI models. Unit testing was also performed to verify the functionality of the common LLM client. This project provides a foundation for building flexible, reusable, and scalable AI applications.
