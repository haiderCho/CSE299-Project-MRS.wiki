## Data Collection
The data collection process involves authenticating with the Spotify API and extracting data from various playlists. The primary steps include:
1. **API Authentication**: Using client credentials to obtain an access token from Spotify.
2. **Data Extraction**: Retrieving track information, including audio features, album details, and popularity metrics from selected playlists.

##### Code Snippet for API Authentication:
```python
import requests
import base64

CLIENT_ID = 'your_client_id'
CLIENT_SECRET = 'your_client_secret'
client_credentials = f"{CLIENT_ID}:{CLIENT_SECRET}"
client_credentials_base64 = base64.b64encode(client_credentials.encode())

token_url = 'https://accounts.spotify.com/api/token'
headers = {'Authorization': f'Basic {client_credentials_base64.decode()}'}
data = {'grant_type': 'client_credentials'}
response = requests.post(token_url, data=data, headers=headers)
access_token = response.json()['access_token']
```

##### Code Snippet for Data Extraction:
```python
import pandas as pd
import spotipy
from spotipy.oauth2 import SpotifyOAuth

def get_playlist_data(playlist_id, access_token):
    sp = spotipy.Spotify(auth=access_token)
    playlist_tracks = sp.playlist_tracks(playlist_id, fields='items(track(id, name, artists, album(id, name)))')
    music_data = []
    for track_info in playlist_tracks['items']:
        track = track_info['track']
        track_data = {
            'Track Name': track['name'],
            'Artists': ', '.join([artist['name'] for artist in track['artists']]),
            'Album Name': track['album']['name'],
            'Album ID': track['album']['id'],
            'Track ID': track['id'],
            'Popularity': track.get('popularity', None),
            'Release Date': track['album'].get('release_date', None),
            'Duration (ms)': track.get('duration_ms', None),
            'Explicit': track.get('explicit', None),
            'External URLs': track['external_urls'].get('spotify', None),
            'Danceability': track['audio_features'].get('danceability', None),
            'Energy': track['audio_features'].get('energy', None),
            'Key': track['audio_features'].get('key', None),
            'Loudness': track['audio_features'].get('loudness', None),
            'Mode': track['audio_features'].get('mode', None),
            'Speechiness': track['audio_features'].get('speechiness', None),
            'Acousticness': track['audio_features'].get('acousticness', None),
            'Instrumentalness': track['audio_features'].get('instrumentalness', None),
            'Liveness': track['audio_features'].get('liveness', None),
            'Valence': track['audio_features'].get('valence', None),
            'Tempo': track['audio_features'].get('tempo', None),
        }
        music_data.append(track_data)
    return pd.DataFrame(music_data)
```
### Dataset Details

The dataset used for the Spotify Recommender System project is sourced from the Spotify Web API. It includes a variety of features and metadata for a comprehensive set of tracks. Below are the details of the dataset:

#### Data Source
- **Spotify Web API**: The primary source for the dataset, which provides extensive information about tracks, artists, albums, and audio features.

#### Dataset Components

1. **Track Metadata:**
   - **Track ID**: Unique identifier for each track.
   - **Track Name**: The name of the track.
   - **Artists**: List of artists associated with the track.
   - **Album**: The album to which the track belongs.
   - **Release Date**: The release date of the track or album.
   - **Duration**: The length of the track in milliseconds.
   - **Popularity**: A popularity score (0-100) based on Spotify's algorithm considering play counts and recent plays.

2. **Audio Features:**
   - **Danceability**: Describes how suitable a track is for dancing based on tempo, rhythm stability, beat strength, and overall regularity (0.0 to 1.0).
   - **Energy**: Measure of intensity and activity (0.0 to 1.0). Higher energy tracks feel fast, loud, and noisy.
   - **Key**: The key in which the track is played (integer value representing musical keys).
   - **Loudness**: The overall loudness of the track in decibels (dB).
   - **Mode**: Mode of the track, indicating major (1) or minor (0) scales.
   - **Speechiness**: The presence of spoken words in a track (0.0 to 1.0).
   - **Acousticness**: The confidence measure of whether the track is acoustic (0.0 to 1.0).
   - **Instrumentalness**: Predicts whether a track contains no vocals (0.0 to 1.0).
   - **Liveness**: The presence of a live audience in the recording (0.0 to 1.0).
   - **Valence**: Describes the musical positiveness conveyed by a track (0.0 to 1.0).
   - **Tempo**: The speed of the track in beats per minute (BPM).

