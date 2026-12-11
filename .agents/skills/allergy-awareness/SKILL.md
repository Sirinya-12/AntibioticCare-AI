# Allergy Awareness Skill

## Description

This Skill provides basic information about possible antibiotic allergic reactions and helps users recognize symptoms that may require medical attention.

It is activated when users report symptoms after taking antibiotics, suspect a drug allergy, or ask about possible allergic reactions.

The Skill provides safety advice but does not diagnose drug allergies.

## Required Input

1. Name of the antibiotic or medication suspected of causing the reaction.
2. Symptoms reported by the user, such as rash, itching, swelling, or difficulty breathing.
3. Time when the symptoms started and the relationship to medication use.
4. History of previous drug allergies, if available.
5. Relevant reference documents about drug allergies and adverse drug reactions.

## Step-by-step Instructions

1. Receive the user's question or report of possible allergic symptoms.
2. Identify the medication suspected of causing the reaction.
3. Review the symptoms reported by the user.
4. Ask for additional information, such as when the symptoms started and whether the user has experienced similar reactions before, if necessary.
5. Check the relevant reference documents for information about allergic reactions and medication-related adverse effects.
6. Check whether the reported symptoms include emergency warning signs, such as difficulty breathing, swelling of the face or tongue, or fainting.
7. If emergency warning signs are present, advise the user to seek emergency medical care immediately.
8. If an allergic reaction is suspected without emergency warning signs, advise the user to contact a doctor or pharmacist promptly for further assessment and before taking another dose of the suspected medication.
9. Use the Response Validation Skill to review the accuracy and safety of the response.
10. Provide the final answer using simple language and clear safety recommendations.

## Required Resources

1. `references/allergy_information.md` – Information about drug allergies and allergic reactions.
2. `references/drug_information.md` – Information about medications and their adverse effects.
3. `tools/reference_checker.md` – Used to check information against available references.
4. `response-validation` Skill – Used to review the accuracy and safety of the final response.

## Expected Output

1. A clear explanation of the possible allergic symptoms reported by the user.
2. Identification of emergency warning signs that require immediate medical attention.
3. Appropriate recommendations based on the symptoms reported.
4. Advice to consult a doctor or pharmacist when further assessment is needed.

## Quality Criteria

1. Information must be accurate and consistent with the available references.
2. The Skill must not diagnose a drug allergy.
3. Emergency warning signs must be clearly identified.
4. Users with severe symptoms must be advised to seek emergency medical care immediately.
5. Recommendations must be safe, clear, and easy to understand.
6. The response must not include unsupported medical information.
