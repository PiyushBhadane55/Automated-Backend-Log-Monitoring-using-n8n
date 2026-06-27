# 🚀 Automated Backend Log Monitoring using n8n

Automatically monitor Apache Tomcat/Spring Boot application logs over SSH, detect backend errors, and notify your QA or development team through Slack, Email, or Jira.

---

# 📌 Overview

Manual log monitoring is time-consuming, especially during API testing and regression testing. This project automates the process using **n8n**, allowing QA engineers to continuously monitor backend logs without manually connecting to the server.

The workflow connects to a remote Linux server via SSH, reads the latest application logs, detects errors such as `ERROR`, `Exception`, `HTTP 500`, and `NullPointerException`, and immediately sends notifications.

---

# ✨ Features

* ⏰ Automatic scheduled monitoring
* 🔐 Secure SSH connection to Linux server
* 📄 Read Apache Tomcat/Spring Boot logs
* 🔍 Detect backend exceptions automatically
* 📩 Send notifications to Slack, Gmail, Teams, or Discord
* 🎫 Optional Jira ticket creation
* ⚡ Beginner-friendly n8n workflow
* 🧩 Easily customizable

---

# 🏗 Workflow Architecture

```text
                Schedule Trigger
                       │
                       ▼
            Execute Command / SSH
                       │
                       ▼
           Read Latest Application Logs
                       │
                       ▼
             IF (Contains ERROR?)
                 │             │
              TRUE          FALSE
                 │             │
                 ▼             ▼
        Extract Error Lines    End
                 │
                 ▼
       Format Notification
                 │
                 ▼
      Slack / Email / Jira
                 │
                 ▼
                End
```

---

# 🛠 Technologies Used

| Technology    | Purpose                        |
| ------------- | ------------------------------ |
| n8n           | Workflow Automation            |
| SSH           | Connect to Remote Linux Server |
| Apache Tomcat | Application Server             |
| Spring Boot   | Backend Application            |
| Linux         | Remote Server                  |
| Slack API     | Notifications                  |
| Gmail SMTP    | Email Alerts                   |
| Jira API      | Bug Creation (Optional)        |

---

# 📋 Prerequisites

Before starting, ensure you have:

* Node.js installed
* n8n installed
* Access to a Linux server
* SSH credentials
* Tomcat/Spring Boot log location
* Slack or Gmail account (optional)

---

# 📦 Installation

## Install Node.js

Download and install the latest LTS version from:

https://nodejs.org/

---

## Install n8n

```bash
npm install -g n8n
```

---

## Start n8n

```bash
n8n
```

Open:

```
http://localhost:5678
```

---

# 📁 Project Workflow

## Step 1 – Schedule Trigger

Purpose:

Runs the workflow automatically.

Example:

* Every minute
* Every 5 minutes
* Every hour

---

## Step 2 – Execute Command / SSH

Connect to the server.

Example:

```bash
ssh user@192.168.1.10 "tail -100 /opt/tomcat/logs/catalina.out"
```

or

```bash
tail -100 /opt/tomcat/logs/catalina.out
```

Output:

```text
INFO Server Started

INFO Login

ERROR Database Timeout

java.lang.NullPointerException
```

---

## Step 3 – IF Node

Condition:

```
Does stdout contain ERROR?
```

If TRUE

↓

Continue workflow

If FALSE

↓

End Workflow

---

## Step 4 – Extract Error Lines

Instead of sending the complete log file, extract only error-related lines.

Input

```text
INFO Login

INFO API

ERROR SQL Failed

INFO Logout

java.lang.NullPointerException
```

Output

```text
ERROR SQL Failed

java.lang.NullPointerException
```

---

## Step 5 – Notification

Supported services:

* Slack
* Gmail
* Microsoft Teams
* Discord
* Telegram
* Jira

Example Slack Message

```text
🚨 Backend Error Detected

Server : QA

Error:

ERROR Database Timeout

java.lang.NullPointerException
```

---

# 📂 Workflow Nodes

| Step | Node                  |
| ---- | --------------------- |
| 1    | Schedule Trigger      |
| 2    | Execute Command / SSH |
| 3    | IF                    |
| 4    | Code (Optional)       |
| 5    | Slack / Gmail         |
| 6    | Jira (Optional)       |

---

# 📊 Workflow Flow

```text
Schedule Trigger
        │
        ▼
Execute Command
        │
        ▼
Read Logs
        │
        ▼
IF (ERROR?)
     │
 ┌───┴────┐
 │        │
 ▼        ▼
TRUE    FALSE
 │        │
 ▼        End
Extract Error
 │
 ▼
Slack / Gmail
 │
 ▼
Jira (Optional)
 │
 ▼
End
```

---

# 📂 Example Log

```text
2026-06-28 11:45:12 INFO Server Started

2026-06-28 11:45:18 INFO API Called

2026-06-28 11:45:20 ERROR Database Connection Failed

java.lang.NullPointerException

2026-06-28 11:45:30 INFO User Logout
```

Notification

```text
🚨 Backend Error Detected

Server : QA

Time : 11:45

ERROR Database Connection Failed

java.lang.NullPointerException
```

---

# 💡 Why Use This Workflow?

Instead of:

* SSH into server
* Open logs
* Search manually
* Copy error
* Inform developers

Everything happens automatically.

Benefits:

* Saves debugging time
* Faster bug reporting
* Continuous monitoring
* No manual log inspection
* Useful for QA, SDET, and DevOps teams

---

# 📈 Future Enhancements

* AI-based stack trace summarization
* Auto-create Jira tickets
* Duplicate error detection
* Severity classification
* Database storage
* Multi-server monitoring
* Daily monitoring reports
* Dashboard integration
* Microsoft Teams integration
* Telegram notifications

---

# 📸 Sample Workflow

```text
Schedule Trigger
        │
        ▼
SSH / Execute Command
        │
        ▼
Read Tomcat Logs
        │
        ▼
IF
Contains ERROR?
      │
 ┌────┴────┐
 │         │
 ▼         ▼
TRUE     FALSE
 │         │
 ▼         ▼
Extract    End
Error
 │
 ▼
Slack
 │
 ▼
Jira
 │
 ▼
End
```

---

# 🎯 Learning Outcomes

By completing this project, you will learn:

* n8n workflow automation
* Schedule-based automation
* SSH integration
* Linux command execution
* Log monitoring
* Conditional workflows
* Notification automation
* DevOps fundamentals
* QA automation concepts

---

# 👨‍💻 Author

**Piyush Bhadane**

QA Engineer | Software Test Engineer | API Testing | SQL | Automation | n8n | Spring Boot | Apache Tomcat

---

NOTE:: This is format and a fabricated JSON or a template/pseudocode for learning purposes only..

