# Simple Gmail Mail Sender — Python Automation Project

![Python](https://img.shields.io/badge/Python-3.x-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![Type](https://img.shields.io/badge/Type-Automation%20Script-red)
![Feature](https://img.shields.io/badge/Feature-Gmail%20SMTP-orange)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

A lightweight Python script that sends automated emails using Gmail SMTP. The script supports scheduled email delivery — sending an email automatically at a defined time interval using the `schedule` library.

---

## Problem Statement

Sending repetitive or scheduled emails manually is time-consuming. This project automates email delivery using Python's built-in `smtplib` library with Gmail SMTP SSL, making it easy to send notifications, reminders, or reports at regular intervals without any manual effort.

---

## Project Structure

```
Simple_Gmail_Mail_Sender/
│
├── MailSender.py       # Main script — compose and send emails via Gmail SMTP
└── README.md
```

---

## Key Features

| Feature | Description |
|---------|-------------|
| Gmail SMTP SSL | Sends emails securely using Gmail SMTP on port 465 with SSL encryption |
| App Password Authentication | Authenticates using a Google App Password instead of the main Gmail password |
| Scheduled Email Delivery | Sends emails automatically at a defined time interval using `schedule` |
| Configurable Parameters | Sender, receiver, subject, and body are all passed as function parameters |

---

## Functions Overview

| Function | Description |
|----------|-------------|
| `send_mail` | Composes and sends an email using Gmail SMTP SSL with the provided credentials |
| `main` | Entry point — configures email details and schedules the send_mail function |

---

## How It Works

**Step 1 — Configure Email Details**
The sender email, App Password, receiver email, subject, and body are defined in the `main` function.

**Step 2 — Compose the Email**
An `EmailMessage` object is created and the From, To, Subject, and body fields are set.

**Step 3 — Connect to Gmail SMTP**
An SSL-encrypted connection is established to `smtp.gmail.com` on port 465.

**Step 4 — Login and Send**
The script logs in using the sender's Gmail address and App Password, sends the email, and closes the connection.

**Step 5 — Repeat on Schedule**
The `send_mail` function is scheduled to run automatically every 1 minute. The script runs in an infinite loop so the scheduler keeps triggering at the defined interval.

---

## Command Line Usage

```bash
python MailSender.py
```

The script will start running and send the configured email every 1 minute. Press `Ctrl + C` to stop.

---

## Email Configuration

This project uses a **Google App Password** for authentication. To set it up for your own Gmail account:

1. Go to your Google Account settings
2. Enable 2-Step Verification
3. Go to Security and generate an App Password
4. Replace the `sender_email` and `app_passward` values in the script with your own


---

## Tech Stack

- Python 3
- `smtplib` — built-in Python library for sending emails via SMTP
- `email.message.EmailMessage` — composing structured email messages
- `schedule` — scheduling the email to send at regular time intervals
- `time` — keeping the script alive between scheduled runs

---

## How to Run

1. Clone this repository
2. Install the required library:
   ```bash
   pip install schedule
   ```
3. Update the email credentials in `MailSender.py`
4. Run the script:
   ```bash
   python MailSender.py
   ```

---

## Key Concepts Covered

- Email Automation using Python
- Gmail SMTP SSL Authentication (`smtplib.SMTP_SSL`)
- Google App Password Setup
- Composing Emails using `EmailMessage`
- Scheduled Task Execution (`schedule` library)



---

## Author

**Rushikesh Chavhan**

Built as a Python Automation Project to understand email automation, SMTP protocol, SSL authentication, and scheduled task execution using pure Python.
