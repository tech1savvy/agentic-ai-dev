---
id: 07 test cases
aliases: []
tags: []
---

## Using Test Cases To Spot Errors With Code Interpreter

### Core idea

- One of the most reliable ways to catch mistakes is to use **test cases where you already know the answer**.
- You then check whether code interpreter reaches the same answer.
- This:
  - Builds confidence when things work as expected.
  - Helps detect hidden errors in reasoning or extraction.

---

## Types of Test Cases

### 1. Real data with known answers

- Use a real document, question, or scenario where:
  - You already know the correct outcome.
  - Or an expert has already validated the answer.

- Ask code interpreter to solve it and compare:
  - If it matches, you gain confidence.
  - If not, you’ve discovered a failure mode.

### 2. Synthetic (fake) data you control

- Create **synthetic documents** that imitate real ones (e.g., a fake car rental receipt).
- Benefits:
  - You can design them to trigger specific rules or edge cases.
  - They look realistic but contain no sensitive or private data.
  - You fully control the “ground truth.”

---

## Example: Car Rental Receipt + Policy

### Scenario

- Goal: Test reasoning against the **Vanderbilt travel expense policy**.
- Policy rule (simplified):
  - Car cost may be reimbursed.
  - Extra insurance purchased from the rental company is **not** reimbursable (because Vanderbilt already has coverage).

### Negative test case (should fail policy)

- Create a **fake car rental receipt** that:
  - Includes all forms of insurance (e.g., collision damage waiver).
  - Is saved as a PDF to simulate a real document.

- Ask code interpreter:
  - To analyze the receipt.
  - To check if it complies with the policy.

- Expected result:
  - It should flag that the collision damage waiver (CDW) for domestic travel should be declined.
  - It should explain that vehicles are already insured under the institution’s portfolio.

### Positive test case (should pass policy)

- Generate another synthetic receipt that:
  - Uses a similar structure and style.
  - **Does not** include any optional insurance charges.

- Ask again if it complies with the policy.
- Expected result:
  - It should say it complies and not flag insurance issues.

---

## Why Synthetic Test Data Is Useful

- Allows safe experimentation when:
  - You don’t want to upload real sensitive data.
  - Legal or privacy approvals are not in place yet.

- Workflow:
  - Take a public policy document (e.g., travel policy).
  - Combine it with fake but realistic receipts, invoices, etc.
  - Test whether the model:
    - Finds violations.
    - Correctly passes compliant examples.

- You can generate **many variations**:
  - Positive cases (should pass).
  - Negative cases (should fail).
  - Edge cases (borderline or ambiguous).

---

- Think of test cases like:
  - Throwing a dummy into a pool to see if the lifeguard reacts.
  - You “throw” fake or known-answer documents at the model to see if it:
    - Spots problems when it should.
    - Approves things when it should.

---

## Practical Tips

- Use both:
  - **Negative tests**: data that clearly violates a rule.
  - **Positive tests**: data that clearly follows the rule.
