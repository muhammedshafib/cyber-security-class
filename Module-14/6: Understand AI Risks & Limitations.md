# **6: Understand AI Risks & Limitations**

AI is becoming an important part of cybersecurity operations. It can analyze logs, investigate alerts, summarize threat intelligence, assist threat hunting, and generate incident reports.

However, AI is not always correct.

An AI system can produce incorrect information, misunderstand security events, overlook important evidence, or expose sensitive information if used improperly.

For a SOC analyst, understanding these risks is just as important as knowing how to use AI.

## **Learning objectives**

By the end of this module, you should understand:

1. AI hallucinations
2. False conclusions
3. Missing context
4. Data privacy concerns
5. Human validation requirements

## **1. AI Hallucinations**

### **1.1 What is an AI hallucination?**

An AI hallucination occurs when an AI system generates information that sounds believable but is incorrect, unsupported, or fabricated.

In simple words:

**AI gives an answer confidently, but the answer is not based on reliable evidence.**

AI models generate responses based on learned patterns and provided context. They do not automatically verify every statement against real-world facts.

### **1.2 Cybersecurity example**

Imagine a SOC analyst provides this information:

```
Alert: Suspicious Network Connection
Source IP: 192.168.1.50
Destination IP: 203.0.113.10
Port: 443
Protocol: TCP
```

The analyst asks AI to investigate the connection.

A bad AI response might say:

```
The destination IP is confirmed to be
a command-and-control server operated
by a ransomware group.

The organization is under active attack.
```

What is wrong?

The supplied information only confirms that a network connection was observed. It does not prove that the destination is malicious or associated with ransomware.

This is an example of an unsupported AI conclusion.

### **1.3 Why do hallucinations happen?**

Common reasons include:

- Insufficient information.
- Ambiguous prompts.
- Outdated model knowledge.
- Incorrect assumptions.
- Missing source documents.
- The model generating plausible information without verification.

### **1.4 How to prevent hallucinations**

1. Provide accurate and sufficient data.
2. Ask AI to identify missing information.
3. Request sources for factual claims.
4. Separate confirmed evidence from hypotheses.
5. Verify important claims using trusted security tools.
6. Never allow AI to invent IOCs, event details, or investigation results.

### **1.5 Practical AI prompt**

```
Act as a SOC analyst.

Analyze the following network event:

Source IP: 192.168.1.50
Destination IP: 203.0.113.10
Port: 443
Protocol: TCP

Rules:
1. Use only the supplied evidence.
2. Do not invent threat intelligence.
3. Do not declare the destination malicious
   without verified evidence.
4. Identify missing information.
5. Separate confirmed facts from hypotheses.
6. Recommend investigation steps.

If there is insufficient information,
clearly state that.
```

**Remember:** A confident answer is not necessarily a correct answer.

## **2. False Conclusions**

### **2.1 What are false conclusions?**

A false conclusion occurs when an AI system interprets available information incorrectly and produces an inaccurate result.

This can happen even when the input data is genuine.

Hallucinations and false conclusions are related, but not identical:

| Hallucination                       | False conclusion                                         |
| ----------------------------------- | -------------------------------------------------------- |
| AI invents unsupported information  | AI incorrectly interprets available information          |
| May contain fabricated details      | May use real evidence incorrectly                        |
| Example: inventing a malware family | Example: treating legitimate login activity as an attack |

### **2.2 Cybersecurity example: Failed login attempts**

Suppose a security system detects:

```
Username: employee01
Failed logins: 5
Time: 10:00 AM
Source IP: 192.168.1.20
```

AI concludes:

```
This is a confirmed brute-force attack.
```

But other explanations are possible:

- The employee entered the wrong password.
- A saved password is outdated.
- An application repeatedly attempted authentication.
- A legitimate user had a temporary authentication problem.
- An attacker attempted password guessing.

The evidence does not yet distinguish these explanations.

### **2.3 False positives and false negatives**

These are important concepts in cybersecurity detection.

**False positive**

Incorrect detection

A legitimate activity is classified as malicious.

Example: An employee's normal login is flagged as an attack.

**False negative**

Missed detection

Malicious activity is classified as normal or is not detected.

Example: An attacker successfully logs in, but the detection system raises no alert.

### **2.4 Detection result matrix**

| Actual situation   | System says malicious | System says normal |
| ------------------ | --------------------- | ------------------ |
| Malicious activity | True positive         | False negative     |
| Normal activity    | False positive        | True negative      |

Why does this matter?

- Too many false positives waste analyst time.
- False negatives allow real threats to go unnoticed.
- Both can reduce trust in security monitoring systems.