3. **Playlist Information:**
   - **Playlist ID**: Unique identifier for each playlist.
   - **Playlist Name**: The name of the playlist.
   - **Playlist Description**: A brief description of the playlist.
   - **Number of Tracks**: Total number of tracks in the playlist.
   - **Curator**: The user or entity that created the playlist.

#### Data Collection Process

1. **API Requests:**
   - The Spotify Web API was queried to retrieve data for tracks, artists, albums, and playlists.
   - Endpoints such as `/tracks`, `/audio-features`, `/albums`, and `/playlists` were utilized.

2. **Normalization and Preprocessing:**
   - Data was normalized using Min-Max scaling to ensure consistency across features.
   - Missing values were handled by imputation or exclusion, depending on the feature's importance.

3. **Storage:**
   - The collected data was stored in a structured format, such as CSV or a database, to facilitate efficient processing and retrieval.
   - JSON format was used for initial API responses, which were then converted into tabular formats for analysis.

#### Summary of Dataset Characteristics

- **Volume**: The dataset includes thousands of tracks and their associated features, providing a broad and diverse set of data points for analysis.
- **Variety**: A wide range of audio features and metadata ensures comprehensive coverage of track characteristics.
- **Veracity**: Data quality is maintained through normalization and careful handling of missing values.
- **Velocity**: While the dataset is static for this project, real-time data fetching can be integrated for up-to-date recommendations.

The dataset's richness and variety make it well-suited for building a robust recommender system, allowing the model to capture nuanced patterns in user preferences and track characteristics.

## Data Preprocessing
Data preprocessing is crucial for ensuring the features used in the recommendation system are uniform and suitable for machine learning algorithms. This involves:
1. **Normalization**: Using Min-Max scaling to normalize the range of features like danceability, energy, loudness, and tempo.
2. **Handling Missing Values**: Addressing any missing values in the dataset to avoid errors in the recommendation algorithms.

##### Code Snippet for Feature Normalization:
```python
from sklearn.preprocessing import MinMaxScaler
scaler = MinMaxScaler()
music_features = music_df[['Danceability', 'Energy', 'Key', 
                           'Loudness', 'Mode', 'Speechiness', 'Acousticness',
                           'Instrumentalness', 'Liveness', 'Valence', 'Tempo']].values
music_features_scaled = scaler.fit_transform(music_features)
```

## Recommendation Algorithms
The recommender system employs two main types of algorithms:
1. **Content-Based Filtering**: This method recommends songs that are similar to a given input song based on their features. It calculates the cosine similarity between the features of the input song and all other songs in the dataset.
2. **Hybrid Method**: Combines content-based filtering with popularity weighting. It enhances recommendations by considering both the similarity of song features and the popularity of the songs.

##### Code Snippet for Content-Based Filtering:
```python
from sklearn.metrics.pairwise import cosine_similarity

def content_based_recommendations(input_song_name, num_recommendations=10):
    if input_song_name not in music_df['Track Name'].values:
        print(f"'{input_song_name}' not found in the dataset.")
        return
    input_song_index = music_df[music_df['Track Name'] == input_song_name].index[0]
    similarity_scores = cosine_similarity([music_features_scaled[input_song_index]], music_features_scaled)
    similar_song_indices = similarity_scores.argsort()[0][::-1][1:num_recommendations + 1]
    return music_df.iloc[similar_song_indices][['Track Name', 'Artists', 'Album Name', 'Release Date', 'Popularity']]
```

