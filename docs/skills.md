[← Back to my profile](https://github.com/abdul4rehman215) · [Capstones and architecture →](./capstones-and-architecture.md)

# Skills and tools

My profile gives the short version. Here you can see how far I have taken each skill, and open the project behind it.

Everything here comes from my own lab, my projects or course labs. One case is a real attack, on my own server.

## 📊 Skill matrix

### 🟢 Built and tested

I set it up or ran it from start to finish, and checked the result.

| Skill | What I did | See it |
|---|---|---|
| **🛡️ SOC operations and triage** | Took a real attack from the first alert to a closed case | [Real SSH attack](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/03-real-ssh-bruteforce-incident-response), [AI SOC platform](https://github.com/abdul4rehman215/ai-soc-automation-platform) |
| **📊 SIEM and detection engineering** | Write and tune Wazuh rules and decoders, and test them before they go live | [Detection-as-code](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/27-genai-detection-as-code-v2-mcp-rag-agentic-wazuh-n8n-thehive), [credential access hunting](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/18-auditd-wazuh-credential-access-hunting) |
| **🧾 Incident response and case handling** | Case, evidence, containment, closure and report in TheHive | [Malware case](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/19-capstone-soc-soar-malware-incident-response) |
| **🧠 Threat intelligence** | Look up indicators in Cortex and VirusTotal, map ATT&CK, share the checked ones in MISP | [VirusTotal integration](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/09-wazuh-virustotal-integration), [malware case](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/19-capstone-soc-soar-malware-incident-response) |
| **🌐 Network and web security** | Suricata, Snort and Zeek feeding Wazuh, and a web firewall that blocks SQL injection and XSS | [Suricata](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/08-suricata-network-threat-detection), [Zeek](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/17-zeek-network-monitoring-wazuh), [web firewall](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/11-nginx-wazuh-modsecurity-waf) |
| **🔎 DNS security** | Hunt for tunneling, DGA and Fast Flux in Splunk, with a team of four | [DNSentinel](https://github.com/DNSentinel-Lab), [DNS sinkhole](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/14-automated-dns-sinkholing-wazuh) |
| **🧬 AI security** | Detect prompt injection, risky tool calls and poisoned AI memory | [Version 1](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/26-genai-detection-as-code-cicd-wazuh-n8n-thehive), [version 2](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/27-genai-detection-as-code-v2-mcp-rag-agentic-wazuh-n8n-thehive) |
| **🤖 AI agents and MCP** | Agents that ask a person before a risky step | [AI agents](https://github.com/abdul4rehman215/Kaggle-AI-Agents-Vibe-Coding-Portfolio), [MCP server](https://github.com/abdul4rehman215/Hugging-Face-AI-Learning-Portfolio/tree/main/courses/mcp-course/unit3-mcp-for-production-automation) |
| **⚙️ Workflow automation** | n8n on a protected AWS server, with alerts, cases and reports running through it | [Secure n8n](https://github.com/abdul4rehman215/secure-self-hosted-n8n-on-aws), [AI triage](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/20-ai-driven-soc-alert-triage-automation) |

### 🔵 Used in projects

Part of my own projects, with a write-up you can read.

| Skill | What I did | See it |
|---|---|---|
| **☁️ AWS security** | Watch CloudTrail, deal with a leaked key, and set up a private network in Terraform | [CloudTrail](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/06-aws-cloudtrail-ec2-monitoring-wazuh), [identity automation](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/24-aws-iam-identity-security-automation-capstone), [secure network](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/25-aws-secure-infrastructure-mvp) |
| **🐧 Linux** | Run and harden my own Ubuntu servers, plus 260 Linux and Red Hat labs | [n8n server](https://github.com/abdul4rehman215/secure-self-hosted-n8n-on-aws), [labs](https://github.com/abdul4rehman215/security-labs-index#-linux-and-red-hat-administration) |
| **🐍 Python** | APIs, checks and data tools, plus 78 labs | [BazaarSync](https://github.com/abdul4rehman215/Bazaarsync-Whatsapp-Workflow), [labs](https://github.com/abdul4rehman215/security-labs-index#-python-and-data) |

### ⚪ Practised in labs

Guided course labs, done step by step.

| Skill | What I did | See it |
|---|---|---|
| **🧪 Vulnerability assessment and hardening** | 60 assessment labs and 30 on CIS controls | [Labs](https://github.com/abdul4rehman215/security-labs-index#-vulnerability-product-and-governance) |
| **🐳 Containers and Ansible** | 40 container labs and 40 Ansible labs. Docker is also in my projects | [Labs](https://github.com/abdul4rehman215/security-labs-index#-containers-automation-and-integration) |
| **📈 Data science and machine learning** | 57 labs, from pandas to forecasting | [Labs](https://github.com/abdul4rehman215/Data-Science-With-Python) |

**Networking:** TCP/IP, the OSI model, subnetting, VLANs, DNS, DHCP, TLS, VPNs, firewalls and packet analysis.

## 🛠️ Toolbox

Open a group to see what I used each tool for, and where.

### 📊 SIEM and detection

![Wazuh](https://img.shields.io/badge/Wazuh-326CE5?style=for-the-badge&logo=wazuh&logoColor=white) ![Splunk](https://img.shields.io/badge/Splunk-000000?style=for-the-badge&logo=splunk&logoColor=white) ![Elastic Stack](https://img.shields.io/badge/Elastic%20Stack-005571?style=for-the-badge&logo=elastic&logoColor=white) ![OpenSearch](https://img.shields.io/badge/OpenSearch-005EB8?style=for-the-badge&logo=opensearch&logoColor=white) ![Sysmon](https://img.shields.io/badge/Sysmon-0F766E?style=for-the-badge) ![auditd](https://img.shields.io/badge/auditd-4B5563?style=for-the-badge) ![Osquery](https://img.shields.io/badge/Osquery-0B5FFF?style=for-the-badge) ![Sigma](https://img.shields.io/badge/Sigma-111827?style=for-the-badge)

<details>
<summary><b>What I used them for</b></summary>
<br>

| Tool | Used for | Where |
|---|---|---|
| **Wazuh** | Rules, decoders, file monitoring, dashboards, and sending alerts to other tools | [Windows](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/05-wazuh-sysmon-windows), [Linux](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/07-sysmon-linux-endpoint-detection), [AWS](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/06-aws-cloudtrail-ec2-monitoring-wazuh) |
| **Splunk** | Searches and detections for four DNS attack scenarios | [DNSentinel](https://github.com/DNSentinel-Lab) |
| **Elastic Stack** | Log collection, parsing, correlation and dashboards | [40 SIEM labs](https://github.com/abdul4rehman215/Security-Information-Event-Management-SIEM) |
| **Sysmon** | Windows and Linux endpoint events | [Windows](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/05-wazuh-sysmon-windows), [Linux](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/07-sysmon-linux-endpoint-detection) |
| **auditd** | Catching access to password files | [Credential access hunting](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/18-auditd-wazuh-credential-access-hunting) |
| **Osquery** | Asking a computer what is running on it | [Endpoint visibility](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/15-osquery-endpoint-visibility-wazuh) |
| **Sigma** | Detection rules checked in a pull request | [Detection-as-code](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/26-genai-detection-as-code-cicd-wazuh-n8n-thehive) |

</details>

### 🧾 Cases and threat intelligence

![TheHive](https://img.shields.io/badge/TheHive-F5B041?style=for-the-badge&logo=thehive&logoColor=black) ![Cortex](https://img.shields.io/badge/Cortex-7B61FF?style=for-the-badge) ![MISP](https://img.shields.io/badge/MISP-2C3E50?style=for-the-badge) ![VirusTotal](https://img.shields.io/badge/VirusTotal-394EFF?style=for-the-badge&logo=virustotal&logoColor=white) ![AlienVault OTX](https://img.shields.io/badge/AlienVault%20OTX-0F766E?style=for-the-badge) ![MITRE ATT&CK](https://img.shields.io/badge/MITRE%20ATT%26CK-111827?style=for-the-badge) ![OWASP LLM Top 10](https://img.shields.io/badge/OWASP%20LLM%20Top%2010-000000?style=for-the-badge&logo=owasp&logoColor=white)

<details>
<summary><b>What I used them for</b></summary>
<br>

| Tool | Used for | Where |
|---|---|---|
| **TheHive** | Alerts, cases, tasks, timelines and closure | [Malware case](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/19-capstone-soc-soar-malware-incident-response) |
| **Cortex** | Looking up addresses, domains and file hashes from inside a case | [Malware case](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/19-capstone-soc-soar-malware-incident-response) |
| **MISP** | Sharing checked indicators, so the next case is faster | [Real SSH attack](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/03-real-ssh-bruteforce-incident-response) |
| **VirusTotal** | Checking new files automatically | [Wazuh integration](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/09-wazuh-virustotal-integration) |
| **OWASP LLM Top 10** | Naming the risk behind an AI alert | [Detection-as-code](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/26-genai-detection-as-code-cicd-wazuh-n8n-thehive) |

</details>

### 🌐 Network and web

![Suricata](https://img.shields.io/badge/Suricata-EF3B2D?style=for-the-badge) ![Snort](https://img.shields.io/badge/Snort-CC0000?style=for-the-badge) ![Zeek](https://img.shields.io/badge/Zeek-1F4E79?style=for-the-badge) ![ModSecurity](https://img.shields.io/badge/ModSecurity-2E7D32?style=for-the-badge) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white) ![Apache](https://img.shields.io/badge/Apache-D22128?style=for-the-badge&logo=apache&logoColor=white) ![Fail2Ban](https://img.shields.io/badge/Fail2Ban-4B5563?style=for-the-badge) ![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white) ![Nmap](https://img.shields.io/badge/Nmap-4682B4?style=for-the-badge)

<details>
<summary><b>What I used them for</b></summary>
<br>

| Tool | Used for | Where |
|---|---|---|
| **Suricata, Snort, Zeek** | Intrusion detection and network records, sent to Wazuh | [Suricata](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/08-suricata-network-threat-detection), [Snort](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/16-snort-ids-wazuh-integration), [Zeek](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/17-zeek-network-monitoring-wazuh) |
| **ModSecurity** | Web firewall with the OWASP rules, on Nginx and Apache | [Nginx](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/11-nginx-wazuh-modsecurity-waf), [Apache](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/10-apache-wazuh-modsecurity-waf) |
| **Fail2Ban** | Blocking an address after repeated attacks | [Automatic blocking](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/12-fail2ban-modsecurity-ip-block) |
| **Wireshark, tcpdump, Nmap** | Packet analysis and network scanning in labs | [Labs index](https://github.com/abdul4rehman215/security-labs-index) |

</details>

### ☁️ AWS and infrastructure

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white) ![CloudTrail](https://img.shields.io/badge/CloudTrail-FF9900?style=for-the-badge) ![IAM](https://img.shields.io/badge/IAM-FF9900?style=for-the-badge) ![GuardDuty](https://img.shields.io/badge/GuardDuty-FF9900?style=for-the-badge) ![Security Hub](https://img.shields.io/badge/Security%20Hub-232F3E?style=for-the-badge) ![AWS Config](https://img.shields.io/badge/AWS%20Config-FF9900?style=for-the-badge) ![VPC Flow Logs](https://img.shields.io/badge/VPC%20Flow%20Logs-0F766E?style=for-the-badge) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white) ![Checkov](https://img.shields.io/badge/Checkov-111827?style=for-the-badge)

<details>
<summary><b>What I used them for</b></summary>
<br>

| Tool | Used for | Where |
|---|---|---|
| **CloudTrail** | Seeing who did what in the account | [AWS monitoring](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/06-aws-cloudtrail-ec2-monitoring-wazuh) |
| **GuardDuty, Security Hub, IAM** | From an identity finding to a disabled key and a case | [Identity automation](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/24-aws-iam-identity-security-automation-capstone) |
| **Terraform, Checkov** | A private network as code, scanned for mistakes | [Secure AWS](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/25-aws-secure-infrastructure-mvp) |
| **AWS Config, VPC Flow Logs, EventBridge, SNS** | Watching the setup after it is running | [Secure AWS](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/25-aws-secure-infrastructure-mvp) |

</details>

### 🐧 Linux, containers and administration

![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white) ![RHEL](https://img.shields.io/badge/RHEL-EE0000?style=for-the-badge&logo=redhat&logoColor=white) ![CentOS](https://img.shields.io/badge/CentOS-262577?style=for-the-badge&logo=centos&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Podman](https://img.shields.io/badge/Podman-892CA0?style=for-the-badge&logo=podman&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white) ![OpenShift](https://img.shields.io/badge/OpenShift-EE0000?style=for-the-badge&logo=redhatopenshift&logoColor=white) ![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white) ![Kafka](https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)

<details>
<summary><b>What I used them for</b></summary>
<br>

| Tool | Used for | Where |
|---|---|---|
| **Ubuntu** | The servers behind my SOC and n8n | [Secure n8n](https://github.com/abdul4rehman215/secure-self-hosted-n8n-on-aws) |
| **RHEL, SELinux, OpenSCAP** | Administration, hardening and compliance scans | [RHEL security labs](https://github.com/abdul4rehman215/rhel-security-labs) |
| **Docker** | Running n8n and the whole AI SOC platform | [AI SOC platform](https://github.com/abdul4rehman215/ai-soc-automation-platform) |
| **Podman, Kubernetes, OpenShift** | Images, Compose files and deployments | [40 container labs](https://github.com/abdul4rehman215/podman-kubernetes-container-labs) |
| **Ansible** | Playbooks, roles, Vault, and services such as DNS and mail | [Services labs](https://github.com/abdul4rehman215/rhel-services-ansible-labs) |
| **Kafka, Apache Camel** | Moving messages between systems | [20 labs](https://github.com/abdul4rehman215/camel-kafka-integration-labs) |

</details>

### 🤖 AI and automation

![n8n](https://img.shields.io/badge/n8n-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white) ![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=claude&logoColor=white) ![Gemini](https://img.shields.io/badge/Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white) ![OpenAI API](https://img.shields.io/badge/OpenAI%20API-412991?style=for-the-badge) ![Google ADK](https://img.shields.io/badge/Google%20ADK-4285F4?style=for-the-badge) ![MCP](https://img.shields.io/badge/MCP-8E24AA?style=for-the-badge) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white) ![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge) ![LlamaIndex](https://img.shields.io/badge/LlamaIndex-111827?style=for-the-badge) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white) ![llama.cpp](https://img.shields.io/badge/llama.cpp-4B5563?style=for-the-badge)

<details>
<summary><b>What I used them for</b></summary>
<br>

| Tool | Used for | Where |
|---|---|---|
| **n8n** | Alert triage, AWS identity cases, lead research | [AI triage](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/20-ai-driven-soc-alert-triage-automation), [lead research](https://github.com/abdul4rehman215/n8n-AI-Lead-Intelligence) |
| **Claude** | Directing several AI agents on one job. Also reads shop messages in BazaarSync | [BazaarSync](https://github.com/abdul4rehman215/Bazaarsync-Whatsapp-Workflow) |
| **Gemini** | First draft of an alert report for the analyst | [AI triage](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/20-ai-driven-soc-alert-triage-automation) |
| **Google ADK** | An expense agent that sends risky requests to a person | [AI agents](https://github.com/abdul4rehman215/Kaggle-AI-Agents-Vibe-Coding-Portfolio) |
| **MCP** | Connecting Claude to pull requests, build results and Slack | [MCP server](https://github.com/abdul4rehman215/Hugging-Face-AI-Learning-Portfolio/tree/main/courses/mcp-course/unit3-mcp-for-production-automation) |
| **LangChain, FAISS** | Answers from a PDF, with the pages shown | [Urdu voice chatbot](https://github.com/abdul4rehman215/AI-Advanced-Course-Portfolio/tree/main/12-rag-and-langchain-pipeline/assignments/assignment-09-urdu-voice-chatbot) |
| **Ollama, llama.cpp** | AI models that run on my own computer, so data stays there | [AI SOC platform](https://github.com/abdul4rehman215/ai-soc-automation-platform), [offline AI](https://github.com/abdul4rehman215/portable-offline-ai-workstation) |
| **LangGraph, LlamaIndex, Hugging Face** | Agent and LLM course work | [Hugging Face courses](https://github.com/abdul4rehman215/Hugging-Face-AI-Learning-Portfolio) |

</details>

### 🐍 Code, testing and data

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)

<details>
<summary><b>What I used them for</b></summary>
<br>

| Tool | Used for | Where |
|---|---|---|
| **Python, FastAPI** | The service that turns a WhatsApp message into a record | [BazaarSync](https://github.com/abdul4rehman215/Bazaarsync-Whatsapp-Workflow) |
| **JavaScript** | Code steps inside n8n workflows | [AI triage](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/20-ai-driven-soc-alert-triage-automation) |
| **PostgreSQL, Redis, pytest** | Job queues, saved state and tests | [Python security labs](https://github.com/abdul4rehman215/Python-Programming-AI-Augmented-Security-Automation-and-Cloud-Simulation) |
| **Prometheus, Grafana** | Metrics and dashboards for Python services | [Python security labs](https://github.com/abdul4rehman215/Python-Programming-AI-Augmented-Security-Automation-and-Cloud-Simulation) |
| **GitHub Actions** | Checks and build results on pull requests | [MCP server](https://github.com/abdul4rehman215/Hugging-Face-AI-Learning-Portfolio/tree/main/courses/mcp-course/unit3-mcp-for-production-automation) |
| **SQLite** | Small databases for scripts | [Python lab](https://github.com/abdul4rehman215/Python-Deep-Dive/tree/main/lab29-basic-sqlite-usage) |
| **pandas, scikit-learn, TensorFlow, PyTorch** | Analysis, prediction and first neural networks | [57 labs](https://github.com/abdul4rehman215/Data-Science-With-Python) |

</details>

### 🧪 Security testing and forensics (labs)

![OpenVAS](https://img.shields.io/badge/OpenVAS-00B14F?style=for-the-badge) ![OpenSCAP](https://img.shields.io/badge/OpenSCAP-EE0000?style=for-the-badge) ![Volatility](https://img.shields.io/badge/Volatility-4B5563?style=for-the-badge) ![Ghidra](https://img.shields.io/badge/Ghidra-CC0000?style=for-the-badge)

<details>
<summary><b>What I used them for</b></summary>
<br>

| Tool | Used for | Where |
|---|---|---|
| **OpenVAS** | Vulnerability scans, and checking the findings by hand | [60 labs](https://github.com/abdul4rehman215/Vulnerability-Assessment-in-line-with-Various-Frameworks) |
| **Volatility** | Memory forensics | [Lab](https://github.com/abdul4rehman215/Incident-Response-and-Adversary-Emulation/tree/main/lab03-memory-forensics-with-volatility) |
| **Ghidra** | Reading a program without its source code | [Lab](https://github.com/abdul4rehman215/Product-Security-Supply-Chain-Assurance/tree/main/lab11-decompile-binaries-ghidra-dotpeek) |

</details>

## 🧭 What I am working on now

- **SOC and detection:** rules that catch the attack without flooding the analyst, and a shorter way from a leaked AWS key to a closed case.
- **AI automation:** n8n and Python workflows that take over the repeated work, in a SOC or in a small business.
- **AI agents:** agents that use real tools but ask a person before a risky step, and ways to watch what they do.
- **Building a company:** I'm part-time co-founder and CTO at Bayt Al Hikmah, where I design hands-on courses in security and AI. I'm also the creator of [TextToTest](https://abdul4rehman215.github.io/texttotest/), which turns a book into a quiz app.

I don't want to automate everything. Programs can collect, sort and draft. A person should still be able to see why, and make the decision.

**Next:** [see how the big projects work](./capstones-and-architecture.md), or [message me on LinkedIn](https://linkedin.com/in/abdul4rehman215).
