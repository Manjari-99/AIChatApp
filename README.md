# AI Chat App

A small command-line chat assistant built with the OpenAI Python SDK and a model deployed on Azure. It ships in two flavors:

| Script | Style | Response mode |
|---|---|---|
| `chat-app.py` | Synchronous | Streams the reply token by token |
| `chat-async.py` | Asynchronous (`asyncio`) | Waits for the full reply, then prints it |

Both use the OpenAI **Responses API** and authenticate with **Microsoft Entra ID** through `DefaultAzureCredential`, so no API key is stored in the code or the `.env` file.

---

## Features

- Interactive prompt loop in the terminal (type `quit` to exit)
- Streaming output in the sync version, printed as it is generated
- Async client in the second version, ready to be embedded in an async app
- Keyless authentication with Azure (`DefaultAzureCredential` plus a bearer token provider)
- Configuration through environment variables

## Prerequisites

- Python 3.9 or later
- An Azure AI Foundry / Azure OpenAI resource with a **deployed chat model**
- Access to that resource through Entra ID, for example the *Cognitive Services OpenAI User* role on the resource
- One way for `DefaultAzureCredential` to sign you in, such as the [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli) (`az login`), Visual Studio Code, or environment-based credentials

## Installation

```bash
git clone <your-repo-url>
cd AIChatApp

# Optional but recommended
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install -r requirements.txt
```

Dependencies (`requirements.txt`): `python-dotenv`, `aiohttp`, `azure-identity`, `openai`.

## Configuration

Create a `.env` file in the project root:

```env
AZURE_OPENAI_ENDPOINT=<your-endpoint-url>
MODEL_DEPLOYMENT=<your-model-deployment-name>
```

| Variable | Description |
|---|---|
| `AZURE_OPENAI_ENDPOINT` | Base URL for your Azure resource. It is passed to the OpenAI client as `base_url`. |
| `MODEL_DEPLOYMENT` | Name of the model deployment to call. |

Sign in to Azure before running (for example `az login`).

> Keep `.env` out of version control by adding it to `.gitignore`.

## Usage

**Streaming (sync) version**

```bash
python chat-app.py
```

**Async version**

```bash
python chat-async.py
```

Example session:

```
Enter a prompt (or type "quit" to exit): What is the capital of France?
The capital of France is Paris.

Enter a prompt (or type "quit" to exit): quit
```

## How it works

1. `load_dotenv()` reads the endpoint and deployment name from `.env`.
2. `DefaultAzureCredential` finds your Azure identity, and `get_bearer_token_provider` turns it into a token provider for the scope `https://ai.azure.com/.default`.
3. The token provider is passed as the `api_key` of an `OpenAI` (or `AsyncOpenAI`) client pointed at your endpoint.
4. Each prompt is sent with `client.responses.create(...)` along with a system instruction: *"You are a helpful AI assistant that answers questions and provides information."*
5. The sync script streams `response.output_text.delta` events as they arrive. The async script awaits the full response and prints `response.output_text`.
6. The async script closes its credential session when it exits.

## Project structure

```
AIChatApp/
├── .env               # Has the endpoints and deployment name
├── chat-app.py        # Synchronous, streaming chat loop
├── chat-async.py      # Asynchronous chat loop
└── requirements.txt   # Python dependencies
```
