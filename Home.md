# 1. Overview of Sentiment Analysis

## 1.1 Relevance to Banking Industry
Sentiment analysis is a branch of natural language processing (NLP) that involves analyzing text data to determine the sentiment expressed within it. In the banking industry, sentiment analysis plays a critical role in understanding customer feedback, opinions, and emotions towards banking products, services, and overall customer experience. Its relevance are listed, not to exhaustion, below:

Customer Feedback Analysis: Banks can use sentiment analysis to analyze customer reviews, comments, and social media posts to gauge customer satisfaction, identify strengths, weaknesses, and improve services. Positive and negative sentiments can indicate the bank’s strengths and weaknesses respectively.

Brand Reputation Management: Sentiment analysis helps banks monitor their brand reputation by tracking online conversations and sentiment trends. They can address negative sentiments promptly, mitigate reputation risks, and enhance brand perception.
Product and Service Improvement: Banks can identify common complaints, pain points, and preferences. This data guides them in improving existing products/services, launching new offerings, and tailoring solutions to meet customer needs.

Risk Management: Sentiment analysis can be applied in risk management to assess public sentiment towards financial markets, economic indicators, and regulatory changes. Banks can anticipate market reactions, identify potential risks, and make informed decisions.

Customer Experience Enhancement: Banks can personalize interactions, offer relevant solutions, and deliver superior customer experiences. Positive sentiment can lead to increased loyalty, retention, and positive word-of-mouth recommendations.

Compliance Monitoring: Sentiment analysis can aid banks in monitoring compliance-related discussions, detecting potential compliance breaches, and addressing regulatory concerns proactively.

Overall, sentiment analysis enables banks to gain valuable insights into customer sentiments, market trends, and brand perception, empowering them to make data-driven decisions, enhance customer relationships, and stay competitive in the financial industry.


# 2. Common Sentiment Analysis Practices
## 2.1 SA Tasks
The most common sentiment analysis task is to classify text based on polarity, from positive,neutral, to negative. This is often represented by a numeric scale (e.g. -1 to 1) or other predefined numeric scale that can express positive and negative numbers. A more advanced version of this task would be to go beyond just polarity, and move onto classifying emotions from a text (e.g. happy, angry, sad). One possible downside of classifying emotions, would be that this is a more subjective scale and is more sensitive based on the text’s original context. It will be important to acknowledge these downsides before using sentiment analysis on such texts. (E.g. This product is bad! v.s. This product is bad ass!)

## 2.2 SA Algorithms
There are many algorithms being used in sentiment analysis, with each of them having their own set of advantages and disadvantages.

The first algorithm, which is a rules or lexicon based approach. Rules are first created and then used to identify polarity from text data. For example, a list of negative words is created (E.g. “horrible”, “bad”, “worst”) and a list of positive words is created (E.g. “great”, “amazing”, “outstanding”). When texts are being processed, the algorithm will count the number of negative and positive words that appear in the text, and determine the overall sentiment based on whether the negative or positive word count is higher. This method is quick and easy to implement, but focuses only on words and may misinterpret meaning of texts by ignoring the way how certain words are phrased together. In the long term, the initial rules made need to be constantly updated and refined when dealing with more text data over time.

The second algorithm, which is an automated or machine-learning focused approach, relies on machine learning to understand sentiment of text data. This approach is often represented as a classification problem in machine learning, where a text is processed into a model, and a category is returned (e.g. positive, neutral, negative).

![How Does Sentiment Analysis Work](https://monkeylearn.com/static/30607381159c995d7e967c1f0530e50f/95a1e/how-does-sentiment-analysis-work%402x.webp)
(Image Credits: Monkey Learn)

A model is first given the known categories/tags of the training datasets. In the training process, the feature extractor will extract out features from the text data, transforming them into feature vectors. These vectors are then fed into the model to create a machine learning model. Methods used in this feature extraction include bag-of-words, representing texts by counting the frequency of the words that appear in them regardless of when they appeared. N-grams, where n is the number of words to be included in a given window that moves from start to end of the texts. (E.g. 2-gram or bigram has 2 words in the window, which then moves from start to end of a sentence one word at a time).

Afterwards, in the prediction process, text data that model has not been trained on before will undergo the same process, but now the model does not know the true categories of the text data, and will have to give predictions that will be assessed for accuracy in the end. 

![Bayes' Theorem](https://cdn1.byjus.com/wp-content/uploads/2020/10/Bayes-Theorem.png)
(Image Credits: Byjus)

Another algorithm used is the Naive Baynes method, borrowing the concept of conditional probability from statistics, which is the probability that event A occurs when event B occurs. It calculates the probability of which category the text belongs to, and returns the one with the highest probability.

Algorithms used in sentiment analysis are not limited to these common few, and it is also possible to combine these different algorithms to create a hybrid approach to utilise the benefits of these different approaches.

# 3. Tutorials
## 3.1 Pre-processing Customer Feedback/Review Data
There are various pre-processing techniques employed to prep customer feedback and review data for prediction. Multiple techniques will be used on the same text to pre-process the data. 

1) **Converting words to lowercase**:
   This ensures uniformity and makes sure the same words regardless of their case are interpreted the same by the model. For example, ‘Happy’ would be interpreted the same way as ‘happy’. This can be achieved using built in string methods such as `str.lower()`.

2) **Remove stopwords**:
   Another technique would be to remove stopwords. Stopwords are words which do not help in predicting the sentiments. These include words like ‘the’, ‘a’, ‘is’ and ‘there’ etc. The benefits of this process include increased computational efficiency as the model has fewer tokens and an increased focus on relevant information. To achieve this the NTLK library provides a list of stopwords for multiple languages to be reduced. SpaCy is another library that offers built-in support for removing stopwords. 

