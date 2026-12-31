# 🎂 Birthday Reminder Automation

An automated birthday email reminder system built using Google Apps Script, Google Sheets, and Gmail.

## 🚀 Project Overview

Birthday Reminder Automation automatically checks birthday dates stored in Google Sheets and sends personalized birthday emails through Gmail.

It helps users remember important birthdays without manually sending emails.

## ✨ Features

- Automated daily birthday checking.
- Personalized birthday email messages.
- Gmail integration using Google Apps Script.
- HTML and plain-text email support.
- Custom birthday messages.
- Optional inline birthday images or attachments.
- Recipient timezone support.
- Duplicate email prevention using LastSent. 
- Customizable email subject and message templates.

## 🛠️ Technologies Used

- JavaScript
- Google Apps Script
- Google Sheets
- Gmail

## 📋 Google Sheets Setup

Create a sheet named `Birthdays` with these columns:

| Column | Description |
|---|---|
| Pre-Name | Greeting prefix |
| Name | Recipient name |
| Email | Recipient email |
| Birthday | Birthday date |
| Timezone | Recipient timezone |
| Image URL | Optional birthday image |
| messages | Optional custom message |
| LastSent | Last email sent date |

## ⚙️ Installation & Setup

1. Create a Google Spreadsheet.
2. Create a sheet named `Birthdays`.
3. Add the required column headers.
4. Open Google Apps Script.
5. Add the JavaScript code to the script editor.
6. Save the project.
7. Run `setDailyTrigger()` once.
8. Authorize the required Google permissions.

## ⏰ Automation

The system checks birthdays daily using a time-based trigger configured for 9 AM in the script's timezone.

When a matching birthday is found, it sends a personalized email through Gmail.

## 🧪 Testing

Run `testSendFirstRow_FORCE()` to test sending an email to the first data row.

**Warning:** This function sends a real email. Make sure the first row contains your own test email address.

## 📜 License

This project is licensed under the MIT License.

Copyright (c) 2024 Code-With-CEO

## 👨‍💻 Author

**Code-With-CEO**

GitHub: https://github.com/agceo
