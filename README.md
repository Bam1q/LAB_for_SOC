# AWS SOC Lab: Detecting and Analyzing SSH Brute Force Attacks

A practical, hands-on lab focused on building a secure log management pipeline within AWS to detect and investigate simulated SSH Brute Force attacks. This project demonstrates skills in cloud networking, log collection with Fluent Bit, data storage on S3, and data analytics using Amazon Athena (SQL).

## 🚀 Overview
<img width="1024" height="484" alt="f604878f-ef19-4753-8737-ae938b15e54b" src="https://github.com/user-attachments/assets/cf489a7d-017a-4b36-b9c2-ecbb7c769d94" />

This lab demonstrates a full "Threat to Insight" lifecycle:
1.  **Attack:** Simulating an SSH Brute Force attack from a Kali Linux host against an Ubuntu Victim server.
2.  **Detection:** Capturing authentications logs (`/var/log/auth.log`) on the victim.
3.  **Forwarding:** Using `Fluent Bit` to securely stream logs to an AWS S3 data lake.
4.  **Analysis:** Querying the logs with `Amazon Athena` using SQL to extract actionable Threat Intelligence (forensics).

---

## 🏗️ Lab Architecture

Here is the complete workflow of the lab, from the attack to the final security insight.


### The 4 Stages of the Workflow:

| Stage | Name | Description |
| :--- | :--- | :--- |
| **Stage 1** | **ATTACK HOST** | Simulate an SSH Brute Force attack from Kali Linux on a specific subnet. |
| **Stage 2** | **VICTIM HOST** | An Ubuntu VM running OpenSSH. All authentication logs (`auth.log`) are generated here. |
| **Stage 3** | **AWS CLOUD PIPELINE** | Logs are forwarded by the `Fluent Bit Service` and securely stored as JSON in an `Amazon S3 Bucket` (`my-soc-lab-logs-2026`). |
| **Stage 4** | **THREAT HUNTING** | Logs are analyzed using `Amazon Athena` with SQL queries. The results provide forensic insights like the attacker's IP, targeted users, and timestamps. |

---

## 🛠️ Key Technologies Used

This project demonstrates proficiency across the following cloud security stack:

- **Attacker Tools:** `Kali Linux`, `Hydra` (SSH Brute Force).
- **Victim Environment:** `Ubuntu VM`, `OpenSSH`.
- **Log Management:** `Fluent Bit` (Log Collector and Forwarder).
- **AWS Data Services:** `Amazon S3` (Data Lake), `Amazon Athena` (Serverless SQL Query Service).

---

## 📂 Project Repository Structure

- `/aws/`: Contains CloudFormation templates, IAM policies, and Athena SQL queries.
- `/configs/`: Sample configuration files for Fluent Bit.
- `/screenshots/`: Screenshots of success (e.g., Hydra attack, Athena results).
- `README.md`: This file.
- `workflow.png`: The lab workflow infographic.

---

## 💡 Key Forensic Insights (Results)

The following intelligence was successfully extracted from the raw logs using Athena:

- **Who? (Attacker IP):** Identified as `192.168.56.xxx` (Attacker Host).
- **What? (Attack Type):** SSH Brute Force.
- **When? (Attack Timestamps):** Detected a rapid surge of failed attempts over a specific period.
- **Victim? (Targeted Accounts):** High frequency of attempts against `root` and `vboxuser` accounts.

## 🏆 Key Achievements & Learning Outcomes

1.  Successfully deployed a scalable, cloud-native log aggregation pipeline.
2.  Mastered the use of **SQL/Athena** for deep security forensics on cloud data lakes.
3.  Gained hands-on experience in detecting real-world attack vectors in real-time.

---

