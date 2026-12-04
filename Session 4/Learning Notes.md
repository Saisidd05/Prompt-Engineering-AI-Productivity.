# Session 3 – Testing & AI Productivity

## 1. Introduction

This session focuses on evaluating prompt quality, creating reusable prompt templates, and building simple productivity workflows with Python. It concludes with a mini project that organizes study notes into a structured revision record.

## 2. Prompt Testing and Evaluation

**Definition:** Prompt testing is the process of trying a prompt with suitable inputs and reviewing whether the response meets the task requirements. Prompt evaluation uses clear criteria to judge prompt quality and response quality.

**Useful evaluation criteria:**
- **Clarity:** Is the instruction easy to understand?
- **Specificity:** Does it clearly describe the task?
- **Output format:** Does it specify the required structure?
- **Context:** Does it provide enough relevant background?
- **Constraints:** Does it explain limits, such as length or tone?
- **Grounding:** Does it ask the model not to invent unsupported information?

**Example:**

Weak prompt:
```text
Summarize this.
```

Improved prompt:
```text
Summarize the text below in exactly 3 bullet points.
Use simple language, include only the key ideas,
and do not add information that is not in the text.

Text: [Paste text here]
```

**Good practice:** Test prompts with more than one input. Record the prompt, input, output, evaluation criteria, and changes made. A checklist can assess prompt design, but the generated answer must also be checked for correctness and relevance.

## 3. Reusable Prompt Templates

**Definition:** A reusable prompt template is a prompt structure containing placeholders that can be filled in for different tasks.

**Example template:**
```text
Task: [What should the AI do?]
Audience: [Who is the response for?]
Context: [Relevant background information]
Output format: [Bullets, table, JSON, etc.]
Constraints: [Length, tone, or other requirements]
```

**Example use – summarization:**
```text
Task: Summarize the supplied text.
Audience: A beginner.
Output format: 3 bullet points.
Additional instruction: Keep the main ideas and do not invent facts.
Text: [Paste text here]
```

**Benefits:**
- Saves time on repeated tasks.
- Encourages consistent instructions.
- Makes prompts easier to maintain and improve.
- Helps teams reuse proven prompt structures.

## 4. AI Productivity Toolkit

**Definition:** An AI productivity toolkit is a collection of reusable prompts and workflows that help complete common tasks more efficiently.

**Possible toolkit components:**
- Summarization prompt.
- Email drafting prompt.
- Study-plan prompt.
- Classification prompt.
- Code explanation and debugging prompt.

**Good practice:** Choose tools based on the task, protect confidential information, review AI-generated content, and keep reusable templates organized.

## 5. Final Mini Project – Study Notes Productivity Workflow

**Objective:** Create a simple workflow that converts raw study notes into a structured revision record.

**Workflow steps:**
1. Provide a topic and raw study notes.
2. Extract the non-empty note lines as key points.
3. Add a revision checklist.
4. Store the result in a Python dictionary.
5. Convert the dictionary into JSON.
6. Parse the JSON to validate its structure.

**Expected result structure:**
```json
{
    "topic": "Prompt Engineering",
    "key_points": [
        "Prompt engineering means writing clear instructions for an AI system."
    ],
    "review_checklist": [
        "Read and understand each key point",
        "Try one practical example",
        "Check AI-generated information",
        "Revise the topic"
    ]
}
```

The notebook uses Python to demonstrate this workflow. It is a productivity-workflow prototype, not a live AI integration.

## 6. Best Practices

1. Define measurable criteria before evaluating a prompt.
2. Test prompts using different representative inputs.
3. Compare outputs against the original task requirements.
4. Change one prompt element at a time when possible.
5. Save effective prompts as reusable templates.
6. Review AI-generated information before sharing or using it.
7. Avoid entering confidential or sensitive information into tools without authorization.

## 7. Conclusion

Prompt testing and evaluation help improve the clarity and usefulness of AI instructions. Reusable templates make common tasks more consistent and efficient. A productivity toolkit combines these prompts and workflows into practical resources. The mini project demonstrates how Python can organize study notes into a structured revision record and validate the resulting JSON.

## 8. Learning Outcomes

After completing this session, I can:

- Explain prompt testing and evaluation.
- Identify criteria for reviewing prompt quality.
- Improve a vague prompt by adding clear instructions.
- Create reusable prompt templates.
- Describe components of an AI productivity toolkit.
- Build a simple Python productivity workflow.
- Convert structured Python data into JSON and validate it.
