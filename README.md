# Datetime Extraction Pipeline

This repository contains a **Colab notebook** demonstrating how to build and test
a **Large Language Model (LLM)–based datetime extraction pipeline** using
[LangChain](https://www.langchain.com/) and the [Groq](https://groq.com/) hosted **LLaMA 3** model.

---

##  Overview
The notebook walks through:
1. **Google Drive & Hugging Face Authentication** – access datasets and download models.
2. **Environment Setup** – installation or upgrade of required dependencies.
3. **Model Initialization** – connecting to Groq’s hosted **llama3-8b-8192** model through LangChain.
4. **Schema Definition** – a Pydantic model (`DatetimeInfo`) for structured output.
5. **Utility Function** – `convert_llm_output_to_json` to transform raw LLM text output into JSON.
6. **Few-Shot Prompting** – reference examples to guide the LLM for higher extraction accuracy.
7. **Batch Testing** – run the extraction pipeline on an Excel dataset and save results.
8. **Alternative LLM Invocation** – a direct Hugging Face `transformers` pipeline as a comparison to LangChain.

---
## References
* [LangChain Official Tutorial – Information Extraction](https://python.langchain.com/docs/tutorials/extraction/)
  – This notebook builds on ideas and examples from the official LangChain extraction tutorial.

## Requirements
* Python 3.10+
* Google Colab environment (recommended)
* Groq API key
* Hugging Face account (for optional model downloads)

Main Python packages:
```bash
transformers
langchain[groq]
langchain-core
pandas
torch
pydantic

