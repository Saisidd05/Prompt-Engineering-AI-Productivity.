# Session 2 – Prompting Techniques

## 1. Introduction

Prompt Engineering is the process of designing and improving instructions given to Generative AI models to obtain accurate, relevant, and useful responses.

Different prompting techniques help users communicate effectively with AI and improve the quality of generated outputs.

## 2. Zero-shot Prompting

**Definition:**

Zero-shot prompting is a technique where an AI model is given a task without providing any examples.

**Example:**

Prompt:
```text
Classify the following sentence as Positive,
Negative, or Neutral.

Sentence: I love learning Python.
```

Expected Output:
```text
Positive
```

**Advantages:**
- Simple and easy to use.
- Saves time.
- Useful for straightforward tasks.
- Does not require example preparation.

## 3. One-shot Prompting

**Definition:**

One-shot prompting provides the AI model with one example to demonstrate how a task should be performed.

**Example:**

Prompt:
```text
Classify the sentiment of the sentence.

Example:
Sentence: The food was excellent.
Sentiment: Positive

Now classify:
Sentence: The service was terrible.
```

Expected Output:
```text
Negative
```

**Advantages:**
- Demonstrates the expected output format.
- Provides basic task guidance.
- Useful when a specific response pattern is required.

## 4. Few-shot Prompting

**Definition:**

Few-shot prompting provides multiple examples to help an AI model understand a task and follow a particular pattern.

**Example:**

Prompt:
```text
Classify the following sentences.

Example 1:
Sentence: I love this product.
Sentiment: Positive

Example 2:
Sentence: This is a terrible experience.
Sentiment: Negative

Example 3:
Sentence: The product is okay.
Sentiment: Neutral

Now classify:
Sentence: The movie was fantastic.
```

Expected Output:
```text
Positive
```

**Advantages:**
- Helps AI understand patterns.
- Improves consistency.
- Useful for classification and structured tasks.
- Demonstrates multiple input-output examples.

## 5. Role-based Prompting

**Definition:**

Role-based prompting assigns a specific role or identity to an AI model to guide its response style and perspective.

**Example:**

Prompt:
```text
Act as an experienced Python programming teacher.

Explain Python loops to a beginner
using simple examples.
```

Expected Output:

The AI explains Python loops from the perspective of a programming teacher, using beginner-friendly language and examples.

**Advantages:**
- Controls the response style.
- Provides domain-specific perspectives.
- Makes explanations more relevant.
- Useful for education, coding, and professional tasks.

## 6. Context-based Prompting

**Definition:**

Context-based prompting provides background information or relevant details along with the task so that the AI model can generate more appropriate responses.

**Example:**

Prompt:
```text
Context:
I am a beginner learning Python.
I understand variables and data types,
but I do not understand functions.

Task:
Explain Python functions using simple
examples suitable for a beginner.
```

Expected Output:

The AI provides an explanation of Python functions based on the learner's existing knowledge and experience level.

**Advantages:**
- Provides relevant background information.
- Improves response relevance.
- Helps AI understand the user's requirements.
- Useful for personalized explanations.

## 7. Comparison of Prompting Techniques

| Technique | Examples Provided | Main Purpose |
|---|---|---|
| Zero-shot | No examples | Direct task execution |
| One-shot | One example | Demonstrate expected pattern |
| Few-shot | Multiple examples | Teach patterns through examples |
| Role-based | Role instruction | Guide AI's perspective and style |
| Context-based | Background information | Provide relevant task context |

## 8. Best Practices for Prompt Engineering

1. Use clear and specific instructions.
2. Provide relevant context when necessary.
3. Include examples when the task requires a particular pattern.
4. Specify the expected output format.
5. Avoid unnecessary or confusing instructions.
6. Test different prompts and compare their outputs.
7. Improve prompts based on the generated results.

## 9. Practical Applications

Prompting techniques can be used in:

- Sentiment Analysis
- Text Classification
- Content Generation
- Code Generation
- Programming Assistance
- Educational Explanations
- Customer Support
- Text Summarization

## 10. Conclusion

Prompting techniques are essential for communicating effectively with Generative AI models.

Zero-shot, One-shot, and Few-shot prompting help control how examples are provided to AI. Role-based prompting guides the AI's response perspective, while Context-based prompting provides relevant background information.

Understanding these techniques helps users create better prompts, improve AI-generated responses, and increase productivity.

## 11. Learning Outcomes

After completing this session, I can:

- Understand the fundamentals of Prompt Engineering.
- Explain Zero-shot, One-shot, and Few-shot prompting.
- Create role-based prompts.
- Create context-based prompts.
- Compare different prompting techniques.
- Design effective prompts for practical tasks.
