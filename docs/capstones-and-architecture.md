[← Back to my profile](https://github.com/abdul4rehman215) · [Skills and tools →](./skills.md)

# Capstones and architecture

My profile shows these projects in one line each. Here is how they work: the problem, what I did, what happened, and what is still missing.

| | Project | Open it if you want to see |
|---|---|---|
| ⭐ | [AI-assisted SOC platform](#-ai-assisted-soc-platform) | 400 alerts become 9 cases, and people decide |
| 1 | [Malware case, alert to closure](#1-malware-case-alert-to-closure) | How I investigate |
| 2 | [AI-assisted alert triage](#2-ai-assisted-alert-triage) | A small automation that saves time |
| 3 | [AWS identity automation](#3-aws-identity-automation) | A leaked key, contained and closed |
| 4 | [Secure AWS network](#4-secure-aws-network) | Infrastructure as code |
| 5 | [Detection-as-code for AI apps](#5-detection-as-code-for-ai-apps) | Rules tested before they go live |
| 6 | [Detection-as-code, version 2](#6-detection-as-code-version-2) | Watching AI agents, tools and memory |

The six numbered capstones are in [SOC-SOAR-ECOSYSTEM-AWS](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS). They are lab projects, not work for a client.

## ⭐ AI-assisted SOC platform

![Wazuh raises the alert, n8n checks it and removes repeats, TheHive holds the case, Cortex and MISP add what is known, a local AI model drafts a note, the analyst decides, a second person approves the block](https://raw.githubusercontent.com/abdul4rehman215/ai-soc-automation-platform/main/assets/architecture.png)

- **Problem:** a night shift gets hundreds of alerts, and the few that matter look like all the others.
- **My part:** I'm the architect of the platform, and I created the 100-lab course around it at Bayt Al Hikmah. Programs sort the alerts, a local AI model drafts a note, and a person decides.
- **Result:** in the final test, 400 alerts became 9 cases. All 12 lines of the break-in were found, with 3 false positives. Nothing was blocked without a second person's approval.
- **Good to know:** the pension fund is fictional, the alerts are practice alerts, and blocking is simulated.

**[▶ Play the night](https://abdul4rehman215.github.io/3am/)** · **[Read the case study](https://github.com/abdul4rehman215/ai-soc-automation-platform)**

## 1. Malware case, alert to closure

![A simulated malware attack on a Windows computer, from Sysmon and Wazuh to triage, the decision, the case in TheHive, enrichment, response, sharing in MISP and the final report](./workflow.webp)

- **Problem:** an alert alone doesn't tell you what happened on the computer.
- **What I did:** simulated the attack on a Windows server in AWS, then worked it as an analyst: checked the Sysmon events in Wazuh, opened a case in TheHive and looked up the indicators with Cortex.
- **Result:** closed as a true positive, with three ATT&CK techniques: PowerShell (T1059.001), file transfer (T1105) and registry change (T1112). The checked indicators went to MISP.

<details>
<summary><b>See the closed case in TheHive</b></summary>
<br>

![TheHive close case window: status true positive, with a summary listing T1059.001, T1105 and T1112](https://raw.githubusercontent.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/main/docs/images/thehive-case-closed.png)

</details>

**[Open the project](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/19-capstone-soc-soar-malware-incident-response)**

## 2. AI-assisted alert triage

![n8n workflow: a Wazuh alert arrives, is cleaned up, goes to Gemini, becomes a report and is sent by email](https://raw.githubusercontent.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/main/docs/images/n8n-triage-workflow.png)

- **Problem:** the first look at an alert is the same work every time, and it takes 15 to 20 minutes.
- **What I did:** sent Wazuh alerts of level 7 and higher to n8n, where Gemini writes a short report: what happened, how risky it is, how likely a false alarm is, and what to check next.
- **Result:** the first look now takes seconds. The analyst still makes the call.

**[Open the project](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/20-ai-driven-soc-alert-triage-automation)**

## 3. AWS identity automation

![Four n8n workflows: triage and enrich, contain, scheduled hygiene checks, and closing the loop](https://raw.githubusercontent.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/main/24-aws-iam-identity-security-automation-capstone/resources/aws-iam-identity-security-capstone-architecture.png)

- **Problem:** when an AWS key leaks, the facts are spread over five or six screens.
- **What I did:** designed four n8n workflows. One adds the context, one contains, one looks for weak accounts on a schedule, and one brings the closed case back into the records.
- **Result:** in testing, a person started the containment, the exposed key was switched off, and the alert became a case in TheHive. The scheduled check looks for missing MFA and unused keys.
- **Still missing:** it's a prototype. The containment step needs the first workflow to have opened the alert.

**[Open the project](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/24-aws-iam-identity-security-automation-capstone)**

## 4. Secure AWS network

![One guarded way in through a bastion host, a private application server behind it, and logging around both](https://raw.githubusercontent.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/main/25-aws-secure-infrastructure-mvp/diagrams/architecture_diagram.png)

- **Problem:** many practice setups put the server straight on the internet.
- **What I did:** wrote the Terraform for a network with one guarded entrance and a private server behind it, and scripts that scan the setup, fix common mistakes and turn on monitoring.
- **What it covers:** least-privilege roles, encrypted disks and logs, Checkov scans, and GuardDuty alerts for serious findings.
- **Good to know:** the outputs in the evidence folder are samples.

**[Open the project](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/25-aws-secure-infrastructure-mvp)**

## 5. Detection-as-code for AI apps

![A rule change is checked in a pull request, approved by a person, deployed to Wazuh with a backup, and then watches the AI app](https://raw.githubusercontent.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/main/26-genai-detection-as-code-cicd-wazuh-n8n-thehive/resources/genai-wazuh-capstone-architecture.png)

- **Problem:** a SOC watches servers and networks. Attacks on an AI app often leave no alert there.
- **What I did:** made a demo AI app write its security events to a log, and wrote Wazuh rules for them. Every rule change goes through a pull request, tests and an approval.
- **Result:** Wazuh caught all three kinds of test attack: direct prompt injection, hidden prompt injection and unsafe output. A deployment without approval was stopped.

**[Open the project](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/26-genai-detection-as-code-cicd-wazuh-n8n-thehive)**

## 6. Detection-as-code, version 2

![Version 2 adds labs for risky tool calls, poisoned memory and agents that step outside their policy, plus replay tests and a dashboard](https://raw.githubusercontent.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/main/27-genai-detection-as-code-v2-mcp-rag-agentic-wazuh-n8n-thehive/resources/genai-detection-v2-master-architecture.png)

- **Problem:** newer AI systems use tools, read documents and remember things. Each of those can be attacked.
- **What I did:** added detections for risky tool calls (MCP), poisoned documents and memory (RAG), and agents that step outside their policy. Known attacks are replayed to see if a rule still works.
- **Result:** a good change passed all 13 checks. A broken one failed and was stopped before it touched Wazuh. All three kinds of alert reached Slack and TheHive.
- **What went wrong:** the memory alert first landed in the wrong table. I fixed the routing and ran it again.
- **Still missing:** more rules, and a trial on more than one server.

**[Open the project](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS/tree/main/27-genai-detection-as-code-v2-mcp-rag-agentic-wazuh-n8n-thehive)**

---

Want to ask about a design choice? [Message me on LinkedIn](https://linkedin.com/in/abdul4rehman215).
