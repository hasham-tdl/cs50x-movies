# Movies — SQL Query Set

**13 SQL queries against an IMDb-derived database of movies, directors, actors, and ratings — ranging from simple selects to multi-table joins.**

## What It Does

Each `.sql` file answers one question about the movie database:

| File | Query |
|------|-------|
| `1.sql` | All movies released in 2008 |
| `2.sql` | Birth year of Emma Stone |
| `3.sql` | All movies released after 2018, alphabetically |
| `4.sql` | Movies with rating ≥ 9.0 |
| `5.sql` | Movies starring Johnny Depp and Helena Bonham Carter |
| `6.sql` | Actors in 2010 movies, by birth year |
| `7.sql` | All movies and their ratings, sorted by rating desc |
| `8.sql` | Movies with ratings ≥ 8, directed by Chazelle or Spielberg |
| `9.sql` | Unique years in which Ken Watanabe starred in a movie |
| `10.sql` | Movies in which both Bradley Cooper and Jennifer Lawrence starred |
| `11.sql` | Distinct names of everyone who directed a movie starring Chadwick Boseman |
| `12.sql` | Titles of all movies in which both Helena Bonham Carter and Johnny Depp starred |
| `13.sql` | People who starred in movies in which Kevin Bacon (born 1958) also starred |

## Tech Stack

`SQL` · `SQLite` · Joins · Subqueries · `INTERSECT` · `DISTINCT`

## The Hard Part

Query 13 (co-stars of Kevin Bacon) requires finding all movie IDs Kevin Bacon appears in, then finding all people in those movies, excluding Kevin Bacon himself — using nested `SELECT ... WHERE person_id IN (SELECT ...)` to chain the lookup across the `stars` join table.

---
*CS50x — Week 7: SQL*
