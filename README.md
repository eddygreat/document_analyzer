# 📄 AI Document Insight Extractor (with Word Export)

A powerful, agentic AI application designed to automate document analysis, insight extraction, and report generation. Built with **LangChain**, **LangGraph**, and **Gradio**, this tool leverages the **Gemini 2.5 Flash** model to provide a seamless end-to-end extraction workflow.

---

## ✨ Overview

This application allows users to upload PDF or TXT files and provide specific extraction goals (e.g., "Summarize safety hazards"). An AI agent then:
1.  **Reads** the document using specialized tools.
2.  **Analyzes** the content based on the user's instructions.
3.  **Generates** a structured report.
4.  **Exports** the findings into a downloadable Microsoft Word (`.docx`) document.

---

## 🛠️ Key Features

*   **Agentic Intelligence:** Uses a ReAct agent which "reasons" and "acts" to fulfill complex extraction requests.
*   **Multi-Format Support:** Robust parsing for both PDF and Text files.
*   **Automated Reporting:** Instant conversion of AI insights into professional Word documents.
*   **Intuitive UI:** A clean, side-by-side Gradio interface for seamless user interaction.
*   **Robust Error Handling:** Built-in "Safety Nets" to manage LLM hallucinations and data formatting inconsistencies.

---

## 📦 Prerequisites

Before running the application, ensure you have:
*   Python 3.9+
*   A Google Gemini API Key (stored as `GOOGLE_API_KEY`)
*   The following libraries installed:
    *   `langchain`
    *   `langchain-google-genai`
    *   `langchain-community`
    *   `langgraph`
    *   `pypdf`
    *   `gradio`
    *   `python-docx`

---

## 🚀 Installation & Setup

1.  **Clone the Repository:**
    ```bash
    git clone <your-repo-url>
    cd week_11
    ```

2.  **Install Dependencies:**
    ```bash
    pip install -qU langchain langchain-google-genai langchain-community langgraph pypdf gradio python-docx
    ```

3.  **Configure API Key:**
    *   **In Google Colab:** Add your `GOOGLE_API_KEY` to the Secrets tab.
    *   **In local environment:** Set it as an environment variable:
        ```bash
        export GOOGLE_API_KEY='your_api_key_here'
        ```

4.  **Run the App:**
    ```bash
    python document_analyzer.py
    ```

---

## 🖥️ Usage Guide

1.  **Launch:** Run the script to start the Gradio server.
2.  **Upload:** Drag and drop a PDF or TXT file into the "Upload Report" box.
3.  **Instruct:** Define what you want the agent to find in the text box (e.g., *“Extract all equipment IDs and mention if any maintenance is overdue”*).
4.  **Extract:** Click **"Extract Insights"**.
5.  **Download:** Once the process is complete, the summary will appear on the right, and a download link for the Word report will be generated.

---

## 🏗️ Architecture

### **The Agent Engine**
The core uses `create_react_agent` from LangGraph, which equips the LLM with a `read_document` tool. This tool uses `PyPDFLoader` and `TextLoader` to feed raw text back to the agent for processing.

### **Robustness Strategy**
*   **Force-Typed Tool Inputs:** Prevents the LLM from accidentally passing non-string arguments.
*   **HumanMessage Wrapping:** Ensures reliable message passing between the user and the agent.
*   **Temporary Server Storage:** Uses `tempfile` for safe, transient report generation.

---

## ⚖️ License

Distributed under the MIT License. See `LICENSE` for more information.
