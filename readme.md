# 📧 CLI Email Sender

A simple and professional command-line interface tool for sending emails via Gmail's SMTP server. Built with Python, this tool allows you to send emails quickly from your terminal with minimal setup.

## ✨ Features

- 🔐 **Secure SMTP connection** using SSL encryption
- 📁 **Environment variable support** for sensitive credentials
- 🚀 **Simple CLI interface** with required arguments
- ⚡ **Lightweight** with minimal dependencies
- 🛡️ **Error handling** with descriptive messages

## 📋 Prerequisites

Before you begin, ensure you have:

- Python 3.6 or higher installed
- A Gmail account
- App password generated from your Google Account ([How to create app password](https://support.google.com/accounts/answer/185833?hl=en))

## 🛠️ Installation

1. **Clone the repository:**
```bash
git clone https://github.com/yourusername/cli-email-sender.git
cd cli-email-sender
```

2. **Install dependencies:**
```bash
pip install -r requirements.txt
```

3. **Set up environment variables:**

Create a `.env` file in the project root:
```env
MY_EMAIL=your_email@gmail.com
APP_PASSWORD=your_app_password_here
```

## ⚙️ Usage

### Basic Command Structure:
```bash
python main.py --to "recipient@example.com" --sb "Email Subject" --msg "Your message here"
```

### Command Line Arguments:
- `--to`: Recipient's email address (required)
- `--sb`: Email subject (required)
- `--msg`: Email message body (required)

### Examples:

**Send a simple email:**
```bash
python main.py --to "john@example.com" --sb "Meeting Reminder" --msg "Hi John, don't forget our meeting tomorrow at 10 AM."
```

**Send an email with longer content:**
```bash
python main.py --to "team@company.com" --sb "Weekly Report" --msg "$(cat weekly_report.txt)"
```

**Using in scripts:**
```bash
#!/bin/bash
python main.py --to "admin@example.com" --sb "Backup Complete" --msg "The backup process completed successfully at $(date)"
```

## 🔧 Configuration

### Setting Up App Password:
1. Go to your Google Account settings
2. Navigate to **Security** → **2-Step Verification** → **App passwords**
3. Generate a new app password for "Mail"
4. Copy the 16-character password to your `.env` file

### File Structure:
```
cli-email-sender/
├── main.py          # Main script
├── requirements.txt # Dependencies
├── .env            # Environment variables (create this)
└── README.md       # This file
```

## 📦 Dependencies

- `python-dotenv` - Load environment variables from .env file
- Built-in Python modules:
  - `smtplib` - SMTP protocol client
  - `email` - Email message handling
  - `argparse` - Command-line argument parsing

## 🚨 Security Notes

⚠️ **Important Security Practices:**

1. **Never commit your `.env` file** to version control
2. Add `.env` to your `.gitignore` file:
   ```
   echo ".env" >> .gitignore
   ```
3. Use app passwords instead of your main Gmail password
4. Regularly rotate your app passwords
5. Store your `.env` file in a secure location

## 🐛 Troubleshooting

| Error | Solution |
|-------|----------|
| `Authentication failed` | Verify app password is correct and 2FA is enabled |
| `SMTPConnectError` | Check internet connection and firewall settings |
| `SMTPAuthenticationError` | Ensure app password is properly set in `.env` |
| `Recipient refused` | Verify recipient email address is valid |

## 📝 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check [issues page](https://github.com/yourusername/cli-email-sender/issues).

## 👤 Author

**Your Name**
- GitHub: [@yourusername](https://github.com/yourusername)
- Email: your_email@example.com

---

## ⭐ Support

If you find this project useful, please give it a star on GitHub!

---
*Disclaimer: This tool is for legitimate personal and professional use only. Always comply with email sending regulations and anti-spam laws.*