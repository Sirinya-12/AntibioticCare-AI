---
name: antibiotic-education
description: Provides basic education about antibiotics, bacterial and viral infections, and the rational use of antibiotics.
---

# Skill Name: Antibiotic Education Skill

## Description

This Skill provides basic knowledge about antibiotics and promotes the rational use of antibiotics. It helps users understand what antibiotics are, which infections may require antibiotics, and why antibiotics should not be used unnecessarily.

This Skill is activated when users ask general questions about antibiotics, bacterial and viral infections, or whether antibiotics are necessary for common illnesses.

## Required Input

1. The user's question about antibiotics.
2. Information about the illness or symptoms, if provided.
3. Relevant reference documents about antibiotics and their appropriate use.

## Step-by-step Instructions

1. Receive the user's question and identify the main topic.
2. Determine whether the question concerns basic antibiotic knowledge, infection types, or appropriate antibiotic use.
3. Review the information provided by the user and ask for additional details if necessary.
4. Search the available references for relevant antibiotic information.
5. Explain the difference between bacterial and viral infections when relevant.
6. Explain that antibiotics are used to treat certain bacterial infections and do not treat viral infections.
7. Provide general advice about the appropriate use of antibiotics and the risks of unnecessary use.
8. Avoid diagnosing the user's illness or recommending a specific antibiotic.
9. Use the Response Validation Skill to check the accuracy and safety of the answer.
10. Provide the final explanation in simple and understandable language.

## Required Resources

1. `references/antibiotic_guidelines.md` – Information about appropriate antibiotic use.
2. `references/drug_information.md` – Basic information about antibiotics.
3. `tools/knowledge_search.md` – Used to search relevant information from available references.
4. `response-validation` Skill – Used to check the accuracy and safety of the response.

## Expected Output

1. Basic information about antibiotics.
2. An explanation of bacterial and viral infections.
3. General guidance about when antibiotics may be necessary.
4. Advice on avoiding unnecessary antibiotic use.
5. Relevant precautions and recommendations.

## Quality Criteria

1. Information must be accurate and supported by available references.
2. The explanation must clearly distinguish bacterial infections from viral infections.
3. The Skill must not recommend antibiotics for viral infections.
4. The response must not diagnose diseases or prescribe antibiotics.
5. The explanation must be clear,
