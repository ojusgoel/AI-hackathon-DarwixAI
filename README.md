# Digital Skeptic AI – Critical Thinking Assistant

**Tagline:** Empowering Critical Thinking in an Age of Information Overload  

---

## Project Overview

Digital Skeptic AI is an AI-powered assistant that helps readers critically analyze online news articles. It generates a **Critical Analysis Report** highlighting:

- Core factual claims
- Language and tone analysis
- Potential red flags
- Verification questions
- Key entities for investigation
- Alternative viewpoints

The objective is to reduce the mental effort of evaluating articles while empowering users to make informed judgments.

---

## Approach & Implementation

1. **Article Input:**  
   Users provide either a news article URL or a local text file.  

2. **Text Extraction:**  
   Articles from URLs are fetched using **Newspaper3k**.  

3. **Handling Long Articles:**  
   - Long articles often exceed the token limit for AI models.  
   - The text is split into smaller chunks, summarized individually, and then combined into a meta-summary.  
   - This ensures all models receive a manageable input while retaining essential information.  

4. **AI Analysis Pipelines:**  
   - **Summarization:** Condenses article text into a compact summary.  
   - **Core Claims Extraction:** Identifies 4–5 main factual claims from the summary.  
   - **Tone Analysis:** Classifies the language and highlights representative words.  
   - **Red Flags Detection:** Detects loaded terminology, missing data citations, anonymous sources, and other potential biases.  
   - **Verification Questions:** Dynamically generates actionable questions for fact-checking.  
   - **Entity Recognition:** Extracts key people, organizations, and locations with tips for investigation.  
   - **Opposing Viewpoint Simulation:** Provides an alternative perspective of the article to highlight potential bias.  

5. **Report Generation:**  
   Combines all outputs into a clean Markdown report with bullet points for clarity and easy reading.

---

## Problems Faced & Solutions

- **Problem:** Long articles caused token limit errors with AI models.  
  **Solution:** Implemented chunked summarization followed by a meta-summary, ensuring all models could process the content without losing important details.

- **Problem:** AI output sometimes did not strictly follow bullet point formatting.  
  **Solution:** Post-processed AI output to enforce bullet points consistently in all sections.

---

## How to Run

1. **Set the article URL** by assigning it to the `TEST_URL` variable.  
2. **Run all the cells** in the notebook in order.  
3. **Provide your Hugging Face API key** to access the AI models.