### **2.5 How to reduce false conclusions**

- Correlate multiple security events.
- Examine historical user behavior.
- Check the source and reliability of data.
- Consider legitimate explanations.
- Use appropriate detection thresholds.
- Require analyst verification for important decisions.

**SOC lesson:** One suspicious event is a reason to investigate, not automatically proof of an attack.

## **3. Missing Context**

### **3.1 What is missing context?**

Missing context means the AI system does not have enough relevant information to understand an event correctly.

Security investigations often require information from multiple systems.

For example, a login event alone may not reveal whether the activity is legitimate.

An analyst may need:

- User identity and role.
- Device information.
- Login history.
- Source IP reputation.
- Geographic and network context.
- Authentication method.
- Time of activity.
- Related alerts.
- Organization security policies.

### **3.2 Practical example**

Consider this event:

```
User: admin
Activity: Successful Login
Time: 02:30 AM
Source IP: 198.51.100.25
```

AI might describe this as suspicious.

But imagine the missing context reveals:

- The user is an authorized system administrator.
- The organization has scheduled maintenance at 02:30 AM.
- The IP belongs to an approved company VPN.
- The login used the expected multi-factor authentication process.

The activity may be legitimate.

The original event alone was insufficient to make a reliable judgment.

### **3.3 Context enrichment**

Context enrichment means adding relevant information to security data so the investigation becomes more meaningful.

| Original data      | Additional context                      |
| ------------------ | --------------------------------------- |
| Successful login   | Is this a normal login time?            |
| Source IP          | Is it an approved corporate VPN?        |
| Username           | Is the account privileged?              |
| Process execution  | Is the process expected on this device? |
| Network connection | Is the destination approved?            |
| File hash          | Is there verified threat intelligence?  |

### **3.4 How AI handles missing context**

A well-designed AI-assisted system should:

1. Identify the information it has received.
2. Identify missing fields.
3. Explain which missing information matters.
4. Avoid unsupported conclusions.
5. Suggest where an analyst can retrieve additional evidence.

### **3.5 Practical prompt**

```
Act as a SOC investigation assistant.

Analyze this event:

User: admin
Activity: Successful Login
Time: 02:30 AM
Source IP: 198.51.100.25

Tasks:
1. Explain what is confirmed.
2. Identify missing investigation context.
3. Explain why the event may be suspicious.
4. Provide possible legitimate explanations.
5. Recommend additional logs to collect.
6. Suggest next investigation steps.

Do not declare this event malicious
based only on the supplied information.
```

**Important concept:** More data does not automatically mean better analysis. The data must also be relevant, accurate, and trustworthy.

## **4. Data Privacy Concerns**

### **4.1 What is data privacy in AI security?**

Data privacy concerns arise when sensitive information is collected, processed, stored, or shared with AI systems without appropriate authorization or protection.

SOC analysts often work with sensitive organizational data.

Examples include:

- Employee usernames and personal information.
- Internal IP addresses and network diagrams.
- Authentication logs.
- API keys and access tokens.
- Cloud infrastructure details.
- Customer information.
- Incident investigation records.

Uploading this information to an unauthorized AI service could expose confidential organizational data.

