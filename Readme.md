# 🚀 Get Started with Qwen AI - Super Simple Guide

> **Up and running in under 2 minutes!**

---

## 🎯 Choose Your Path

### Option 1: Use Qwen Online (Fastest - No Installation) ⚡

**Just visit the website and start chatting!**

```
🔗 https://chat.qwen.ai
```

**Steps:**
1. Open your browser
2. Go to **https://chat.qwen.ai**
3. Sign up / Log in (Google, GitHub, or Email)
4. Start chatting! 🎉

---

### Option 2: Install Qwen CLI (Command Line)

#### 🪟 Windows

Open **PowerShell** or **Command Prompt** and run:

```bash
curl -fsSL -o %TEMP%\install-qwen.bat https://qwen-code-assets.oss-cn-hangzhou.aliyuncs.com/installation/install-qwen.bat && %TEMP%\install-qwen.bat
```

#### 🍎 macOS / 🐧 Linux

Open **Terminal** and run:

```bash
curl -fsSL https://qwen-code-assets.oss-cn-hangzhou.aliyuncs.com/installation/install-qwen.sh -o install-qwen.sh && chmod +x install-qwen.sh && ./install-qwen.sh
```

**After Installation:**

```bash
qwen login
```

This will open your browser to authenticate.

---

## 🔐 Login Methods

### Method 1: Browser Login (Recommended)

```
1. Visit: https://chat.qwen.ai
2. Click "Sign Up" or "Log In"
3. Choose: Google / GitHub / Email
4. Done! ✅
```

### Method 2: CLI Login

```bash
# After installing CLI
qwen login

# Or with API key
qwen config --api-key YOUR_API_KEY
```

### Method 3: Get API Key (For Developers)

```
1. Go to: https://dashscope.console.aliyun.com/
2. Sign in with your account
3. Navigate to "API Keys"
4. Click "Create New Key"
5. Copy and save it securely 🔒
```

---

## 💻 Quick Usage

### In Your Browser

```
Just go to → https://chat.qwen.ai
Type your message → Get instant answers!
```

### In Your Terminal (After CLI Install)

```bash
# Start a chat
qwen chat

# Ask a quick question
qwen ask "What is machine learning?"

# Get code help
qwen code "Write a Python function to sort a list"
```

### In Your Code (Node.js Example)

```bash
# Install
npm install @dashscope/sdk

# Create a file: test.js
```

```javascript
const DashScope = require('@dashscope/sdk');

const qwen = new DashScope({
  apiKey: 'YOUR_API_KEY'
});

async function main() {
  const response = await qwen.chat.completions.create({
    model: 'qwen-max',
    messages: [{ role: 'user', content: 'Hello!' }]
  });
  console.log(response.choices[0].message.content);
}

main();
```

```bash
# Run it
node test.js
```

---

## 📱 Access Qwen Anywhere

| Platform | How to Access |
|----------|---------------|
| 🌐 **Web** | [chat.qwen.ai](https://chat.qwen.ai) |
| 💻 **CLI** | `qwen chat` (after install) |
| 📱 **Mobile** | Use browser on your phone |
| 🔌 **API** | Get key from dashscope console |
| 📎 **VS Code** | Install Qwen extension |

---

## ✅ Quick Checklist

```
□ Visit https://chat.qwen.ai
□ Create account / Log in
□ Start chatting!

OR

□ Run install command for your OS
□ Run: qwen login
□ Start using!
```

---

## 🆘 Need Help?

| Issue | Solution |
|-------|----------|
| Can't login? | Try password reset or use Google/GitHub login |
| CLI not working? | Re-run install command as admin/root |
| API not responding? | Check your internet & API key |
| Need more help? | Visit [help.qwen.ai](https://help.qwen.ai) |

---

## 🎉 That's It!

**You're ready to use Qwen AI!**

```
🔗 Start Now: https://chat.qwen.ai
```

<div align="center">

### 💡 Tips for Best Results

- Be specific with your questions
- Use clear, simple language
- For code, specify the programming language
- Break complex tasks into smaller steps

---

**Happy Chatting! 🚀**

</div>
