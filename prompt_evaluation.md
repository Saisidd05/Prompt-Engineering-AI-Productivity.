# Prompt Evaluation Report

## 1. Objective

The objective of prompt evaluation is to check whether an AI prompt
produces clear, relevant, accurate, and properly formatted responses.
This report provides a simple method for testing and improving prompts.

## 2. Evaluation Method

Each prompt can be tested using the following steps:

1.  Write the prompt with a clear task and expected output.
2.  Enter the prompt into the selected AI tool.
3.  Review the generated response.
4.  Compare the response with the expected result.
5.  Identify missing details, incorrect information, or formatting
    issues.
6.  Improve the prompt and test it again.

For a fair comparison, use the same AI tool and keep the task and
evaluation criteria consistent when comparing prompt versions.

## 3. Evaluation Criteria

  Criterion      What to check
  -------------- -------------------------------------------------
  Relevance      Does the response answer the given task?
  Accuracy       Is the information correct and logically sound?
  Clarity        Is the response easy to understand?
  Completeness   Does it cover all required points?
  Format         Does it follow the requested structure?
  Consistency    Does it follow the instructions throughout?

## 4. Prompt Test Cases

### Test Case 1: Direct Instruction

**Technique:** Zero-shot prompting

**Prompt:**

``` text
Explain the difference between AI and machine learning in five simple bullet points.
```

**Expected result:** - Gives a correct distinction between AI and
machine learning. - Uses simple language. - Provides five relevant
bullet points.

**Evaluation notes:** Check the number of points, clarity, and technical
correctness.

### Test Case 2: Pattern Following

**Technique:** Few-shot prompting

**Prompt:**

``` text
Classify each review as Positive or Negative.

Review: "The product is excellent."
Sentiment: Positive

Review: "The delivery was late and the item was damaged."
Sentiment: Negative

Review: "The quality is very good."
Sentiment:
```

**Expected result:** The final review should be classified as Positive,
following the examples.

**Evaluation notes:** Check whether the AI follows the demonstrated
labels and output pattern.

### Test Case 3: Role and Audience

**Technique:** Role-based prompting

**Prompt:**

``` text
Act as a beginner-friendly Python tutor.
Explain Python lists with one simple code example and three practice questions.
```

**Expected result:** - Explains Python lists at a beginner level. -
Includes a relevant code example. - Provides three practice questions.

**Evaluation notes:** Check the suitability of the explanation for a
beginner and whether all requested items are included.

### Test Case 4: Structured Output

**Technique:** Structured output prompting

**Prompt:**

``` text
Compare Python and Java in a Markdown table.
Include syntax, typing, performance, and common uses.
```

**Expected result:** A Markdown table containing all four requested
comparison areas.

**Evaluation notes:** Check table formatting and whether every requested
feature is covered.

## 5. Evaluation Scorecard

Use this scorecard after running each test. Give each criterion a score
from 1 to 5.

  Score   Meaning
  ------- -------------------
  1       Poor
  2       Needs improvement
  3       Satisfactory
  4       Good
  5       Excellent

  Test Case       Relevance   Accuracy   Clarity   Completeness   Format
  ------------- ----------- ---------- --------- -------------- --------
  Test Case 1           ---        ---       ---            ---      ---
  Test Case 2           ---        ---       ---            ---      ---
  Test Case 3           ---        ---       ---            ---      ---
  Test Case 4           ---        ---       ---            ---      ---

**Note:** Fill in the scores after running the prompts. Do not treat
blank scores as completed test results.

## 6. Prompt Improvement Example

**Initial prompt:**

``` text
Explain cybersecurity.
```

**Issue:** The prompt is broad and does not specify the audience,
topics, length, or format.

**Improved prompt:**

``` text
Explain cybersecurity to first-year engineering students.
Cover its meaning, three common threats, and three safety practices.
Use simple English and keep the answer under 200 words.
```

**Expected improvement:** The revised prompt gives the AI a clear
audience, scope, language level, and length requirement. This makes the
response easier to evaluate.

## 7. Observations

Record observations after testing the prompts:

-   Which prompt produced the most relevant response?
-   Did the AI follow all instructions?
-   Were any facts unclear or incorrect?
-   Did the requested output format appear correctly?
-   What changes improved the response?

**Actual observations:** Add findings based on your own test outputs.

## 8. Conclusion

Prompt evaluation helps identify whether an instruction produces the
required result. Clear prompts with relevant context and output
requirements are generally easier to evaluate and refine. Testing,
reviewing, and improving prompts is an important part of using AI tools
effectively.

**Reminder:** AI-generated responses should be checked before they are
used or submitted, especially when factual accuracy is important.
