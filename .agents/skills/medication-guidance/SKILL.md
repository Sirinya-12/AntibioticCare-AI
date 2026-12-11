---
name: medication-guidance
description: Provides general guidance about antibiotic use, medication instructions, precautions, and possible adverse effects.
---

# Skill Name: Medication Guidance Skill

## Description

This Skill provides general information about the appropriate use of antibiotics, including medication instructions, precautions, and possible adverse effects.

It is activated when users ask how to take antibiotics, have questions about medication instructions, or want to know what precautions should be followed when using antibiotics.

## Required Input

1. Name of the antibiotic or medication.
2. Medication instructions or prescription details, if available.
3. The user's question or concern about medication use.
4. Relevant drug information and antibiotic guidelines.

## Step-by-step Instructions

1. Receive the user's question about antibiotic use.
2. Identify the name of the medication and the user's main concern.
3. Check whether the medication was prescribed by a healthcare professional or obtained without a prescription.
4. Review the available drug information and relevant references.
5. Explain the medication instructions based on the available prescription information.
6. Provide general information about precautions and possible adverse effects.
7. Remind users not to share antibiotics with others or use leftover antibiotics.
8. Advise users not to change the dose, stop, or extend the treatment duration on their own.
9. Recommend consulting a pharmacist or doctor if the instructions are unclear or problems occur.
10. Use the Response Validation Skill to check the accuracy and safety of the answer.
11. Provide the final response in clear and simple language.

## Required Resources

1. `references/drug_information.md` – Information about antibiotic use and medication precautions.
2. `references/antibiotic_guidelines.md` – Guidelines for rational antibiotic use.
3. `tools/knowledge_search.md` – Used to search relevant medication information.
4. `tools/reference_checker.md` – Used to check information against available references.
5. `response-validation` Skill – Used to review the final response.

## Expected Output

1. General information about the requested antibiotic.
2. Explanation of medication instructions based on available information.
3. Important precautions when using the medication.
4. Information about possible adverse effects.
5. Recommendations to consult a healthcare professional when necessary.

## Quality Criteria

1. Medication information must be accurate and supported by references.
2. The Skill must not invent medication doses or treatment durations.
3. Instructions must not contradict the user's prescription.
4. Users must be advised not to adjust their medication without professional advice.
5. Important precautions and possible adverse effects must be included when relevant.
6. The response must be clear and easy to understand.
