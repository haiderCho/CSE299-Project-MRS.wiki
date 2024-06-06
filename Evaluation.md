Evaluation assesses the system's performance, accuracy, and user satisfaction. It highlights the strengths and weaknesses of the system, providing insights for potential improvements. 

The evaluation metrics necessary to assess the performance of the recommender system include:

### 1. Quantitative Metrics

#### Accuracy Metrics
- **Precision**: The ratio of relevant recommendations to the total recommendations made. Higher precision means fewer irrelevant items are recommended.
$$\text{Precision} = \frac{|\{relevant\ items\} \cap \{recommended\ items\}|}{|\{recommended\ items\}|}$$

- **Recall**: The ratio of relevant recommendations to the total relevant items available. Higher recall means more relevant items are being recommended.
$$\text{Recall} = \frac{|\{relevant\ items\} \cap \{recommended\ items\}|}{|\{relevant\ items\}|}$$

- **F1-Score**: The harmonic mean of precision and recall. It provides a balance between the two metrics.
$$F1 = 2 \cdot \frac{\text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}}$$

- **Mean Average Precision (MAP)**: The mean of the average precision scores for all users. It considers the order of recommendations.
$$MAP = \frac{1}{|U|} \sum_{u \in U} \text{Average Precision}(u)$$

- **Mean Reciprocal Rank (MRR)**: The average of the reciprocal ranks of the first relevant item in the recommended list for all users.
$$MRR = \frac{1}{|U|} \sum_{i=1}^{|U|} \frac{1}{rank_i}$$

#### Ranking Metrics
- **Normalized Discounted Cumulative Gain (NDCG)**: Measures the ranking quality of the recommendations by considering the position of relevant items.
$$NDCG = \frac{DCG}{IDCG}$$
  where \( DCG \) (Discounted Cumulative Gain) is:
$$DCG = \sum_{i=1}^{|R|} \frac{2^{rel_i} - 1}{\log_2(i + 1)}$$
  and \( IDCG \) is the ideal DCG, i.e., the DCG for the perfect ranking.

- **Hit Rate**: The fraction of users for whom at least one relevant item is present in the recommended list.

#### Error Metrics
- **Root Mean Squared Error (RMSE)**: Measures the average magnitude of errors between predicted and actual ratings.
  $$
  RMSE = \sqrt{\frac{1}{N} \sum_{i=1}^{N} (pred_i - actual_i)^2}
  $$

- **Mean Absolute Error (MAE)**: The average of the absolute differences between predicted and actual ratings.
  
  $$MAE = \frac{1}{N} \sum_{i=1}^{N} |pred_i - actual_i|$$
  
### 2. Qualitative Metrics

- **User Satisfaction**: Often gathered through surveys or feedback, measuring how satisfied users are with the recommendations.
- **User Engagement**: Metrics like click-through rate (CTR), time spent on recommended content, or interaction rate with recommended items.
- **Diversity**: Evaluates how varied the recommendations are, ensuring that the system does not recommend too many similar items.
- **Novelty**: Measures the ability of the system to recommend items that the user might not have discovered otherwise.
- **Serendipity**: The extent to which the recommendations pleasantly surprise the user by suggesting unexpected but relevant items.

### 3. A/B Testing

- **A/B Testing**: Comparing the performance of the recommendation system against a baseline or another version by splitting the user base into different groups. Metrics to measure in A/B tests include conversion rate, engagement, and retention.


All the metrics presented are derived from user interactions and feedback. However, due to the limitations of our dataset, we were unable to evaluate our system comprehensively and satisfactorily.

Given enough time, resources and access here's a plan to collect relevant user data for the recommender system.

## Plan for User Data Collection 
### Step 1: User Interaction Data Collection

**Pilot Testing Phase:**   
1. **Selection of Users:**  
    - Choose a group of users who regularly use the system you are evaluating.
    - Invite these users to participate in a pilot testing phase.
2. **Testing Period:**  
    - Provide access to the recommender system.
    - Ask users to interact with the system over a specified period (e.g., two weeks).

**Interaction Logging:**   
1. **Log User Interactions:**
    - Record the songs or items users search for and select as input.
    - Track the recommendations users click on.
    - Monitor the time spent engaging with each recommended item.
    - Log any skips or replays of recommended items.

**Automated Feedback Collection:**   
1. **Prompt for Feedback:**
    - After each interaction session, prompt users with a quick feedback form.
    - Request users to rate the relevance of the recommendations on a scale of 1 to 5.
    - Encourage users to provide brief comments on why they found a recommendation relevant or irrelevant.

### Step 2: Qualitative User Feedback Collection

**Surveys:**  
1. **Detailed Survey Post-Testing:**
    - At the end of the testing period, ask users to complete a detailed survey.
    - Include questions on overall satisfaction, specific likes or dislikes, and suggestions for improvement.
    - Request ratings on various parameters such as relevance, diversity, and novelty.

**Focus Groups:**  
1. **Conduct Focus Group Discussions:**
    - Organize small focus group discussions to gather in-depth feedback.
    - Encourage participants to discuss their experiences, share specific examples of recommendations they liked or disliked, and suggest enhancements.

### Step 3: Data Analysis

**Quantitative Analysis:**
1. **Analyze Ratings and Logs:**
    - Calculate precision, recall, F1-score, MRR, and MAP@K using the collected data.
    - Compare the recommended items to a predefined set of relevant items based on user profiles and interactions.

**Qualitative Analysis:**
1. **Categorize and Analyze Feedback:**
    - Categorize comments from automated feedback forms and survey responses to identify common themes and insights.
    - Transcribe and analyze feedback from focus groups to extract key points and actionable suggestions.

### Summary of User Interaction and Feedback Collection

By combining quantitative and qualitative methods, you can gain a comprehensive understanding of user interactions and perceptions of the recommender system's performance. This structured approach ensures the evaluation is grounded in real user experiences, covering both statistical performance metrics and user sentiment.

Gathering detailed interaction data and soliciting user feedback through multiple channels allows for identifying strengths and areas for improvement, leading to actionable insights for enhancing the recommender system.