# SQL labs

Three SQL labs I completed in February 2025 for Cisco Networking Academy's Data Analytics Essentials. Each file is the finished lab, with the questions, my queries and the results. GitHub shows HTML files as code, so use the links below to read them as pages.

| Lab | What it practises | Tables |
|---|---|---|
| [Ordering and Limiting](https://leonard-ccna.github.io/MY-WEBSITE/Lab%20-%20Ordering%20and%20Limiting.html) | `ORDER BY`, `DESC`, `LIMIT`, filtering with `WHERE` before sorting | moons, countries, animals |
| [Successful Movies](https://leonard-ccna.github.io/MY-WEBSITE/Lab%20-%20Successful%20Movies.html) | Ranking 50 years of films by rating and revenue, and finding the ones that lost money | movies |
| [Joining Tables](https://leonard-ccna.github.io/MY-WEBSITE/Lab%20-%20Joining%20Tables.html) | `NATURAL JOIN` across tables that share a key, then filtering the result | countries, geoloc, coastlines |

One of the queries, from the films lab:

```sql
SELECT * FROM movies
WHERE revenue < budget;
```

The pivot-table labs that go with these are in [data-science-projects](https://github.com/LEONARD-CCNA/data-science-projects). My newer work is at [leonard-ccna.github.io](https://leonard-ccna.github.io).
