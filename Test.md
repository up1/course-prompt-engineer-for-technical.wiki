## 1. When configuring an LLM API call for a deterministic task like code syntax transformation, which parameter configuration is most appropriate ?
* **A. Temperature = 0.0, Top-P = 1.0**
* B. Temperature = 1.0, Top-P = 0.1
* C. Temperature = 0.8, Top-P = 0.9
* D. Temperature = 0.0, Top-P = 0.0

## 2. You are building an automated pipeline that feeds LLM outputs directly into a database. Which approach guarantees the highest schema compliance and prevents application crashes ?
* A. Appending 'Return only valid JSON, do not include markdown blocks' to the system prompt
* **B. Enforcing JSON Schema mode or Structured Outputs via native API parameters (e.g., response_format)**
* C. Writing a regex script to fix missing commas and brackets in the raw string output
* D. Using a higher temperature to give the model flexibility to format its markdown block

## 3. Which prompting technique is best suited to prevent cascading reasoning errors when asking an LLM to debug a multi-layered software architecture problem ?
* **A. Chain of Thought (CoT) prompting**
* B. Iterative temperature scaling cycles
* C. A dynamic negative system prompt block
* D. Zero-Shot instruction wrapping

## 4. What occurs when text inputs exceed the designated context window size of a Large Language Model ?
* **A. The earliest tokens are truncated or ignored, causing the model to lose track of early context**
* B. The context window shifts all computations to an internal classical relational database structure
* C. The model automatically fires an parallel fine-tuning sub-process to scale its context layers
* D. The API translates the excess payload into an encrypted binary embedding vector file