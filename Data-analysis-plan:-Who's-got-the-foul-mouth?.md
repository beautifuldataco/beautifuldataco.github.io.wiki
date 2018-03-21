# Description

Canadians are known as nice folks. Just go online and you'll find tons of memes portraying Canadians as some of the nicest and most courteous people in the world. But we still have a fair bit of fighting spirit in us and the cyberspace is one of the places where we let the inner beast escape. Let's look at what Canadians say on social media and see which city got the most foul mouth.

# Questions
|Primary|Secondary|
|---|---|
|How aggressive/vulgar are social media feeds from the largest Canadian cities compared to those from the largest U.S cities? | What are the most frequently vulgar/swear words used by each city?|


# Scope
## Cities
|Canada|U.S|
|---|---|
|Toronto<br/>Vancouver<br/>~~Montreal~~<sup>Limited knowledge in French...</sup>|New York<br/>Los Angeles<br/>Chicago|

## Social media
+   Twitter
+   Reddit
+   ~~Facebook~~
+   ~~Instagram~~<sup>Public feed APIs not available</sup>  

## Period
+   ~~Past year~~Past 7 days<sup>Limitation with Standard Twitter API</sup>  

# Data sources
__Twitter__
+   API source: [Standard search API](https://developer.twitter.com/en/docs/tweets/search/api-reference/get-search-tweets)
+   Python helper: [python-twitter](https://github.com/bear/python-twitter)

__Reddit__
+   API source: [Reddit API](https://www.reddit.com/dev/api/)
+   Python helper: [PRAW](https://praw.readthedocs.io/en/latest/)

# Measures

*Twitter and Reddit data will be analyzed separately.*

__Primary__
+   Number of profane words per 1000 words in feeds per city

__Secondary__
+   Distribution of the number of profane words per 1000 words per user
+   Distribution of the number of profane words per 1000 words per time of day
+   Distribution of the number of profane words per 1000 words per day of the week

__Tertiary__
+   Average sentiment analysis score of each feed per city

# Analysis methods
__Primary__
+   Word tokenization
+   Frequency table
+   Profanity detection (e.g., bag of words)

__Secondary__
+   Sentiment analysis
+   String metric (e.g., Levenshtein distance)

# Visualizations
+   Map with colour scaled bubbles?
+   Histogram
+   Kernel density plot
