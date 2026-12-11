# Knowledge Search Tool
# Tool: Knowledge Search Tool

## 1. Description
The Knowledge Search Tool searches for information about antibiotics and rational antibiotic use from prepared reference documents. It helps the Agent retrieve relevant information before answering user questions.

This tool is used when the Agent needs additional information about antibiotic education, medication guidance, drug allergies, or antibiotic resistance.

## 2. Input Parameters
- `user_question`: The question or message submitted by the user.
- `topic`: The category of information to search for.
- `search_keywords`: Keywords related to the information being searched.
- `reference_files`: Names of reference documents to search.

## 3. Operation
1. Receive the user's question and the topic that requires information.
2. Identify relevant keywords from the question.
3. Select relevant documents from the `references` folder.
4. Search the documents using the identified keywords.
5. Retrieve information related to the user's question.
6. Collect relevant information together with document names or sources.
7. Return the search results to the Agent for accuracy checking.

## 4. Data Source and Technology
- Antibiotic guidelines and academic reference documents.
- `antibiotic_guidelines.md`
- `drug_information.md`
- `allergy_information.md`
- Keyword Search for finding relevant information within reference documents.

## 5. Output Specification
- Retrieved information relevant to the user's question.
- Names of the documents or sources used.
- Important information that can be used to answer the question.
- Search status: `found`, `not_found`, or `insufficient_information`.

## 6. Error Handling
- If the user's question is unclear, the Agent should ask for additional information before searching.
- If no information is found, try alternative related keywords.
- If information is unavailable in the reference documents, report this to the Agent instead of generating unsupported information.
- If a reference file cannot be accessed, report the access problem.
- If retrieved information is incomplete, notify the Agent so that additional searching or clarification can be considered.
