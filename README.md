# 🎙️ AMMA'S VOICE

### Adaptive Telugu-English Voice Learning Assistant

**Learn. Listen. Speak with Confidence.**

AMMA'S VOICE is an adaptive, voice-based English learning platform designed to help Telugu-speaking learners improve their English pronunciation, speaking confidence, and communication skills.

The application combines English text-to-speech, speech recognition, Telugu explanations, pronunciation analysis, and adaptive learning techniques to create an interactive learning experience.

The idea is inspired by the supportive way a mother teaches a child—with patience, encouragement, and personalized guidance.

---

## 🌟 Project Overview

Many people understand English but hesitate to speak because of pronunciation difficulties, lack of confidence, and limited opportunities for speaking practice.

AMMA'S VOICE addresses this problem through a bilingual learning environment where users can listen, understand, speak, and practice English at their own pace.

### 🎯 Problem Statement

Traditional English learning platforms often emphasize grammar and written exercises rather than practical speaking skills.

Telugu-speaking learners may face challenges such as:

- Difficulty pronouncing English words correctly.
- Lack of confidence while speaking English.
- Difficulty understanding unfamiliar English phrases.
- Limited access to personalized speaking feedback.
- Lack of interactive Telugu-supported learning resources.

### 💡 Our Solution

AMMA'S VOICE provides an interactive learning assistant that combines voice technology and bilingual explanations to make English speaking practice easier and more accessible.

---

## ✨ Key Features

### 1. 🗣️ Voice-Based Learning

- Listen to English phrases using Text-to-Speech.
- Practice speaking through microphone input.
- Interact with the application using voice.
- Adjust speech speed for comfortable learning.

### 2. 🌐 Telugu-English Learning

- Understand English phrases through Telugu meanings.
- Learn using bilingual explanations.
- Switch between Telugu and English interface languages.
- Improve vocabulary through practical examples.

### 3. 🎧 Pronunciation Analysis

- Recognize spoken sentences.
- Compare recognized speech with target phrases.
- Calculate pronunciation performance scores.
- Identify correctly recognized and difficult words.
- Provide feedback to improve speaking.

### 4. 🧠 Adaptive Learning Engine

The application adjusts learning difficulty according to user performance.

Available learning approaches include:

- ⚡ Normal Learning – Regular speaking practice.
- 🎧 Slow Learning – Reduced speech speed.
- 🐢 Deep Practice – Additional practice for difficult phrases.

### 5. 🔤 Difficult Word Assistant

- Practice individual English words.
- Enter difficult words manually.
- Use microphone input for speaking practice.
- Listen to word pronunciation.
- Repeat difficult words for better understanding.

### 6. 📊 Learning Progress Tracking

Monitor learning activities through:

- Total phrases.
- Practiced phrases.
- Understood phrases.
- Partially understood phrases.
- Phrases requiring additional practice.
- Average pronunciation score.

### 7. 🎨 Interactive User Interface

- Modern landing page.
- Responsive learning dashboard.
- Light and dark themes.
- Telugu-English language toggle.
- Learning session completion report.
- User-friendly navigation.

---

## 🛠️ Technology Stack

| Category                  | Technologies                   |
| ------------------------- | ------------------------------ |
| Frontend                  | React.js, Vite                 |
| Programming Language      | JavaScript                     |
| Styling                   | CSS                            |
| Backend                   | Node.js, Express.js            |
| API Communication         | Axios                          |
| Text-to-Speech            | Rime AI                        |
| Speech Recognition        | Browser Speech Recognition API |
| Environment Configuration | dotenv                         |
| Cross-Origin Requests     | CORS                           |
| Version Control           | Git and GitHub                 |

---

## 🏗️ System Architecture

The application follows a frontend-backend architecture.

```text
             USER
               |
               v
       REACT FRONTEND
               |
       +-------+-------+
       |       |       |
       v       v       v
    Speech  Adaptive  Learning
    Input    Engine   Dashboard
       |       |       |
       +-------+-------+
               |
               v
        EXPRESS BACKEND
               |
               v
            RIME AI
               |
               v
        GENERATED AUDIO
               |
               v
        USER LISTENS
```

The frontend handles user interaction, learning activities, and progress display.

The Express backend manages API requests and communicates with the Rime AI Text-to-Speech service.

---

## 📂 Project Structure

```text
amma-s-voice/
│
├── public/
│
├── src/
│
├── App.jsx
├── App.css
├── index.css
├── main.jsx
│
├── server.js
├── adaptiveEngine.js
├── speechRecognition.js
├── phrases.js
│
├── index.html
├── vite.config.js
│
├── package.json
├── package-lock.json
├── .gitignore
├── .env
│
└── README.md
```

*Note: This is a logical overview. Update the directory tree to match the final repository structure.*

---

## ⚙️ Installation and Setup

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- Git
- A modern web browser with microphone support
- Rime AI API credentials

### Step 1: Clone the Repository

```bash
git clone https://github.com/venkatalakshmi21/amma-s-voice.git
```

### Step 2: Navigate to the Project

```bash
cd amma-s-voice
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Configure Environment Variables

Create a `.env` file in the backend project directory.

```env
PORT=5000
RIME_API_KEY=your_rime_api_key
```

Replace `your_rime_api_key` with your actual API key.

**Important:** Never upload API keys or other secrets to GitHub.

### Step 5: Start the Backend

```bash
npm start
```

The backend runs at:

```text
http://localhost:5000
```

### Step 6: Start the Frontend

Open another terminal in the frontend project directory and run:

```bash
npm install
npm run dev
```

The frontend is available at:

```text
http://localhost:5173
```

*Setup note: Configure the frontend and backend dependencies and scripts according to their respective package.json files. The current repository should be checked for the frontend's Vite setup before using these commands.*

---

## 🔐 Environment Variables

| Variable     | Description                    |
| ------------ | ------------------------------ |
| PORT         | Backend server port            |
| RIME_API_KEY | Authentication key for Rime AI |

Keep your environment variables private.

---

## 🚀 Future Enhancements

The following improvements can make AMMA'S VOICE more powerful:

- AI-powered pronunciation evaluation.
- More accurate Telugu pronunciation and explanations.
- Personalized learning paths.
- Daily speaking challenges.
- Advanced vocabulary-building exercises.
- User authentication and individual learning profiles.
- Long-term learning progress storage.
- Additional Indian language support.
- Offline learning capabilities.

---

## 🎯 Project Objectives

- Make English speaking practice accessible to Telugu-speaking learners.
- Improve pronunciation through voice-based interaction.
- Reduce hesitation and build speaking confidence.
- Provide personalized learning experiences.
- Combine modern AI voice technology with bilingual education.

---

## 👩‍💻 Project Information

**Project Name:** AMMA'S VOICE

**Category:** AI-Based Learning / EdTech

**Domain:** Voice Technology and Language Learning

**Developer:** Venkata Lakshmi Ambugam

**GitHub:** [venkatalakshmi21](https://github.com/venkatalakshmi21)

**Repository:** [AMMA'S VOICE](https://github.com/venkatalakshmi21/amma-s-voice)

---

## 🤝 Contributing

Contributions, suggestions, and feedback are welcome!

If you would like to improve this project:

1. Fork the repository.
2. Create a new feature branch.
3. Make your changes.
4. Commit your changes.
5. Submit a Pull Request.

---

## 📜 License

This project is currently available for educational and learning purposes. A formal open-source license can be added to define reuse and distribution permissions.

---

\<p align="center">   \<b>AMMA'S VOICE\</b>\<br>   Learn with Patience. Practice with Confidence. Speak Without Fear. ❤️ \</p>
