Car Recommendation system :

Overview

The AI Powered Car Rental System is a smart web-based platform that allows users to search, view, and rent cars online while receiving personalized car recommendations using machine learning techniques.

The system improves the traditional rental process by providing an intelligent recommendation engine that suggests suitable cars based on user preferences, historical booking data, and behavioral patterns.

This platform helps users quickly find the most appropriate vehicle and enhances the overall customer experience through automation and data-driven insights.

Key Features

1. User-friendly web interface for browsing and renting cars

2. AI-powered recommendation system

3. Personalized car suggestions based on user preferences

4. Efficient car availability management

5. Smart filtering of cars based on category, price, and ratings

6. Secure backend API integration

7. Database-driven car and user information storage

Project Objectives

The main objectives of this project are:
1. To develop a fully functional car rental web application

2. To integrate machine learning-based recommendation algorithms

3. To improve user experience through personalized car suggestions

4. To automate the car rental management process

5. To provide a scalable platform for future intelligent features

System Architecture

The system consists of three major layers:

1. Frontend

The frontend provides the user interface where customers can browse available cars, view recommendations, and book vehicles.

Technologies used: Streamlit - HTML/CSS (via Streamlit components)

2. Backend

The backend handles API requests, business logic, and communication between the frontend, database, and recommendation engine.

Technologies used:Flask (Python backend framework)

3. Database

The database stores information about:

1. Users

2. Cars

3. Bookings

Technology used:MongoDB (NoSQL database)

Recommendation System

The intelligent recommendation module suggests cars to users using machine learning techniques.

Two major approaches are implemented.

1. Content-Based Filtering (CBF)

Content-based filtering recommends cars based on similar features of cars that the user previously interacted with.

How it Works

Each car has attributes such as:

1. Car type

2. Price

3. Fuel type

4. Brand

A feature vector is created for every car.

Cosine similarity is calculated between cars.

Cars with the highest similarity scores are recommended.

2. Collaborative Filtering (CF)

Collaborative filtering recommends cars based on user interaction patterns.

Instead of relying on car features, it uses user behavior and ratings.

Method Used

1. Matrix Factorization using Alternating Least Squares (ALS)

2. ALS Model

Used for collaborative filtering.

Function:

1. Factorizes the user-item matrix

2. Learns latent factors for users and cars

2. Similarity Model

Used for content-based filtering.

Technique used:

1. Cosine Similarity

This model finds cars that are most similar to the cars previously selected by the user.

2. Data Processing

The dataset is processed using Pandas for:

3. Data cleaning

Feature extraction

Matrix creation

Recommendation computations


Recommendation engine processes user preferences

Model generates personalized car recommendations

Recommended cars are displayed on the dashboard