[Financial automation: An introduction](https://images.openai.com/static-rsc-4/KgYVirJagCR4VNQiia3Jq65ddVbGraV_GRXH0zi71TrQZpb9a1yAdfxEEw0DEpyofYKriB7rh7u_nxOO-Dar1NvTs-riyiUCXkADwZKkh_SL8ZPwEvsVG3uDyjN1DVCA_SjsD4_W8J8b0yfjFTO2aBhvZmNOn-8FCa5BYX3i--Q?purpose=inline)

[fennech.com](https://www.fennech.com/post/financial-automation?utm_source=chatgpt.com)

### **4.2 Example: Accidental data exposure**

Imagine an analyst copies this information into a public AI service:

```
AWS Access Key: AKIA...
Secret Access Key: ...
Username: admin
Internal Server: 10.0.0.15
Customer Database: production
```

This is dangerous because credentials and internal infrastructure details may be exposed.

Even when an AI provider offers privacy protections, analysts must follow their organization's approved data-handling rules.

### **4.3 Types of sensitive security information**

| Data                    | Risk                                |
| ----------------------- | ----------------------------------- |
| Passwords               | Unauthorized account access         |
| API keys                | Unauthorized API operations         |
| Access tokens           | Session or resource access          |
| Customer data           | Privacy and compliance violations   |
| Internal IP addresses   | Infrastructure exposure             |
| Incident evidence       | Confidential investigation exposure |
| Security configurations | Increased attack surface            |

### **4.4 Data protection techniques**

**1. Data masking**

Replace sensitive values with placeholders.

Before:

```
Username: muhammad
Internal IP: 10.0.0.15
```

After:

```
Username: USER_001
Internal IP: INTERNAL_IP_001
```

**2. Data redaction**

Remove sensitive information completely when it is not needed.

Before:

```
Authorization: Bearer eyJhbGciOi...
```

After:

```
Authorization: [REDACTED]
```

**3. Data minimization**

Only provide the information required for the investigation.

**4. Access control**

Allow only authorized users and systems to access security data.

**5. Encryption**

Protect sensitive information while it is stored and transmitted.

**6. Local AI processing**

Consider running an approved local model, for example using Ollama, when organizational policy requires data to remain within controlled infrastructure.

Local processing reduces the need to send data to an external AI provider, but it does not eliminate privacy or security risks.

### **4.5 Practical: Mask sensitive data using Python**

```
import relog = """Username: adminEmail: admin@example.comAPI_Key: ABC123SECRETSource_IP: 192.168.1.50"""log = re.sub(    r"API_Key:\s*\S+",    "API_Key: [REDACTED]",    log)log = re.sub(    r"Email:\s*\S+",    "Email: [REDACTED]",    log)print(log)
```

Expected output:

```
Username: admin
Email: [REDACTED]
API_Key: [REDACTED]
Source_IP: 192.168.1.50
```

This is a simple demonstration, not a complete sensitive-data detection system. Real-world systems should use more comprehensive secret scanning, structured-field redaction, and validation.

### **4.6 Useful data protection resources**

- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/?utm_source=chatgpt.com)
- [NIST Privacy Framework](https://www.nist.gov/privacy-framework?utm_source=chatgpt.com)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework?utm_source=chatgpt.com)

## **5. Human Validation Requirements**

### **5.1 What is human validation?**

Human validation means a qualified person reviews AI-generated findings before accepting them or using them to make important decisions.

AI can assist with investigation, but a human analyst remains responsible for evaluating the evidence and deciding what action is appropriate.

### **5.2 Why is human validation important?**

AI may:

- Misinterpret a security event.
- Generate incorrect threat intelligence.
- Miss an important log entry.
- Recommend unnecessary account blocking.
- Misunderstand an organization's security policy.
- Produce an inaccurate incident report.

A human analyst can evaluate business context, verify evidence, and understand operational impact.

### **5.3 Example: AI recommends blocking an IP**

Suppose AI analyzes a firewall alert and recommends:

```
Recommendation:
Immediately block 203.0.113.10
at the organization firewall.
```

Before taking action, the analyst should check:

1. Is the IP actually associated with malicious activity?
2. Is it an approved business service?
3. Is there reliable threat intelligence?
4. Are there related events?
5. Could blocking it interrupt a legitimate service?
6. Is the analyst authorized to make this change?

Only after appropriate verification and approval should the action be taken.

### **5.4 Human-in-the-Loop workflow**

**1. Security event detected**

**2. AI analyzes available data**

**3. AI produces findings and recommendations**

**4. Human analyst validates findings**

Approved

Authorized response

Rejected

Reinvestigate or correct

Record the evidence, decision, approval and action taken.

### **5.5 Human validation checklist**

Before accepting an AI-generated security finding, ask:

- Is the finding supported by original evidence?
- Are the timestamps and IP addresses correct?
- Is the threat intelligence from a reliable source?
- Is important context missing?
- Are there alternative explanations?
- Does the recommendation follow security policy?
- Is the proposed action authorized?
- Has the final decision been documented?

### **5.6 Human vs AI responsibilities**

| AI assistant                    | Human analyst                     |
| ------------------------------- | --------------------------------- |
| Summarizes logs                 | Verifies original logs            |
| Identifies possible patterns    | Evaluates whether patterns matter |
| Suggests threat classifications | Validates classifications         |
| Drafts reports                  | Approves final reports            |
| Recommends response actions     | Authorizes appropriate actions    |
| Retrieves relevant knowledge    | Evaluates its applicability       |

## **6. Five Major AI Risks: Quick Revision**

| Risk                     | Meaning                               | Example                           |
| ------------------------ | ------------------------------------- | --------------------------------- |
| Hallucination            | Fabricated or unsupported information | Invented malware attribution      |
| False conclusion         | Incorrect interpretation              | Legitimate login marked as attack |
| Missing context          | Insufficient relevant information     | No user or VPN history            |
| Data privacy             | Sensitive data exposure               | Uploading API keys                |
| Lack of human validation | Unverified AI decisions               | Blocking an IP without checking   |

## **7. Integrated Practical: AI Security Output Validator**

Hands-on project

Now let's build a small Python tool that checks whether an AI-generated security analysis includes basic investigation safeguards.

### **7.1 Project objective**

Create a Python program that:

- Accepts a security finding.
- Checks whether evidence is available.
- Checks whether missing context is identified.
- Checks whether sensitive information needs redaction.
- Checks whether human verification is required.
- Produces a validation checklist.

### **7.2 Folder structure**

```
AI-Security-Output-Validator/
│
├── main.py
├── validator.py
├── security_data.json
└── README.md
```

Create it in Windows PowerShell:

```
mkdir AI-Security-Output-Validator
cd AI-Security-Output-Validator

New-Item main.py -ItemType File
New-Item validator.py -ItemType File
New-Item security_data.json -ItemType File
New-Item README.md -ItemType File
```

### **7.3 Sample security data**

Put this inside `security_data.json`:

```
{
  "event": "Multiple Failed Logins",
  "username": "admin",
  "failed_attempts": 25,
  "source_ip": "192.168.1.50",
  "evidence_available": true,
  "context_available": false,
  "sensitive_data_present": false,
  "human_validation_required": true
}
```

### **7.4 Create the validation engine**

Put this inside `validator.py`:

```
def validate_security_data(data):    print("AI SECURITY OUTPUT VALIDATOR")    print("----------------------------")    if data["evidence_available"]:        print("[PASS] Evidence is available")    else:        print("[WARNING] Evidence is missing")    if data["context_available"]:        print("[PASS] Context is available")    else:        print("[WARNING] Additional context required")    if data["sensitive_data_present"]:        print("[WARNING] Sensitive data detected")        print("Action: Redact before external processing")    else:        print("[PASS] No sensitive data flagged")    if data["human_validation_required"]:        print("[REQUIRED] Human analyst validation")    print("\nValidation completed.")
```

### **7.5 Main program**

Put this inside `main.py`:

```
import jsonfrom validator import validate_security_datawith open("security_data.json", "r") as file:    data = json.load(file)validate_security_data(data)
```

Run:

```
python main.py
```

Expected output:

```
AI SECURITY OUTPUT VALIDATOR
----------------------------
[PASS] Evidence is available
[WARNING] Additional context required
[PASS] No sensitive data flagged
[REQUIRED] Human analyst validation

Validation completed.
```

This is a basic rule-based validator, not an AI model or a complete security control. It demonstrates how validation rules can be built around AI-assisted workflows.

### **7.6 Future improvements**

You can expand the tool with:

1. Automatic password and API-key detection.
2. IP address and domain validation.
3. Log evidence comparison.
4. AI-generated finding verification.
5. Source citation checks.
6. Human approval records.
7. Integration with your IAM Misconfiguration Analyzer.

## **8. Knowledge Check**

Test your understanding of this module.

**Module 6 quiz**

0/6 answered

**1. What is an AI hallucination?**

A verified security alert

An unsupported or fabricated AI-generated claim

A type of firewall

**2. What is a false positive?**

Normal activity incorrectly flagged as malicious

Malicious activity missed by detection

A verified attack

**3. Why does missing context matter?**

It always improves accuracy

It can lead to incorrect interpretations

It deletes security logs

**4. What should an analyst do before sending logs to an external AI service?**

Include all credentials

Check authorization and remove unnecessary sensitive information

Disable all logging

**5. What is Human-in-the-Loop?**

AI makes every decision independently

A human reviews and validates AI outputs

A tool that collects IP addresses

**6. AI recommends blocking an IP. What should happen next?**

Block it immediately without review

Verify evidence and follow authorization procedures

Delete the alert

Submit answers

## **9. Module 6 Completion Checklist**

**Learning progress**

0/7

I can explain AI hallucinations.

I understand false positives and false negatives.

I can identify missing context in security investigations.

I understand data privacy risks when using AI.

I can explain Human-in-the-Loop validation.

I can build a basic Python validation tool.

I understand why AI recommendations require human approval.

## **10. Final takeaway**

The five rules every AI-assisted SOC analyst should remember:

1. **Never trust AI blindly.** Verify its claims.
2. **Never confuse suspicion with confirmation.** Investigate before concluding.
3. **Never ignore context.** Correlate information from multiple sources.
4. **Never expose sensitive data unnecessarily.** Protect logs, credentials and incident records.
5. **Never remove human responsibility.** Important security decisions need appropriate human validation.

**Next module: Module 7, Understand Machine Learning for Cybersecurity.** You will explore how machine learning models learn from security data, detect anomalies, classify threats, and identify suspicious behavior.
