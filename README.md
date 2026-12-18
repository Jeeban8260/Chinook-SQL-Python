# 🎵 Chinook Music Store: SQL and Python Analysis

Answering business questions about a digital music store by running SQL queries on the Chinook SQLite database from Python, then loading the results into pandas and visualising them with matplotlib.

## 🎯 Objective
Explore the Chinook database schema, write SQL (SELECT, JOIN, GROUP BY, ORDER BY, HAVING) to answer business questions, load the results into pandas DataFrames, and compare the SQL approach with pandas.

## 📂 Dataset
- Source: [Chinook sample database](https://github.com/lerocha/chinook-database) (SQLite version)
- 11 tables: Album, Artist, Customer, Employee, Genre, Invoice, InvoiceLine, MediaType, Playlist, PlaylistTrack, Track
- 412 invoices, with a total revenue of 2,328.60
- The database file is included in this repo: `Data/Chinook_Sqlite.sqlite`

## ❓ Business Questions
| # | Question | Tables used |
|---|---|---|
| 1 | What are the 10 best-selling tracks? | InvoiceLine, Track, Album, Artist |
| 2 | Which country generates the most revenue? | Invoice |
| 3 | Who is the top-performing sales employee? | Employee, Customer, Invoice |
| Bonus | Which genres generate the most revenue? | InvoiceLine, Track, Genre |

## 📊 Key Findings

### 1. Best-selling tracks
No single track stands out: the highest number of units sold by any track is 2, and 256 tracks share that figure. The top 10 is therefore a tie-break selection (units sold, then revenue, then track name). Because TV episodes are priced at 1.99 and music tracks at 0.99, 8 of the top 10 are TV episodes.

Example query:
```sql
SELECT t.Name AS track_name,
       ar.Name AS artist,
       SUM(il.Quantity) AS units_sold,
       SUM(il.UnitPrice * il.Quantity) AS revenue
FROM InvoiceLine il
JOIN Track t ON il.TrackId = t.TrackId
JOIN Album al ON t.AlbumId = al.AlbumId
JOIN Artist ar ON al.ArtistId = ar.ArtistId
GROUP BY t.TrackId
ORDER BY units_sold DESC, revenue DESC, track_name
LIMIT 10
```

### 2. Revenue by country
The USA generates the most revenue (523.06, about 22.5% of the total), followed by Canada (303.96) and France (195.10). The top 2 countries together account for about 35.5% of all revenue.

![Top 10 countries by revenue](Images/01_revenue_by_country.png)

### 3. Top sales employee
Jane Peacock is the top performer with 833.04 from 21 customers (about 35.8% of the total), ahead of Margaret Park (775.40) and Steve Johnson (720.16). Jane leads mainly because she supports the most customers. Revenue per customer is similar for all three, and it is highest for Steve Johnson (40.01).

### Bonus: Revenue by genre
Rock is the top genre with 826.65 (about 35.5% of the total). The top 4 genres (Rock, Latin, Metal, Alternative & Punk) bring in about 73.5% of all revenue.

![Top 10 genres by revenue](Images/02_revenue_by_genre.png)

## ⚖️ SQL vs Pandas
The country revenue question was answered with both tools and the results were identical. SQL is more convenient when several tables must be joined and aggregated (the top 10 tracks needed one SQL query, but 4 loaded tables and 3 merges in pandas). Pandas is better once the result is in memory and needs charts or further calculations.

## ✅ Data Checks
- Total of `Invoice.Total` matches the total of `InvoiceLine` (UnitPrice x Quantity): 2,328.60
- The revenue of the 3 sales agents adds up to the same 2,328.60
- The SQL and pandas results for revenue by country are identical

## ⚠️ Limitations
- Best-selling tracks are decided by a tie-break, because 256 tracks sold 2 units each.
- The database does not state a currency, so revenue is shown as plain amounts.
- Employee performance counts only the customers each sales support agent supports.

## 🛠️ Tools Used
Python, sqlite3, pandas, matplotlib, Jupyter Notebook, Git and GitHub.

## ▶️ How to Run
1. Clone this repository
2. Install the libraries: `pip install pandas matplotlib jupyter`
3. Open `Notebooks/Chinook SQL Analysis.ipynb` in Jupyter and run all cells

## 📁 Project Structure
```
Chinook-SQL-Python/
├── Data/Chinook_Sqlite.sqlite
├── Images/              (2 charts)
├── Notebooks/Chinook SQL Analysis.ipynb
└── README.md
```

## 👤 Author
Jeeban Jyoti Das
[GitHub](https://github.com/Jeeban8260) | [LinkedIn](https://linkedin.com/in/jeebanjyotidas8260)