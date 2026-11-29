# **Security Tools & Project Landscape: Research Map**

**A clearer way to frame your question:**

"Can you map the major categories of cybersecurity tools and projects, including their objectives, underlying techniques, popular implementations, and the specific security problems they address? I want to use this landscape to identify narrower, experimentally feasible research opportunities."

I would organize the security ecosystem by **what security problem a tool attempts to solve**, rather than by programming language, technology, or deployment environment.

There are several major families: scanners, detection systems, enforcement systems, analysis engines, testing frameworks, monitoring platforms, and response systems.

The map below is intended to help you understand the landscape and identify potential research directions, not just collect software names.

## **1. The overall security landscape**

## **Cybersecurity tool ecosystem**

**PREVENTION**

Reduce the probability of vulnerabilities and attacks

**Security scanning**

SAST, DAST, SCA, secrets, IaC, container scanners

**Access enforcement**

Firewalls, WAF, IAM, NAC, policy engines

**Security testing**

Fuzzers, pentest frameworks, exploit validation

**Hardening**

Configuration auditing, compliance, sandboxing

**DETECTION**

Identify suspicious activities and security violations

**Network detection**

NIDS, NDR, protocol analysis

**Host detection**

HIDS, EDR, file integrity monitoring

**Application detection**

RASP, API security, runtime monitoring

**Threat intelligence**

IOC matching, anomaly detection, threat hunting

**RESPONSE & RECOVERY**

Contain attacks, investigate incidents, restore systems

**Incident response**

SOAR, automated containment, playbooks

**Forensics**

Disk, memory, network and malware analysis

This is the high-level structure. Let's break it down into actual tools and projects.

# **2. Security scanners**

Scanners inspect a target and identify vulnerabilities, misconfigurations, policy violations, or suspicious patterns.

This is a particularly important category for research because scanners have a relatively clear input, output, baseline, and evaluation methodology.

## **2.1 Static Application Security Testing (SAST)**

**Objective:** Identify security vulnerabilities by examining source code without executing the application.

