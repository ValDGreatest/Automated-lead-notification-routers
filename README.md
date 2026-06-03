# 🚀 Automated Multi-Channel Notification Router (n8n)

An intelligent automation system built with **n8n** that streamlines lead management by routing data from Google Sheets to the appropriate communication channel based on custom conditional logic.

![Workflow Overview](./workflow-screenshot.png)

## 📋 Project Overview
In many business environments, fast response times are critical. This workflow eliminates the manual task of checking spreadsheets. As soon as a new row is added to a Google Sheet (e.g., a new lead or support ticket), the system evaluates the data and instantly notifies the relevant team via **Telegram** (for urgent/high-priority items) or **Gmail** (for standard updates).

### Key Features:
- **Real-time Monitoring:** Uses Google Sheets triggers to react instantly to new data.
- **Conditional Routing:** An "If-Node" logic gate that determines the communication path based on specific criteria (e.g., Lead Value, Department, or Priority).
- **Multi-Platform Integration:** Seamlessly connects Google Workspace with messaging apps like Telegram.

## 🛠️ Tech Stack
- **Automation Tool:** [n8n.io](https://n8n.io/)
- **Data Source:** Google Sheets API
- **Messaging:** Telegram Bot API
- **Email:** Gmail API / OAuth2

## ⚙️ How It Works
1. **Trigger:** The workflow listens for a `rowAdded` event in a specific Google Sheet.
2. **Logic Gate:** The data passes through an `If` node. If a specific condition is met (True), it flows to Telegram.
3. **Action A (Telegram):** Sends a formatted message to a specific Chat ID or Group.
4. **Action B (Gmail):** If the condition is False, it sends a professional email summary to a designated address.

## 🚀 How to Use
1. **Clone this repo.**
2. **Import the JSON:** Download the `workflow.json` file from this repository.
3. **n8n Import:** In your n8n instance, click on **Workflows** -> **Import from File** and select the JSON.
4. **Configure Credentials:**
   - Set up your Google Cloud Console credentials for Sheets and Gmail.
   - Create a Telegram Bot via @BotFather and add your API Token.
5. **Activate:** Hit 'Execute' to test and then 'Active' to go live.

---
*Created by [ValDGreatest](https://github.com/ValDGreatest)*<img width="1366" height="768" alt="Screenshot (807)" src="https://github.com/user-attachments/assets/a9147c63-4c43-48bb-9442-e93e261e0967" />
