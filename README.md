# 🎲 Probability Playground

An interactive web application to simulate real-world probability experiments and visualize how randomness behaves over multiple trials.

---

## 🧠 Overview

Understanding probability theoretically is one thing — but seeing it in action makes it much clearer.

**Probability Playground** allows users to run simulations like coin tosses and dice rolls, and observe how outcomes change as the number of trials increases.

It demonstrates how experimental results approach theoretical probability over time.

---

## 🚀 Features

- 🎯 Simulate basic probability experiments:
  - Coin Toss (Heads / Tails)
  - Dice Roll (1–6 outcomes)

- 📊 Visualize results using graphs:
  - Frequency distribution (bar charts)
  - Trend over trials (line charts)

- ⚡ Real-time results:
  - Number of outcomes
  - Experimental probability

- 📈 Compare:
  - Expected probability vs actual results

---

## 🧮 Concepts Used

This project is based on fundamental concepts from Probability & Statistics:

- Sample Space  
- Random Experiments  
- Probability  
- Frequency Distribution  
- Law of Large Numbers (intuitive understanding)

---

## 🛠️ Tech Stack

**Frontend:**
- React.js
- Recharts (for data visualization)

**Backend:**
- Python
- FastAPI

---

## 📂 Project Structure
probability-playground/
├── frontend/
├── backend/
│ ├── simulate.py
│ └── main.py
└── README.md


---

## ⚙️ How It Works

1. User selects a simulation (coin toss / dice roll)  
2. Inputs number of trials  
3. Backend runs simulation using random sampling  
4. Results are sent to frontend  
5. Graphs and statistics are displayed  

---

## 📊 Example Insight

As the number of trials increases, the experimental probability gets closer to the expected probability.

Example:
- Expected (Coin Toss): 50% Heads  
- After 10 trials → 60%  
- After 1000 trials → ~50%  

---

## 🔮 Future Improvements

- Add more simulations (cards, custom probability events)  
- Add animations for better visualization  
- Store past simulations for comparison  
- Add user-defined probability scenarios  

---

## 💡 Why This Project?

This project was built to bridge the gap between theory and intuition in probability by making learning interactive and visual.

---

## 🧑‍💻 Author

Built by a student exploring Computer Science, Mathematics, and problem-solving.
