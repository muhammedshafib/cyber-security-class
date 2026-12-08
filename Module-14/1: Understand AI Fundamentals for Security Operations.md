# **1: Understand AI Fundamentals for Security Operations 🤖🔐**

This module introduces Artificial Intelligence (AI) and explains how it is used in cybersecurity, especially in Security Operations Centers (SOC).

The goal is to understand how AI works, how it learns from data, and how security professionals use it to detect, investigate, and respond to cyber threats.

## **Module learning objectives**

By the end of this module, you should be able to:

1. Understand Artificial Intelligence fundamentals.
2. Explain Machine Learning and its types.
3. Understand Large Language Models (LLMs).
4. Explain Generative AI and how it works.
5. Identify practical AI applications in cybersecurity.

# **1. Artificial Intelligence Fundamentals**

## **1.1 What is Artificial Intelligence?**

**Artificial Intelligence (AI)** is a branch of computer science that develops systems capable of performing tasks that normally require human intelligence.

These tasks include:

- Learning from experience.
- Understanding language.
- Recognizing patterns.
- Solving problems.
- Making predictions.
- Supporting decisions.

**Simple example:**

Imagine a security system that monitors thousands of login attempts.

A traditional system follows predefined rules.

An AI-powered system can analyze login patterns and identify unusual behavior that might indicate an account compromise.

