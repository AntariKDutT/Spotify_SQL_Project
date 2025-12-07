# 🎵 Spotify Music Data Analysis Using SQL

<img width="2560" height="770" alt="image" src="https://github.com/user-attachments/assets/dba70ba3-e78b-4b51-b2ef-2263260cf3db" />

<p align="center">

[![SQL](https://img.shields.io/badge/Language-SQL-red?style=for-the-badge)]()
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-blue?style=for-the-badge)]()
[![Project](https://img.shields.io/badge/Status-Completed-green?style=for-the-badge)]()
[![Dataset](https://img.shields.io/badge/Dataset-Spotify-orange?style=for-the-badge)]()

</p>

---

## 📌 Table of Contents

1. [Overview](#overview)
2. [Objectives](#objectives)
3. [Dataset](#dataset)
4. [Schema](#schema)
5. [ER Diagram](#er-diagram)
6. [EDA](#eda-exploratory-data-analysis)
7. [Data Analysis](#data-analysis)
8. [Findings & Insights](#findings-and-insights)
9. [Author](#author)

---

## 📘 Overview

This project performs a **comprehensive SQL-based analysis on Spotify track metadata**, including audio features, streaming data, engagement metrics, and platform performance.

Using **PostgreSQL**, this project covers:

✔ Stream analysis
✔ Artist and album performance
✔ Audio feature statistics (energy, danceability, liveness)
✔ Window function analytics
✔ Track popularity and platform comparison
✔ Cumulative metrics

Each business question includes a **clear SQL query & meaningful output**.

---

## 🎯 Objectives

* Explore dataset structure & performance metrics
* Analyze track popularity across platforms
* Discover artist patterns (most tracks, most views, etc.)
* Study audio features & compute insights
* Use **window functions**, **CTEs**, & **aggregate functions**
* Build a full-fledged SQL portfolio project

---

## 📁 Dataset

The dataset contains:

* Artist & Album metadata
* Audio features like danceability, energy, loudness, valence, etc.
* Platform stream counts (YouTube vs Spotify)
* Engagement metrics (likes, comments, views)

---

## 🏛 Schema

```sql
DROP TABLE IF EXISTS spotify;
CREATE TABLE spotify (
    artist VARCHAR(255),
    track VARCHAR(255),
    album VARCHAR(255),
    album_type VARCHAR(50),
    danceability FLOAT,
    energy FLOAT,
    loudness FLOAT,
    speechiness FLOAT,
    acousticness FLOAT,
    instrumentalness FLOAT,
    liveness FLOAT,
    valence FLOAT,
    tempo FLOAT,
    duration_min FLOAT,
    title VARCHAR(255),
    channel VARCHAR(255),
    views FLOAT,
    likes BIGINT,
    comments BIGINT,
    licensed BOOLEAN,
    official_video BOOLEAN,
    stream BIGINT,
    energy_liveness FLOAT,
    most_played_on VARCHAR(50)
);
```

---

# 🗺 ER Diagram

A conceptual ER diagram to represent normalized relationships:

```mermaid
erDiagram

    SPOTIFY {
        VARCHAR artist
        VARCHAR track
        VARCHAR album
        VARCHAR album_type
        FLOAT danceability
        FLOAT energy
        FLOAT loudness
        FLOAT speechiness
        FLOAT acousticness
        FLOAT instrumentalness
        FLOAT liveness
        FLOAT valence
        FLOAT tempo
        FLOAT duration_min
        VARCHAR channel
        FLOAT views
        BIGINT likes
        BIGINT comments
        BOOLEAN licensed
        BOOLEAN official_video
        BIGINT stream
        VARCHAR most_played_on
    }

    ARTIST {
        INT artist_id PK
        VARCHAR artist_name
    }

    ALBUM {
        INT album_id PK
        VARCHAR album_name
    }

    PLATFORM {
        INT platform_id PK
        VARCHAR platform_name
    }

    SPOTIFY ||--o{ ARTIST : by
    SPOTIFY ||--o{ ALBUM : contains
    SPOTIFY ||--o{ PLATFORM : streamed_on
```

---

# 🔍 EDA (Exploratory Data Analysis)

```sql
SELECT COUNT(*) FROM spotify;

SELECT COUNT(DISTINCT artist) FROM spotify;

SELECT COUNT(DISTINCT album) FROM spotify;

SELECT DISTINCT album_type FROM spotify;

SELECT MAX(duration_min) FROM spotify;

SELECT MIN(duration_min) FROM spotify;

SELECT * FROM spotify WHERE duration_min = 0;

DELETE FROM spotify
WHERE duration_min = 0;

SELECT * FROM spotify
WHERE duration_min = 0;

SELECT DISTINCT most_played_on FROM spotify;
```

---

# 📊 Data Analysis

Below are all queries performed for deeper insights:

---

### ⭐ Tracks with more than **1 billion streams**

```sql
SELECT * 
FROM spotify
WHERE stream > 1000000000;
```

---

### ⭐ List all albums with their respective artists

```sql
SELECT album, artist 
FROM spotify;
```

---

### ⭐ Total number of comments on licensed tracks

```sql
SELECT SUM(comments) AS total_comments
FROM spotify 
WHERE licensed = 'true';
```

---

### ⭐ Tracks with album type = "single"

```sql
SELECT *
FROM spotify
WHERE album_type = 'single';
```

---

### ⭐ Total number of tracks by each artist

```sql
SELECT artist, COUNT(*) AS total_tracks
FROM spotify
GROUP BY artist
ORDER BY total_tracks;
```

---

### ⭐ Average danceability per album

```sql
SELECT album, AVG(danceability) AS avg_danceability
FROM spotify
GROUP BY album
ORDER BY avg_danceability DESC;
```

---

### ⭐ Top 5 highest energy tracks

```sql
SELECT track, energy
FROM spotify
ORDER BY energy DESC
LIMIT 5;
```

---

### ⭐ Tracks with views & likes where official video = TRUE

```sql
SELECT track, views, likes
FROM spotify
WHERE official_video = 'true';
```

---

### ⭐ Total views per track grouped by album

```sql
SELECT album, track, SUM(views) AS total_views
FROM spotify
GROUP BY album, track
ORDER BY total_views DESC;
```

---

### ⭐ Tracks streamed more on Spotify than YouTube

```sql
SELECT track
FROM (
    SELECT 
        track,
        COALESCE(SUM(CASE WHEN most_played_on = 'Spotify' THEN stream END), 0) AS streamed_on_spotify,
        COALESCE(SUM(CASE WHEN most_played_on = 'Youtube' THEN stream END), 0) AS streamed_on_youtube
    FROM spotify
    GROUP BY track
) t1
WHERE streamed_on_spotify > streamed_on_youtube
  AND streamed_on_youtube != 0;
```

---

### ⭐ Top 3 most-viewed tracks per artist (Window Function)

```sql
SELECT artist, track, views, ranking
FROM (
    SELECT 
        artist,
        track,
        views,
        DENSE_RANK() OVER (PARTITION BY artist ORDER BY views DESC) AS ranking
    FROM spotify
) t1
WHERE ranking <= 3;
```

---

### ⭐ Tracks with above-average liveness

```sql
SELECT * 
FROM spotify
WHERE liveness >= (SELECT AVG(liveness) FROM spotify);
```

---

### ⭐ Difference between max & min energy in each album (CTE)

```sql
WITH new_table AS (
    SELECT 
        album,
        MAX(energy) AS max_energy,
        MIN(energy) AS min_energy
    FROM spotify
    GROUP BY album
)
SELECT 
    album,
    ROUND((max_energy - min_energy)::NUMERIC, 3) AS delta
FROM new_table;
```

---

### ⭐ Energy-to-liveness ratio > 1.2

```sql
SELECT track, energy, liveness
FROM spotify
WHERE energy / liveness > 1.2;
```

---

### ⭐ Cumulative likes by album (Window Function)

```sql
WITH album_stats AS (
    SELECT 
        album,
        SUM(likes) AS total_likes,
        SUM(views) AS total_views
    FROM spotify
    GROUP BY album
)
SELECT 
    album,
    total_likes,
    total_views,
    SUM(total_likes) OVER (ORDER BY total_views DESC) AS cumulative_likes
FROM album_stats
ORDER BY total_views DESC;
```

---

# 📊 Findings and Insights

### ✔ Tracks with higher energy correlate with high popularity

### ✔ Albums show strong variation in danceability and energy

### ✔ Some artists dominate viewership across platforms

### ✔ Window functions provide deep ranking-based insights

### ✔ Spotify-only dominant streams indicate platform preference

---

# 🧑‍💻 Author

### **Antarik Dutt**

📧 **Email:**
**[antarik.dutt@gmail.com](mailto:antarik.dutt@gmail.com)**

🔗 **LinkedIn:**
**[https://www.linkedin.com/in/antarik-dutt-b96181210](https://www.linkedin.com/in/antarik-dutt-b96181210)**

---

If you'd like, I can also:

✅ Generate GitHub repository folder structure
✅ Add a project logo
✅ Add a "How to Run" section
✅ Add summary tables or visuals

Just tell me **“add more sections”** or **“generate visuals”**!
