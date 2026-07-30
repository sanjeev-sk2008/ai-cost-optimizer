# AI-Powered Azure Telemetry & Cost Optimizer

An automated, serverless cloud diagnostic tool that acts as an "AI Detective" for enterprise cloud environments. 

This system ingests raw application telemetry and billing logs, indexes them into a vector database, and uses Microsoft Semantic Kernel to orchestrate a Large Language Model (Google Gemini). Engineers can query the system in natural language to instantly diagnose the root cause of cloud cost spikes or application errors, turning hours of manual log-reading into a 5-second chat.

## Business Value
*   **Cost Reduction:** Rapidly identifies anomalous cloud billing spikes and their root application causes.
*   **Downtime Mitigation:** Correlates application error logs to instantly diagnose server health issues.
*   **Developer Productivity:** Eliminates manual log-parsing by providing a natural language interface for telemetry data.

## System Architecture

1.  **Ingestion:** A simulated application generates mock telemetry data (errors, API latency, token costs).
2.  **Processing:** Azure Functions ingest the logs and store them securely in Azure Blob Storage.
3.  **Vectorization:** Azure AI Search chunks and indexes the raw JSON logs into searchable vector embeddings.
4.  **Orchestration:** Microsoft Semantic Kernel acts as the enterprise AI middleware.
5.  **Intelligence (RAG):** When an engineer asks a question, Semantic Kernel retrieves the relevant logs via Azure AI Search and constructs a prompt for the Google Gemini API to generate a plain-English diagnosis.
6.  **Presentation:** A React frontend provides a dashboard for cost trends and a chat interface for the AI diagnostic tool.

## Tech Stack

*   **Backend / Serverless:** C# (.NET 8), Azure Functions
*   **Data Storage:** Azure Blob Storage
*   **Vector Database:** Azure AI Search
*   **AI Orchestration:** Microsoft Semantic Kernel
*   **LLM Provider:** Google Gemini Pro (via API)
*   **Frontend:** React, Node.js

## Prerequisites

*   [.NET 8 SDK](https://dotnet.microsoft.com/)
*   [Node.js](https://nodejs.org/)
*   An active Azure Subscription (Free Tier works for Blob Storage and Functions)
*   A Google AI Studio API Key (for Gemini)

## Setup & Installation

**1. Clone the repository**
`git clone https://github.com/sanjeev-sk2008/ai-cost-optimizer.git`

**2. Setup the Backend (Azure Functions)**
Navigate to the `backend` directory. Restore the C# packages using `dotnet restore`. 

**3. Configure Environment Variables**
Create a `local.settings.json` file in the backend directory. **Never commit this file to GitHub.** Add the following keys:
*   `AzureWebJobsStorage`: Your Azure Blob Storage connection string.
*   `AzureSearchEndpoint`: Your Azure AI Search endpoint URL.
*   `GeminiApiKey`: Your Google AI Studio API key.

**4. Setup the Frontend (React)**
Navigate to the `frontend` directory. Run `npm install` to install dependencies, then start the local server using `npm start`.

## Usage

1.  Run the local Python script `mock_telemetry_generator.py` to simulate server load and generate mock log data.
2.  Ensure your local Azure Function is running to catch the data and send it to Azure.
3.  Open the React dashboard (`localhost:3000`).
4.  Use the chat interface to ask questions like: *"Why did our database read costs increase yesterday at 3:00 PM?"*
