# **3: Understand Prompt Engineering for SOC Analysts 🧠🔐**

**Topic:** Designing Effective AI Prompts for Security Operations

Prompt Engineering is an important skill for modern SOC analysts. Security analysts work with large amounts of logs, alerts, threat intelligence, and incident information. AI tools can help analyze this information, but the quality of the output depends heavily on the instructions given to the AI.

In this module, you will learn how to communicate with AI systems effectively to perform cybersecurity investigations.

## **Module learning objectives**

By the end of this module, you should be able to:

1. Understand prompt design fundamentals.
2. Create prompts for threat investigations.
3. Write prompts for security log analysis.
4. Use AI prompts during incident response.
5. Create threat hunting prompts.
6. Validate AI-generated security findings.

# **1. Prompt Design Fundamentals**

## **1.1 What is Prompt Engineering?**

**Prompt Engineering** is the process of designing and writing clear instructions (prompts) for an AI model to generate useful, accurate, and relevant responses.

In simple words:

A prompt is the instruction or question you give to an AI system.

The quality of the prompt affects the usefulness of the response.

**Example:**

Weak prompt:

```
Analyze this security log.
```

Better prompt:

```
Act as a SOC analyst.

Analyze the following Linux authentication logs.

Identify:
1. Failed login attempts.
2. Successful login attempts.
3. Suspicious IP addresses.
4. Possible brute-force activity.
5. Recommended investigation steps.

Present the findings in a structured report.
```

The second prompt gives the AI a role, task, clear instructions, and expected output.

## **1.2 Why is Prompt Engineering important in cybersecurity?**

SOC analysts use AI for different security activities.

| Activity             | Prompt Engineering purpose          |
| -------------------- | ----------------------------------- |
| Threat investigation | Understand suspicious activity      |
| Log analysis         | Identify unusual events             |
| Incident response    | Generate response recommendations   |
| Threat hunting       | Search for potential threats        |
| Malware analysis     | Understand suspicious file behavior |
| Phishing analysis    | Identify phishing indicators        |
| Report generation    | Prepare incident documentation      |

## **1.3 Five important components of a good prompt**

A good cybersecurity prompt generally includes five components.

**1. Role**

Define the AI's role.

Example: Act as an experienced SOC analyst.

**2. Context**

Explain the security situation.

Example: A SIEM generated an alert about repeated failed logins.

**3. Task**

Explain exactly what the AI must do.

Example: Investigate possible brute-force activity.

**4. Constraints**

Define limitations and rules.

Example: Do not assume an attack is confirmed without evidence.

**5. Output Format**

Define how the answer should be presented.

Example: Provide findings in a table with severity and recommendations.

## **1.4 The R-C-T-C-O prompt framework**

Use this simple framework when designing SOC prompts:

| Letter | Meaning     | Example                         |
| ------ | ----------- | ------------------------------- |
| R      | Role        | SOC analyst                     |
| C      | Context     | Suspicious login alert          |
| T      | Task        | Investigate the activity        |
| C      | Constraints | Do not invent evidence          |
| O      | Output      | Structured investigation report |

This is a learning framework, not a mandatory industry standard.

## **1.5 Important prompt engineering techniques**

**A. Zero-shot prompting**

Give the AI a task without providing examples.

```
Identify suspicious login activity
in the following authentication logs.
```

**B. Few-shot prompting**

Provide examples so the AI understands the expected classification.

```
Example 1:
Failed login from unknown IP
Repeated 15 times = Suspicious.

Example 2:
Normal login during working hours
from known device = Normal.

Now analyze the following login events
using these examples.
```

**C. Role-based prompting**

Assign a specific role to the AI.

```
Act as a Tier 1 SOC analyst.
Analyze the following security alert.
```

**D. Structured prompting**

Give a specific output format.

```
Return your findings using these sections:

1. Alert Summary
2. Evidence
3. Risk Assessment
4. Recommended Actions
5. Investigation Status
```

**E. Context-aware prompting**

Provide relevant information about the environment.

```
Context:
This is a Windows Active Directory environment.

Task:
Analyze the authentication events and
identify possible account compromise.
```

## **1.6 Important prompt engineering concepts**

