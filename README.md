# Simple SMTP Mail Server

## 📌 Overview
This project is a basic SMTP mail server built using Node.js and the `smtp-server` package.  
It demonstrates how an SMTP server handles email connections, sender and recipient details, and incoming email data.

## 🛠️ Technologies Used
- Node.js
- smtp-server (npm package)

## ⚙️ Features
- Accepts SMTP connections
- Logs sender (MAIL FROM) and recipient (RCPT TO) details
- Reads and prints email content from the data stream
- Runs on port 25

## 🚀 How to Run
1. Install dependencies:
   ```bash
   npm install smtp-server