[View findings | Semgrep](https://images.openai.com/static-rsc-4/J-xY2nH15q9qqjm-hoKjFq-NIrOLeb9cz0tQk9sqcdfdds7ZmBS10rpEbTkDNlofextEFMXmWyoX_DIgpd_o3D6pemXR0m4bT2Wmy_2NfA6kLT2L47OHo_OjBrYsebCIXt53Wq_W9J9ycvoOZmWZ6Pw8PM7r2c9JzvjT3C11lRs?purpose=inline)

**Popular projects**

- Semgrep
- CodeQL
- SonarQube
- Bandit
- Flawfinder

| Scanner    | Main focus                                  |
| ---------- | ------------------------------------------- |
| Semgrep    | Pattern-based code vulnerability detection  |
| CodeQL     | Query-based semantic and data-flow analysis |
| SonarQube  | Code quality and security issues            |
| Bandit     | Python security analysis                    |
| Flawfinder | C/C++ dangerous function detection          |

**Techniques:**

- Abstract Syntax Trees (AST)
- Control-flow analysis
- Data-flow analysis
- Taint analysis
- Interprocedural analysis
- Symbolic execution

**Possible research subbranches:**

- Cross-function taint propagation.
- Context-sensitive vulnerability detection.
- Detection of vulnerabilities in dynamically generated code.
- False-positive reduction.
- Vulnerability detection across multiple programming languages.

## **2.2 Dynamic Application Security Testing (DAST)**

**Objective:** Discover vulnerabilities by interacting with a running application.

[Zed Attack Proxy (Formerly OWASP ZAP): 7 Key Features & Tutorial | Radware](https://images.openai.com/static-rsc-4/stQy0yJma1Kh2rpllJ4L27owOBycfgYejMkrAd5eH1faA01WnbprROPp5g6OaON8giHmr1FbiY8ty8z_iFTLjUv-k5ZLLS2MQ5TXm-nHG27m6dI9hNSu4XhPMTrqkYsuWOQkqRp-dpgB4Z6q3kzt8nNyYNRyrmrcSN7TMgHscmk?purpose=inline)

**Popular projects**

- OWASP ZAP
- Burp Suite
- Nuclei
- Wapiti
- Arachni

| Scanner    | Main focus                            |
| ---------- | ------------------------------------- |
| OWASP ZAP  | Automated web application testing     |
| Burp Suite | Web security testing and interception |
| Nuclei     | Template-based vulnerability scanning |
| Wapiti     | Black-box web vulnerability detection |
| Arachni    | Web application security testing      |

**Techniques:**

- Request mutation
- Payload injection
- Crawling
- Authentication testing
- Response analysis
- Automated exploit verification

**Research subbranches:**

- Stateful application testing.
- Authentication-aware crawling.
- API attack-surface discovery.
- Intelligent payload generation.
- Detection of business logic vulnerabilities.

## **2.3 Software Composition Analysis (SCA)**

**Objective:** Identify vulnerabilities and risks introduced by third-party dependencies.

[Jenkins : OWASP Dependency-Check Plugin](https://images.openai.com/static-rsc-4/jZvZKuB7MuFgGHz5uxDTzAZoPIq1dzV1Dyke7ze3o2GF2VRKQZ5LihXaPZxfTVFxXiKiMnvfJVKshQL3Jk010JlezkKF3P9xyQ4nIrMOvnEBbRcyc4OaNOyGgRS-RfpMpon3Gl1N63OJqO3lJpQEvA3hbhbSx4NPK0skjCiLv18?purpose=inline)

**Popular projects**

- OWASP Dependency-Check
- Trivy
- OSV-Scanner
- Grype
- Syft

| Tool             | Main focus                                   |
| ---------------- | -------------------------------------------- |
| Dependency-Check | Known vulnerable dependencies                |
| Trivy            | Dependencies, containers, IaC and secrets    |
| OSV-Scanner      | Vulnerabilities using OSV data               |
| Grype            | Vulnerability scanning of software artifacts |
| Syft             | Software Bill of Materials generation        |

**Research subbranches:**

- Transitive dependency risk.
- Dependency confusion.
- Vulnerable but unreachable dependencies.
- Malicious package detection.
- SBOM accuracy and provenance.
- Vulnerability prioritization based on exploitability.

## **2.4 Other specialized scanners**

| Scanner family         | What it detects                        | Popular projects          |
| ---------------------- | -------------------------------------- | ------------------------- |
| Secrets scanners       | Exposed credentials and keys           | Gitleaks, TruffleHog      |
| IaC scanners           | Cloud infrastructure misconfigurations | Checkov, KICS, tfsec      |
| Container scanners     | Vulnerable images and configurations   | Trivy, Grype              |
| Kubernetes scanners    | Cluster misconfigurations              | Kubescape, kube-bench     |
| TLS scanners           | Weak TLS configurations                | testssl.sh, SSLyze        |
| Network scanners       | Exposed ports and services             | Nmap, Masscan             |
| Vulnerability scanners | Known system vulnerabilities           | Greenbone, Nessus         |
| Web content discovery  | Hidden endpoints and directories       | Gobuster, ffuf, Dirsearch |
| Cloud security posture | Cloud configuration weaknesses         | Prowler, ScoutSuite       |
| Malware scanners       | Malicious files and signatures         | YARA, ClamAV              |

# **3. Intrusion Detection & Threat Detection**

These systems observe events and determine whether something suspicious is happening.

Unlike scanners, which generally inspect a target, detection systems continuously or periodically analyse activity.

## **3.1 Network Intrusion Detection Systems (NIDS)**

**Objective:** Detect malicious activity in network traffic.

[Software to read Zeek logs - Zeek - Zeek](https://images.openai.com/static-rsc-4/yfpSFGVE0NDWao5tAdxAQtSdcbmoNuoMy8LbSbFnOrLzMYFrNjQDcHd8n67ZJBArA8kyBfedoDdr0AI7E4nG9of-f24dkO7x5xle6cmfeFy64kXA7-RjlPXzLXKfkX89l_4rot4tOB_tB7JWOV8SGUHl5DGNKTXQY9UwITCQCjo?purpose=inline)

[Detecting Facebook Traffic with Snort IDS on Kali Linux | by Mavanidharmik | Jan, 2026 | Medium](https://images.openai.com/static-rsc-4/4eI2xak8FlfiMC7CTI7VH5QCcCGV7CqWX1NE5ZYwN-ksAJsYCa0lKTxuhr2n_lC2v7fgOjHpHIYWHNdVdJm7u2i7pR8mbQjOs6A4m09wvRbE5cpPztsikVNF4i9lS_zOgXPG-5CfX2vsvaw3x-6pnNhDg-_V3XC94Q444ZnJmOI?purpose=inline)

9

| Project  | Main approach                                     |
| -------- | ------------------------------------------------- |
| Suricata | Signature and protocol-based detection            |
| Snort    | Rule-based network IDS/IPS                        |
| Zeek     | Network protocol analysis and behavioural logging |
| Arkime   | Full packet capture and network investigation     |
| RITA     | Network traffic analytics and beacon detection    |

**Research subbranches:**

- Encrypted traffic analysis.
- Zero-day attack detection.
- Network anomaly detection.
- Lateral movement detection.
- DNS tunnelling detection.
- Low-and-slow attack detection.
- Detection under high-volume traffic.

## **3.2 Host Intrusion Detection Systems (HIDS)**

**Objective:** Detect suspicious activity occurring within individual systems.

[Platform Overview: Open Source XDR & SIEM | Wazuh](https://images.openai.com/static-rsc-4/NDITUC_lB-iHwQaDHRcHbu35Ma2PjakzeVMZnFzkfq6Uue1BKGNrWuqPAyPyA26NLO3KiNfnItbQh92ZCTeAVa1EqESAls7NFa3LgBYsUNHKqA58tdpRE4a_JDdE_DoJNLqQeqtsMLViv3f_3OPplP2_R05QFAs4FBWaMjcPvFQ?purpose=inline)

[OSSEC 2.8 Server, Client, Web UI and Analogi Dashboard Installation tutorial - Raymii.org](https://images.openai.com/static-rsc-4/C7k3oteV1KeNuEouB8UsrBc1Fu1RG6WgGo1bhlb2nSKIBGAVx8gDArdGL_ibeZ2PKP2yfSAtDYlQrEAnwxgHlPifAhhLrBG33mJMoVc5F98HZRKnisUuD2aT3jOs0b-pSPMX8eqHwvjCM4WZzLycHpIa413gzuz-R6DGgAJLV8I?purpose=inline)

[AIDE - File Integrity Monitoring for System Security | Sebos Technology](https://images.openai.com/static-rsc-4/3QnUyHs0Yl9JWkD3YfNMKhoJsgmjuOt18u2Xnm2TOhT8Av9QYwCn7E-gQh-FazEkUh9Li6Xnja_b9Ntc6NERLKAn0A1vm4okFFNSBxB1nYyn2QjRO1kWLPUzsPPl-7vu_-EzzBZ5Fd3jyVCgB2tt8t0KKpJ5-pKnwV0eFJkvQCY?purpose=inline)

6

| Project  | Main approach                                 |
| -------- | --------------------------------------------- |
| Wazuh    | Host monitoring, threat detection and SIEM    |
| OSSEC    | Log analysis and host intrusion detection     |
| AIDE     | File integrity monitoring                     |
| Falco    | Runtime system behaviour monitoring           |
| Tetragon | eBPF-based runtime security and observability |

**Research subbranches:**

- Process behaviour analysis.
- Fileless malware detection.
- Privilege escalation detection.
- System call anomaly detection.
- Rootkit detection.
- Container escape detection.

## **3.3 Endpoint Detection and Response (EDR)**

**Objective:** Monitor endpoint activity, investigate threats, and support containment.

Popular projects:

- Velociraptor: Endpoint visibility and digital forensics.
- osquery: SQL-based operating system instrumentation.
- Wazuh: Endpoint security monitoring.
- Elastic Defend: Endpoint threat detection and response.

Research subbranches:

- Process lineage analysis.
- Behavioural malware detection.
- Living-off-the-land attack detection.
- Endpoint telemetry correlation.
- Attack reconstruction.

## **3.4 SIEM and Security Analytics**

**Objective:** Collect security events from multiple sources, correlate them, and identify incidents.

[Security Software & Solutions | Splunk](https://images.openai.com/static-rsc-4/Ofbn8hm4ZLjx4s-DP2dU7NU31fUP9qbsvLzDP6JNnqR5yD0GfE_3Y1k9nvAYiftSHEQ-YrBNy6uba7Y7u_jTzLlUd4LPgaxIMkAxjSNlw8zrWnf8V4IFr-tf0TY1FMUGFIYR3Ok2MVqLp-3V6ess59ibLS-oCA5Y9P1LF-Lc7AI?purpose=inline)

[Security Overview | Elastic](https://images.openai.com/static-rsc-4/eGP4fOm4JMCGcpYQCyzB5QAn6SgRRdca6cY7ZulCk0otx8dPmlybqjHU_dMmO-DJS9onwggl9moZ0l042M2XKdQApcVmWvuAuffltEJiB_i9EobiCqtrHuTfqgY1T7_XWuVUdgMTmvL38Cu9o7KiFDZmfVI2L4dSvs0E8VPA_rA?purpose=inline)

[Security Onion SIEM Setup](https://images.openai.com/static-rsc-4/ZmiSarCfBZZtlUzHtnVn2uwkwVScQtr5fr__qKUiCwGAtujPS6A0RwO_iey4Lqr9U0b53KI5R1nmhSz4-uHI6kfv6ZNM-Hk4IKyhN4ibZ2BRGIih543U6bro8UsPxReZa4KqiRm9IURFuyubfLc3KHafhXyQcBydTqrDgQWAy_E?purpose=inline)

10

| Project                       | Main focus                                        |
| ----------------------------- | ------------------------------------------------- |
| Splunk                        | Enterprise log analytics and SIEM                 |
| Elastic Security              | Search, detection and investigation               |
| Security Onion                | Integrated network security monitoring            |
| OpenSearch Security Analytics | Log-based threat detection                        |
| Graylog                       | Centralized log management and security analytics |

**Research subbranches:**

- Multi-source event correlation.
- Alert fatigue reduction.
- Detection rule optimization.
- Attack-chain reconstruction.
- Threat intelligence enrichment.
- Explainable anomaly detection.

# **4. Firewalls & Access Control Systems**

These systems enforce security policies by controlling what is allowed to communicate, execute, or access a resource.

## **4.1 Network Firewalls**

**Objective:** Control network traffic based on predefined security policies.

[OPNsense vs pfSense : Full Comparison of Features, UI, and Hardware](https://images.openai.com/static-rsc-4/a9p8i2sPWL6Kq-FQOkGAEzI44AytilX3wRfDLFL5-6WtAU16JmTX5Wv2-B8EaA__a26e1-yl2Ddf5uTpMXFkpHvZJDmWWsCRgt1ZQh583rrzTiLxpBeb9Wfa_VDoili1M3wtZOwO7YviGif1i2GgmBQys0e72vlOC45CNnJ3odY?purpose=inline)

[Setting Up Firewall Rules | Re:Lab - Starting A Homelab From Zero](https://images.openai.com/static-rsc-4/XY61EYZ1W80OZNGGs8Yihw5gmyzmyMYfltX1hKrCJu9MRpCbUKREIWVvkrGYig_H2faZmSdYxknvKRDXB_-1zAnsQ29cu824ZMLxOTtxi5o37IcuYBheCRtf93VIRPSb76A0vUEm0dLUY7YPwL8lOvTDukR_0RmBHG8F_d8_5mU?purpose=inline)

[Getting Errors and No Access w/ NFTables - Community Help - Pi-hole Userspace](https://images.openai.com/static-rsc-4/zKl1gpITw3nZwSltSNp0Ap9MFPQoIv_p_E_gw7l69fUnGBgdQFoVRfxDhNO0KE27Io5cOSFccX9X_AtQ6kxx-kMWe_Quq32OG5mxWECKQZwOLzQpBeVpbvzFkby_PcR5jpGWsLOD-bXwfgOz_7ZoqzQr4vMMlvraFDTRqUVYRUY?purpose=inline)

5

| Project  | Main focus                        |
| -------- | --------------------------------- |
| iptables | Linux packet filtering            |
| nftables | Modern Linux packet filtering     |
| pfSense  | Firewall and network gateway      |
| OPNsense | Open-source firewall platform     |
| IPFire   | Linux-based firewall distribution |

Research subbranches:

- Stateful versus stateless filtering.
- Dynamic firewall rule generation.
- Policy conflicts.
- Firewall misconfiguration detection.
- Adaptive network segmentation.

## **4.2 Web Application Firewalls (WAF)**

**Objective:** Protect web applications by inspecting HTTP requests and responses.

[Continuous Security Monitoring using ModSecurity & ELK | NotSoSecure](https://images.openai.com/static-rsc-4/dUwNBqC81A5uJi2b0R2SzMecJeZ337jsiKHQSZASgWXD2Y8AuJGGlpXV8Wg2oVan_BNhHn32Qo5NfjIPShnVdRTWpWVZAmYoamwBnQUVX9VROHsHjEfwc3XbemLoC1ea-TCUCDOvTs1U6zU_zRrtJe6Kxf7bKC9HMd9gTOjO5Wc?purpose=inline)

[From Zero to Production-Grade WAF | Traefik Labs](https://images.openai.com/static-rsc-4/9qE_cV_yM-xrt6wJQFJOfotDxGvJawRdHG1Zq4gcjWzeTpc3CI1B8MtPpwzpNWTILLfpyWFv-o05IzmvwApxAdtJFLpmYCquygyx6ov1IAbuVvpYKWiJv5e7vO8kK1kq_LsNEekz41FWExKX5f9wVMvAvQp4MA0lGDnuzUS26Rw?purpose=inline)

[Best WAFs for Website Protection: Top 5 Solutions in 2025](https://images.openai.com/static-rsc-4/0GTRcnVgIzMIFnjvbIOAwX07YheFRYC23vYr8lPMhT-NycRzPP1X9Bd5L69g_FcphU9tsev8Th5T0uNztq3um4hcpIrB0fgehwk19M99CPw53Pz1KoBEVh0vtfZEZFdSFaI6LXaKbpTDBgJGKkhcwuP-uU6tiV3yZ9W6pdr0o_E?purpose=inline)

12

| Project             | Main focus                       |
| ------------------- | -------------------------------- |
| ModSecurity         | Open-source WAF engine           |
| OWASP Core Rule Set | Generic attack detection rules   |
| Coraza              | Modern open-source WAF           |
| BunkerWeb           | Web application security gateway |

Research subbranches:

- Evasion-resistant attack detection.
- False-positive reduction.
- API-specific WAF policies.
- HTTP request smuggling detection.
- Adaptive rules for application behaviour.

## **4.3 Identity and Access Management (IAM)**

**Objective:** Ensure users, services, and applications access only authorized resources.

[Configure authentication | Malcolm](https://images.openai.com/static-rsc-4/j-c-k9wvefj8qZHogB0mIjFzkcLhRyXpE42UF28NcTHd_wa1dWzTcJy8J-s5tjT1mrjpea90gNj70n7ck7r6qnnRxa3-cOFAqgIvgrudsVa4zRrer1XldjuT7xPrZ4xe_vT7AGk7N4zYX91BY13I1NMZXK4bgenhTbMIwLji_ag?purpose=inline)

[Open Policy Agent - Homepage | Open Policy Agent](https://images.openai.com/static-rsc-4/iG6NLSWPUUI79s3q_-pYLQmgaACcPcBkxdYS3PYIfgAa__R83YkK-MOSkSdm0gZCEIzRgx8nZExXqqG61ScD-BYKA4gzdJ5zQhGlfIho7Y1yia3eIpV4oKEfCwTW-QveS1TcAIhS-PCjCzwWqvxUNq5YlYCdIq1NiQGAKV_lTN4?purpose=inline)

[Vault 1.18 introduces support for IPv6 and CMPv2 while improving security team user experience](https://images.openai.com/static-rsc-4/KoMzyG9lyipxGH_HBSB__I6uGHiW9vkC3JBzCL8ywBX59qxCazOlQdB-MJRH19XNimx-KytXdhtCcZKlAMD2jH-9ORr7dhv8KMbBno36mJr2MthrWL2S5ORzs16H_BAMTqbK8HVhXyM3Zxd0527YmHImOt4bYbEBmf_LZISGQgw?purpose=inline)

7

| Project           | Main focus                                    |
| ----------------- | --------------------------------------------- |
| Keycloak          | Identity management and authentication        |
| Open Policy Agent | General-purpose policy enforcement            |
| Casbin            | Authorization and access control              |
| HashiCorp Vault   | Secrets and credential management             |
| OpenFGA           | Fine-grained relationship-based authorization |
| SpiceDB           | Relationship-based authorization              |

Research subbranches:

- Attribute-based access control (ABAC).
- Relationship-based access control (ReBAC).
- Authorization policy conflicts.
- Privilege escalation.
- Permission inheritance.
- Delegation and revocation.
- Just-in-time access.

This is particularly relevant to your agent security research.

# **5. Fuzzing & Security Testing Frameworks**

These tools deliberately test systems with unusual, malformed, or adversarial inputs.

Unlike ordinary scanners, fuzzers systematically explore input spaces to uncover unexpected behaviour.

[CS3214 Computer Systems - Spring 2022](https://images.openai.com/static-rsc-4/ZuWcOpx-EpDSr4pmr4cM9dOGSD1D5d61ekOQ_0vw4xQavXzU6gGZfyQUlsnKTws_gaaioZXj7yxZ7l74AzDhEupONRhqDT_WZDn-I2KKE4G0rEm40UwY3f-KRIJBysFv8RBxKPVxMr7EhXMxk5f3L9-iVXeC7xl2rKz9CLiS4Ms?purpose=inline)

[ClusterFuzz | OSS-Fuzz](https://images.openai.com/static-rsc-4/uD-1GDli9_9HKtL93NuOFAPj14UuvgKdait3H17LEhre9mDhGmFryjPMrdYt9iiPjv3y8xBf5oeFyG22pZmflFFGGJqPgq7HvokK9ZrZ8nW0hH-tSUq57LcRE9bEAvYZB3AF7CThxe1fo1V0M5Csww7x_XmCB7_ZroyWEjsPLQc?purpose=inline)

[libFuzzer Training - (1) Start :: L0Z1K](https://images.openai.com/static-rsc-4/1Ee2m8ucKx43lP_GXWMTcFfnMM_c6ovnnFfY3eSQiopRmONKH2xolXfymy43Mz8fhm0cDMheQHCfJgjOGgMEoghYDNcLFP6wht5HU2XqpoP4mQe4UY0ivgeJOjTVTXQrP2Qzt8lXwsI6yB_gXgw0PiZhLnfDfgq_a-Ck5lz0t64?purpose=inline)

10

| Project    | Main focus                         |
| ---------- | ---------------------------------- |
| AFL++      | Coverage-guided fuzzing            |
| libFuzzer  | In-process coverage-guided fuzzing |
| Honggfuzz  | General-purpose fuzzing            |
| OSS-Fuzz   | Continuous fuzzing infrastructure  |
| Jazzer     | JVM fuzzing                        |
| Hypothesis | Property-based testing             |
| Boofuzz    | Network protocol fuzzing           |

**Specialized testing families:**

| Category               | Objective                                         |
| ---------------------- | ------------------------------------------------- |
| Protocol fuzzing       | Discover malformed protocol handling              |
| API fuzzing            | Test unexpected API inputs and states             |
| Grammar-based fuzzing  | Generate structured valid and invalid inputs      |
| Stateful fuzzing       | Discover failures across operation sequences      |
| Differential fuzzing   | Compare behaviour between implementations         |
| Kernel fuzzing         | Discover kernel vulnerabilities                   |
| Smart contract fuzzing | Discover contract logic and state vulnerabilities |

**Research subbranches:**

- Stateful API vulnerability discovery.
- Intelligent input generation.
- Coverage-guided security testing.
- Fuzzing of authentication workflows.
- Differential testing of security implementations.
- LLM-assisted fuzzing.

# **6. Malware Analysis & Reverse Engineering**

These projects investigate malicious software, its execution, and its underlying functionality.

[Install Ghidra on Linux | Flathub](https://images.openai.com/static-rsc-4/Eu5GrMOGCTB2eaUfJQr5Yg4dGU0F0PRPmHxjunwUAZeCpCae8IK2aH9jc33mAfQf9U29YCd80mXUrZLKGnrxavQ97X8gaVLnGsPKQN0msHZtRudrN9kdVnXxGG7WVseGcgqDpzQONw1IvNfclGA1iMouxqunqMGHLTW-RE7K4UU?purpose=inline)

[Cuckoo sandbox deploy tutorial | S0cke3t Blog](https://images.openai.com/static-rsc-4/_BgWGvVxBfnl5NDyZFLpKndWi9jkEDjNGuDAknxj7Vx1qw9uHleKPMokqykc3GDw7Fs5fothmXJknX1KlJGytvMszF0pYCAeNuII0Ebv6SPZAzlkiYaVtYlZcTj6TVRjYGCO5BS6UdbWqycfQTDFfpkDxCxM-PV0LBO1ro5CKLI?purpose=inline)

[Why REMnux Is My Go-To VM for Malware and Forensics Analysis | by Imane Ismail | HawkEyeSec | Medium](https://images.openai.com/static-rsc-4/PJioVy6n3R3_i6AC1IiZ8edC9kyzcsYyoirgPOA9hozlS9IvRyKRuxOXodoX8CVzHbKSIad9EYV3_KIZDyBfaHoEMX-vpNygcP9uq-cSbXqxTWOgUPva7GXAjW_lchcJ6KywQ0iVg55aAtAMvyA319VhVllsLcwu5Hyn2mdKd00?purpose=inline)

8

| Project        | Main focus                                   |
| -------------- | -------------------------------------------- |
| Ghidra         | Reverse engineering                          |
| IDA Free       | Binary analysis and disassembly              |
| Cutter         | Reverse engineering GUI                      |
| Radare2        | Binary analysis framework                    |
| Cuckoo Sandbox | Automated malware analysis                   |
| CAPEv2         | Malware sandbox and configuration extraction |
| YARA           | Rule-based malware identification            |
| Volatility 3   | Memory forensics                             |

Research subbranches:

- Malware behaviour classification.
- Polymorphic malware detection.
- Evasion detection.
- Sandbox escape detection.
- Memory-resident malware analysis.
- Malware family attribution.
- Behavioural similarity analysis.

# **7. Digital Forensics & Incident Response**

These systems help investigators reconstruct what happened during a security incident.

[Autopsy - A Digital Forensic Lab - Carlo Alberto Scola](https://images.openai.com/static-rsc-4/thnmBj0F2MqIhxDR-jYf74Gm3j1_k2t4WDXn5CmtXPC6A2CnA9byDT4r9C1bZ6CdzLTBmYtRA9bccx1QRJBsBRn5pkPpIIKaxT83PI4cy8uvKKvg2A4O-8l0eUtil4k45alGlUOhXAt1tYk3_nmFbuinOdiUFk_qn9QmOZOvxTM?purpose=inline)

[Memory Forensics for Incident Response](https://images.openai.com/static-rsc-4/covQfJcpdOpazrI1j4PxCocEDDuyNqHW1d3tzS5n6YdTefxPFl6-ROJmde1gGaVQ51tOJoDhGa2CI2B3uAxVJ4TcUY_AeuD3T8MZVj915MfzRtnrNhgjgxU_YwXXcpdYfyD0xqOPlS9tC9WZAlzFIVBa9ltiba7p6LtOStHD6eY?purpose=inline)

[Bulk File Acquisition](https://images.openai.com/static-rsc-4/yACkFyr2udx_VN8Yd-0CFZUf1amk-hq95_TUeYyHaj5Xq7_dDdsmj43hU8LZAOx_ep_YN6SuEvYKiF9l9xH6yywwxZnDWdIAOGftbLyiYCKqPDVy91RCzJGwVN9r75C8x7tdvqoeKdG5IPAVm45tGiYFoy5YEjdTTWscs4FuYxo?purpose=inline)

10

| Project    | Main focus                               |
| ---------- | ---------------------------------------- |
| Autopsy    | Disk forensics                           |
| Sleuth Kit | Filesystem forensics                     |
| Volatility | Memory forensics                         |
| Plaso      | Timeline creation                        |
| Timesketch | Collaborative forensic timeline analysis |
| TheHive    | Incident response case management        |
| DFIR-IRIS  | Incident response management             |

Research subbranches:

- Forensic timeline reconstruction.
- Anti-forensics detection.
- Log integrity verification.
- Cross-source evidence correlation.
- Automated incident reconstruction.
- Attribution of suspicious activities.

# **8. Threat Intelligence & Threat Hunting**

These systems collect, normalize, correlate, and operationalize information about threats.

[MISP - Dashboard For A Real Time Overview Of Threat Intelligence](https://images.openai.com/static-rsc-4/KQt85l4qN_qTmUPAliK9XSjNzBvIP94Upb--Wi3Mb7ZXb_hAdlgIVsoTqSyCN4M-yJN0adTNSAnx-_ZTcrO0PMa8gm5X4rQeG6VDtVdr6zgiSlHPgj0nvMtb18v4A70NoCBbqTVAjnIZo_ruh6LfXUy5Lwgt-w17flCW0k3X8Hc?purpose=inline)

[オープンソースの脅威インテリジェンス・プラットフォーム2024｜紹介編](https://images.openai.com/static-rsc-4/ipYtmAR3tgliRjmPTWjy8kU3_u_25aA5kRQQ1xG8EcfkfZkH-j7xPuERAh85KrW_wPjFPO7_RWE5WAKvluf8tjC7eHQwKs0ye4-ytC_bJgT8KwANxxU3Hqtv1GxNzK4aFbms4pPK5fxMSQQDVD3iiFbdKoYQTZULIF1agtwcDok?purpose=inline)

[Using Mitre Attack Navigator Locally](https://images.openai.com/static-rsc-4/8JUSc1o3bkEEy0PeS9YMQr9f88vcHUdq7Sh3GSmD-tGHuCN0AJMLr4J0eqVAdQGPvPSd__k9XlysTRlylIsppDvmm-6fJ2jsf4mheg3DxFPQZ-X0IkHcgI4w1q_tKHZm_mMzn18mrZ96o_Kb3YA66iw9AnMs0xh-o8K0OtDzYSg?purpose=inline)

10

| Project                | Main focus                          |
| ---------------------- | ----------------------------------- |
| MISP                   | Threat intelligence sharing         |
| OpenCTI                | Threat intelligence knowledge graph |
| MITRE ATT&CK Navigator | Attack technique mapping            |
| Sigma                  | Generic SIEM detection rules        |
| YARA                   | Malware signatures                  |
| TheHive                | Threat investigation and response   |

Research subbranches:

- IOC correlation.
- Threat intelligence quality assessment.
- Attack technique mapping.
- Threat attribution.
- Detection rule generation.
- Intelligence sharing and privacy.
- Attack graph construction.

# **9. Cloud, Container & Infrastructure Security**

This category focuses on protecting infrastructure rather than just applications.

[Prowler: Leading the Open Cloud Security Movement - Decibel](https://images.openai.com/static-rsc-4/_p1B4N1p6vvlkCF7fvkIZa8DWr7n6BvgimJ_OlJ4L5WKl9VxxWmpiTkhklOJTzky-DVqJ1pvLCyxzL298pi8xMc8HWsWyge5RTz6Hv4Za26n-NskcbIxrQdSxXj9Sy81GiRBFhEbhJFFMdqhJX6uyC3FivHvv4eqTWQGZh0HiMw?purpose=inline)

[Kubescape: A CNCF Sandbox Platform for All Kubernetes Security - The New Stack](https://images.openai.com/static-rsc-4/W2o_jjHHof8MTAc-ApWVM9bXU7hEhTfEkr5-XpzdmYeP3IcMX-0cQ7F-tzh6-EuRw1VPCnmGheeL948-MosJ1BF434hMfuVYVcyN8lTTY9q8LcNnw0OxgDlu6YkuKCPqOig7B3C7CjPmqS5pwHcqm8RWXlB5t4Xns-LTEjTGeKQ?purpose=inline)

[8 Best Open Source Container Security Tools (2026)](https://images.openai.com/static-rsc-4/v1Kt7aSICVuNs12lwOZyblwq-tZj2WJxHGz6pTrHaPerHljhDqnB09Aec2gkWrz443EC9o5A4sHRV2oAcMG5f0QYBPGJaPxHcFOlAmSeUUxWqYnCyi9aqR6DCRxV64cmPckFlMuTLx-cxbVXtkZaZSQOP4evLPmQn3qAC_v-8uU?purpose=inline)

10

| Project    | Main focus                        |
| ---------- | --------------------------------- |
| Prowler    | Cloud security posture assessment |
| ScoutSuite | Multi-cloud security auditing     |
| Checkov    | Infrastructure-as-code analysis   |
| Kubescape  | Kubernetes security posture       |
| kube-bench | Kubernetes CIS benchmark checks   |
| Falco      | Runtime threat detection          |
| Tetragon   | eBPF-based runtime enforcement    |
| Terrascan  | IaC security scanning             |

Research subbranches:

- Cloud privilege escalation.
- Kubernetes lateral movement.
- Container escape detection.
- Runtime policy enforcement.
- Cloud identity misconfigurations.
- Infrastructure drift detection.
- Supply-chain security.

# **10. Application Security & API Security**

These tools focus on the interfaces through which applications expose functionality and exchange data.

| Category                     | Popular projects           | Objective                                   |
| ---------------------------- | -------------------------- | ------------------------------------------- |
| API discovery                | Kiterunner, Arjun          | Discover hidden API endpoints               |
| API testing                  | Schemathesis, RESTler      | Test API specifications and behaviour       |
| API fuzzing                  | RESTler, RESTest           | Discover API vulnerabilities                |
| GraphQL security             | InQL, Clairvoyance         | Inspect and test GraphQL APIs               |
| Dependency security          | Renovate, Dependabot       | Identify and update vulnerable dependencies |
| Browser security             | DOM Invader, CSP Evaluator | Inspect client-side attack surfaces         |
| Runtime application security | Contrast Assess, OpenRASP  | Monitor application execution               |

**Research subbranches:**

- Broken object-level authorization (BOLA).
- API state-machine vulnerabilities.
- Authentication bypass.
- Business logic flaws.
- Cross-service authorization.
- API schema and implementation mismatch.
- Security of dynamically generated APIs.

# **11. Deception & Honeypot Systems**

Instead of only detecting attackers on real infrastructure, these systems create decoy resources that attract malicious activity.

[An Introduction to T-POT: The All-in-One Honeypot Solution](https://images.openai.com/static-rsc-4/rZ_d6JCHQ2Gr4fpdNnu6qexAHJqPFUTu4lFu7JO4rbsK2GBBb2egP3Fj33ZxlzeL8XzC8pLIR0elB48fxeEW9c4rg_N5Ng6rqJWQjRkwIwwjjxpFQrTodZD62PNsm2RWFygdR4M7TXkP_WDjKrrVWjQlWJcv7k67OKyBPn8dWiw?purpose=inline)

[Honeypots and Hand Grenades – Ian Cox – Cybersecurity Researcher](https://images.openai.com/static-rsc-4/EG5zGvxT_HxuLYy8p-Lnu41c7jcPobo7KCcyCQ4PP6CDp9K5UMbZfnK8GeJDECWwXCjMRiUP8vqq7RrtHPehjzuWgxZHph1yhtwSW_fHjZZlpkJGjmHei_UiVcn1h7bGhvJyAhKeZMRlwhqp3PJA0J2WWpEBoL_wQ07WgSYyTNQ?purpose=inline)

[Solved: How to achieve a field extraction where field diff... - Splunk Community](https://images.openai.com/static-rsc-4/3ApvSZIFBGvEo48PIdBbE4M-E6K-r3ywFIFLEAMt9dEXyc310T4h1TaG3io7wRrLGd7yPK-XjUhxnBYQwCCJUAP-W5NN0tEn6z1iPBx0eGC4daZJ6a33_S3PIpzB8fBabZpki5iVZI06bmeiGG4GAmQ0g0j8s60vDyvygynhQh4?purpose=inline)

10

| Project      | Main focus                              |
| ------------ | --------------------------------------- |
| Cowrie       | SSH/Telnet honeypot                     |
| OpenCanary   | Lightweight service honeypot            |
| T-Pot        | Multi-honeypot platform                 |
| Dionaea      | Malware and service interaction capture |
| Canarytokens | Deception tokens                        |

Research subbranches:

- Attacker behaviour profiling.
- Adaptive deception.
- Honeypot fingerprinting resistance.
- Lateral movement detection.
- Deception-based insider threat detection.
- Automated threat intelligence extraction.

# **12. Cryptography & Privacy Engineering**

This family focuses on protecting information through mathematical mechanisms and privacy-preserving computation.

| Category                       | Popular projects         | Objective                               |
| ------------------------------ | ------------------------ | --------------------------------------- |
| Cryptographic libraries        | OpenSSL, libsodium       | Cryptographic primitives                |
| Password auditing              | Hashcat, John the Ripper | Password strength and hash auditing     |
| Secret management              | Vault, SOPS              | Secure secret storage                   |
| Privacy-preserving computation | OpenMined / PySyft       | Privacy-aware ML                        |
| Differential privacy           | OpenDP                   | Statistical privacy                     |
| Formal verification            | Verifpal, ProVerif       | Protocol and cryptographic verification |
| TLS testing                    | testssl.sh, SSLyze       | Transport security assessment           |

Research subbranches:

- Cryptographic protocol verification.
- Key management.
- Side-channel analysis.
- Privacy-preserving machine learning.
- Differential privacy attacks.
- Secure multiparty computation.
- Post-quantum cryptography.

# **13. AI, LLM & Agent Security**

Since this is your current research interest, I am separating it from conventional application security.

[LLM guardrails: Best practices for deploying LLM apps securely | Datadog](https://images.openai.com/static-rsc-4/VNqdZWKGUqgxRKG_rybQGuqw-iAKc4KTPxrpBPYY1uLEhrqSl_Q0B5U7HNvCuD7_ZRf4Tw6JsJRVcjzxecQcw7cXLhVqkgTr617KNbGLMZw84fTUrg60PAa2pL816V-TU-t2IcocVm6U49X-gT9g6Oxd7xur0FBY9sh6sIEwa68?purpose=inline)

[MCP Explained](https://images.openai.com/static-rsc-4/B40MiGwufr39znx1cpVRjRSCEexcpXRJU7zurf8P98bxiqJ5pNg_RbvznAmVdn-Sr8rZel7cjD0sXdGcS10IbYAOwT0bhooNiV1QytaxN50SKJvv71wPAR9JXYMx8hR_YWLWtYpEEVmEtkDnkHQdw7WXcsACoVevgk414wrQxhk?purpose=inline)

[LLM red teaming guide (open source) | Promptfoo](https://images.openai.com/static-rsc-4/L08ljEzWVUFZUOXmbSmrd3eUpUCrw52seLuPZT_QLw1EFydjxxLvU5nhI6cm3RTxoVNalfNGrnkBcECzTh5h-QJqeVe32C5tevxwab9zySLhOVwZCxCWk2RlTRNZbvEm9OKrwWdfGr0cCEEyF6p-ZZuEEGw_-R_-ZER5lrPmJ80?purpose=inline)

11

| Category                 | Popular projects                   | Objective                                                |
| ------------------------ | ---------------------------------- | -------------------------------------------------------- |
| LLM guardrails           | NeMo Guardrails, Guardrails AI     | Enforce constraints on LLM inputs and outputs            |
| Prompt injection testing | Garak, PyRIT                       | Identify LLM vulnerabilities                             |
| LLM evaluation           | Inspect AI, DeepEval               | Evaluate model behaviour and safety                      |
| Agent security           | AgentDojo                          | Benchmark attacks and defences against tool-using agents |
| Agent evaluation         | τ-bench                            | Evaluate agents in realistic tool-use environments       |
| MCP security             | MCP-Scan and MCP-specific scanners | Inspect MCP integrations                                 |
| AI supply-chain security | ModelScan                          | Inspect ML model artifacts                               |
| Model privacy            | Privacy Meter                      | Evaluate privacy leakage                                 |

### **Major research subbranches**

1. Prompt injection and instruction hierarchy.
2. Tool authorization and capability security.
3. Agent identity and authentication.
4. Multi-agent trust and delegation.
5. Memory poisoning and retrieval security.
6. Agent-to-agent communication security.
7. Data exfiltration through tool chains.
8. Model supply-chain security.
9. Agent sandboxing and isolation.
10. Runtime monitoring and enforcement.
11. Agent workflow integrity.
12. Human approval and consent enforcement.
13. Security of autonomous recovery and replanning.
14. Agent observability and forensic reconstruction.

# **14. A different way to classify security projects**

The previous sections classified tools by their security domain. There is another classification that is arguably more useful for research ideation.

It classifies them by their underlying technical mechanism.

This is important because the same mechanism can be applied to different security domains.

| Technical mechanism   | What it does                                 | Example projects     |
| --------------------- | -------------------------------------------- | -------------------- |
| Static analysis       | Examines code without executing it           | CodeQL, Semgrep      |
| Dynamic analysis      | Examines behaviour during execution          | Valgrind, DAST tools |
| Taint analysis        | Tracks untrusted or sensitive data           | CodeQL, Joern        |
| Symbolic execution    | Explores execution paths mathematically      | KLEE, angr           |
| Fuzzing               | Explores inputs to find failures             | AFL++, libFuzzer     |
| Rule-based detection  | Matches known patterns                       | Snort, YARA, Sigma   |
| Behavioural analysis  | Detects deviations from normal activity      | Zeek, Falco          |
| Anomaly detection     | Identifies unusual patterns                  | Wazuh, Elastic       |
| Graph analysis        | Models relationships and attack paths        | BloodHound, OpenCTI  |
| Policy enforcement    | Allows or denies operations                  | OPA, Casbin          |
| Sandboxing            | Isolates untrusted execution                 | gVisor, Firecracker  |
| Formal verification   | Proves specified properties                  | TLA+, ProVerif       |
| Differential analysis | Compares implementations or outputs          | Differential fuzzers |
| Provenance tracking   | Tracks the origin and transformation of data | SPADE, CamFlow       |

This classification exposes a useful research opportunity: **applying an established security mechanism to a new, poorly understood execution environment.**

For example:

- Taint analysis + multi-agent communication.
- Fuzzing + agent workflows.
- Graph analysis + delegated authorization.
- Formal verification + tool execution policies.
- Provenance tracking + LLM memory.
- Differential analysis + MCP implementations.

# **15. Where I would look for research opportunities**

Not every category has the same research potential. I would prioritize areas where there are identifiable security properties, reproducible attacks, and measurable improvements.

Here is my assessment:

| Area                  | Experimental feasibility | Potential research depth |
| --------------------- | ------------------------ | ------------------------ |
| Static analysis       | High                     | High                     |
| Dynamic analysis      | High                     | High                     |
| Fuzzing               | High                     | High                     |
| Network IDS           | High                     | Medium-High              |
| Host IDS              | High                     | High                     |
| IAM and authorization | High                     | High                     |
| Cloud security        | High                     | High                     |
| Software supply chain | High                     | High                     |
| Digital forensics     | Medium-High              | High                     |
| Deception systems     | High                     | Medium-High              |
| Formal verification   | Medium                   | Very High                |
| AI agent security     | High                     | Very High                |

These are qualitative assessments, not literature-derived rankings.

## **16. My suggested research exploration map**

I would use the following branches as your next exploration targets. Notice that these are more specific than simply saying "research IDS" or "research static analysis."

## **Research exploration map**

**CYBERSECURITY RESEARCH**

**Code & Program Security**

- Interprocedural analysis
- Path-sensitive analysis
- Semantic vulnerability detection
- Dependency reachability
- Binary analysis

**Runtime Security**

- Behavioural monitoring
- System call analysis
- Runtime policy verification
- Process lineage
- Evasion resistance

**Network Security**

- Encrypted traffic analysis
- Protocol state analysis
- Lateral movement
- DNS covert channels
- Adaptive detection

**Identity & Authorization**

- Permission propagation
- Delegation consistency
- Policy conflicts
- Revocation semantics
- Privilege escalation

**Infrastructure Security**

- Configuration drift
- Cloud attack paths
- Container isolation
- Supply-chain provenance
- Runtime enforcement

**AI & Agent Security**

- Tool-chain security
- Agent state integrity
- Memory provenance
- Multi-agent trust
- Workflow security

**Detection Engineering**

- Alert correlation
- False-positive reduction
- Detection rule generation
- Attack reconstruction
- Adversarial evasion

**Security Verification**

- Protocol verification
- Security invariants
- Differential testing
- Model checking
- Automated exploit validation

## **17. How I suggest you use this map**

Don't start by selecting a tool and attempting to improve it. Instead, select a technical mechanism and investigate its limitations.

For example:

| Existing tool | Underlying mechanism                     | Question worth investigating                                                     |
| ------------- | ---------------------------------------- | -------------------------------------------------------------------------------- |
| Semgrep       | Pattern-based static analysis            | What vulnerabilities escape pattern matching due to indirect execution?          |
| Suricata      | Rule-based IDS                           | How can attackers evade detection through protocol ambiguity?                    |
| Falco         | Runtime behavioural monitoring           | What security events become invisible due to incomplete telemetry?               |
| Trivy         | Vulnerability and configuration scanning | How can actual exploitability be distinguished from mere vulnerability presence? |
| OPA           | Policy evaluation                        | How can inconsistent policies across distributed services be detected?           |
| AFL++         | Coverage-guided fuzzing                  | How can security-relevant state coverage improve beyond code coverage?           |
| Wazuh         | Host monitoring                          | How can related low-severity events be correlated into an attack chain?          |
| BloodHound    | Graph-based attack-path analysis         | How can temporal changes in permissions affect attack-path validity?             |

These are starting questions, not verified research gaps.

## **My recommendation for your next exploration**

I would shortlist these five families for deeper research:

**1. Static and semantic analysis**

Priority

Strong foundations in program analysis, with room for specialized analysis engines.

**2. Runtime security and monitoring**

Priority

Many systems observe events, but visibility, attribution, and enforcement remain challenging.

**3. Fuzzing and automated testing**

Priority

Excellent for building a prototype, generating reproducible failures, and evaluating improvements.

**4. Identity and authorization**

Priority

Rich in formal properties, distributed-system problems, and experimentally testable failures.

**5. Detection engineering**

Priority

Useful for investigating correlation, adversarial evasion, detection quality, and explainability.

**One important strategic suggestion:** Don't restrict yourself to AI security while exploring. You can borrow mature techniques from operating systems, network security, program analysis, and distributed systems, then apply them to agentic environments.

That is often a better way to discover a differentiated contribution than inventing yet another AI-specific security scanner.
