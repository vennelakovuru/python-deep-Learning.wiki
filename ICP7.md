VideoLink: https://www.youtube.com/watch?v=yM-iOTORBo0

**1. Change the classifier in the given source code to**
**a.  SVM and see how accuracy changes**

Given source code calculating accuracy score using Multinomial Naive Bayes model.
[[/Images/ICP7/code1.PNG|Capture]]

Here we have changed the classifier to SVM and calculated the accuracy score.
[[/Images/ICP7/code2.PNG|Capture]]


**b. Set the tfidf vectorizer parameter to use bigram and see how the accuracy changes TfidfVectorizer(ngram_range=(1,2))**

Here we are setting the tfidf vectorizer and used bigram. Calculated the accuracy score after prediction
[[/Images/ICP7/code3.PNG|Capture]]

**c. Set tfidf vectorizer argument to use stop_words='english' and see how accuracy changes**

This is an extension to above method , using an addition argument stop_words and calculated accuracy score
[[/Images/ICP7/code4.PNG|Capture]]


Output:
Here are the accuracy scores of the given conditions and we see that there are only slight increase and decrease with the categories that we have taken from the given dataset set.

[[/Images/ICP7/AccuracyOuputs.PNG|Capture]]


**2. Extract the following web URL text using BeautifulSoup and save the result in a file “input.txt”. Apply the following on the “input.txt” file **
**https://en.wikipedia.org/wiki/Google**
Here we are web scraping the text from the given URL and saving it in the input text file. For our convenience, I have taken only the first 100 lines from the input file that we have got after web scraping.
[[/Images/ICP7/code21.PNG|Capture]]

Applying the nlp methods for the input file that we have got after web scraping
[[/Images/ICP7/code22.PNG|Capture]]


**•	Tokenization**


[[/Images/ICP7/code23.PNG|Capture]]

**Output:**
[[/Images/ICP7/Tokenization.PNG|Capture]]


**•	POS**

[[/Images/ICP7/code24.PNG|Capture]]

**Output:**
[[/Images/ICP7/posOutput.PNG|Capture]]


**•	Stemming**

[[/Images/ICP7/code25.PNG|Capture]]

**Output:**
[[/Images/ICP7/Stemming1.PNG|Capture]]
[[/Images/ICP7/steeming2.PNG|Capture]]
[[/Images/ICP7/stemming3.PNG|Capture]]



**•	Lemmatization **

[[/Images/ICP7/code26.PNG|Capture]]

**Output:**
[[/Images/ICP7/Lemmatization.PNG|Capture]]


**•	Trigram**

[[/Images/ICP7/code27.PNG|Capture]]

**Output:**
[[/Images/ICP7/Trigram.PNG|Capture]]


**•	Named Entity Recognition**

[[/Images/ICP7/code28.PNG|Capture]]


**Output:**
[[/Images/ICP7/Named.PNG|Capture]]
