# **5: Understand Security Data for AI Systems**

This module explains the data that AI systems use to understand cybersecurity events, detect threats, investigate incidents, and support SOC analysts.

AI systems are only as useful as the data they receive. If security data is incomplete, inaccurate, outdated, or poorly organized, AI may produce misleading results.

Think of security data as the fuel for an AI-powered SOC. The AI engine processes the information, but the quality of the result depends heavily on the quality of the fuel.

## **Learning objectives**

By the end of this module, you should understand:

1. Security logs
2. Threat intelligence feeds
3. Security alerts
4. Incident data
5. Security knowledge repositories

You will also learn how these data sources connect to Python, AI models, and SOC investigation workflows.

## **1. Security Logs**

### **1.1 What are security logs?**

Security logs are records of activities performed on computers, servers, networks, applications, and cloud environments.

They help security analysts understand:

- Who accessed a system?
- When did an activity happen?
- What action was performed?
- Which IP address was involved?
- Was the activity successful or unsuccessful?
- Did anything unusual happen?

**Example:**

When someone attempts to log in to a Linux server, the server can record the authentication event in its log files.

### **1.2 Types of security logs**

[How to List Unsuccessful SSH Logins on Linux](https://images.openai.com/static-rsc-4/5SY0StBUTaKSbN6ZSSkvoH-FeEWXsxGNroBYQ_YqfUu4gIazZDC5VfWJt7aWy8DM0tlmM6wLzR5TBl0bKM0ulnCLBRDu-9RjDUbZbo0AKJlXd3xL71HL-DiP_4zvYgd-sGbSPXxiPww3FlLr_DOlpYvzWXsRxg3uv6yBr7szd5Q?purpose=inline)

**1. Linux authentication logs**

Record successful and failed logins, SSH activity, and authentication events.

Common locations: `/var/log/auth.log` on many Debian-based systems and `/var/log/secure` on some Red Hat-based systems.

[How to Gain Insight into Failed Login Attempts on WIndows](https://images.openai.com/static-rsc-4/7-PMVdrAWJPx3CeDOtzDcnVKinfdNJIaLdQWMROGQ2uboMqS_t6tJYl-HEhqovllRr3oRulP52fbpEYpbaGMvrRi4AipMa4tHHwiWMSeTXAz0XpToTJZRBfDq6OVDRg2nZ0z0Zx7XpnRYG_LJo_GUXO3ldJ_aowbSlpk9MOAKow?purpose=inline)

**2. Windows Event Logs**

Record Windows system, application, and security events.

Tool: Windows Event Viewer.

Example event IDs: 4624 (successful logon), 4625 (failed logon).

[Traffic Monitor](https://images.openai.com/static-rsc-4/UHfzP6HdkXGWHrU54Xo3lapfhXjlzyC74zbo7JfY2PJvDAzGGMKMy3sgWLBzgBZzIxXYwUY61GFrVc6ziK0N8K_JRKZhRhd3dYgq08Q9eZEQ_lIbcPUz-zJVFuu24YfbIOGsdYf2p7quMbcolhF79ZFe8QuPdPxwF8gOPPHIOyI?purpose=inline)

**3. Firewall logs**

Record allowed or blocked network traffic, source IPs, destination IPs, ports, and protocols.

[Setting Up a Web Server on CentOS Using Apache HTTP | by Dorothy Glade | Medium](https://images.openai.com/static-rsc-4/Dm-ORxOV2tF3_WGGKVQ8m59V1n8rcgOE2160k2u2cqdkolDKibW6mHWaAfxW5xsXXgGeJWMvYkuXbsveYMxiokVGogVOry7VbvKPrw8HyZiof-pfb31gGyJQw82U722aEmD0h2q6cfi0cdFp9qREm00zRJCoCc7UDrFo2eWr5_4?purpose=inline)

**4. Web server logs**

Record HTTP requests, client addresses, requested paths, response status codes, and user agents.

[Analyze security logs from Amazon Security Lake with Datadog | Datadog](https://images.openai.com/static-rsc-4/bWLQvF3HVeRdMgM7MtclsEpxH1rW5DyGfRY80g_93uEwwqViE_LbsNpCKBnt6-tNfAOMNmLT5Mir98ECRKmYAggyO6_WJtbzMxsw9D4j621DhSJ1z8ppLdglq53LFvCpp87V13Nfm4JT5CLI4zB2DPnLghpVZ5Yb3I2PM4-RZZU?purpose=inline)

**5. Cloud audit logs**

Record activities involving cloud accounts, users, permissions, and resources.

Examples: AWS CloudTrail and Azure Activity Log.

### **1.3 Structure of a security log**

Consider this example:

```
2026-12-07 10:30:15
Event: Failed Login
Username: admin
Source IP: 192.168.1.50
Status: Failure
Service: SSH
```

A structured version could look like this:

```
{
  "timestamp": "2026-12-07T10:30:15",
  "event_type": "failed_login",
  "username": "admin",
  "source_ip": "192.168.1.50",
  "status": "failure",
  "service": "SSH"
}
```

**Understand the fields:**

| Field        | Meaning                 |
| ------------ | ----------------------- |
| `timestamp`  | When the event happened |
| `event_type` | Type of activity        |
| `username`   | Account involved        |
| `source_ip`  | Originating IP address  |
| `status`     | Success or failure      |
| `service`    | Service involved        |

Structured logs are easier for Python programs, SIEM platforms, and AI systems to process than inconsistent, unstructured text.

### **1.4 How AI uses security logs**

AI can help with:

- Detecting unusual login patterns.
- Identifying suspicious process activity.
- Summarizing thousands of log entries.
- Grouping related events.
- Identifying possible attack sequences.
- Explaining technical events in simple language.

**Example:** An AI-assisted system receives 500 authentication events and identifies a pattern of repeated failed logins followed by a successful login. It can flag this sequence for analyst investigation.

### **1.5 Practical: Read a JSON security log using Python**

Create a file named `security_log.json`.

```
{
  "timestamp": "2026-12-07T10:30:15",
  "event_type": "failed_login",
  "username": "admin",
  "source_ip": "192.168.1.50",
  "status": "failure"
}
```

Create `read_log.py`:

```
import jsonwith open("security_log.json", "r") as file:    log = json.load(file)print("Security Log Analysis")print("Timestamp:", log["timestamp"])print("Event:", log["event_type"])print("Username:", log["username"])print("Source IP:", log["source_ip"])print("Status:", log["status"])
```

Run in Windows PowerShell:

```
python read_log.py
```

You have now loaded structured security data using Python. This is one of the first steps in building an AI-assisted security analysis system.

## **2. Threat Intelligence Feeds**

### **2.1 What is threat intelligence?**

Threat intelligence is information about cyber threats that helps organizations understand, identify, and defend against malicious activity.

It can contain information about:

- Malicious IP addresses.
- Suspicious domains.
- Malware file hashes.
- Phishing URLs.
- Attacker techniques.
- Vulnerabilities.
- Known threat campaigns.

**Example:**

A firewall detects an outbound connection to an unfamiliar IP address.

The security analyst wants to know whether that IP has been associated with malicious activity.

Threat intelligence can provide additional context.

### **2.2 What is a threat intelligence feed?**

A threat intelligence feed is a regularly updated collection of threat-related information shared through a file, API, platform, or data-sharing mechanism.

[Threat Intelligence on the ReliaQuest GreyMatter Platform](https://images.openai.com/static-rsc-4/IknDBvetHCKMTIJaX5ze3GF64i03EYpGv0hFVc9EHhL7ghKgSn0Wat3bU4kPhgv8dLKLt-H6ozoSGd20igxXmIbxOYtXVozpQmf_48DxjfumWh6EA3WvMhCFwyNYLhCTf_9cRMEQrRIP6mAaWkVc03snIiclztCfseOA3xNh9H0?purpose=inline)

[reliaquest.com](https://reliaquest.com/resources/videos/the-reliaquest-greymatter-platform-provides-threat-intelligence/?utm_source=chatgpt.com)

A feed may provide:

| Data            | Example                                         |
| --------------- | ----------------------------------------------- |
| IP address      | `203.0.113.10`                                  |
| Domain          | `malicious-example.test`                        |
| File hash       | SHA-256 value                                   |
| URL             | Suspicious web address                          |
| Malware family  | Malware classification                          |
| Threat category | Phishing, malware, botnet                       |
| Confidence      | How strongly the source supports its assessment |

The IP and domain above are documentation examples, not verified malicious indicators.

### **2.3 Types of threat intelligence**

| Type        | Description                                | Example                        |
| ----------- | ------------------------------------------ | ------------------------------ |
| Strategic   | High-level threat trends                   | Threats affecting an industry  |
| Tactical    | Attacker tactics and techniques            | Credential theft methods       |
| Operational | Information about campaigns and operations | A particular phishing campaign |
| Technical   | Machine-readable indicators                | IPs, domains, hashes           |

### **2.4 Threat intelligence sources and tools**

[Virustotal logo - free Icon PNG, SVG](https://images.openai.com/static-rsc-4/fLuJx-h5jbIsR6MtYRu4nA3GfFvh2epD4EK91u7lkGpSgwmPkGQS__3Tyan_KsdqwpCJ1byZwMBA1Gl5vQjFTVGZF8dc5uE7dohlVUV9y_tqwvveXnJjBt2HvRxRBj1Z2_kcaR8rFxXnkELX1N7bdSdR8r4P-KcP688QPLHJem8?purpose=inline)

**VirusTotal**

Investigates file hashes, IP addresses, domains, and URLs.

[Official website](https://www.virustotal.com/?utm_source=chatgpt.com)

[Integrations | AbuseIPDB](https://images.openai.com/static-rsc-4/fOTOgyO1iI5r3sO8Ndl7qpEV-dNGtyArg-ON5yi6lG-20ptjDsBD3RkEZgFnA3pxVpB2NXq1UdshPYfKCwzZfH5cc5AVY5wNEJlJp2-3eq8yeQVsWu9CazIEwxZghWBmLBCYCNe1IaQGr8HjK-RDzky4ZMg8U2ICpmH3BK-ByN4?purpose=inline)

**AbuseIPDB**

Provides reports and reputation information about IP addresses.

[Official website](https://www.abuseipdb.com/?utm_source=chatgpt.com)

[AlienVault | KuppingerCole Analysts](https://images.openai.com/static-rsc-4/tJDfq2BKi4rZGQa6fLYstdNiESA96xvrMlcYT6_pSWV1qUUqOOe8jXXsF8vIPqUyA1V2UjnEUdMOdAzyIzEzgBeroKCPNa6xwzRBXoQXPz4XeE1xaHgXn8Ex21ZtjpIQaN7_3rU-4ZeCItDztls7uqTjQX4b2hHPmjLEifEhXl8?purpose=inline)

**AlienVault OTX**

Shares threat intelligence and community-created threat pulses.

[Official website](https://otx.alienvault.com/?utm_source=chatgpt.com)

[Vodafone Fiji - Cybersecurity Solutions](https://images.openai.com/static-rsc-4/E0lThk5--JuXfZXzzRtpdkiC9lQ4j-4rU6xlb71quSQ3GKqnMV5JgNG0X7LoeLxVu4PBICLl5h_N2AWqlGdFDNUnPfDPojKAby9IiUkRZk-j9RleHWCASNmvkzl-7AcotQUz4ePkfI6W008YD7tTJAGL8DjPGakY87GkQWeMMw4?purpose=inline)

**MISP**

Helps collect, organize, correlate, and share threat intelligence.

[Official website](https://www.misp-project.org/?utm_source=chatgpt.com)

### **2.5 How AI uses threat intelligence**

Imagine your SOC detects a suspicious domain.

An AI-assisted system can:

1. Receive the domain from a security alert.
2. Retrieve relevant intelligence from authorized sources.
3. Organize reputation and observation information.
4. Compare it with other indicators in the environment.
5. Summarize possible risks.
6. Recommend further investigation.

**Important:** A reputation score is not proof that an indicator is malicious. Consider source reliability, reporting date, context, and false-positive possibilities.

### **2.6 Practical: Understand a threat intelligence feed**

A simplified threat intelligence record may look like this:

```
{
  "indicator": "203.0.113.10",
  "type": "ip-address",
  "threat_type": "suspicious_activity",
  "source": "training_dataset",
  "confidence": 60,
  "first_seen": "2026-12-01",
  "last_seen": "2026-12-07"
}
```

Python can read and display the information:

```
import jsonwith open("threat_feed.json", "r") as file:    feed = json.load(file)print("Threat Intelligence Record")print("Indicator:", feed["indicator"])print("Type:", feed["type"])print("Threat:", feed["threat_type"])print("Source:", feed["source"])print("Confidence:", feed["confidence"])
```

Here, `confidence: 60` is just a sample dataset value. It is not a real threat score.

**AI prompt:**

```
Act as a threat intelligence analyst.

Analyze this threat intelligence record.

Explain:
1. What the indicator represents.
2. What the threat category means.
3. What the confidence value tells us.
4. What additional information is required.
5. How a SOC analyst should investigate it.

Do not treat the sample record as verified malicious activity.
```

## **3. Security Alerts**

### **3.1 What are security alerts?**

A security alert is a notification generated when a security tool detects activity that may require investigation.

Alerts can be generated by:

- SIEM systems.
- Intrusion Detection Systems (IDS).
- Endpoint Detection and Response (EDR).
- Firewalls.
- Antivirus software.
- Cloud security monitoring systems.
- Identity and access monitoring systems.

**Example:** An IDS detects repeated connection attempts to a server and generates an alert for the SOC team.

[Evaluating Security Alerts: A day In a Security Operations Centre | by Glorious Israel | Jan, 2026 | Medium](https://images.openai.com/static-rsc-4/kF8OCa3apqasuIiNxZgowXFlnLKxNIO_GZxFDz-PcK4Sy-7SGrkZyDqlhBUI-sc_gvVvWNpiW0lg1L84II-I_LmjerPheKZcFCKeb0otuRf2Nxwcxb7zCloSGC4S0TMH-rfE4SL64KvhWGn-4VTGz3xDYKvMl89gv1NrhUVQcCs?purpose=inline)

[medium.com](https://medium.com/%40gloriousisrael76/evaluating-security-alerts-a-day-in-a-security-operations-centre-925d100da877?utm_source=chatgpt.com)

### **3.2 Security alert structure**

Example:

```
{
  "alert_id": "ALT-1005",
  "timestamp": "2026-12-07T11:15:00",
  "alert_name": "Multiple Failed Logins",
  "severity": "medium",
  "source_ip": "192.168.1.50",
  "username": "admin",
  "failed_attempts": 25,
  "source": "SIEM"
}
```

| Field             | Purpose                         |
| ----------------- | ------------------------------- |
| `alert_id`        | Unique alert identifier         |
| `timestamp`       | Alert generation time           |
| `alert_name`      | Detected activity               |
| `severity`        | Initial severity classification |
| `source_ip`       | Related IP address              |
| `username`        | Related account                 |
| `failed_attempts` | Observed count                  |
| `source`          | Tool that generated the alert   |

### **3.3 Alert vs log vs IOC**

These three concepts are related, but they are not the same.

| Data  | Meaning                                            | Example                     |
| ----- | -------------------------------------------------- | --------------------------- |
| Log   | Record of an event                                 | A failed login was recorded |
| Alert | Notification about potentially suspicious activity | 25 failed logins detected   |
| IOC   | Indicator associated with possible compromise      | A suspicious IP address     |

A log may contribute to an alert. An alert may contain an IOC. The IOC can then be enriched with threat intelligence.

### **3.4 How AI uses security alerts**

AI can:

- Summarize alerts.
- Group similar alerts.
- Identify duplicate or related alerts.
- Suggest investigation priorities.
- Explain technical detection rules.
- Correlate alerts with logs and threat intelligence.
- Suggest next investigation steps.

For example, AI may connect several alerts involving the same account, endpoint, and source IP into one investigation.

This is called *alert correlation*.

### **3.5 Practical: Categorize alerts using Python**

Create `alerts.json`:

```
[
  {
    "alert_id": "ALT-001",
    "name": "Failed Login",
    "severity": "medium"
  },
  {
    "alert_id": "ALT-002",
    "name": "Ransomware Detection",
    "severity": "critical"
  },
  {
    "alert_id": "ALT-003",
    "name": "Suspicious Network Connection",
    "severity": "high"
  }
]
```

Create `alert_analysis.py`:

```
import jsonwith open("alerts.json", "r") as file:    alerts = json.load(file)for alert in alerts:    print("\nAlert ID:", alert["alert_id"])    print("Name:", alert["name"])    print("Severity:", alert["severity"])    if alert["severity"] == "critical":        print("Priority: Immediate review")    elif alert["severity"] == "high":        print("Priority: High priority investigation")    elif alert["severity"] == "medium":        print("Priority: Investigation required")    else:        print("Priority: Routine review")
```

This is rule-based categorization, not AI. It gives you a foundation for later adding an AI analysis component.

## **4. Incident Data**

### **4.1 What is a cybersecurity incident?**

A cybersecurity incident is an event, or series of events, that threatens or affects the confidentiality, integrity, or availability of systems, data, or services.

Examples:

- Unauthorized account access.
- Malware infection.
- Ransomware activity.
- Data exposure.
- Phishing-related account compromise.
- Unauthorized changes to cloud permissions.
- Denial-of-service activity.

Not every alert becomes a confirmed incident. An analyst must investigate and determine whether the evidence meets the organization's incident criteria.

### **4.2 What is incident data?**

Incident data is the information collected and maintained during an investigation.

It may include:

| Data type      | Example                                |
| -------------- | -------------------------------------- |
| Incident ID    | INC-2026-001                           |
| Detection time | 10:30 AM                               |
| Affected asset | Windows workstation                    |
| Affected user  | Employee account                       |
| Related alerts | Multiple failed login alerts           |
| Evidence       | Authentication and endpoint logs       |
| IOCs           | Related IP, domain or file hash        |
| Timeline       | Sequence of observed events            |
| Impact         | Confirmed business or technical impact |
| Response       | Actions actually performed             |
| Status         | Investigating, contained, resolved     |

### **4.3 Example incident dataset**

```
{
  "incident_id": "INC-2026-001",
  "incident_type": "account_compromise_suspected",
  "severity": "high",
  "affected_user": "employee01",
  "affected_asset": "workstation-01",
  "evidence": [
    "multiple_failed_logins",
    "unusual_successful_login"
  ],
  "status": "investigating",
  "confirmed_impact": "not_yet_determined"
}
```

Notice the difference between `account_compromise_suspected` and confirmed compromise. Good security data preserves uncertainty instead of turning a suspicion into a fact.

### **4.4 How AI uses incident data**

AI can help with:

1. Building incident timelines.
2. Summarizing investigation records.
3. Connecting related alerts and IOCs.
4. Identifying missing evidence.
5. Drafting incident reports.
6. Suggesting containment and recovery considerations.
7. Comparing current incidents with previously documented incidents.

**Example:**

An analyst has 20 alerts related to the same account. AI can summarize the events chronologically and highlight which evidence is still missing.

### **4.5 Practical: Extract information from incident data**

```
import jsonwith open("incident.json", "r") as file:    incident = json.load(file)print("Incident Summary")print("----------------")print("Incident ID:", incident["incident_id"])print("Type:", incident["incident_type"])print("Severity:", incident["severity"])print("Affected User:", incident["affected_user"])print("Affected Asset:", incident["affected_asset"])print("Status:", incident["status"])print("\nEvidence:")for item in incident["evidence"]:    print("-", item)
```

This gives a simple incident summary that can later be provided to an AI model, with appropriate privacy and access controls.

## **5. Security Knowledge Repositories**

### **5.1 What is a security knowledge repository?**

A security knowledge repository is an organized collection of cybersecurity information used by analysts, security tools, and AI systems.

It stores knowledge that can help answer questions, investigate incidents, and understand security procedures.

Examples of stored information:

- Security policies.
- Incident response procedures.
- Threat intelligence reports.
- Vulnerability documentation.
- Malware analysis reports.
- Security investigation guides.
- Previous incident reports.
- MITRE ATT&CK techniques.
- Internal security playbooks.

[IT Information Security Process Playbook: A Comprehensive Guide to ISO – ITSM Docs - ITSM Documents & Templates](https://images.openai.com/static-rsc-4/KCR24Lf3AfQ5uumy7YhwvdW7DoUjqFTgQ-dJVCFOf6r3fvLH8y579mFp6VX3EX0cOnsToNViBcqqoIqg1zr6zxcP_dZw9fSgktUwTmf_F09DJjrVjUoRo9P6auVFQIWKaWq1Qv4DPGffkXoaAlYtdznI2L8c9pKYDUVKKuUHV5A?purpose=inline)

[itsm-docs.com](https://www.itsm-docs.com/blogs/it-operations-playbook/it-information-security-process-playbook-a-comprehensive-guide-to-iso-27001-best-practice-mapping-in-it-operations?utm_source=chatgpt.com)

### **5.2 Examples of security knowledge repositories**

| Repository                  | Information                         |
| --------------------------- | ----------------------------------- |
| MITRE ATT&CK                | Attacker tactics and techniques     |
| OWASP                       | Application security guidance       |
| NIST publications           | Security standards and guidance     |
| CISA advisories             | Threat and vulnerability advisories |
| Internal SOC knowledge base | Organization-specific procedures    |
| Incident database           | Previous security investigations    |

Useful resources:

- [MITRE ATT&CK](https://attack.mitre.org/?utm_source=chatgpt.com)
- [OWASP](https://owasp.org/?utm_source=chatgpt.com)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework?utm_source=chatgpt.com)
- [CISA advisories](https://www.cisa.gov/news-events/cybersecurity-advisories?utm_source=chatgpt.com)

### **5.3 How AI uses security knowledge repositories**

AI can search and use relevant information from a repository to answer questions.

For example, an analyst asks:

> What should I investigate when I suspect a compromised employee account?

The AI system may retrieve:

- The organization's account-compromise response procedure.
- Relevant authentication investigation guidance.
- Previously documented incident examples.
- Relevant MITRE ATT&CK techniques.

It then creates an answer based on the retrieved information.

### **5.4 Understand RAG**

One important concept in AI-powered security systems is **RAG (Retrieval-Augmented Generation)**.

RAG combines information retrieval with AI text generation.

Instead of depending only on what a language model learned during training, a RAG system retrieves relevant information from a selected knowledge source and provides it to the model as context.

**RAG workflow for a SOC knowledge assistant**

**1. Analyst asks a question**

"How do I investigate a suspicious login?"

**2. Retrieval system searches knowledge**

Playbooks · Policies · Security documentation

**3. Relevant documents are retrieved**

**4. AI generates an answer using retrieved context**

**5. Analyst reviews the answer and references**

### **5.5 Important RAG terminology**

| Term            | Simple explanation                         |
| --------------- | ------------------------------------------ |
| Document        | A file containing knowledge                |
| Chunking        | Splitting documents into smaller sections  |
| Embedding       | Representing text as numerical vectors     |
| Vector database | Stores and searches vector representations |
| Retrieval       | Finding relevant document sections         |
| Context         | Information supplied to the AI             |
| Generation      | AI produces an answer                      |

### **5.6 Tools for building a security knowledge assistant**

| Tool       | Purpose                              |
| ---------- | ------------------------------------ |
| Ollama     | Run supported AI models locally      |
| ChromaDB   | Store and retrieve vector embeddings |
| FAISS      | Search similar vectors               |
| LangChain  | Build retrieval and LLM workflows    |
| LlamaIndex | Organize and retrieve knowledge      |

These tools have different deployment and resource requirements. You can begin with a small collection of text files and add a vector database later.

## **6. How All Five Security Data Sources Work Together**

This is one of the most important concepts in this module.

A real AI-assisted SOC does not depend on only one type of data. It combines multiple sources to understand a security event.

### **Example: Suspicious account activity**

Suppose an employee account has unusual login activity.

| Step | Data source          | Information                                |
| ---- | -------------------- | ------------------------------------------ |
| 1    | Security logs        | Repeated failed logins                     |
| 2    | Security alerts      | Multiple login failures detected           |
| 3    | Threat intelligence  | Information about the source IP            |
| 4    | Incident data        | Investigation details and affected account |
| 5    | Knowledge repository | Account compromise investigation procedure |

AI can combine these sources to prepare an investigation summary.

**Complete AI security data architecture**

**Security logs**

**Threat intelligence**

**Security alerts**

**Incident data**

**Security knowledge repositories**

**Data collection and normalization**

Python · APIs · JSON · CSV · SIEM connectors

**AI analysis and retrieval**

LLM · ML · RAG · Correlation

**SOC investigation results**

Threat analysis · Findings · Recommendations · Reports

**Human verification and authorized response**

## **7. Important Concepts: Security Data Quality**

Before connecting data to AI, you must understand data quality.

Poor-quality data can cause inaccurate threat detection and misleading AI responses.

### **7.1 Five important data quality requirements**

| Requirement  | Meaning                                   |
| ------------ | ----------------------------------------- |
| Accuracy     | Data should correctly represent events    |
| Completeness | Important fields should not be missing    |
| Consistency  | Data should follow a common format        |
| Timeliness   | Data should be sufficiently up to date    |
| Reliability  | Data should come from trustworthy sources |

### **7.2 Data normalization**

Different security tools may record the same event in different formats.

For example:

```
Tool A: source_ip = 192.168.1.50

Tool B: src_ip = 192.168.1.50

Tool C: sourceAddress = 192.168.1.50
```

A security system can normalize all of them into:

```
{
  "source_ip": "192.168.1.50"
}
```

This makes it easier to compare events and correlate information.

### **7.3 Data protection when using AI**

Security data can contain sensitive information such as:

- Employee usernames.
- Internal IP addresses.
- Authentication information.
- Cloud account details.
- Customer information.
- Incident evidence.

Follow these practices:

1. Remove passwords, tokens, API keys, and secrets.
2. Mask personal information when it is not required.
3. Use authorized AI systems.
4. Apply access controls to security datasets.
5. Avoid uploading confidential logs to public AI services.
6. Keep records of AI-assisted investigation activities.
7. Verify AI-generated conclusions against original evidence.

## **8. Hands-on Mini Project: Security Data Analyzer**

Practical project

Let's combine the five data sources into a small Python project.

### **8.1 Project objective**

Create a program that reads:

- Security logs.
- Threat intelligence records.
- Security alerts.
- Incident information.
- Security knowledge documents.

It will display a simple summary of the available security data.

### **8.2 Project folder structure**

```
AI-Security-Data-Analyzer/
│
├── data/
│   ├── security_logs.json
│   ├── threat_feed.json
│   ├── alerts.json
│   └── incidents.json
│
├── knowledge/
│   └── incident_response.txt
│
├── analyzer/
│   ├── log_reader.py
│   ├── threat_reader.py
│   ├── alert_reader.py
│   └── incident_reader.py
│
└── main.py
```

### **8.3 Create the project in Windows PowerShell**

```
mkdir AI-Security-Data-Analyzer
cd AI-Security-Data-Analyzer

mkdir data, knowledge, analyzer

New-Item data/security_logs.json -ItemType File
New-Item data/threat_feed.json -ItemType File
New-Item data/alerts.json -ItemType File
New-Item data/incidents.json -ItemType File

New-Item knowledge/incident_response.txt -ItemType File

New-Item analyzer/log_reader.py -ItemType File
New-Item analyzer/threat_reader.py -ItemType File
New-Item analyzer/alert_reader.py -ItemType File
New-Item analyzer/incident_reader.py -ItemType File

New-Item main.py -ItemType File
```

### **8.4 Create a sample security log dataset**

Put this inside `data/security_logs.json`:

```
[
  {
    "event": "failed_login",
    "username": "admin",
    "source_ip": "192.168.1.50"
  },
  {
    "event": "successful_login",
    "username": "employee01",
    "source_ip": "192.168.1.20"
  }
]
```

### **8.5 Read the security data**

Put this inside `main.py`:

```
import jsondef load_data(filename):    with open(filename, "r") as file:        return json.load(file)logs = load_data("data/security_logs.json")threats = load_data("data/threat_feed.json")alerts = load_data("data/alerts.json")incidents = load_data("data/incidents.json")print("AI SECURITY DATA ANALYZER")print("-------------------------")print("Security Logs:", len(logs))print("Threat Records:", len(threats))print("Security Alerts:", len(alerts))print("Incidents:", len(incidents))print("\nSecurity Log Details")for log in logs:    print(        log["event"],        log["username"],        log["source_ip"]    )
```

For the first test, add `[]` to each of the three other JSON files so they contain valid empty lists.

Run:

```
python main.py
```

Expected output:

```
AI SECURITY DATA ANALYZER
-------------------------
Security Logs: 2
Threat Records: 0
Security Alerts: 0
Incidents: 0

Security Log Details
failed_login admin 192.168.1.50
successful_login employee01 192.168.1.20
```

### **8.6 Future project improvements**

After the basic program works, develop it in stages:

| Stage | Improvement                                  |
| ----- | -------------------------------------------- |
| 1     | Read and validate JSON and CSV files         |
| 2     | Normalize different log formats              |
| 3     | Extract IPs, domains and hashes              |
| 4     | Connect authorized threat intelligence APIs  |
| 5     | Add alert correlation                        |
| 6     | Integrate a local AI model using Ollama      |
| 7     | Add a RAG-based security knowledge assistant |
| 8     | Generate structured incident reports         |

This can become a useful component in a larger SOC investigation toolset.

## **9. Knowledge Check**

Test what you have learned.

**Module 5 quiz**

0/6 answered

**1. What is the primary purpose of security logs?**

Record system and security activities

Store only passwords

Replace antivirus software

**2. What is a threat intelligence feed?**

A computer operating system

A collection of threat-related information

A programming language

**3. What is the difference between a log and an alert?**

They are always identical

A log records an event; an alert flags potentially suspicious activity

An alert is a type of password

**4. What does incident data contain?**

Only IP addresses

Investigation evidence, timeline, impact and response details

Only software installation files

**5. What does RAG stand for?**

Retrieval-Augmented Generation

Random Analysis Generator

Remote Access Gateway

**6. Why is data normalization important?**

It makes all data secret

It gives different data sources a consistent structure

It removes all security alerts

Submit answers

## **10. Module 5 Revision Sheet**

| No. | Topic                           | Key concept                                               |
| --- | ------------------------------- | --------------------------------------------------------- |
| 1   | Security logs                   | Records of system and network activities                  |
| 2   | Threat intelligence feeds       | Information about known and emerging threats              |
| 3   | Security alerts                 | Notifications about potentially suspicious events         |
| 4   | Incident data                   | Evidence and records of security investigations           |
| 5   | Security knowledge repositories | Organized cybersecurity knowledge used by analysts and AI |

**Your key takeaway:** AI does not magically understand an organization's security environment. It needs relevant, structured, trustworthy data and appropriate access to that data.

**Module 5 completion checklist**

- Understand different security log types.
- Understand threat intelligence feeds.
- Identify security alert fields.
- Understand incident data structures.
- Explain security knowledge repositories.
- Understand RAG and its purpose.
- Read security JSON data using Python.
- Understand data quality and protection.

**Next module: Module 6, Understand AI Models and Machine Learning for Cybersecurity.** This will connect your security data knowledge with how AI and ML models learn, classify suspicious activity, and support threat detection.
