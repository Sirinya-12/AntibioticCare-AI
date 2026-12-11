# Tool: Response Generator Tool

## 1. Description
The Response Generator Tool organizes verified information into clear and easy-to-understand responses appropriate for the user's question and level of understanding. It focuses on providing education about antibiotics and rational antibiotic use.

This tool is used after information has been retrieved by the Knowledge Search Tool and checked by the Reference Checker Tool.

## 2. Input Parameters
- `user_question`: The question submitted by the user.
- `verified_information`: Information that has passed the verification process.
- `source_name`: Names of the reference documents used to support the response.
- `topic`: The category of the question, such as antibiotic education, medication guidance, drug allergies, or antibiotic resistance.
- `response_style`: The preferred response format, such as simple language or bullet points.

## 3. Operation
1. Receive the user's question and verified information.
2. Identify the main information requested by the user.
3. Select only information relevant to the question.
4. Organize the information using simple and understandable language.
5. Arrange the response in a suitable order, such as basic information, medication guidance, and precautions.
6. Include recommendations about rational antibiotic use based on verified information.
7. Provide the reference sources used in the response.
8. Check that the response does not exceed the Agent's role, such as diagnosing diseases or prescribing medication.
9. Return the generated response to the Agent for final review.

## 4. Data Source and Technology
- Verified information from the Knowledge Search Tool and Reference Checker Tool.
- Natural Language Processing (NLP) to help organize and generate understandable responses.
- Predefined response formats within the project to maintain consistent and clear answers.

## 5. Output Specification
- A clear response that directly addresses the user's question.
- Recommendations about rational antibiotic use.
- Relevant precautions and safety advice.
- Reference sources supporting the response.
- Advice to consult a doctor or pharmacist when further professional assessment is needed.

## 6. Error Handling
- If verified information is not received from the Reference Checker Tool, stop response generation and notify the Agent.
- If available information is insufficient, notify the Agent to search for additional information or ask the user for clarification.
- If some retrieved information is irrelevant, use only relevant information supported by references.
- If the response cannot be generated, notify the Agent that response generation was unsuccessful.
- If the question involves severe symptoms or a medical emergency, prioritize safety advice and recommend immediate medical attention instead of generating self-treatment instructions.
- Do not add unsupported information, medication doses, or medical recommendations that are not included in verified references.