##### Code Snippet for Hybrid Method:
```python
def hybrid_recommendations(input_song_name, num_recommendations=10, alpha=0.5):
    content_based_rec = content_based_recommendations(input_song_name, num_recommendations)
    popularity_score = music_df.loc[music_df['Track Name'] == input_song_name, 'Popularity'].values[0]
    weighted_popularity_score = popularity_score * calculate_weighted_popularity(music_df.loc[music_df['Track Name'] == input_song_name, 'Release Date'].values[0])
    input_song_data = {
                       'Track Name': [input_song_name], 
                       'Artists': [music_df.loc[music_df['Track Name'] == input_song_name, 'Artists'].values[0]], 
                       'Album Name': [music_df.loc[music_df['Track Name'] == input_song_name, 'Album Name'].values[0]], 
                       'Release Date': [music_df.loc[music_df['Track Name'] == input_song_name, 'Release Date'].values[0]], 
                       'Popularity': [weighted_popularity_score]
                      }
    input_song_df = pd.DataFrame(input_song_data)
    hybrid_recommendations = pd.concat([content_based_rec, input_song_df], ignore_index=True)
    return hybrid_recommendations.sort_values(by='Popularity', ascending=False).query("`Track Name` != @input_song_name")
```
## Implementation
##### Code Snippet for implementation:
```python
input_song_name = "Breaking the Habit"

cb_recommendations = content_based_recommendations(input_song_name, num_recommendations=10)
print(f"Content based recommended songs for '{input_song_name}':\n")
print(cb_recommendations.to_string(index=False))

print("\n \n")

h_recommendations = hybrid_recommendations(input_song_name, num_recommendations=10)
print(f"Hybrid recommended songs for '{input_song_name}':\n")
print(h_recommendations.to_string(index=False))
```
##### Sample Output for Content-Based Recommendations:
```
Content based recommended songs for 'Breaking the Habit':

               Track Name                    Artists                                                           Album Name    Release Date  Popularity
              Last Resort                 Papa Roach                                                               Infest      2001-04-25          82
    Weight Beneath My Sin    Five Finger Death Punch    The Wrong Side Of Heaven And The Righteous Side Of Hell, Volume 2      2013-11-18          38
        Bottom of The Top    Five Finger Death Punch                                                                   F8      2020-02-28          44
               In the End                Linkin Park                                        Hybrid Theory (Bonus Edition)            2000          88
               In the End                Linkin Park                                        Hybrid Theory (Bonus Edition)            2000          88
          CASTLE OF GLASS                Linkin Park                                                        LIVING THINGS      2012-06-19          74
                   Awaken                  Disturbed                                                              Believe      2002-09-16          48
Levitating (feat. DaBaby)           Dua Lipa, DaBaby                                            Levitating (feat. DaBaby)      2020-10-01          69
   Down with the Sickness                  Disturbed                                                         The Sickness      2000-03-07          78
```

##### Sample Output for Hybrid Recommendations:
```
Hybrid recommended songs for 'Breaking the Habit':

               Track Name                    Artists                                                           Album Name    Release Date  Popularity
               In the End                Linkin Park                                        Hybrid Theory (Bonus Edition)            2000        88.0
               In the End                Linkin Park                                        Hybrid Theory (Bonus Edition)            2000        88.0
              Last Resort                 Papa Roach                                                               Infest      2001-04-25        82.0
   Down with the Sickness                  Disturbed                                                         The Sickness      2000-03-07        78.0
          CASTLE OF GLASS                Linkin Park                                                        LIVING THINGS      2012-06-19        74.0
Levitating (feat. DaBaby)           Dua Lipa, DaBaby                                            Levitating (feat. DaBaby)      2020-10-01        69.0
                   Awaken                  Disturbed                                                              Believe      2002-09-16        48.0
        Bottom of The Top    Five Finger Death Punch                                                                   F8      2020-02-28        44.0
    Weight Beneath My Sin    Five Finger Death Punch    The Wrong Side Of Heaven And The Righteous Side Of Hell, Volume 2      2013-11-18        38.0
```
