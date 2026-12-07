# LinguoAI

LinguoAI is a cutting-edge AI-powered language learning platform designed to help users master new languages efficiently and enjoyably. Leveraging advanced machine learning techniques and interactive exercises, LinguoAI provides personalized learning experiences, real-time feedback, and engaging practice tools for learners of all levels.

## Team

- [Namrata Mali](https://github.com/namumali)
- [Likhitha Lakshmi Gudivada](https://github.com/lilly-1234)
- Sumit K C

## Features

- **Personalized Learning Paths:** Adaptive lessons tailored to your proficiency and goals.
- **AI Conversation Partner:** Practice speaking and writing with an intelligent, responsive AI.
- **Grammar & Vocabulary Drills:** Interactive exercises to reinforce key concepts.
- **Progress Tracking:** Visualize your learning journey and achievements.
- **Multilingual Support:** Learn multiple languages with a single platform.
- **Speech Recognition:** Get instant feedback on your pronunciation.
- **Community & Leaderboards:** Connect with other learners and compete for top ranks.

## Getting Started

### Prerequisites

- [Python 3.8+](https://www.python.org/downloads/)
- [pip](https://pip.pypa.io/en/stable/)
- (Optional) [Node.js & npm](https://nodejs.org/) if contributing to the web frontend

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/namumali/LinguoAI.git
   cd LinguoAI
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application:**
   ```bash
   python app.py
   ```
   The app will be available at `http://localhost:8000` by default.

### Frontend (if applicable)

If there is a frontend directory:
```bash
cd frontend
npm install
npm start
```

## Usage

- Sign up and create your profile.
- Select the language you wish to learn.
- Follow your personalized curriculum, practice with the AI partner, and track your progress.

## Project Structure

```
LinguoAI/
├── app.py
├── requirements.txt
├── README.md
├── frontend/          # Frontend application (if any)
├── linguoai/          # Main application package
│   ├── models/
│   ├── static/
│   └── templates/
└── tests/
```

## Contributing

Contributions are welcome! Please open issues and submit pull requests for improvements or bug fixes.

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a pull request

## Screenshots

### Login

![LinguoAI login screen with email and password fields](docs/screenshots/01-login.png)

*Sign in to continue learning with LinguoAI.*

### Native Language Selection

![LinguoAI screen for selecting a native language](docs/screenshots/02-native-language.png)

*Choose the language you already speak fluently.*

### Alphabet Learning

![LinguoAI alphabet card showing the Hindi character for A with a listen option](docs/screenshots/03-alphabet.png)

*Learn alphabet characters with pronunciation support.*

### Practice Words

![LinguoAI word practice card for the Hindi greeting namaste with pronunciation](docs/screenshots/04-practice-words.png)

*Practice vocabulary with translations and pronunciation guidance.*

### Speaking Prompt

![LinguoAI speaking practice prompt in Hindi with English translation](docs/screenshots/05-speaking-prompt.png)

*Respond to speaking prompts in the language you are learning.*

### Speaking Feedback

![LinguoAI speaking practice conversation with pronunciation feedback](docs/screenshots/06-speaking-feedback.png)

*Review your spoken responses and pronunciation feedback.*

### Explore and Progress

![LinguoAI Explore screen showing progress, lessons, words, day streak, and upcoming schedule](docs/screenshots/07-explore-progress.png)

*Track progress and see upcoming practice sessions.*
