# AZ-104 Exam Practice Portal

An open-source, community-driven platform for practicing **Microsoft Azure Administrator (AZ-104)** exam questions.  
Built with **React**, **Node.js**, **Python**, and **TensorFlow**.

The goal is to create the most realistic, high-quality, and constantly improving AZ-104 practice environment — powered by open collaboration.

---

## 🚀 Features

- 🧠 **AI-assisted question generation** using TensorFlow  
- 🔍 **Searchable** question bank  
- 📚 **Topic-based filtering** aligned with official AZ-104 exam objectives  
- 📝 **Realistic question structure** modeled after Microsoft’s preparation materials  
- 🎯 **Progress tracking** & scoring  
- 🌐 **Modern UI** built with React  
- 🔗 **API backend** built in Node.js  
- 🐍 **Python services** for data processing & model training  
- 🤝 **Open-source & community contributions encouraged**

---

## 🧩 How It Works

1. We gather **publicly available**, open-source exam-style questions and community discussions.  
2. We analyze the structure of Microsoft’s official AZ-104 preparation guidelines.  
3. TensorFlow models help:
   - classify questions  
   - detect duplicates  
   - generate new variations  
4. The backend formats and stores the data.  
5. The React frontend displays clean, categorized practice tests.

---

## 🛠️ Tech Stack

### Frontend
- React  
- Vite / Webpack  
- Tailwind or CSS Modules (optional)

### Backend
- Node.js  
- Express  
- MongoDB / Firestore

### AI / Data
- Python  
- TensorFlow  
- Pandas / NumPy  
- Public data scrapers (optional)

---

## 👐 Contributing

This project is 100% **open source**.

We welcome:
- Pull Requests  
- Issue reports  
- New questions  
- Improved explanations  
- UI/UX improvements  
- Bug fixes  
- TensorFlow model enhancements

### Setup

\`\`\`bash
git clone https://github.com/<your-repo>/az104-exam-portal.git
cd az104-exam-portal
npm install
npm run dev
\`\`\`

Backend:

\`\`\`bash
cd backend
npm install
npm start
\`\`\`

Python ML services:

\`\`\`bash
pip install -r requirements.txt
python train_model.py
\`\`\`

---

## 📂 Project Structure

\`\`\`
az104-exam-portal/
│
├── frontend/          # React UI
├── backend/           # Node.js API
├── data/              # Dataset & generated questions
├── ml/                # TensorFlow + Python scripts
└── docs/              # Documentation
\`\`\`

---

## 📜 License

MIT License — free to use, modify, and contribute.

---

## ⭐ Support the Project

If you like this project, please give it a **star ⭐ on GitHub** and help the community grow!
