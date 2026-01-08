# Problem Statement 1:
# 1. API Data Retrieval & Storage
To begin with, I would first check the API response to understand how the data is structured and which fields are actually relevant for storage.This helps me avoid storing unnecessary information and keeps the database simple.

I would then use Python to fetch the data from the API and store only the required attributes such as title, author, and publication year in a local SQLite database. I chose SQLite because it does not require any additional setup, works well for local testing, and is sufficient for handling small to medium datasets.

To confirm that the process works correctly, I would query the database after insertion and display the stored records. Seeing the data successfully retrieved from the database gives me confidence that the end-to-end flow from API call to database storage is functioning as expected.


# 2. Data Processing & Visualization
After fetching the student score data from the API, the first thing I would do is calculate the average score to get a quick sense of the overall performance of the group. A single value like the average helps me understand whether the results are generally strong,average or below expectations.

Instead of relying only on numbers, I prefer to visualize the data because it makes comparison much easier. By plotting the scores in a bar chart, I can quickly see how individual students are performing relative to each other and to the average score.

From my experience working with data during internships and projects, visualizations often reveal trends or outliers that are not obvious when looking at raw data alone.


# 3. CSV Data Import to SQLite
# Python Script:

import csv
import sqlite3

# Connect to SQLite database
connection = sqlite3.connect("users.db")
cursor = connection.cursor()

# Create table to store user information
cursor.execute("""
CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT,
    email TEXT
)
""")

# Read data from CSV file and insert into database
with open("users.csv", "r") as file:
    reader = csv.DictReader(file)
    for row in reader:
        cursor.execute(
            "INSERT INTO users (name, email) VALUES (?, ?)",
            (row["name"], row["email"])
        )

# Commit changes and close connection
connection.commit()
connection.close()

I kept the script simple and readable to focus on the core requirement of reading data from a CSV file and inserting it into a SQLite database.This approach reflects how I usually build small data ingestion scripts starting with clarity and correctness before adding complexity if required.


# 4. Most Complex Python Code

# GitHub Link: https://github.com/Yogeswaran-94/EcoFriend-AI.git

EcoFriend AI is the most complex Python project I have worked on so far. I built it as a personal sustainability assistant using Streamlit and locally hosted language models. The application allows users to ask questions related to eco-friendly living and receive AI-generated guidance in their preferred language.

From a Python perspective, this project required integrating multiple components such as user input handling, AI model interaction, language detection and translation, and response generation within a single workflow. I structured the code to keep the logic modular and readable.

# 5. Most Complex Database Code

# GitHub Link: https://github.com/Yogeswaran-94/RailSathiBE-Docker.git

This project represents my most complex work involving databases and backend integration.It is a Django-based backend application that uses PostgreSQL as the primary database and is fully containerized using Docker and Docker Compose.

In this project, I worked with database migrations, Django ORM models, and Django Admin to manage and interact with application data. I also handled database configuration using environment variables and ensured smooth interaction between the Django application and PostgreSQL within a containerized setup.
