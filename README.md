<a id="top"></a>

# Day 1: Generative AI Introduction and Python Deep Dive

<div align="center">

![Day](https://img.shields.io/badge/Day-01-ff6f61?style=flat-square)
![GenAI](https://img.shields.io/badge/Generative_AI-8A2BE2?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-2ea44f?style=flat-square)

</div>

## 🌟 Overview
This module introduces Generative AI and foundation models, and covers Python fundamentals up to functions, lambda, `map` and `filter`.

## 🎯 Learning Objectives
- Understand how foundation models are built, evaluated, deployed and used
- Apply core Python concepts as a base for building AI applications

<div align="center">

[![GenAI](https://img.shields.io/badge/Part_1-Generative_AI-1f4e79?style=for-the-badge)](#-part-1-generative-ai)
[![Python](https://img.shields.io/badge/Part_2-Python-0f6e78?style=for-the-badge)](#-part-2-python-fundamentals)
[![Quiz](https://img.shields.io/badge/Test-Self_Assessment-444444?style=for-the-badge)](#-self-assessment)

</div>

> Click any ▶ section to expand it.

---

## 🤖 Part 1: Generative AI

### Assessing the Relevance of GenAI
Four questions to judge it by:
- Does it solve real-world problems?
- Is it useful on a daily basis?
- Is it impacting world economies?
- Is it creating new jobs?

### 🧱 Foundation models
> [!IMPORTANT]
> Learn this definition first: everything else builds on it.

A **foundation model** is a very large neural network trained on massive data for a general task, whose learning transfers to many other tasks.

| Need | Meaning |
|------|---------|
| Architecture | Scalable, state-of-the-art neural network with billions of parts (the slides say neurons) |
| Data | Massive, diverse, multiple modalities |
| Task | General, e.g. next-word prediction (language) or image captioning (vision) |

**Model families**

```mermaid
graph TD
    A[Foundation Models] --> B[Language: BERT, GPT-3, T5]
    A --> C[Vision: ResNet, EfficientNet, YOLO]
    A --> D[Generative: DALL-E, GANs, VAEs]
    style A fill:#8A2BE2,color:#fff
    style B fill:#1f77b4,color:#fff
    style C fill:#2ca02c,color:#fff
    style D fill:#e8590c,color:#fff
```

> BERT, GPT-3 and T5 are Transformers. ResNet, EfficientNet and YOLO began as convolutional networks, and GANs and VAEs are not tied to the Transformer.

### 🏗️ Builder Perspective
```mermaid
graph LR
    P[Pre-training] --> O[Optimization] --> F[Fine-tuning] --> E[Evaluation] --> D[Deployment]
    style P fill:#8A2BE2,color:#fff
    style O fill:#1f77b4,color:#fff
    style F fill:#0f7b6c,color:#fff
    style E fill:#e8590c,color:#fff
    style D fill:#c2255c,color:#fff
```

<details><summary><b>Details of each stage</b></summary>

- **Pre-training:** objectives, tokenization, training strategies, handling challenges
- **Optimization:** training optimization, model compression, faster inference
- **Fine-tuning:** task-specific tuning, instruction tuning, continual pre-training
- **Evaluation:** compare with other models using performance metrics
- **Deployment:** host on a cloud server so people can use it
</details>

### 👤 User Perspective
Build applications on top of a foundation model:
- Open-source vs closed-source models
- LLM and multimodal APIs
- Hugging Face and Ollama models
- LangChain

**AI engineer roles** can call for user-side skills, builder-side skills or both.

**Improving output:** Prompt Engineering, Fine-tuning, RAG. **Next level:** AI Agents and LLMOps.

---

<p align="right"><a href="#top">Back to top</a></p>

## 🐍 Part 2: Python Fundamentals
> [!TIP]
> Type each example yourself and change the values to see what happens.

<details><summary><b>Basics: variables, I/O, types, operators</b></summary>

- Python is high-level, interpreted and dynamically typed
- `input()` always returns a string, so convert with `int()` or `float()`
- Types: `str`, `int`, `float`, `complex`, `bool`, `list`, `tuple`, `set`, `dict`, `None`
- Operators: arithmetic, comparison, logical, assignment, bitwise, identity, membership

```python
name = "Asha"
marks = 86
print(f"{name} scored {marks}")
```
</details>

<details><summary><b>Data structures</b></summary>

| Type | Ordered | Mutable | Note |
|------|:---:|:---:|------|
| List `[]` | Yes | Yes | Slicing, methods, comprehensions |
| Tuple `()` | Yes | No | Fixed data, unpacking |
| Dict `{k: v}` | Yes | Yes | Unique keys |
| Set `{}` | No | Yes | Unique items, union and intersection |

```python
squares = [n**2 for n in range(1, 6)]
```
</details>

<details><summary><b>Conditions and loops</b></summary>

- `if / elif / else` and the one-line ternary form
- `for`, `while`, `enumerate`, `zip`
- `break`, `continue`, `pass`, and loop `else`
</details>

<details><summary><b>Functions, lambda, map and filter</b></summary>

- Default, keyword, `*args` and `**kwargs` parameters
- Recursion needs a base case

```python
evens = list(filter(lambda n: n % 2 == 0, range(10)))
doubled = list(map(lambda n: n * 2, evens))
```
</details>

---

## 🛠️ Try It Yourself
- [ ] Write a function with a default parameter
- [ ] Square a list using `map` and `lambda`
- [ ] Keep only the even numbers using `filter`

<p align="right"><a href="#top">Back to top</a></p>

---

## 🧠 Self-Assessment
Choose an answer, then expand to check it.

**Q1. What is a foundation model?**

- A) A small model built for one task
- B) A large model trained on massive data whose learning transfers to many tasks
- C) A database of prompts

<details><summary>Show answer</summary>

**B**
</details>

**Q2. What does RAG add to a model?**

- A) Retrieved information at answer time
- B) A new architecture
- C) More training epochs

<details><summary>Show answer</summary>

**A**
</details>

**Q3. What does `filter()` keep?**

- A) Every item, transformed
- B) Only the first item
- C) Items for which the function returns True

<details><summary>Show answer</summary>

**C**
</details>

**Q4. What is `list(map(lambda x: x * 2, [1, 2, 3]))`?**

- A) `[1, 2, 3, 1, 2, 3]`
- B) `[2, 4, 6]`
- C) `[1, 4, 9]`

<details><summary>Show answer</summary>

**B**
</details>

## 🏁 Summary
Foundation models are the base of GenAI applications, and Python provides the programming base for building them.
