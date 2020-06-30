Literature Survey
Most cited papers on twitter sentiment Analysis :

•	B Liu, “Sentiment analysis and opinion mining “, Synthesis lectures on human language technologies, 2012 -(5329). 
•	Efthymios Kouloumpis, Theresa Wilson, Johanna Moore,” Twitter Sentiment Analysis: The Good the Bad and the OMG!”- (1310).
•	Ahmed Abbasi, Hsinchun Chen, and Arab Salem. 2008. Sentiment analysis in multiple languages: Feature selection for opinion classification in Web forums. ACM Trans. Inf. Syst. 26, 3, Article 12 (June 2008), 34 pages. DOI:https://doi.org/10.1145/1361684.1361685 - (1015).
•	Preslav Nakov, Alan Ritter, Sara Rosenthal, Fabrizio Sebastiani, “-2016 Task 4: Sentiment Analysis in Twitter.” – (807).
•   Alec Go, Richa Bhayani, and Lei Huang. 2009. Twitter sentiment classification using distant supervision Technical report, Stanford. - (2818).



Top researchers in sentiment analysis based on h index:

Hsinchun Chen - 99,
Bing Liu - 91,
Liang Huang - 75,
Johanna Moore - 56,
Preslav Nakov - 43


Discussion : 
Out of the five papers mentioned above, the paper that is similar to my project is "Twitter sentiment classification using distant supervision ".
I came to this conclusion by evaluating the title, abstract, and keywords of the five papers.

Title review:
* The keywords to look into title are Twitter, Sentiment Analysis.
* Three papers will be selected : 
   1. Twitter Sentiment Analysis: The Good the Bad and the OMG!.
   2. Task 4: Sentiment Analysis in Twitter.
   3. Twitter sentiment classification using distant supervision.

Abstract review:

* If we read the abstract for the first paper, it doesn't mention the models used and the abstract is too short and doesn't mention tweets.
* The second paper also doesn't mention the methods and tweets and quite irrelevant to the topic.
* The third paper clearly mentions the models employed in the paper and these models relate to my project and it mentions about emoticons in the tweets.





Key Technologies : 
**Classification **
1. Naive Bayes 
2. Maximum Entropy
3.Support Vector Machines (SVM) 

**Feature Extraction**
1. unigram
2. Bigram
3. unigram and Bigram
4. unigrams with POS

The relevance of problems being addressed : 
1. Normalizing the effect of query terms.
2. Role of emoticons as noisy labels.
3. The tweet containing both the positive and negative emotions are removed.
4. Repeated tweets are removed.

Similarity/applicability of solutions being proposed/presented : 
1. Replacing the twitter handles with USERNAME.
2. Removing links on twitter.
3. Repeated letter words.
4. Retweets are removed.

Results and performance: 
* Considering unigrams as features report 81.0%, 80.4%, 82.9% accuracy for Naive Bayes, MaxEnt, and SVM respectively.
* Considering bigrams as features are of no use because the feature space is sparse.
*  Compared to unigram features, accuracy improved for considering both unigrams and bigrams - Naive Bayes (81.3% from to 82.7%) and MaxEnt (from 80.5 to 82.7). However, there was a decline for SVM (from 82.2% to 81.6%). 
* By using the POS tags, the accuracy for Naive Bayes and SVM is decreased whereas the accuracy for Maximum Entropy is increased.
* The classifiers perform better if limited to specific domains.

Future research in sentiment Analysis:
* Usage of semantics
* Need to handle neutral tweets
* Internationalization of tweets
* Considering emoticons in tweets




