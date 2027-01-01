# 🔄 Round Robin Scheduler using Google Calendar & Google Meet

<p align="center">

![n8n](https://img.shields.io/badge/n8n-Automation-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)
![Google Calendar](https://img.shields.io/badge/Google%20Calendar-4285F4?style=for-the-badge&logo=googlecalendar&logoColor=white)
![Google Meet](https://img.shields.io/badge/Google%20Meet-00897B?style=for-the-badge&logo=googlemeet&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)

![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-success?style=flat-square)
![Workflow](https://img.shields.io/badge/Built%20With-n8n-orange?style=flat-square)

</p>

---

# 📌 Overview

This project automates **Round Robin Meeting Scheduling** using **Google Calendar**, **Google Meet**, **Google Sheets**, **Gmail**, and **n8n**.

Instead of manually assigning meetings, the workflow automatically rotates appointments among team members, creates Google Meet links, sends confirmation emails, and logs every booking.

---

# 🚀 Features

- 🔄 Automatic Round Robin Assignment
- 📅 Google Calendar Event Creation
- 🎥 Automatic Google Meet Link Generation
- 📧 Gmail Meeting Confirmation
- 📊 Google Sheets Booking Log
- ⚡ Built entirely with n8n

---

# 🛠 Tech Stack

- n8n
- Google Calendar API
- Google Meet
- Google Sheets API
- Gmail API
- JavaScript (Round Robin Logic)

---

# ⚙ Workflow

```text
Manual Trigger
      │
      ▼
Google Sheets
(Get Team Members)
      │
      ▼
Code Node
(Round Robin Logic)
      │
      ▼
Google Calendar
(Create Event + Google Meet)
      │
      ├────────► Gmail
      │           Send Confirmation
      │
      └────────► Google Sheets
                  Log Booking
```

---

# 📋 Business Problem

Scheduling meetings manually becomes inefficient as teams grow.

This workflow automatically distributes meetings fairly among team members while eliminating manual scheduling, reducing conflicts, and improving operational efficiency.

---

# 💡 Round Robin Logic

1. Retrieve team members from Google Sheets.
2. Select the next person in rotation.
3. Create a Google Calendar event.
4. Generate a Google Meet link.
5. Send a confirmation email.
6. Log the booking into Google Sheets.

---

# 📊 Example Booking Log

| Date | Assigned To | Email | Meet Link |
|------|-------------|--------|-----------|
| 2026-07-29 | Belio | beliosinangote2@gmail.com | https://meet.google.com/... |

---

# 📈 Future Improvements

- Availability (Free/Busy) Checking
- Booking Form Integration
- Webhook Trigger
- Slack Notifications
- Microsoft Teams Support
- Time Zone Detection
- Buffer Time Between Meetings
- Automatic Meeting Reminders

---

# 📁 Repository Structure

```text
Round-Robin-Scheduler-using-Google-Calendar-Google-Meet/
├── README.md
└── Round Robin Scheduler using Google Calendar & Google Meet.json
```

This inventory reflects the files and folders currently present at the repository root. Import the named workflow export into your own n8n instance and configure credentials locally.

---

# 👨‍💻 Author

**Belio Sinangote**  
AI Automation Specialist · n8n Workflow Developer

[GitHub Profile](https://github.com/belioautomation) · [LinkedIn](https://www.linkedin.com/in/belio-sinangote-180375402/)

