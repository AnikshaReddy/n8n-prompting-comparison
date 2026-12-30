Prompting Techniques Comparison Using n8n
====================================
*Project Overview
This project compares three prompting techniques using n8n and Google Gemini AI to solve mathematical word problems and evaluate answer accuracy.

* Prompting Techniques
1. Plain Prompting – Direct instructions to the LLM.
2. Role-Based Prompting – Assigning a specific role to the LLM.
3. Step-by-Step Prompting – Providing structured problem-solving instructions.

*Technologies Used
- n8n
- Google Gemini AI
- JavaScript
- n8n Data Table

*Workflow
1. Collects problem details using a Form Trigger.
2. Sends the problem to three LLM prompting techniques.
3. Merges the generated responses.
4. Uses JavaScript to extract and evaluate answers.
5. Stores the results in an n8n Data Table.

*Evaluation
Accuracy = (Correct Answers / Total Answers) × 100`

*Conclusion
The project automates the comparison of different prompting techniques and evaluates their effectiveness in generating correct answers using an LLM.