[ΑΠΟ ΤΟ THREAT INTELLIGENCE ΣΤΗ ΔΡΑΣΗ Η ΕΠΙΧΕΙΡΗΣΙΑΚΗ ΜΕΤΑΜΟΡΦΩΣΗ ΤΟΥ CTI ΜΕΣΩ AI](https://images.openai.com/static-rsc-4/3JLy0MN9zbPemu9ue0CRX7htdIs0jYhRhfGbyewUM7tY3MqeebUlSeW9Ska-57tAK8blp70Pg6RHsKKQu1Z6kdrhstBh5XuKmBecAzD5i6QNe7y0_5FS9GxrxWHrKaTCEWnc2VnKcYvlGAYLRMo4lJEhg3axO670t5b4O_GOdww?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/%CE%B1%CF%80%CE%BF-%CF%84%CE%BF-threat-intelligence-%CF%83%CF%84%CE%B7-%CE%B4%CF%81%CE%B1%CF%83%CE%B7-%CE%B7-%CE%B5%CF%80%CE%B9%CF%87%CE%B5%CE%B9%CF%81%CE%B7%CF%83%CE%B9%CE%B1%CE%BA%CE%B7-%CF%84%CE%BF%CF%85-papadakis-cgd7f?utm_source=chatgpt.com)

## **1.2 How does AI work?**

AI systems generally follow these steps:

**1. Data Collection**

Collect information from different sources.

**2. Data Processing**

Clean and organize the collected data.

**3. Model Training**

Learn patterns from available data.

**4. Prediction / Analysis**

Analyze new information and identify patterns.

**5. Output / Decision Support**

Generate alerts, predictions, or recommendations.

## **1.3 Types of Artificial Intelligence**

| Type             | Explanation                                | Example             |
| ---------------- | ------------------------------------------ | ------------------- |
| Narrow AI        | Designed for specific tasks                | Spam detection      |
| General AI (AGI) | Human-level intelligence across many tasks | Not yet achieved    |
| Super AI         | Hypothetical intelligence beyond humans    | Theoretical concept |

**Important:** Today's practical cybersecurity systems primarily use Narrow AI.

## **1.4 AI vs Traditional Programming**

| Traditional Programming         | AI-based System                  |
| ------------------------------- | -------------------------------- |
| Follows predefined instructions | Learns patterns from data        |
| Depends on explicit rules       | Can identify learned patterns    |
| Usually predictable rules       | Predictions may be probabilistic |
| Requires manual rule updates    | Can be retrained with new data   |

**Cybersecurity example:**

- Traditional: Alert whenever more than five failed login attempts occur.
- AI-based: Identify suspicious login behavior by considering location, time, device, and historical login patterns.

# **2. Machine Learning Overview**

## **2.1 What is Machine Learning?**

**Machine Learning (ML)** is a subset of Artificial Intelligence that allows computers to learn patterns from data and make predictions or decisions without being explicitly programmed for every individual situation.

In simple words:

Instead of writing every rule manually, we provide data to a machine learning model so it can learn patterns.

[Traditional Programming  vs  Machine Learning  Explained](https://images.openai.com/static-rsc-4/GWuno7GxN6LzmF86iQR_7EmFbtDUyq_AHIJLhNvg1fuCNV1_VL1HSr2rJU-ywaYwgCvYaDGwr1xOSezom82VItmaKht6evroyHXIL1BMDWiBD4RX4PBQH8JaSfKpohb9HZwrE7KhpQMYeI16mzrDA1MHs9QuPk3o-c1QTLmfddQ?purpose=inline)

[upgrad.com](https://www.upgrad.com/blog/traditional-programming-vs-machine-learning/?utm_source=chatgpt.com)

### **Example in cybersecurity**

Suppose we provide a machine learning system with historical network traffic data.

It learns the differences between normal and suspicious traffic.

When new network traffic arrives, it can identify potentially malicious activity.

## **2.2 Types of Machine Learning**

There are three important types.

[What is the definition and intuition behind PAC learning? | by Samiran Pal | FAQK like Socrates | Medium](https://images.openai.com/static-rsc-4/95ahm6Vt21OOuNatAr7fU7mQ3PiHbzm68sFvtRC_nXt3LiEhWtUQ233_ik1yhnJC8f6TJz_QnDMjMikADu616uswfFMa8s25xVEIX-u0tNJN7_fFF4bT-bED30qowerFnDJR9eWgvgvjuzmR_V7MD1ve0Kyje6eDtKynCnWu0VU?purpose=inline)

**1. Supervised Learning**

The model learns using labeled data.

Example: Training a model with emails labeled as spam or legitimate.

Cybersecurity: Malware classification

[What is Clustering in Machine Learning? - Scaler Topics](https://images.openai.com/static-rsc-4/HsN8wKOJ-pv-KuF4SNQaXebLMadD5dD07oQ0CtSv2CC908WECNl_5Br15l--DB8ghGrxzuiFbFXfqYuXbRqlRHdJT1zBqZ_v1oK6zTdABKPsaedKWAU8LHT4fH3rBzvtiKrI9y8NfWH4wQ7nM3pDckX-2fAli0A_mbjJ4ZvDcwc?purpose=inline)

**2. Unsupervised Learning**

The model learns patterns from unlabeled data.

Example: Grouping network activities based on similarities.

Cybersecurity: Anomaly detection

[Improved DDPG algorithm-based path planning for unmanned surface vehicles](https://images.openai.com/static-rsc-4/StjbNBayUjIunjkfJnU-ZIEqFPFwYiLrfDFGdKYRv557tyKvvy-Gqnv5gBP5XcoFQTpJJDZbJcQIzOc_lFCB6Cdwf5YwWh98agChg12amQoG2XLbvo-9sxSFm9_hiHW9_eMoWc2ONTRaoybfqVWGym39seLN54AEQXMJy7DCZ-s?purpose=inline)

**3. Reinforcement Learning**

An agent learns by taking actions and receiving rewards or penalties.

Example: Learning an optimal response strategy in a simulated environment.

Cybersecurity: Simulated security response optimization

## **2.3 Important Machine Learning terminology**

| Term       | Meaning                              |
| ---------- | ------------------------------------ |
| Dataset    | Collection of data                   |
| Features   | Individual properties of data        |
| Label      | Expected category or answer          |
| Model      | System trained to recognize patterns |
| Training   | Teaching the model using data        |
| Testing    | Evaluating model performance         |
| Prediction | Model's output                       |
| Accuracy   | Percentage of correct predictions    |

## **2.4 Practical example: Detecting suspicious login activity**

Imagine the following dataset:

| Login time | Failed attempts | Location | Status     |
| ---------- | --------------- | -------- | ---------- |
| 9:00 AM    | 0               | India    | Normal     |
| 10:00 AM   | 1               | India    | Normal     |
| 2:00 AM    | 15              | Unknown  | Suspicious |
| 11:00 AM   | 0               | India    | Normal     |

The model learns patterns from these examples.

When it receives unusual login activity, it can flag it for investigation.

**Important:** Anomaly does not automatically mean an attack. Human verification is still important.

# **3. Large Language Models (LLMs)**

## **3.1 What is an LLM?**

A **Large Language Model (LLM)** is an AI model trained on large amounts of text data to understand and generate human-like language.

LLMs can:

- Answer questions.
- Explain programming code.
- Summarize security reports.
- Analyze log entries.
- Generate Python scripts.
- Help investigate security incidents.

Examples of LLMs include:

[La nueva función ChatGPT facilita la búsqueda de chats antiguos](https://images.openai.com/static-rsc-4/X4iKVB49AU6MSA8Yoo_wkpsX-E5tyYrYovSSprgyh48wLPSgeJ3SHnqB09ZlIAIGDiRc3Km7_xMm4c2Dai_u3_Rv7EliS4xH75751aPeMmObkH_psVO7pVjOQD0G4VahMqp6u9ykJ22_8E9EwiiPijcYEVLMKO_1j7EyqCj_G3g?purpose=inline)

**GPT**

OpenAI

[AI Services | Technology Services](https://images.openai.com/static-rsc-4/3hrfCn8XiIFJ5isTDs9cQKgEw4Nm6fgG8IgT4z8Sp_xIWrmGElCvtkwLVYvfdCBGpBlR1rPrb0RSpxRkNv0obb4SdAfNYXlqrFZ-X8-PmPS4JqPa5QpzWgw0CbIwKajBUWVRvqRRaxBDdghUVc7DaAsLm03fKrV24NlB5C2UzGY?purpose=inline)

**Gemini**

Google

[Claude vs ChatGPT 2025: Which AI is Better?](https://images.openai.com/static-rsc-4/-v_FjNPL7jG3u5oJB79d32qFCucLFGQg2LSrSVMzWUfvJvr2UB7ZotCbjDPm2wKl7r2xqmJh8Q_viOclL81XRw43cW6movr4IKRtnF7Mfa8OAq6XHyDpUk_RkXbAikpezjCfhWUcB5-bihxMYocd897p8gAXBd86xox9b5j4l_k?purpose=inline)

**Claude**

Anthropic

[AWS Marketplace: LLaMA 3.2 3b Boosted by openSUSE MultiCortex HPC](https://images.openai.com/static-rsc-4/4EkJ3krKrQiUzBSwrkTaZLH1LN4NLnBsoDuaDIRqzTEe3g99GV9i8rM095NMfkzLJ_MrtHZRAlcFRjP7z67rEIq_OSBf2ft4N2fJl2g49Jnu9JVPMHJnmeuxeBvPU-aqZ8As89sGk5CCDCEAA6P7SZC9427NdrpAh7X6yW7aZ6Q?purpose=inline)

**Llama**

Meta

## **3.2 How does an LLM work?**

LLMs use a deep learning architecture called the **Transformer**.

Basic workflow:

1. User enters a prompt.
2. The text is converted into tokens.
3. The model processes relationships between tokens using attention mechanisms.
4. The model predicts the next token.
5. It generates a response token by token.

[How Do Large Language Models Work? | Manthan Patel](https://images.openai.com/static-rsc-4/Nj440YJQvUjW7w7keL6nGer9cGQO53LrNdh6Q-XEpy4E1FOkhNKKNXs-h1ToFCB4qoGgDsCZ3nFChkfSXBdrPipS9w_xwXz8yHfeA74pVjybSCK8v6kkuIYprCsqd0aBfXwhuoAws8Xb9m717PaKVVtUpLVJWSGFthBj6nQBNJ8?purpose=inline)

[linkedin.com](https://www.linkedin.com/posts/leadgenmanthan_how-do-large-language-models-work-the-diagram-activity-7413787581881942016-BgX3?utm_source=chatgpt.com)

## **3.3 What is Prompt Engineering?**

Prompt engineering means writing clear instructions to get useful results from an AI model.

**Example:**

Weak prompt:

"Analyze this log."

Better prompt:

"Analyze the following authentication log. Identify failed login attempts, suspicious IP addresses, possible brute-force activity, and provide a short security report."

A better prompt gives the AI more context and a clearly defined task.

## **3.4 LLM applications in cybersecurity**

| Application         | Purpose                             |
| ------------------- | ----------------------------------- |
| Log analysis        | Explain suspicious log entries      |
| Threat intelligence | Summarize threat reports            |
| Code analysis       | Identify potential vulnerabilities  |
| Incident response   | Assist investigation                |
| Security reporting  | Generate incident reports           |
| Security automation | Help generate scripts and workflows |

## **3.5 LLM limitations**

LLMs are powerful, but they are not perfect.

- Hallucinations: May generate incorrect information.
- Outdated knowledge: May not know recent threats.
- Data privacy: Sensitive logs should not be shared with unapproved AI services.
- Prompt injection: Malicious instructions can manipulate AI-assisted systems.
- Incorrect code: Generated security scripts must be tested before use.

# **4. Generative AI Fundamentals**

## **4.1 What is Generative AI?**

**Generative AI** is a type of Artificial Intelligence that creates new content based on patterns learned during training.

It can generate:

- Text
- Images
- Audio
- Videos
- Computer code
- Reports and documents

[Testei dezenas de ferramentas de IA generativa para encontrar as 7 melhores para empresas em 2025 | eesel AI](https://images.openai.com/static-rsc-4/JTmp7cw8pAHb2UMZXY0YmTCkK3IvTlVBzBcixVFBAACsv59_pkYpfslGYKW8c_njJ-THItQWT5FWKuuNkb3lEHFweukjpvEXNBvOsXvXSmGxJm9MM2EITetQX3RZCw07ozMG1a8xtq3ll6e9aGgrS-3H6P-RPaLNG9HgcMlbmck?purpose=inline)

[eesel.ai](https://www.eesel.ai/pt/blog/generative-ai-tools?utm_source=chatgpt.com)

## **4.2 How does Generative AI work?**

A simplified process:

1. Collect training data.
2. Train a generative model.
3. Learn patterns and relationships.
4. Receive a user prompt.
5. Generate new content.

For example, a user asks:

"Create a Python script to analyze failed login attempts from a Linux authentication log."

A generative AI model can produce a Python script based on the instruction.

## **4.3 Generative AI vs Traditional AI**

| Traditional AI                 | Generative AI                   |
| ------------------------------ | ------------------------------- |
| Often classifies or predicts   | Creates new content             |
| Detects spam                   | Generates an email              |
| Identifies suspicious activity | Generates an incident report    |
| Classifies malware             | Helps generate analysis scripts |

## **4.4 Important Generative AI concepts**

- **Prompt:** Instructions given to the AI.
- **Token:** A unit of text processed by the model.
- **Context window:** Amount of information a model can process in a conversation or request.
- **Fine-tuning:** Further training a model for a particular task.
- **RAG (Retrieval-Augmented Generation):** Retrieves relevant external information and provides it to an LLM before generating an answer.
- **Multimodal AI:** AI that can process or generate multiple types of information, such as text, images, and audio.

### **What is RAG?**

RAG is especially useful for cybersecurity.

Example:

A SOC analyst wants to understand an alert using the organization's internal security documentation.

**Security Question**

Why was this login flagged?

**RAG Retrieval**

Search internal logs, policies and threat intelligence.

**LLM Analysis**

Use the retrieved information to formulate an explanation.

**Security Report**

Explain the alert and suggest investigation steps.

# **5. AI Applications in Cybersecurity**

This is the most important section for your Security Operations learning.

AI can support cybersecurity teams in identifying threats, analyzing suspicious activities, and responding to incidents.

[Training AI Without Data? Reverse-Approach Privacy Tech Draws Attention - Seoul Economic Daily](https://images.openai.com/static-rsc-4/QQ7XjFJxuKz1Q94Kp7KBJVoQjpXqEzGN8SXYH_IhNP6o4gx-MXgrm73Xtpu0FVjvVyBWk4zRPMEVdN1F-gcFJ8wt0PJA7R067qRLiZGbO6Zs016D_avEkZy0LaQ3pcnTHDsH0ciCzj1oUzOR2mKmqDxiXLjwU-Rav8y4Eiu2R4I?purpose=inline)

[en.sedaily.com](https://en.sedaily.com/property/2026/04/18/training-ai-without-data-reverse-approach-privacy-tech?utm_source=chatgpt.com)

## **5.1 Threat Detection**

AI analyzes network traffic, system activity, and security events to identify potentially malicious behavior.

Example:

- Unusual network connections.
- Suspicious login attempts.
- Unexpected privilege escalation.
- Unusual data transfers.

## **5.2 Malware Detection**

Machine learning models can analyze file characteristics and behavior to identify potentially malicious software.

Example:

- Suspicious file behavior.
- Unusual process execution.
- Unexpected changes to system files.

## **5.3 Phishing Detection**

AI can analyze emails and identify possible phishing attempts.

It examines:

- Email content.
- Sender information.
- Suspicious URLs.
- Attachments.
- Language patterns.

## **5.4 User and Entity Behavior Analytics (UEBA)**

UEBA analyzes the normal behavior of users, devices, and other entities to detect unusual activity.

Example:

An employee usually logs in from India during working hours.

Suddenly, the account logs in from an unfamiliar location at an unusual time and accesses sensitive files.

UEBA can flag this behavior for investigation.

## **5.5 Security Operations Center (SOC) Automation**

AI can assist SOC teams with:

- Alert classification.
- Alert prioritization.
- Log analysis.
- Incident summarization.
- Threat intelligence enrichment.
- Investigation recommendations.
- Report generation.

## **5.6 AI-powered vulnerability analysis**

AI can help security professionals:

- Review source code.
- Identify insecure coding patterns.
- Explain vulnerability reports.
- Suggest remediation.
- Prioritize findings.

AI suggestions should always be validated with security testing tools and human review.

## **5.7 AI in Incident Response**

AI can support the incident response lifecycle.

1. **Detection**

   Identify suspicious activity.
2. **Analysis**

   Examine logs and security alerts.
3. **Investigation**

   Identify affected systems and possible attack methods.
4. **Response**

   Recommend containment actions.
5. **Reporting**

   Generate incident summaries and reports.

# **6. Hands-on Practical Exercises**

Theory becomes useful when you get your hands dirty. Here are three beginner-friendly exercises.

## **Practical 1: Use AI to analyze security logs**

**Objective:** Understand how LLMs can help investigate suspicious authentication activity.

Sample log:

```
Dec 07 09:00:01 server sshd: Accepted password for admin from 192.168.1.10
Dec 07 09:05:21 server sshd: Failed password for admin from 203.0.113.50
Dec 07 09:05:25 server sshd: Failed password for admin from 203.0.113.50
Dec 07 09:05:29 server sshd: Failed password for admin from 203.0.113.50
Dec 07 09:06:10 server sshd: Accepted password for user from 192.168.1.20
```

**Task:** Give this log to an approved AI environment and use this prompt:

```
Act as a SOC analyst.

Analyze the following Linux SSH authentication logs.

1. Identify successful logins.
2. Identify failed login attempts.
3. Find suspicious IP addresses.
4. Check for possible brute-force activity.
5. Explain the security risk.
6. Recommend investigation steps.

Do not assume that suspicious activity
automatically confirms an attack.
```

Expected learning: Recognize failed login patterns and produce an investigation summary.

## **Practical 2: Python Machine Learning introduction**

**Objective:** Understand how a model classifies data.

Install the required library:

```
pip install scikit-learn
```

Example:

```
from sklearn.tree import DecisionTreeClassifier# Training data# [failed_login_attempts]X = [[0], [1], [2], [10], [15], [20]]# Labels# 0 = Normal, 1 = Suspiciousy = [0, 0, 0, 1, 1, 1]# Create modelmodel = DecisionTreeClassifier()# Train modelmodel.fit(X, y)# Test new dataprediction = model.predict([[12]])if prediction[0] == 1:    print("Suspicious login activity")else:    print("Normal login activity")
```

**Expected output:**

```
Suspicious login activity
```

This is a toy educational example, not a production detection system. Real models need representative datasets, more features, proper evaluation, and careful threshold selection.

## **Practical 3: LLM-assisted Python security script**

**Objective:** Learn how Generative AI can assist security automation.

Prompt:

```
Create a Python script that:

1. Reads a Linux authentication log.
2. Extracts failed SSH login attempts.
3. Counts attempts by source IP.
4. Identifies IP addresses with more than
   five failed attempts.
5. Generates a security summary.

Explain every line of the code.
```

Review the generated script, test it using sample logs, and verify its results before using it on real systems.

# **7. Important Tools to Explore**

These are useful tools and platforms for learning AI and cybersecurity.

[File:Google Colaboratory SVG Logo.svg - Wikimedia Commons](https://images.openai.com/static-rsc-4/Vva6xZfcPdjvmM5Y2whHAYqkrhLfkY1DBFPaZ6osRiXnciHTCr2RgsqjlRzyLSB2jnJMRMKSL-qrxSYunjYJ9ND4ZlhbVzT3pyhhvGmKe8Ga46rP7tRKVqSQOl8YYNBfIOVrTyOYEhNE8oSmOaf6QfcgmOs4LR6pf9TDMke4rhU?purpose=inline)

**Google Colab**

Run Python and machine learning experiments in a notebook.

[Open Google Colab](https://colab.research.google.com/?utm_source=chatgpt.com)

[Learn Logo PNG Vectors Free Download](https://images.openai.com/static-rsc-4/cm6QRPaJr-Z8y6AAaM41VhKXFS4PNFfe7VurLShSYRnHXYy8jAPB9KB3Q2-2u-obuVSu2phb_6NtBTzBBQwbnqN3FhWJ94xrDWBaCjrVdd3-qNlqAlVHPRpQhAQVBmr6NWrsqrAWvXgiX1pxmoygmbj1LHzq1B-7PNIfvPwfGPM?purpose=inline)

**Scikit-learn**

Python library for machine learning.

[Official documentation](https://scikit-learn.org/?utm_source=chatgpt.com)

[MTEB Leaderboard - a Hugging Face Space by mteb](https://images.openai.com/static-rsc-4/7gWk-ifaxMvDUAvXO0hC6zoU7a2YPJ7qh1IdZxg72H1qn06UmNIuLBVq1wSorq_I7VouyOXMNZAlvXzhrUyP0umH2qV9t3xesqTCnl5r6bTbhgMTQmZne3kEoYW5NAqd5_X2Sh1hs3W9B-13fZeHyCsI-HjErQ4ieEsx5ltz-pk?purpose=inline)

**Hugging Face**

Explore open-source AI models and datasets.

[Explore models](https://huggingface.co/?utm_source=chatgpt.com)

[Secure AI | Center for Threat-Informed Defense](https://images.openai.com/static-rsc-4/j-jdCQgmD06sHAJGA3l6QQVsC02DxQ7Z8Z7Jtk2VyrAC6q6fMrridPvx49Au00bvr0lGD4CzhFCT6p5yEYBAEoko1AVZVchx6t4ySUdTDJ1mhCzALKuFUa2G_o7pqUnv_rJo0tyFgXHPy2R0WTpUqV9wqBxG1DpNeNZA65oc1Eo?purpose=inline)

**MITRE ATLAS**

Learn about attacks against AI systems.

[Explore MITRE ATLAS](https://atlas.mitre.org/?utm_source=chatgpt.com)

[OWASP Foundation | GSoC Organizations](https://images.openai.com/static-rsc-4/KfMtg_yuZzNGijqvFPMUDaHnCHT2r-8f7DJYeLXR_6SahRu6UZbHtW2nmLkzcJrQlLqyJOH3KExImpybGzV0qlVCxUMPrNgVKJw8VRnonLatTCVbNavQHZSPK_Ckwr6n8jIsQBo2Lqvb6ch48LVCPAC4D1PF6_c3CY3g-d8jGoA?purpose=inline)

**OWASP**

Learn about security risks in LLM applications.

[OWASP GenAI Security Project](https://genai.owasp.org/?utm_source=chatgpt.com)

# **8. Knowledge Assessment**

Test yourself before moving to the next module.

**Module 1 quiz**

0 / 7 answered

**1. What is Artificial Intelligence?**

A programming language

Technology that performs tasks requiring human-like intelligence

A computer operating system

A database

**2. Which type of ML uses labeled data?**

Unsupervised learning

Reinforcement learning

Supervised learning

Deep learning only

**3. What is an LLM?**

Large Language Model

Linux Learning Machine

Local Login Manager

Large Logic Memory

**4. What does Generative AI primarily do?**

Only deletes data

Creates new content

Only blocks network traffic

Only stores passwords

**5. Which AI application can help identify unusual user behavior?**

UEBA

HTML

FTP

DNS

**6. What is RAG?**

A firewall protocol

A way to retrieve relevant information and provide it to an LLM

A password hashing algorithm

A type of malware

**7. Does a suspicious AI alert prove an attack occurred?**

Yes, always

No, it requires investigation

Only at night

Only on Linux

Submit answers

# **9. Quick Revision Notes**

| Topic              | Remember this                                |
| ------------------ | -------------------------------------------- |
| AI                 | Machines performing intelligent tasks        |
| ML                 | Learning patterns from data                  |
| Supervised ML      | Uses labeled data                            |
| Unsupervised ML    | Uses unlabeled data                          |
| Reinforcement ML   | Learns through rewards and penalties         |
| LLM                | Understands and generates language           |
| Generative AI      | Creates new content                          |
| Prompt Engineering | Writing effective AI instructions            |
| RAG                | Retrieves information to ground AI responses |
| UEBA               | Detects unusual user/entity behavior         |
| AI in SOC          | Helps detect, analyze and respond to threats |

## **10. Your learning roadmap for this module**

## **Module 1 completion checklist**

YOUR PROGRESS

**0/8**

Understand AI fundamentals

Learn supervised, unsupervised and reinforcement learning

Understand LLMs and Transformers

Understand Generative AI and RAG

Learn AI applications in cybersecurity

Complete the Python ML practical

Practice AI-based security log analysis

Complete the knowledge assessment

**My recommendation:** Don't just memorize AI definitions. Focus on connecting AI, Machine Learning, LLMs, and Generative AI to real SOC activities, particularly log analysis, anomaly detection, phishing detection, and incident response.

Your next module can build on this foundation by exploring **AI and Machine Learning techniques for real-world threat detection**, with Python-based practical exercises.
