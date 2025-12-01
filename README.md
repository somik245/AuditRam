# AuditRAM Coding Assignment 2 — Browser Automation Email Sender

This repository contains a Python Selenium agent that performs the three required steps:
1. Login to a personal email account (Gmail or Outlook).
2. Compose an email with subject/body provided via the command line.
3. Send the email to `scittest@auditram.com`.

## Files
- `send_email_selenium.py` — main script.

## Requirements
- Python 3.8+ (tested on 3.10/3.11)
- Google Chrome (recommended) or Chromium
- ChromeDriver matching your Chrome version (or provide path)
- `pip install selenium`

## Installation (Linux / Windows / Mac)
1. Install Python 3.8+
2. Install Selenium:

pip install selenium

3. Download ChromeDriver that matches your Chrome version:
- Put `chromedriver` on your PATH or note its path.

## Gmail special notes
- If your account uses 2FA, generate an **App Password** and use that as `--password`.
- If you don't have 2FA and Google blocks the login, you may need to enable appropriate account access settings (Google may block automated sign-ins).
- If Gmail blocks automated sign-ins, try Outlook or a test account.

## How to run (example)
Open a terminal and run:

python send_email_selenium.py --provider gmail
--email "youremail@gmail.com
"
--password "YourAppPasswordOrPassword"
--subject "AuditRAM Assignment 2 Test"
--body "This is a test email from my automation agent."

python send_email_selenium.py --provider gmail --chromedriver-path /path/to/chromedriver

**Do NOT run in `--headless` mode if you are recording your screen** — the assignment requires a screen recording showing the agent running.

## Proof of execution (required by assignment)
1. Use a screen recorder (OBS, Windows Xbox Game Bar, QuickTime on macOS) and record:
   - Opening the terminal
   - Running the command
   - The browser window showing login → compose → send
   - The sent confirmation (e.g., "Message sent")
2. Upload the recording to **YouTube** as **Public**.
3. Submit the YouTube link and GitHub repo URL in the provided Google Form.

## Troubleshooting
- `chromedriver` mismatch: ensure ChromeDriver version matches your Chrome version.
- Gmail blocked sign-in: use an App Password or try an Outlook account.
- If sent confirmation not visible, check the Sent folder of your email account for the message sent to `scittest@auditram.com`.

## Notes / Ethics
- Do not share your password in public. Use an App Password if possible.
- Send only **one** email to `scittest@auditram.com` after successful testing.

