# zero-shot-prompts-hospital-ops
Five tested zero-shot prompts for hospital front-office tasks, weak vs strong, with scores.

readme_content = """# Zero-shot Prompts for Hospital Operations

**Course:** Prompt Engineering, AI & ML | MBA Healthcare, Chitkara Business School | Day 1
**Author:** Nishtha
**Date:** December 2026

## The Idea

Zero-shot prompting means giving an AI a task without providing examples of the expected answer. The quality of the output depends on how clearly the instructions are written.

For this exercise, I used the R-T-C-F-C framework:

- **R – Role:** Define the role of the AI.
- **T – Task:** Clearly explain what the AI needs to do.
- **C – Context:** Provide relevant background information.
- **F – Format:** Specify the expected output format.
- **C – Constraints:** Mention limitations and instructions.

## The Five Tasks

**Note:** The following scores are synthetic academic data for demonstration.

| Task | Weak Prompt Score | Strong Prompt Score |
|---|---:|---:|
| Explain bed occupancy rate to front-desk staff | 2/5 | 5/5 |
| Summarise a NABH news paragraph | 2/5 | 5/5 |
| Classify a patient complaint | 3/5 | 5/5 |
| Translate a fasting instruction to Hindi or Punjabi | 2/5 | 5/5 |
| Email a TPA about a delayed claim | 3/5 | 5/5 |
| **Average** | **2.4/5** | **5/5** |

## Best Prompt (Example)

### Task: Explain Bed Occupancy Rate to Front-Desk Staff

You are an experienced hospital operations manager and healthcare trainer.

Explain the concept of Bed Occupancy Rate (BOR) to front-desk employees working in a 300-bed multispeciality hospital in Punjab.

Your explanation should:

1. Define Bed Occupancy Rate in simple language.
2. Explain why hospitals monitor this metric.
3. Provide the standard formula for calculating BOR.
4. Give one practical numerical example.
5. Explain how high bed occupancy can affect patient admissions and waiting time.

**Format:** Use clear headings, bullet points and a simple calculation.

**Constraints:**
- Use simple English suitable for non-medical staff.
- Keep the explanation under 250 words.
- Avoid unnecessary medical terminology.
- Ensure the calculation is mathematically correct.

## What I Learned

This exercise helped me understand that clear instructions improve the quality and usefulness of AI-generated responses.

I learned how to structure prompts using the R-T-C-F-C framework and convert vague instructions into specific, practical prompts for hospital operations.

I also understood that zero-shot prompting can be useful for staff training, complaint classification, communication and translation.

## Files

- `prompts.md` - All five strong zero-shot prompts, ready to reuse.
- `Zero_Shot_Prompt_Log.xlsx` - Weak versus strong prompt comparison and scoring sheet.

## Skills Shown

Zero-shot Prompting | R-T-C-F-C Prompt Design | Prompt Evaluation | Prompt Logging | Healthcare Communication | CLO02

## AI Use Declaration

ChatGPT was used to generate and evaluate illustrative outputs for this academic exercise.

The prompt examples, scoring framework and learning conclusions are presented for educational purposes. The scores are synthetic and should be replaced with actual evaluation results if the prompts are tested.
"""

with open("README.md", "w", encoding="utf-8") as file:
    file.write(readme_content)

print("README.md created successfully!")