| Concept            | Explanation                                                |
| ------------------ | ---------------------------------------------------------- |
| Token              | A unit of text processed by an AI model                    |
| Context window     | Information the model can process in one request           |
| Hallucination      | AI-generated information that is incorrect or unsupported  |
| Prompt injection   | Malicious instructions intended to manipulate an AI system |
| Temperature        | A model setting that influences output randomness          |
| System instruction | Higher-level instructions defining model behavior          |
| User prompt        | Instructions supplied by the user                          |

**SOC best practice:** Always instruct the AI to distinguish observed evidence, assumptions, and recommendations.

# **2. Threat Investigation Prompts**

## **2.1 What is Threat Investigation?**

Threat investigation is the process of examining suspicious security activities to determine whether they indicate a possible cyberattack.

SOC analysts investigate:

- Suspicious IP addresses.
- Unusual login activity.
- Malware alerts.
- Phishing attempts.
- Unauthorized access.
- Suspicious network connections.
- Privilege escalation.

AI can assist with organizing and interpreting this information.

[Controlware ist APT-Response-Dienstleister](https://images.openai.com/static-rsc-4/yHqMufKNMr7XAUTnljAcZ02KpY80t0_CqLclw_rGYeJ57d6shidz-eEJOzpJfGrk9SdiSh4rD4b8BI8CzdaeqkySIDIR4aDH0IQ16BhgMdhNrsXnzNF7V4gcI73SbipqkL6VJ4IpoCkgdELi4iNSlaAqFOIqcEZAOcBIoq3LCBo?purpose=inline)

[blog.controlware.de](https://blog.controlware.de/detail/controlware-ab-sofort-als-qualifizierter-apt-response-dienstleister-beim-bsi-gelistet-1?utm_source=chatgpt.com)

## **2.2 Threat investigation workflow**

**Security Alert**

Suspicious activity detected

**Collect Evidence**

Logs, IPs, timestamps and event details

**AI-Assisted Investigation**

Analyze the available evidence

**Risk Assessment**

Identify potential impact and uncertainty

**Analyst Decision**

Validate findings and determine next steps

## **2.3 Practical threat investigation prompts**

### **Prompt 1: Suspicious IP investigation**

```
Act as a SOC threat investigation analyst.

Investigate the following IP address using
the evidence provided and authorized
threat intelligence sources.

IP Address: [INSERT IP ADDRESS]

Tasks:
1. Explain what an IP address is.
2. Review its available reputation information.
3. Identify reported malicious activity.
4. Explain possible security risks.
5. Suggest investigation steps.

Important:
- Do not invent reputation information.
- Distinguish verified information from assumptions.
- State when information is unavailable.
- Do not automatically classify an IP as malicious.
```

### **Prompt 2: Brute-force attack investigation**

```
Act as a Tier 2 SOC analyst.

Investigate the following alert:

Alert: Multiple failed SSH login attempts.
Source IP: 192.0.2.50
Username: administrator
Failed Attempts: 25
Time Period: 5 minutes

Analyze:
1. Login failure patterns.
2. Possible brute-force indicators.
3. Whether any successful login followed.
4. Possible account compromise.
5. Recommended containment measures.
6. Additional evidence required.

Return a structured investigation report.
```

### **Prompt 3: Suspicious network activity**

```
Act as a network security analyst.

Analyze the following network activity.

Identify:
1. Unusual connections.
2. Unexpected destination ports.
3. Suspicious communication patterns.
4. Potential command-and-control indicators.
5. Possible data exfiltration indicators.
6. Recommended investigation steps.

Separate observed evidence from hypotheses.
```

# **3. Log Analysis Prompts**

## **3.1 What is Security Log Analysis?**

Security log analysis is the process of examining system, application, network, and security logs to identify suspicious activities, errors, and potential security incidents.

Logs provide valuable information about what happens inside an IT environment.

Examples of security logs:

| Log type                  | Information                              |
| ------------------------- | ---------------------------------------- |
| Linux authentication logs | Login attempts and authentication events |
| Windows Event Logs        | System and security events               |
| Firewall logs             | Network traffic and blocked connections  |
| Web server logs           | HTTP requests and access activity        |
| DNS logs                  | Domain lookup activity                   |
| VPN logs                  | Remote access activity                   |

[Investigating a Brute Force Attack | by Digital Defender | Medium](https://images.openai.com/static-rsc-4/j6tRC2IMXBGYwUm2eIO2NEV1UefzqHzJIIjp7RD4CNOMNLa5oy-1UpKBoq5OVJwZR9llZiRdtkP1CuyuVvcuZV-XA4RVM3h6XvIQEyxy-OBgIq0C9bnmQiCb3P0taqD5so6-ZCDPGx9HcxA8-CB9Vup4lPWZL-mxSJMtd7vllXU?purpose=inline)

[yourdigitaldefender.medium.com](https://yourdigitaldefender.medium.com/investigating-a-brute-force-attack-928c7f27b029?utm_source=chatgpt.com)

## **3.2 Why use AI for log analysis?**

Security environments generate thousands or millions of log events.

AI can help analysts:

- Summarize large log datasets.
- Identify repeated failed logins.
- Detect unusual activity.
- Group related events.
- Explain technical errors.
- Generate investigation reports.

However, AI-generated findings must be verified against the original logs.

## **3.3 Practical log analysis prompts**

### **Prompt 1: Linux authentication log analysis**

```
Act as a Linux security analyst.

Analyze the following authentication logs.

Tasks:
1. Identify successful login attempts.
2. Identify failed login attempts.
3. Extract source IP addresses.
4. Count failed attempts by IP.
5. Identify suspicious login patterns.
6. Check for possible brute-force activity.
7. Recommend security improvements.

Output:
- Summary
- Suspicious IP addresses
- Evidence
- Risk level
- Recommendations

Do not invent missing information.
```

### **Prompt 2: Windows Event Log analysis**

```
Act as a Windows security analyst.

Analyze the following Windows Security Events.

Focus on:
- Event ID 4624: Successful logon
- Event ID 4625: Failed logon
- Event ID 4672: Special privileges assigned
- Event ID 4688: Process creation

Identify:
1. Unusual authentication activity.
2. Suspicious account behavior.
3. Possible privilege-related concerns.
4. Unusual process execution.
5. Events that require further investigation.

Explain the evidence behind each finding.
```

### **Prompt 3: Firewall log analysis**

```
Act as a network security analyst.

Analyze these firewall logs.

Identify:
1. Blocked connections.
2. Allowed connections.
3. Repeated connection attempts.
4. Unusual destination ports.
5. Suspicious source IP addresses.
6. Potential scanning activity.

Provide a summary with:
- Observed events
- Suspicious indicators
- Potential risks
- Recommended investigation steps
```

### **Prompt 4: Web server log analysis**

```
Act as a web application security analyst.

Analyze the provided web server access logs.

Look for:
1. Unusual HTTP requests.
2. Repeated requests to sensitive paths.
3. Possible SQL injection indicators.
4. Possible directory traversal attempts.
5. Suspicious user-agent patterns.
6. Unusual HTTP response codes.

For each finding:
- Show the relevant log evidence.
- Explain why it is suspicious.
- Suggest validation steps.
- Recommend defensive measures.

Do not claim an attack is successful
based only on a suspicious request.
```

## **3.4 Example: Log analysis using AI**

Consider these sample logs:

```
Dec 07 09:00:01 sshd: Accepted password for admin from 192.168.1.10
Dec 07 09:05:21 sshd: Failed password for admin from 203.0.113.50
Dec 07 09:05:25 sshd: Failed password for admin from 203.0.113.50
Dec 07 09:05:29 sshd: Failed password for admin from 203.0.113.50
Dec 07 09:06:10 sshd: Accepted password for user from 192.168.1.20
```

Give these logs to an AI assistant using the following instruction:

```
Analyze these SSH authentication logs.

Create a table with:
1. Timestamp
2. Username
3. Source IP
4. Authentication result
5. Security observation

Identify repeated failed login attempts
and explain whether they require
further investigation.
```

**Expected learning:** The AI should recognize repeated failures from the same source IP and flag them for investigation.

# **4. Incident Response Prompts**

## **4.1 What is Incident Response?**

Incident Response is the structured process used by an organization to identify, investigate, contain, eliminate, and recover from cybersecurity incidents.

Examples:

- Ransomware infections.
- Phishing attacks.
- Account compromise.
- Malware infections.
- Data breaches.
- Unauthorized access.

[Guide to Incident Investigation Using Microsoft Defender XDR](https://images.openai.com/static-rsc-4/N9-OWT-k4VUNZLSYPdjohYgLBwz31bOehsrWb5OlyujDUsJDSSK65dq3ot-DjtxuSEHVn9nSNT1Dcn2F0HGNy6GXBT1S1tT5CeyZMogevPimCZ_pu-7XRCpQmIdy9j7xx1xD53mWKaPClwjY2UnxoGGziLhGVdznVv8vQr2H_ZU?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/guide-incident-investigation-using-microsoft-defender-magdy-ramzy-lphtf?utm_source=chatgpt.com)

## **4.2 Incident Response Lifecycle**

A commonly used framework is the NIST incident response lifecycle.

The updated NIST SP 800-61 Rev. 3 integrates incident response across broader cybersecurity risk management activities. The following four phases are the traditional incident-handling stages used for learning.

1. **Preparation**

   Prepare security policies, tools, teams and response procedures.
2. **Detection and Analysis**

   Identify suspicious activity and investigate evidence.
3. **Containment, Eradication and Recovery**

   Limit damage, remove threats and restore systems.
4. **Post-Incident Activity**

   Document lessons learned and improve security controls.

Reference: [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final?utm_source=chatgpt.com)

## **4.3 How AI helps during incident response**

| Incident response activity | AI assistance                          |
| -------------------------- | -------------------------------------- |
| Detection                  | Explain security alerts                |
| Analysis                   | Summarize investigation evidence       |
| Containment                | Recommend containment options          |
| Eradication                | Suggest remediation steps              |
| Recovery                   | Assist with recovery checklists        |
| Documentation              | Generate incident reports              |
| Lessons learned            | Summarize root causes and improvements |

AI recommendations are not authorization to execute changes in production.

## **4.4 Practical incident response prompts**

### **Prompt 1: Ransomware incident investigation**

```
Act as a senior incident response analyst.

Scenario:
An endpoint security system detected
possible ransomware activity.

Analyze the available evidence.

Tasks:
1. Explain the detection.
2. Identify affected systems.
3. Identify suspicious processes.
4. Look for possible file encryption activity.
5. Assess potential business impact.
6. Recommend immediate containment steps.
7. Suggest evidence preservation methods.
8. Prepare a recovery checklist.

Do not recommend deleting evidence.
Do not execute any system changes.
Separate confirmed facts from hypotheses.
```

### **Prompt 2: Compromised account investigation**

```
Act as an incident response analyst.

Scenario:
An employee account may have been compromised.

Investigate:
1. Unusual login activity.
2. Unknown devices.
3. Suspicious IP addresses.
4. Unusual privilege changes.
5. Unexpected file access.
6. Possible data exfiltration.

Recommend:
- Immediate investigation steps.
- Appropriate containment options.
- Account security improvements.
- Recovery actions.

Explain which findings require additional evidence.
```

### **Prompt 3: Incident report generation**

```
Act as a SOC incident documentation specialist.

Generate an incident response report.

Include:

1. Incident ID
2. Incident title
3. Detection date and time
4. Affected systems
5. Incident description
6. Initial indicators
7. Investigation timeline
8. Evidence collected
9. Impact assessment
10. Containment actions
11. Eradication actions
12. Recovery status
13. Lessons learned

Use only the information supplied.
Mark unavailable information as unknown.
```

## **4.5 Important incident response concept: Evidence vs Recommendation**

A SOC analyst must understand the difference between what actually happened and what AI recommends doing.

| Evidence                             | Recommendation                                   |
| ------------------------------------ | ------------------------------------------------ |
| 15 failed login attempts observed    | Investigate possible brute-force activity        |
| Unknown login location detected      | Verify user and device identity                  |
| Suspicious executable detected       | Isolate the endpoint if justified and authorized |
| Unexpected privilege change recorded | Review account permissions                       |

**Remember:** Evidence describes observations. Recommendations describe possible actions.

# **5. Threat Hunting Prompts**

## **5.1 What is Threat Hunting?**

Threat Hunting is the proactive process of searching through systems, networks, and security data to identify threats that may not have been detected by existing security tools.

Traditional security monitoring usually generates alerts when predefined detection conditions are met.

Threat hunting goes a step further: analysts actively investigate possible hidden threats.

[Gen Blogs | Engineering the Future of Agentic Threat Hunting](https://images.openai.com/static-rsc-4/24Jz_ZPSM-TXpmRofETwBkBEDl75dwYr5_fx5ptUMlIB9RIRtSkCeETwp1U4NVkjkqgmjgEAtN5t5oA4wzvL5k1UEd3wLSBZCL8mLJ5QjOXRtTP_G5Pv2kILQN5q7hbZK8HECvyDkX6l7KtPyRraXpkrXcOwbPhxiZuOms4YxSE?purpose=inline)

[gendigital.com](https://www.gendigital.com/blog/insights/research/engineering-the-future-of-agentic-threat-hunting?utm_source=chatgpt.com)

### **Example**

A SOC analyst suspects that an attacker may be using compromised credentials.

Instead of waiting for an alert, the analyst investigates:

- Unusual login times.
- Repeated authentication failures.
- Unexpected administrative access.
- Suspicious PowerShell execution.
- Unusual network connections.

AI can help formulate hypotheses, create queries, explain results, and suggest further investigation paths.

## **5.2 Threat Hunting Workflow**

**1. Define a Hypothesis**

Example: An account may be compromised.

**2. Collect Security Data**

Authentication, endpoint and network logs.

**3. Search for Indicators**

Look for unusual activity and patterns.

**4. Analyze Findings**

Correlate events and validate hypotheses.

**5. Document Results**

Record findings and improve detections.

## **5.3 Practical threat hunting prompts**

### **Prompt 1: Suspicious login threat hunting**

```
Act as a threat hunting analyst.

Hunting hypothesis:
An attacker may be using compromised
credentials to access an organization.

Analyze the available authentication logs.

Search for:
1. Unusual login times.
2. Repeated failed logins.
3. Successful login after repeated failures.
4. Unfamiliar source IP addresses.
5. Unusual administrative access.
6. Multiple accounts accessed from one source.

Provide:
- Hunting hypothesis
- Relevant evidence
- Investigation findings
- Possible attack techniques
- Recommended next searches

Do not treat anomalies as confirmed attacks.
```

### **Prompt 2: PowerShell threat hunting**

```
Act as a Windows threat hunting analyst.

Investigate suspicious PowerShell activity.

Look for:
1. Unusual PowerShell process execution.
2. Encoded command usage.
3. Suspicious parent-child processes.
4. Unexpected script execution.
5. Network connections initiated by PowerShell.

Explain:
- Why the activity may be suspicious.
- What additional evidence is needed.
- How to validate the findings.
- Recommended defensive actions.

Use the supplied logs only.
```

### **Prompt 3: Network threat hunting**

```
Act as a network threat hunting analyst.

Analyze the available network traffic logs.

Search for:
1. Unusual outbound connections.
2. Repeated connections to unknown hosts.
3. Unusual destination ports.
4. Unexpected DNS queries.
5. Potential command-and-control behavior.
6. Possible data transfer anomalies.

Provide a structured report containing
evidence, hypotheses, findings,
and recommended investigation queries.
```

### **Prompt 4: MITRE ATT&CK mapping**

```
Act as a cybersecurity threat analyst.

Analyze the supplied security events.

Identify any behaviors that may correspond
to MITRE ATT&CK tactics and techniques.

For each potential mapping, provide:
1. Observed behavior.
2. Supporting evidence.
3. Possible ATT&CK tactic.
4. Possible ATT&CK technique ID.
5. Confidence and limitations.

Do not assign ATT&CK techniques
without supporting behavioral evidence.
```

Reference: [MITRE ATT&CK Framework](https://attack.mitre.org/?utm_source=chatgpt.com)

# **6. Practical Exercises: Build Your SOC Prompt Library**

Now combine all five topics into practical exercises.

## **Exercise 1: Create five SOC prompts**

Create one prompt for each activity:

**Practical task checklist**

Threat investigation prompt

Linux log analysis prompt

Windows Event Log analysis prompt

Incident response prompt

Threat hunting prompt

0 of 5 completed

## **Exercise 2: Improve a weak prompt**

Weak prompt:

```
Check these logs and find hackers.
```

Your task is to improve it using the R-C-T-C-O framework.

Think about:

- What role should the AI take?
- What is the investigation context?
- What exactly should it analyze?
- What limitations should it follow?
- What output do you expect?

## **Exercise 3: Create an AI-assisted SOC investigation**

Use this sample scenario:

```
Incident: Suspicious SSH Activity

Username: admin
Source IP: 192.0.2.50
Failed attempts: 20
Time: 02:30 AM
Server: Linux-Web-01
```

Ask the AI to:

1. Analyze the suspicious activity.
2. Identify possible attack patterns.
3. Recommend additional log sources.
4. Suggest containment options.
5. Generate an incident report.

Compare the AI findings with the original evidence.

## **Exercise 4: Python + Prompt Engineering**

Create a small Python program that collects security events and prepares them for AI analysis.

Suggested workflow:

**Linux Authentication Logs**

**Python Log Parser**

Extract IP addresses and failed attempts

**Prompt Generator**

Prepare a structured investigation prompt

**AI-Assisted Analysis**

Explain the findings and suggest next steps

This exercise will connect your Python programming, security automation, and AI learning.

# **7. Important Tools for SOC Prompt Engineering**

These tools can help you practice prompt engineering and security investigations.

[File:ChatGPT-Logo.svg - Wikimedia Commons](https://images.openai.com/static-rsc-4/iIwQvt6lHcQFgj7BguLsxseHBBrUFkMcXG5YNkmFFW4lfJVJx4j903Vj6U7eh4G1RxYAM5rcotiwXgmy1bpDjVeUGauxGKEaWacWqJ6UawIltioycNX9Ru1jiDHQJ6b718nA6kh8GV93DvtXMfEhj4O5IYd7IWQ4fxKOZEoQ6CY?purpose=inline)

**ChatGPT**

Practice writing prompts, log analysis, report generation and Python code explanations.

[Open ChatGPT](https://chatgpt.com/?utm_source=chatgpt.com)

[library](https://images.openai.com/static-rsc-4/iC1pWAxAtGlF4Ppu29pYJyVUYAbL82h0-gEOW2HQi0zMl9OmzSvHrPi1eTJDH-AVbmsne3GGNBazLlCcbxkWQRLQOFsa4cFgyFS1jyYu5fe69eCBdVZE0k1UFHCLXSwVpZTS1U9emNxTbqerTeI9EEnS2WHR7fvgsEfo6fwCP3o?purpose=inline)

**Ollama**

Experiment with locally running LLMs for AI-assisted security analysis.

[Official website](https://ollama.com/?utm_source=chatgpt.com)

[Wazuh](https://images.openai.com/static-rsc-4/SPMmQgl15mzbXgyf0_vGKYxc3QPoiq-XlSw5YAZl7RDAnzSxIuc9he2O04Cu4-eXYl1dcUvrYOMiiB4S08agm5tnzbVCNVqyC9P2w5EFsd2IdBosBtPAS6NZ8xy-HFeoLpmuGNtZTJ8ton-g7YFKcy5o437bB8yGlqeEAk44kTI?purpose=inline)

**Wazuh**

Collect and analyze security events for practical SOC exercises.

[Official website](https://wazuh.com/?utm_source=chatgpt.com)

[Understanding the MITRE ATT&CK Framework for Cybersecurity](https://images.openai.com/static-rsc-4/52xX5xvA7s7wdzZ5yCSk6ky-YmwBe7KCdp9GQ_PLN9IeA-b3_62LqQu1mtcO_GmRtNOriMoe2liuO4sXG582WiovRpD67bJyerinODstwyT0k0S-Zif0_nisG7IYto-zp18iIn-P0GQMa7CSGhwlkFYR1SsC3-MKbnjGcDCqpN4?purpose=inline)

**MITRE ATT&CK**

Research attack techniques and improve threat hunting prompts.

[Official website](https://attack.mitre.org/?utm_source=chatgpt.com)

# **8. Professional SOC Prompt Template**

Here is a reusable template you can use for different cybersecurity investigations.

# SOC Analyst AI Investigation Prompt

**Role:**\
Act as an experienced Security Operations Center (SOC) analyst.

**Context:**\
I am investigating a cybersecurity event in an organization's IT environment.

**Security Data:**\
[Insert security logs, alerts, network events or incident details]

**Investigation Tasks:**

1. Analyze the provided security information.
2. Identify suspicious indicators.
3. Explain possible attack techniques.
4. Assess potential security risks.
5. Identify missing evidence.
6. Recommend additional investigation steps.
7. Suggest appropriate defensive actions.

**Constraints:**

- Use only the supplied evidence and clearly identified external sources.
- Never invent logs, IP reputation, timestamps or findings.
- Separate confirmed observations from assumptions.
- Explain uncertainty and confidence.
- Do not execute security actions.
- Protect sensitive information.

**Expected Output:**

1. Executive Summary
2. Security Findings
3. Evidence Analysis
4. Potential Threats
5. Risk Assessment
6. Recommended Actions
7. Additional Investigation Required
8. Final Investigation Status

**Final Instruction:**\
Provide an accurate, structured and technically understandable SOC investigation report. Human analysts must validate the findings before taking action.

This template can be adapted for threat investigation, log analysis, incident response, and threat hunting.

# **9. Knowledge Assessment**

Test what you have learned in Module 3.

**Module 3 quiz**

6/8 answered

**1. What is Prompt Engineering?**

Writing instructions for AI models

Installing an antivirus

Configuring a firewall

Creating network cables

**2. Which is an important component of a good prompt?**

Role, context, task, constraints and output

Only a username

Only an IP address

Only a password

**3. What is zero-shot prompting?**

Providing many examples

Giving a task without examples

Training an antivirus

Deleting a dataset

**4. Which log is commonly used for Linux authentication analysis?**

auth.log

style.css

index.html

image.png

**5. What is the main purpose of incident response?**

Increase internet speed

Handle and recover from security incidents

Create websites

Manage graphic design

**6. What is Threat Hunting?**

Waiting for alerts only

Proactively searching for hidden threats

Updating a website

Deleting firewall rules

**7. What should an AI-generated security finding include?**

Only guesses

Evidence and clearly stated limitations

Invented IP reputation

Unverified conclusions

**8. What does MITRE ATT&CK provide?**

A database of programming languages

A knowledge base of adversary tactics and techniques

A cloud storage service

A password manager

Submit answers

# **10. Quick Revision Notes**

| Topic                | Important concept                   |
| -------------------- | ----------------------------------- |
| Prompt Engineering   | Designing effective AI instructions |
| Zero-shot            | No examples provided                |
| Few-shot             | Examples provided                   |
| Role-based prompting | Assigning AI a specific role        |
| Threat Investigation | Investigating suspicious activity   |
| Log Analysis         | Examining security events           |
| Incident Response    | Handling security incidents         |
| Threat Hunting       | Proactively searching for threats   |
| MITRE ATT&CK         | Adversary tactics and techniques    |
| Human Validation     | Verifying AI-generated findings     |

## **11. Module Completion Checklist**

**Your learning progress**

## **0/10**

Understand prompt design fundamentals

Learn the R-C-T-C-O framework

Practice zero-shot and few-shot prompting

Create threat investigation prompts

Practice Linux and Windows log analysis prompts

Create incident response prompts

Create threat hunting prompts

Practice MITRE ATT&CK mapping

Build a reusable SOC prompt library

Complete practical exercises and assessment

## **What you should be able to do after Module 3**

You should now be able to write prompts that help an AI assistant:

- Investigate suspicious IP addresses.
- Analyze Linux and Windows security logs.
- Identify possible brute-force attacks.
- Investigate phishing emails.
- Assist with incident response.
- Support proactive threat hunting.
- Generate structured SOC investigation reports.

**My recommendation:** Don't just collect prompts. Practice modifying them using different security scenarios. Learn to check whether the AI's findings are actually supported by the logs.

**Next: Module 4, AI-Powered Security Log Analysis and Threat Detection.** We will connect Python, security logs, AI models, and SOC investigation workflows through practical exercises.
