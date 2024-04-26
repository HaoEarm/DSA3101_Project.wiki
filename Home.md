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