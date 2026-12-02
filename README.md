# ClaimCheck — Financial Report Fact-Checking Assistant

**IAT 360 (NLP) | Group 3:** Martina Hokama, Eugene Yu, Ritah Hu, Vinay Kumar

**ClaimCheck** is a Retrieval-Augmented Generation (RAG) chatbot designed to help everyday investors fact-check claims about public companies against official SEC 10-K annual reports. Users can paste a claim (e.g., *"Apple's effective tax rate was 14.7% in 2023"*) or ask a financial question, and the assistant responds with **Supported**, **Contradicted**, or **Not found in the reports**, quoting the exact report section used to verify the answer.

---

## Architecture & Approach

- **Base Model:** [Qwen2.5-3B-Instruct](https://huggingface.co/Qwen/Qwen2.5-3B-Instruct) (Qwen, 2024; 3B parameters, Qwen Research License for non-commercial use). Used as is, without fine-tuning.
  - **Model Switch Rationale:** We originally planned to use [Meta-Llama-3-8B-Instruct](https://huggingface.co/meta-llama/Meta-Llama-3-8B-Instruct), but in `float16` precision an 8B-parameter model requires ~16 GB of VRAM, exceeding the 15 GB limit of a free T4 GPU and causing severely slow response times. Switching to the smaller 3B-parameter `Qwen2.5-3B-Instruct` keeps inference fast and reliable within our hardware constraints (approved by our TA).
  - Because the model cannot cite sources natively and has a fixed pretrained knowledge cutoff, all answers are grounded in retrieved 10-K report passages.
- **Metadata-Filtered Retrieval:**
  - **Passage-Level Search:** Searches raw 10-K report text rather than Q&A pairs, ensuring the model reasons over source documents instead of looking up pre-written answers.
  - **Company Pre-Filtering:** Extracts the company from the user's query (matching company names and aliases such as "Apple" or "Facebook", or uppercase tickers such as "AAPL"), filters the knowledge base to that company, and then runs similarity search (all-MiniLM-L6-v2 embeddings, top 3 passages by cosine similarity).
  - **Year & Out-of-Scope Handling:** Our knowledge base only covers fiscal year 2023, so questions about other years are answered with *"no information outside of fiscal year 2023"*. If the company is not found, the chatbot asks the user to enter a company name or ticker instead of guessing.
- **Guardrails:**
  - Refuses investment advice (e.g., *"Should I buy this stock?"*).
  - Returns *"Not found in the reports"* when a company, year, or metric is out of scope.
  - Prompts the user for clarification when a claim is vague.
- **Interface & Deployment:** Deployed using the built-in Hugging Face chat interface rather than a custom UI. Document embeddings are hosted on Hugging Face: [yeugeneu33/iat-360-nlp-3-claimcheck-embeddings](https://huggingface.co/datasets/yeugeneu33/iat-360-nlp-3-claimcheck-embeddings).

---

## Knowledge Base & Datasets

- **Knowledge Base — [Financial Q&A 10-K](https://www.kaggle.com/datasets/yousefsaeedian/financial-q-and-a-10k) *(Kaggle)*:**  
  Uses the 10-K report passages (the `context` column) as the retrieval corpus. The `question` and `answer` columns are dropped so the chatbot cannot look up pre-written answers. Passages are cleaned, deduplicated (239 duplicates removed) and labeled with ticker, fiscal year and an `alias` column (company full name and common names). Final corpus: **6,749 passages from 69 companies, all from fiscal year 2023.**
- **Benchmark Test Set — [Multi-Doc-2025](https://huggingface.co/datasets/Anonymous-Team-HC-RAG/Multi-doc-2025) *(CC BY 4.0)*:**  
  The original train/validation/test splits are merged, then filtered to the **315 questions** answerable from a fiscal year 2023 report alone (single-company fact and table questions). The company name is added to questions that don't mention it, so the chatbot can identify the company. Used to evaluate factual accuracy and calculations.

---

## Pipeline

1. **Baseline Testing:** Evaluate `Qwen2.5-3B-Instruct` without RAG.
2. **Data Cleaning & Pre-processing:** Extract, deduplicate, and tag 10-K passages (`context` column) with company, alias and year metadata.
3. **Embeddings & Indexing:** Generate dense embeddings over the 10-K passage corpus and build the vector index.
4. **RAG & Guardrails:** Implement both basic RAG and company-filtered RAG with refusal guardrails.
5. **Evaluation:** Compare No RAG vs. Basic RAG vs. Filtered RAG across the test sets.
6. **Deployment:** Deploy the model with the Hugging Face chat interface.

---

## Evaluation Plan

- **Three-Way Comparison:**
  1. **No RAG** (base LLM only)
  2. **Basic RAG** (standard similarity search)
  3. **RAG with Company Filtering** (metadata pre-filtering + similarity search)
- **Test Sets (Analyzed Separately):**
  - **Kaggle Questions Sample:** Questions from the Kaggle dataset (not part of the knowledge base), guaranteed to be answerable from our passages.
  - **Multi-Doc-2025 Subset:** Benchmark questions matching the companies and fiscal year in our knowledge base.
  - **Custom Test Set (~50 Questions):** Written by the team and analyzed separately to pinpoint failure modes. Includes yes/no questions, open-ended questions, paraphrased variations, 2023 comparisons between two companies, true/false claims, out-of-scope *"I don't know"* queries, and adversarial edge cases designed to provoke hallucinations (wrong years, fake numbers, uncovered companies, and investment advice).
- **Metrics & Error Analysis:**
  - **Binary Accuracy (True/False):** Whether the response matches the ground-truth answer.
  - **LLM-as-a-Judge:** Automated scoring by a separate evaluator model, [Flow-Judge-v0.1](https://huggingface.co/flowaicom/Flow-Judge-v0.1) (3.8B parameters, Apache 2.0), manually verified on a sample.
  - **Hallucination Rate & Failure Analysis:** Tracks how often the chatbot fabricates answers, paired with a qualitative breakdown of what went wrong and why.

---

## Bias, Privacy & Ethical Considerations

- **Scope & Coverage:** Limited to the 69 US companies in our 10-K corpus and to fiscal year 2023; does not cover smaller or international firms, other years, or year-over-year trends.
- **Hallucination Risk:** Mislabeling a false claim as *"Supported"* carries financial risk, which is why exact source citations and strict refusal guardrails are prioritized.
- **Dataset Quality:** Some AI-generated Q&A pairs in the benchmark dataset may contain minor labeling errors despite expert review.
- **Privacy & Disclaimer:** No user queries or personal financial holdings are stored. **ClaimCheck is for educational purposes only and does not constitute financial advice.**

---

## Timeline & Task Distribution

| Milestone | Owner(s) | Target Date |
| :--- | :--- | :--- |
| Discussion post | Martina | Nov 22 |
| Model selection | Eugene | Nov 23 |
| Data cleaning & pre-processing | Ritah, Vinay | Nov 24 |
| RAG pipeline & guardrails | Eugene, Vinay | Nov 28 |
| Integration, testing & evaluation | Eugene, Vinay (link); All (test) | Nov 30 |
| Presentation slides | Ritah (draft); Martina (edit) | Dec 2–4 |
| Final presentation | All | Dec 5 |
| Final report | Martina, Ritah | Dec 8 |
