# Prompting Techniques

## Overview

Prompt engineering is the process of writing clear instructions for an
AI tool to get useful and relevant responses. A well-written prompt
explains the task, provides necessary context, and describes the
expected output.

This document covers common prompting techniques with practical
examples.

## 1. Zero-Shot Prompting

**Meaning:** Give the AI a task directly without providing examples.

**Example prompt:**

``` text
Explain the difference between artificial intelligence and machine learning
in five simple bullet points.
```

**When to use:** For simple and familiar tasks where the expected result
is clear.

## 2. Few-Shot Prompting

**Meaning:** Provide a few examples so the AI can understand the pattern
and follow it.

**Example prompt:**

``` text
Classify each review as Positive or Negative.

Review: "The delivery was quick and the product is excellent."
Sentiment: Positive

Review: "The item arrived late and was damaged."
Sentiment: Negative

Review: "The quality is good and I am happy with the purchase."
Sentiment:
```

**When to use:** When the AI needs to follow a specific format, pattern,
or classification style.

## 3. Role-Based Prompting

**Meaning:** Ask the AI to respond from a particular role or area of
expertise.

**Example prompt:**

``` text
Act as a beginner-friendly Python tutor.
Explain Python lists with a simple example and three practice questions.
```

**When to use:** When the response should match a particular
perspective, expertise, or audience.

## 4. Chain-of-Thought Style Prompting

**Meaning:** Ask the AI to work through a complex problem in a clear,
structured way and provide a concise explanation of the method.

**Example prompt:**

``` text
Solve this problem carefully. Show the key calculation steps,
state the final answer, and briefly explain how you checked it.

Problem: A notebook costs ₹40. What is the total cost of 6 notebooks?
```

**When to use:** For multi-step problems that benefit from a structured
explanation. Always verify important calculations independently.

## 5. Contextual Prompting

**Meaning:** Include relevant background information and constraints so
the AI can produce an answer suited to the situation.

**Example prompt:**

``` text
Context: I am a first-year engineering student learning programming.
Task: Explain what a function is in Python.
Requirements:
- Use simple English.
- Include one short code example.
- Explain the output.
- Keep the answer beginner-friendly.
```

**When to use:** When the quality of the answer depends on the user's
background, purpose, or specific requirements.

## 6. Structured Output Prompting

**Meaning:** Tell the AI exactly how to organize its response.

**Example prompt:**

``` text
Compare Python and Java.

Return the answer as a Markdown table with these columns:
Feature | Python | Java

Include syntax, typing, performance, and common uses.
Finish with a two-sentence summary.
```

**When to use:** When the output must follow a consistent format, such
as a table, checklist, JSON object, or report.

## 7. Prompt Refinement

**Meaning:** Improve an initial prompt by adding missing details,
constraints, or output requirements.

**Initial prompt:**

``` text
Write about cybersecurity.
```

**Refined prompt:**

``` text
Write a beginner-friendly introduction to cybersecurity for engineering students.
Cover its meaning, three common threats, and three safety practices.
Use simple English and keep the answer under 200 words.
```

**When to use:** When the first response is too broad, unclear, lengthy,
or not in the required format.

## Good Prompt-Writing Practices

-   State the task clearly.
-   Add only relevant context.
-   Specify the target audience.
-   Mention constraints such as length, tone, or language.
-   Define the expected output format.
-   Use examples when a pattern must be followed.
-   Review and verify AI-generated information.

## Conclusion

Different prompting techniques are useful for different tasks. Zero-shot
prompting works well for direct instructions, few-shot prompting
demonstrates patterns, and role-based or contextual prompting helps
shape the response. Structured output and prompt refinement make results
easier to use. Choosing the right technique can improve the clarity and
usefulness of AI responses.
