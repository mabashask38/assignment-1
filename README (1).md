# 🚢 Titanic Dataset — Pandas & MySQL Integration

## 📌 About
This project demonstrates how to read a CSV file using Pandas,
store it in a MySQL database, and fetch it back as a DataFrame.

---

## 🛠️ Libraries Used

| Library | Purpose |
|---|---|
| `pandas` | Read CSV & fetch data as DataFrame |
| `sqlalchemy` | Connect Python to MySQL |
| `pymysql` | MySQL database driver |

---

## ⚙️ Installation

```bash
pip install pandas sqlalchemy pymysql
```

---

## 🗄️ Database Details

| Detail | Value |
|---|---|
| Database | titanic_db |
| Table | titanic |
| Rows | 891 |
| Columns | 12 |

---

## 📊 Dataset Columns

| Column | Description |
|---|---|
| PassengerId | Unique ID of passenger |
| Survived | 0 = No, 1 = Yes |
| Pclass | Passenger class (1, 2, 3) |
| Name | Name of passenger |
| Sex | Male or Female |
| Age | Age of passenger |
| SibSp | Siblings/Spouses aboard |
| Parch | Parents/Children aboard |
| Ticket | Ticket number |
| Fare | Passenger fare |
| Cabin | Cabin number |
| Embarked | Port of Embarkation |

---

## 🔁 Process Flow

```
📄 Titanic CSV
      ↓
   pd.read_csv()
      ↓
🐼 Pandas DataFrame
      ↓
   df.to_sql()
      ↓
🗄️ MySQL Database (titanic_db)
      ↓
   pd.read_sql()
      ↓
🐼 Pandas DataFrame ✅
```


## ✅ What I Learned

- How to read CSV using Pandas
- How to connect Python to MySQL using SQLAlchemy
- How to insert DataFrame into MySQL using `to_sql()`
- How to fetch data from MySQL using `read_sql()`
- How data is permanently stored in MySQL even after CSV is deleted

---