3) **Stemming and Lemmatization**:
   This technique involves finding the base form of the word. This means words like ‘walked’, ‘walking’, ‘walks’ will be reduced to ‘walk’. This can be done through the use of vocabulary and analysing word structure and grammar relations. This can be achieved through NTLK and SpaCy which offer stemmers and lemmatizers. 

4) **Handling emojis**:
   Customer review data may contain many emojis which the model cannot interpret. Emojis are useful in determining the sentiment of a given review. This technique involves converting emojis to the emotion they represent. To achieve this, we can use the emoji library in python which replaces emojis with text. 

5) **Part-of-Speech Tagging**:
   This helps to categorise each word into a part of speech (noun, verb, adjective etc). This is helpful for context analysis. This can be done through NTLK and SpaCy which offers part-of-speech tagging as part of the pipeline. 

6) **Tokenization**:
   Tokenization involves dividing the text into words, parts of words and punctuation. This is one of the most essential techniques as it allows the model to understand the context of words and phrases within a sentence. This can be done through NTLK nas SpaCy which offers tokenization services. Furthermore, pre trained models from sites like huggingface, come with their own tokenizers.  

## 3.2 Training SA Models
1) **Training a lexicon/rule-based model**

   1.1 **Data Gathering:** 
     Collect a dataset of text samples that are labelled with sentiment labels (positive, negative, neutral). This dataset can be obtained from various sources such as customer reviews, social media posts, or existing sentiment analysis datasets.

   1.2 **Data Preprocessing:** 
     Preprocess the text data by using the pre-processing techniques stated above.

   1.3 **Lexicon Construction:** 
     Build a lexicon or dictionary of sentiment words, where each word is labelled as positive, negative, or neutral. This can be done manually by annotating words with their sentiment polarity or by using existing sentiment lexicons such as the AFINN lexicon or the NRC Emotion Lexicon.

   1.4 **Rule Definition:** 
     Define rules or patterns to handle certain linguistic expressions or contexts that indicate sentiment. These rules can capture specific linguistic features or expressions that may not be captured by the lexicon alone.

   1.5 **Scoring Algorithm:** 
     Develop an algorithm to score text samples based on the lexicons and rules defined. A common scoring formula is `(number of positive words - number of negative words) / total number of words`. This formula yields a sentiment score that can be used to classify the text as positive, negative, or neutral.

   1.6 **Model Evaluation:** 
     Evaluate the performance of the model using metrics such as accuracy, F1 score, precision, and recall. These metrics provide insights into the model's effectiveness in correctly predicting sentiment labels.

   1.7 **Model Refinement:** 
     Refine the model by adding additional rules and lexicons to handle ambiguous cases, such as sarcasm or negation. Continuously test and iterate on the model to improve its performance on unseen or new data.

   1.8 **Testing on Unseen Data:** 
     Test the model on unseen or new data to assess its generalisation ability. This step helps validate the model's effectiveness in real-world scenarios beyond the training dataset.

