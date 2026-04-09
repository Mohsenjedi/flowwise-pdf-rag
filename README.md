# Flowise PDF RAG Chatflow

This repository contains a [Flowise](https://flowiseai.com/) Chatflow JSON file for a Retrieval-Augmented Generation (RAG) system.

## Overview

The chatflow implements a document QA system with the following components:
- **PDF File Loader**: Loads and parses PDF documents.
- **Recursive Character Text Splitter**: Splits documents into manageable chunks for better retrieval.
- **Google Gemini Embeddings**: Generates vector representations of the text.
- **In-Memory Vector Store**: Stores and retrieves relevant document chunks based on semantic similarity.
- **Mistral AI (mistral-tiny)**: The large language model used for generating conversational responses.
- **Conversational Retrieval QA Chain**: Orchestrates the retrieval and generation process with chat history support.
- **Buffer Memory**: Maintains conversation context.

## How to Use

1.  Install [Flowise](https://docs.flowiseai.com/getting-started).
2.  Open the Flowise dashboard.
3.  Click on **Add New** and select **Import Chatflow**.
4.  Upload the `1 Chatflow.json` file from this repository.
5.  Configure your credentials for:
    - `googleGenerativeAI` (Google Gemini API Key)
    - `mistralAIApi` (Mistral AI API Key)
6.  Save and start chatting!

## Repo Link
[https://github.com/Mohsenjedi/flowwise-pdf-rag](https://github.com/Mohsenjedi/flowwise-pdf-rag)
