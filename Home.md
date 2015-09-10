Welcome to the TextMate wiki!
# ****What is TextMate?****
TextMate is meant to be an app on the android platform which provides statistical analysis on the meta data of user's text messages. It should be able to read the meta data for each of the user's contact's and provide a standardized metric to perform computations and comparisons on.

## Type of meta data we will be looking at:
-Number of texts sent
-Number of texts received
-Date and time for each text
-Size of each text (number of chars / words)

## Goals:
Phase 1. -Based on your conversation data last month, the app should be able to notice if you are texting that person more or less frequently.

Phase 2. -Come up with some metric that prioritizes our meta data in a way that makes sense. ex. Is it better to have 100 individual messages with 1 word each? Or 1 text with 100 words?
ex. ex. size > (#received/#sent) > frequency of conversation ?

Phase 3. -Be able to display this standardizes metric for each user's conversation

Phase 4. -Combine it all. Be able to warn the user if their standardized metric is increasing or decreasing based on some time interval N. (Ex. After 1 month, automatically give the user some update on how things are doing. This should also be able to be done willingly at any time)


## Functions Needed: 
1. Be able to parse the message packet for the data we need
2. Be able to store data from #1 in our sqlite database
3. Be able to compare data measurements over time
