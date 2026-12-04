# Session 3 – AI Outputs & Coding

## 1. Introduction

This session focuses on using Generative AI to produce structured and useful outputs, and on using AI as an assistant during software development. The topics covered are Structured Outputs (JSON), Summarization and Classification, and AI-assisted Coding and Debugging.

## 2. Structured Outputs – JSON

**Definition:** Structured output means presenting information in a predictable format so that it can be read, checked, and processed by software. JSON (JavaScript Object Notation) is a commonly used text format for representing structured data.

**Example:**

```json
{
    "name": "Arun",
    "course": "Python",
    "completed": true,
    "score": 88
}
```

**Important Python functions:**
- `json.dumps()` converts a Python object into a JSON string.
- `json.loads()` parses a JSON string into a Python object.

**Why it is useful:**
- Keeps output organized and consistent.
- Makes it easier for programs to process AI responses.
- Supports data exchange between applications.

**Good practice:** Ask the AI model to return only valid JSON, define the required keys, and validate the response before using it.

## 3. Summarization

**Definition:** Summarization is the process of shortening a longer piece of text while preserving its main ideas.

**Example prompt:**

```text
Summarize the text below in 2 concise bullet points.
Keep the main ideas and do not add unsupported information.

Text:
[Insert text here]
```

**Common uses:**
- Summarizing articles and reports.
- Extracting key points from notes.
- Creating short meeting summaries.
- Reviewing long documents more quickly.

**Good practice:** Specify the desired length, format, audience, and whether the summary should include only information present in the source.

## 4. Classification

**Definition:** Classification is the process of assigning an input to one of a set of predefined categories.

**Example prompt:**

```text
Classify each sentence as Positive, Negative, or Neutral.
Return valid JSON with the keys "sentence" and "label".
Do not include explanations outside the JSON.

Sentence: The service was excellent.
```

**Example output:**

```json
{
    "sentence": "The service was excellent.",
    "label": "Positive"
}
```

**Common uses:**
- Sentiment analysis.
- Sorting customer feedback.
- Categorizing support requests.
- Organizing text into predefined groups.

**Good practice:** Clearly list the allowed labels and explain how ambiguous cases should be handled.

## 5. AI-assisted Coding

**Definition:** AI-assisted coding means using an AI tool to help write, explain, improve, or review code.

**Example prompt:**

```text
Act as a Python coding assistant.
Write a Python function that checks whether a number is even or odd.
Include a short explanation and two example tests.
```

**Ways AI can help:**
- Generate starter code.
- Explain unfamiliar code.
- Suggest improvements.
- Create test cases.
- Help understand error messages.

**Important:** Review and test AI-generated code. Do not assume that generated code is correct, secure, or suitable for every situation.

## 6. Debugging

**Definition:** Debugging is the process of finding, understanding, and fixing errors in a program.

**Example buggy code:**

```python
def calculate_average(numbers):
    return sum(numbers) / len(number)
```

**Problem:** The code uses `number`, but the function parameter is named `numbers`. The undefined variable causes a `NameError`.

**Corrected code:**

```python
def calculate_average(numbers):
    if not numbers:
        raise ValueError("The numbers list cannot be empty.")
    return sum(numbers) / len(numbers)
```

**Example debugging prompt:**

```text
Find and explain the bug in this Python code.
Then provide corrected code and a simple test.

[Paste code here]
```

**Good practice:** Share the complete error message, relevant code, expected behavior, and actual behavior. Run tests after applying a suggested fix.

## 7. Comparison of the Main Topics

| Topic | Purpose | Example |
|---|---|---|
| Structured Outputs | Organize information in a fixed format | JSON response |
| Summarization | Shorten text while keeping key ideas | Article summary |
| Classification | Assign inputs to categories | Positive/Negative/Neutral |
| AI-assisted Coding | Get help creating or understanding code | Generate a Python function |
| Debugging | Find and fix code errors | Correct an undefined variable |

## 8. Best Practices

1. Write clear and specific prompts.
2. State the expected output format.
3. Define required JSON keys and allowed classification labels.
4. Provide enough context for the task.
5. Check AI-generated summaries against the source text.
6. Review generated code before running it.
7. Test corrected code with normal and edge-case inputs.
8. Validate structured responses before using them in another program.

## 9. Conclusion

Structured outputs make AI responses easier to process. Summarization helps reduce long content into key points, while classification organizes information into categories. AI-assisted coding and debugging can support software development, but generated suggestions must be reviewed and tested.

## 10. Learning Outcomes

After completing this session, I can:

- Explain structured outputs and JSON.
- Convert Python objects to JSON and parse JSON strings.
- Write prompts for summarization.
- Write prompts for text classification.
- Explain how AI can assist with coding.
- Identify a simple Python bug and correct it.
- Validate JSON data and test code.
