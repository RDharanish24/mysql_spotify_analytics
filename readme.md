# 🎵 Spotify Track Data to MySQL Database

This project fetches song details from the **Spotify API** and stores them in a **MySQL database** for analysis.  
It uses the `spotipy` library to communicate with Spotify and `mysql-connector-python` to interact with MySQL.

---

## 🚀 Features

- Fetch track details (Name, Artist, Album, Popularity, Duration)
- Store them automatically in a MySQL table
- Query and analyze songs (most popular, longest duration, etc.)
- Works with a list of Spotify track URLs in a text file

---

## 🧰 Requirements

Install all dependencies with:

```bash
pip install -r requirements.txt
