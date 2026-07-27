
# 🛍️ Decoding the Customer: A Shopping Behavior Deep Dive

> *3,900 transactions. One dataset. A hundred small decisions about what people buy, why they come back, and what makes them click "apply discount."*

This repo is my end-to-end walk through a retail customer behavior dataset — from messy raw rows to a polished, stakeholder-ready dashboard. Think of it as a case file: I played data analyst for a retail company trying to figure out *why* customers do what they do, and *what to do about it*.

---

## 🕵️ The Case

A retail company's leadership noticed something: purchasing patterns were shifting — across age groups, product categories, and channels — and nobody could say exactly *why*. Are discounts actually driving loyalty, or just cannibalizing margin? Do subscribers really spend more? Which products practically sell themselves, and which ones only move when they're on sale?

**The brief:** turn raw transactional data into a clear, actionable story for decision-makers.

**My job:** clean it, model it, interrogate it with SQL, visualize it, and hand back real recommendations — not just charts.

---

## 🧰 The Toolkit

| Stage | Tool | What Happened |
|---|---|---|
| 🧹 Clean & Shape | **Python (pandas)** | Wrangled 3,900 rows × 18 columns, handled nulls, engineered new features |
| 🧠 Interrogate | **SQL (PostgreSQL)** | 10 targeted business questions, answered in query form |
| 📊 Visualize | **Power BI** | An interactive dashboard built for people who don't want to read SQL |
| 📝 Communicate | **Report + Deck** | Findings translated into recommendations a non-analyst could act on |

---

## 🔍 What the Data Was Hiding

A few things that surfaced once the dust settled:

- 💸 **Male customers outspent female customers** in total revenue — worth digging into *why*, not just noting *that*.
- 🏷️ **839 customers** used a discount *and* still spent above average — discount-seekers aren't automatically bargain-hunters.
- 👢 Gloves, sandals, and boots top the review-rating charts — quality perception varies sharply by category.
- 📦 Express shipping customers spend only marginally more than Standard — speed isn't the loyalty lever some might assume.
- 🔁 **3,116 of 3,900 customers** already qualify as "Loyal" by purchase history — retention matters more here than acquisition.
- 🎯 Hats, sneakers, and coats are the most discount-dependent products — a signal about price elasticity, not just popularity.

*(Full breakdown of all 10 business questions — with query logic and results — lives in `/sql`.)*

---

## 🗂️ How This Repo Is Organized

```
├── data/               → the raw dataset
├── notebooks/          → Python cleaning, EDA, feature engineering
├── sql/                → 10 business questions, answered in PostgreSQL
├── powerbi/            → the interactive .pbix dashboard
├── reports/            → business problem brief + full analysis writeup
└── presentation/       → stakeholder-facing slide deck
```

Start wherever matches your curiosity: `notebooks/` if you want the cleaning logic, `sql/` if you want the business questions, or just open the `.pbix` if you want to skip straight to clicking around a dashboard.

---

## 📌 A Note on Origin

This project was built as a guided portfolio exercise, based on the excellent walkthrough by **[Amlan Mohanty](https://github.com/amlanmohanty1/customer-trends-data-analysis-SQL-Python-PowerBI)**, used under the MIT License. The dataset, business problem framing, and SQL question set follow his original tutorial structure — I worked through the analysis myself end-to-end (cleaning, querying, dashboarding, and writing up findings) as a way to practice a real analyst workflow. Credit to Amlan for designing such a well-scoped project for people building their portfolios.

If you're using this as a learning project too — fork it, break it, rebuild it your own way. That's the whole point.

---

## 🧾 License

MIT — see [`LICENSE`](./LICENSE). Original copyright retained per license terms; feel free to reuse and build on this the way I did.

---

## 👋 About Me

**Amartya Bargah**
Building my way into data analytics, one messy dataset at a time.

- 💻 GitHub: [AmartyaBargah28](https://github.com/AmartyaBargah28)
- 🔗 LinkedIn: [amartyabargah](https://www.linkedin.com/in/amartyabargah)

If this project sparked an idea, found a bug, or you just want to talk data — feel free to connect.
