# Paris 2024 Olympics Database

A relational database of Paris 2024 Olympics data built in **Microsoft SQL Server**, with a **Java console application** that runs analytical queries against it through **JDBC**.

![Olympic Analytics menu](docs/screenshots/menu.png)

## Overview

The project models athletes, countries, teams, sports, events, venues and medal results. The Java client offers a menu of 12 analytical queries, such as how GDP relates to medals won, which athletes have the most medals, and which sport each country is strongest in. Results are printed as formatted tables in the terminal.

## Database design

- **Modeling:** Athletes, events and competitions were mapped with ER and enhanced-ER (EER) diagrams before any tables were built.
- **Data preparation:** The source datasets were cleaned and transformed before loading.
- **Normalization:** The schema is normalized to reduce redundancy, with primary keys, foreign keys and other integrity constraints keeping related records consistent.

## Queries

| #  | Query |
|----|-------|
| 1  | Order countries by GDP and count total medals won |
| 2  | Order athletes by medal count |
| 3  | Order countries by medal count for a specific sport |
| 4  | Count the number of athletes for each country |
| 5  | Number of athletes per sport for a specific country |
| 6  | Events hosted by each venue and number of athletes |
| 7  | List athletes for a specific team |
| 8  | Average age of athletes in a sport (medalists vs. non-medalists) |
| 9  | Search for medal winners in a specific event |
| 10 | Best performing sport for a country |
| 11 | Athlete medal-to-event participation ratio |
| 12 | Countries participating in all sports |

The queries use multi-table **joins**, **CTEs** to break the logic into readable steps, **subqueries**, and **aggregations** (`GROUP BY`, `COUNT`, `AVG`).

## Java + JDBC client

- Connects to SQL Server through JDBC
- Uses **parameterized queries** (`PreparedStatement`) for all user input, such as a country, sport, team or event name, which prevents SQL injection
- Wraps related operations in **transactions** to keep the data consistent
- Shows results as aligned, colour-coded tables in the terminal

## Screenshots

**Choosing a query that takes user input**

![Query with user input](docs/screenshots/country-query.png)

**GDP vs. medals won (query 1)**

![GDP vs medals table](docs/screenshots/gdp-vs-medals.png)

**Athletes ordered by medal count (query 2)**

![Top athletes table](docs/screenshots/top-athletes.png)

## Tech

Microsoft SQL Server · T-SQL · Java · JDBC
