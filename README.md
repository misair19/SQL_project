## 📚 SQL Data Analysis – Books & Reviews

### 📌 Objective
Analyze a relational database of books, authors, publishers, and reviews to extract insights on publishing trends and reader behavior.

### 🗄️ Data Source
Direct connection to a PostgreSQL database containing five main tables:

- books – book information  
- authors – author data  
- publishers – publishing houses  
- ratings – users rating
- reviews – text reviews  

### 🧩 Data Model
![Diagram](./images/data_model.png)

### ❓ Business Questions to Answer
1. Books published after January 1, 2000
2. Number of reviews and average rating per book
3. Publisher with the most books over 50 pages
4. Author with the highest rating (books with at least 50 ratings)
5. Average reviews per user who rated more than 50 books

### 🛠️ Technologies

SQL – (Main queries)

Python – (Data orchestration and connection)

SQLAlchemy (PostgreSQL database connection)

Pandas (Data manipulation)

Jupyter Notebook (Dcumentation)

### 📊 Analysis Workflow

Data Exploration – Understand schema and relationships

SQL Query Development – Answer each business question

Results Validation – Ensure accuracy and consistency

Strategic Insights – Translate findings into business implications



