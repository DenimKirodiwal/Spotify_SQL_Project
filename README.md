# Spotify Music Data Analysis using SQL 

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/bf6e7d11-dd3a-4c5d-945e-0efd681bac64" />

## 📌 Overview
This project presents a **comprehensive analysis of Spotify’s music dataset** using **PostgreSQL (pgAdmin 4)**.  
The main objective is to extract meaningful insights, answer key business questions, and explore data-driven trends about **artists, tracks, albums, and listener engagement**.  

---

## 🎯 Objectives
- Identify tracks with **over 1 billion streams**.  
- Analyze **total comments** on licensed tracks.  
- Count the **number of tracks per artist**.  
- Calculate the **average danceability** across albums.  
- Find the **top 5 tracks with highest energy levels**.  
- Compare **YouTube vs Spotify streaming performance**.  
- Explore **views and likes for official videos**.  
- Detect tracks with **above-average liveness scores**.  
- Provide overall insights into **audience engagement & music trends**.  

---

## 📂 Dataset
- **Source:** [Kaggle - Spotify Dataset](https://www.kaggle.com/)  
- **Description:** The dataset contains detailed track-level and engagement information such as:  
  - Artist, Track, Album, Album Type  
  - Danceability, Energy, Loudness, Speechiness  
  - Acousticness, Instrumentalness, Liveness, Valence, Tempo  
  - Duration, Channel, Views, Likes, Comments  
  - Licensed, Official Video, Streams, Platform popularity  

---

## 🗄️ Database Schema
```sql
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

## 🔍 Findings & Insights
- **High-Stream Tracks**: Identified songs surpassing the **1B+ stream milestone**.  
- **Artist Dominance**: Highlighted artists with the **largest number of tracks**.  
- **Danceability & Energy Trends**: Found that **high-energy and highly danceable tracks** rank among the most popular.  
- **Platform Comparison**: Some songs perform better on **Spotify**, while others dominate **YouTube**.  
- **Audience Engagement**: Official videos generate massive **views, likes, and comments**, reflecting fan interaction.  
- **Liveness Factor**: Certain tracks stand out for their **strong live-performance attributes**.  

This SQL analysis provides **valuable insights into music streaming trends, audience behavior, and platform-specific content strategy**.  

---

## ⚙️ Tools & Technologies
- **Database**: PostgreSQL (pgAdmin 4)  
- **Language**: SQL  
- **Platform**: Windows 11  
- **Dataset Source**: Kaggle  

---

## 🚀 How to Run the Project
1. Install **PostgreSQL and pgAdmin**.  
2. Download the **Spotify dataset** from Kaggle.  
3. Create the `spotify` table using the provided schema.  
4. Import the dataset into the table.  
5. Run the **SQL queries** to perform analysis and extract insights.  

---

## 📬 Contact
**Feel free to connect if you have any suggestions or feedback!**  

- 👤 **Author**: Denim Karodiwal  
- 📧 **Email**: rajnikarodiwal@gmail.com  
- 🌐 **GitHub**: [@DenimKirodiwal](https://github.com/DenimKirodiwal)  
