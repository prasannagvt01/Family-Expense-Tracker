# 💰 Family Expense Tracker

A simple and interactive web application to manage your family's finances — track members, earnings, expenses, and visualize spending patterns.

## ✨ Features

- **👥 Family Member Management** — Add, update, and delete family members with earning status and income
- **📝 Expense Tracking** — Log expenses across 8 categories: Housing, Food, Transportation, Entertainment, Child-Related, Medical, Investment, and Miscellaneous
- **📊 Financial Overview** — View total earnings, total expenditure, and remaining balance at a glance
- **🥧 Data Visualization** — Interactive pie chart showing expense distribution by category
- **🔄 Smart Merging** — Expenses in the same category are automatically merged

## 🛠️ Tech Stack

| Technology | Purpose |
|-----------|---------|
| Python | Core language |
| Streamlit | Web UI framework |
| Matplotlib | Pie chart visualization |
| CSS | Custom dark-themed styling |

## ⚙️ Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/your-username/Expense-Tracker.git
   cd Expense-Tracker
   ```

2. **Install dependencies**

   ```bash
   pip install streamlit streamlit-option-menu matplotlib
   ```

3. **Run the application**

   ```bash
   python -m streamlit run app.py
   ```

4. Open your browser at **http://localhost:8501**

## 📁 Project Structure

```
Expense-Tracker/
├── app.py               # Streamlit UI (main entry point)
├── main.py              # Business logic (models & tracker)
├── styles/
│   └── main.css         # Custom CSS styling
├── assets/              # Logo images
├── requirements.txt     # Python dependencies
└── README.md
```

## 🚀 Usage

1. **Data Entry** — Add family members and log expenses
2. **Data Overview** — View all members, expenses, and financial summary
3. **Data Visualization** — See a pie chart of your spending distribution

## 📸 Screenshots

| Data Entry | Data Overview | Visualization |
|-----------|--------------|---------------|
| Add members & expenses | View financial summary | Pie chart breakdown |