2) **Training a machine learning model**

   2.1 **Data Gathering:** 
     Collect a dataset of text samples that are labelled with sentiment labels (positive, negative, neutral). This dataset can be obtained from various sources such as customer reviews, social media posts, or existing sentiment analysis datasets.

   2.2 **Data Preprocessing:** 
     Preprocess the text data by using the pre-processing techniques stated above.

   2.3 **Feature Extraction:** 
   Encode the pre-processed texts into numerical vectors. Common techniques for feature extraction include:
   - Bag of Words: Represent each document as a vector of word counts.
   - Word Embeddings: Represent words as dense vectors in a continuous vector space.
   - TF-IDF (Term Frequency-Inverse Document Frequency): Weighs the importance of words in a document relative to a collection of documents.


   2.4 **Model Selection:** 
     Choose a machine learning model for sentiment analysis. Common models include:
     - Logistic Regression
     - Naive Bayes
     - Support Vector Machines
     - Decision Trees
     - Random Forests
     - Gradient Boosting Machines
     - Neural Networks

   2.5 **Dataset Splitting:** 
     Split the dataset into training and testing subsets. The training set is used to train the model, while the testing set is used to evaluate its performance.

   2.6 **Model Training:** 
     Train the selected model using the training dataset. The model learns patterns and relationships between the features and sentiment labels during the training process.

   2.7 **Model Evaluation:** 
     Evaluate the performance of the trained model using metrics such as accuracy, F1-score, precision, and recall. These metrics provide insights into the model's effectiveness in correctly predicting sentiment labels.

   2.8 **Hyperparameter Tuning:** 
     Optimise the model's hyperparameters to improve its performance. Techniques like grid search can be employed to find the best combination of hyperparameters.

   2.9 **Model Monitoring and Maintenance:** 
     Monitor the model's performance over time and periodically retrain or update it with new data to ensure its effectiveness and relevance. This is particularly important in sentiment analysis, as the sentiment of the product or service may change over time due to new reviews and feedback.

# 4. Real life Case Studies of SA
## 4.2 Case Study: 
### Sentiment Analysis at Yellow.ai
 
Yellow.ai harnesses the power of sentiment analysis to improve their customer experience. The platform uses natural language processing (NLP) technologies to analyse customer interactions across various channels such as chatbots, emails, and social media. By interpreting the emotions and sentiments expressed in these interactions, Yellow.ai provides businesses with insights to enhance customer engagement strategies. Its application on sentiment analysis in Yellow.ai involves several key functionalities:

* Customer Interaction Analysis: Yellow.ai’s platform analyses the sentiment of each customer interaction in real-time. This analysis helps in identifying whether customer sentiments towards services or products are positive, negative, or neutral. This instant feedback allows companies to tailor their interactions, enhancing customer satisfaction and engagement.
* Trend Identification: By aggregating sentiment data over time, Yellow.ai helps businesses identify long-term trends in customer attitudes and satisfaction levels. This insight is crucial for strategic planning and can guide improvements in products, services, and customer communication strategies.
* Automated Response Tailoring: Using sentiment analysis, Yellow.ai’s chatbots can adjust their responses based on the sentiment expressed by the customer. This capability ensures that the communication tone is always appropriate, improving the effectiveness of automated customer service channels.

The implementation of sentiment analysis by Yellow.ai has had a significant impact on business operations and customer relations:

* Enhanced Customer Experience: Businesses using Yellow.ai can provide a more responsive and empathetic customer service experience, which often leads to increased customer loyalty and satisfaction.
* Operational Efficiency: Sentiment analysis allows companies to prioritise customer issues based on the urgency and emotional weight, optimising response times and resource allocation.
* Data-Driven Decision Making: The insights derived from sentiment analysis equip businesses with data to make informed decisions regarding product development, marketing strategies, and customer service improvements.

## 4.3 Case Study: 
### Sentiment Analysis at Salience 6
  
Salience 6 is a powerful text analysis tool that offers advanced sentiment analysis capabilities, helping businesses gain deep insights into user sentiments and feedback. Salience 6's sentiment analysis can identify the emotional tone in text, including positive, negative, and neutral sentiments, providing valuable insights for businesses. Key features of Salience 6's sentiment analysis include:
* Real-time Sentiment Analysis: Salience 6 can analyze the sentiment expressed in text in real-time, helping businesses understand user emotions and attitudes.
* Emotion Lexicon Identification: Salience 6 can identify emotion-related lexicons in text, such as words like "like," "dislike," and "satisfied," helping businesses understand user emotions more accurately.
* Sentiment Intensity Analysis: Salience 6 can analyze the intensity of emotions, helping businesses determine the degree of user sentiment.
* Sentiment Trend Analysis: Salience 6 can analyze the trend of emotions over time, helping businesses understand the evolution of user sentiment.

Applications of Salience 6's sentiment analysis include:

* Sentiment Monitoring: Salience 6 can help businesses monitor sentiment on social media and news websites, providing timely insights into public sentiment towards their products and services.
* Product Feedback Analysis: Salience 6 can analyze user feedback and reviews of products, helping businesses improve products and enhance user satisfaction.
* Market Research: Salience 6 can assist businesses in analyzing sentiment trends in the market, understanding consumer preferences and attitudes, and guiding marketing strategies.

In general, Salience 6's sentiment analysis functionality provides businesses with a comprehensive tool to understand user emotions and feedback, helping them develop more effective marketing and product strategies.