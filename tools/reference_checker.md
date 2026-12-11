# Tool: Reference Checker Tool

## 1. Description
The Reference Checker Tool verifies the accuracy and reliability of retrieved information by comparing it with available reference documents. Its purpose is to prevent incorrect or unsupported information from being used in the final response.

This tool is used after the Knowledge Search Tool retrieves information and before the Agent generates a response.

## 2. Input Parameters
- `retrieved_information`: Information obtained from the Knowledge Search Tool.
- `source_name`: The name of the document or information source.
- `user_question`: The user's original question.
- `reference_content`: Relevant content from reference documents used for comparison.

## 3. Operation
1. Receive the retrieved information from the Knowledge Search Tool.
2. Check whether the information is relevant to the user's question.
3. Compare the retrieved information with the reference documents.
4. Verify whether important statements are supported by available sources.
5. Check the consistency of medication names, medication use, precautions, and drug allergy information.
6. Identify conflicting information or unclear details.
7. Summarize the results as verified, incomplete, or unsupported.
8. Return the verification results to the Agent.
9. If information is insufficient, the Agent should search for additional information. If it passes verification, send it to the Response Generator Tool.

## 4. Data Source and Technology
- Reference documents stored in the `references` folder.
- `antibiotic_guidelines.md`
- `drug_information.md`
- `allergy_information.md`
- Content Comparison to compare retrieved information with the original documents.
- Source Verification to check whether information is supported by available references.

## 5. Output Specification
- Results of the information accuracy check.
- List of information supported by reference documents.
- List of unclear or unsupported information.
- Names of the reference documents used for verification.
- Verification status: `passed`, `requires_further_search`, or `failed`.

## 6. Error Handling
- If no reference document is available, report that the information cannot be verified.
- If retrieved information does not match the reference documents, notify the Agent to review it.
- If different documents contain conflicting information, report the inconsistency without making unsupported conclusions.
- If a reference document cannot be accessed or read, report that verification was unsuccessful.
- If information fails verification, it must not be passed to the Response Generator Tool as verified information.
