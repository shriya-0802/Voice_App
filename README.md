

```markdown
# 🎙️ Voice AI Agent (Phone Call Assistant)

A real-time **Voice AI Agent** that can receive and make phone calls, understand user queries, and respond intelligently using AI.

---

## 🚀 Features

- 📞 Make & receive phone calls via AI
- 🧠 Natural conversation using LLMs
- 🔊 Speech-to-Text & Text-to-Speech
- ⏰ Task execution (e.g., reminders)
- 🌐 Real-time communication

---

## 🏗️ Architecture

```

User Call 📱 → Twilio (Telephony) → VideoSDK (Routing) → AI Agent (LLM)
↓
Response (Voice)

````

### Flow:
1. User calls a phone number
2. Call is routed using SIP protocol
3. VideoSDK handles session & routing
4. AI processes:
   - Speech → Text
   - Text → AI response
   - Response → Speech
5. AI replies back in real time

---

## 🛠️ Tech Stack

- Python 🐍
- VideoSDK 🎥
- Twilio ☎️
- Google Gemini / LLM 🤖
- SIP Protocol 📡

---

## ⚙️ Setup Instructions

### 1. Clone the repo
```bash
git clone https://github.com/your-username/Voice_App.git
cd Voice_App
````

---

### 2. Create virtual environment

```bash
python -m venv venv
```

Activate:

```bash
venv\Scripts\activate   # Windows
```

---

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

### 4. Configure environment variables

Create a `.env` file:

```
VIDEOSDK_TOKEN=your_videosdk_token
GOOGLE_API_KEY=your_google_api_key
```

---

### 5. Run the agent

```bash
python main.py
```

---

## 📞 Twilio Setup

1. Create Twilio account
2. Buy a phone number
3. Configure SIP trunk
4. Connect with VideoSDK
5. Add routing rules

---

## 🧪 Example Use Case

> User: “Set a reminder in 2 minutes”
> AI: “Sure, I’ll remind you in 2 minutes.”

---



## 🤝 Contributing

Feel free to fork and improve the project!

---



## 👩‍💻 Author

Shriya


