# Mini-Project-API-and-Web-Data-Scraping-Part-1-
Week 9: Mini Project: API and Web Data Scraping (Part 1)


API-Football (or Kaggle API using)

Task: Make a request to https://v3.football.api-sports.io/fixtures?team=42&season=2023 (Fixtures 2020-2026).

Confirm you can extract at least 100+ rows (one per match).

Website choice: [Soccerstats](https://www.soccerstats.com/latest.asp?league=england) English Premier Leage Table page

Confirm you can load a DataFrame with GF/GA/GD (Goals For / Goals Against / Goal Difference).

Document:

Why you paired API-Football + [Soccerstats](https://www.soccerstats.com/latest.asp?league=england).

What first dataset you pulled.

What HTML structure you’ll scrape.

1–2 mini-questions you’ll explore.

Business Questions & Hypotheses (Premier League / Arsenal focus)

1. Goals For & Against

Question: Does having a higher Goals For vs Goals Against ratio strongly predict winning the league?

Hypothesis: Teams with the highest GF/GA ratio are significantly more likely to finish top 3.

Data:

API-Football (easy, structured JSON): goals for/against per match/season.

Scrape: SoccerSTATS
 (league tables, form).
