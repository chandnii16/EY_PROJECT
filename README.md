#OratoBot - AI Public Speaking Trainer

A full-stack web app built with Python Django to help users improve public speaking, presentations, interviews, and group discussions through AI-powered analysis and gamification.

🎯 Features

Practice Modes: Mirror Mode, Topic Challenge, Interview Mode, Speech Builder, Fear Simulation

Group Discussions: Join/create sessions with AI moderation and performance reports

Gamification: XP, levels, badges, daily streaks, and analytics

Analysis: Speech-to-text, filler word detection, WPM, grammar, vocabulary, and optional body language analysis

🛠️ Tech Stack

Backend: Python 3.8+, Django 4.2.7, SQLite

Frontend: HTML5, CSS3, JavaScript, Web Speech API, MediaStream API, Chart.js

📋 Setup
git clone <repo_url>
cd oratobot
python -m venv venv
# Activate venv:
# Windows: venv\Scripts\activate
# macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser  # optional
python manage.py runserver


Visit http://127.0.0.1:8000/ to start.

🚀 Usage

Sign up and log in

Select a practice mode or join a group discussion

Allow microphone/camera access

Speak naturally and view AI feedback

Track progress, achievements, and streaks in your dashboard

🔒 Privacy & Security

Passwords hashed; no plain-text storage

Audio/video processed locally; no data saved without consent

Users can delete their data anytime

🎨 Browser Compatibility

Best: Chrome, Edge

Limited: Firefox, Safari

Microphone required; camera optional

📄 License & Contributing

Open source and free for educational use. Contributions welcome via issues or pull requests.

Made with ❤️ for aspiring public speakers worldwide.
