## Problem Statement

- Users face difficulty in discovering new music from a vast library of songs.
- Existing music platforms often fail to provide tailored recommendations based on individual preferences.


## Expected Outcome

- Develop a robust music recommender system similar to Spotify's, enhancing user experience and engagement.
- Personalized playlists and song recommendations based on user preferences, behaviour, and historical data.
- Improved user satisfaction and increased retention by delivering a more tailored and enjoyable music discovery experience.


## Methodology

**1.  Data Collection:**
- Obtain a diverse dataset from various sources, including user listening history, explicit feedback (likes/dislikes), playlists, and song features.
- Consider API access to music databases or collaborate with existing platforms for data sharing.

**2.  Data Preprocessing:**
- Handle missing or inconsistent data, ensuring data quality.
- Normalize numerical features and encode categorical variables.
- Split the dataset into training and testing sets.

**3.  User Profiling:**
- Build user profiles based on historical data, considering factors like preferred genres, favourite artists, play frequency, and temporal patterns.
- Implement techniques like TF-IDF (Term Frequency-Inverse Document Frequency) for feature extraction from textual data (e.g., playlist descriptions).

**4.  Content-Based Filtering:**
- Extract relevant features from songs (genre, tempo, artist, etc.).
- Use cosine similarity or other distance metrics to recommend songs similar to a user's historical preferences.
- Implement algorithms such as TF-IDF for textual information (e.g., song lyrics).

**5.  Collaborative Filtering:**
- Explore user-based collaborative filtering by identifying users with similar preferences.
- Implement item-based collaborative filtering by finding similarities between songs.
- Experiment with matrix factorization techniques like Singular Value Decomposition (SVD) or Alternating Least Squares (ALS).

**6.  Hybrid Models:**
- Combine content-based and collaborative filtering results using techniques like weighted averaging or stacking.
- Fine-tune hybrid models to achieve optimal performance.

**7.  Real-Time Recommendation Engine:**
- Implement a streaming recommendation engine for real-time suggestions.
- Use algorithms optimized for low-latency responses, such as online learning methods.

**8.  User Interface Integration:**
- Design an intuitive user interface that seamlessly integrates recommendations into the music streaming platform.
- Implement features like "Discover Weekly" playlists for a personalized touch.

![methodology](https://github.com/haiderCho/CSE299-Project-MRS/assets/117144478/ed01d242-7848-4fdc-8bce-1702948c5b2a)


## Feature List

  |             User-Related Features            |  Song-Related Features  |    Interaction Features   |
  | -------------------------------------------- | ----------------------- | ------------------------- |
  |  Historical listening patterns               |          Genre          |  Play count               |
  |  User preferences (explicit likes/dislikes)  |          Artist         |  Recent activity          |
  |  Playlists created and followed              |          Tempo          |  Seasonal patterns        |
  |  User demographics (age, location, etc.)     |          Mood           |  Time of day preferences  |


## Dataset

Kaggle


## Tech Stack

- Python
- Jupyter Notebook
- VS Code
- Google Colab
- Github