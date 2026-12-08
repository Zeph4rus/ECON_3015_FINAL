# CAN YOU PREDICT THE STOCK MARKET?

The project I have selected is "Project 3: Can You Predict the Stock Market?"

This project is testing to see whether or not the stock market can be predicted. More specifically, it is seeing how useful historical data of the stock market can be, using a machine learning algorithm to predict future stock market changes. It is an interesting problem to study, because the stock market is notorious for being unpredictable. Even if the project fails to product the stock market, we can learn about machine learning and about why the stock market is so difficult to predict.

A manual approach would require observing all past stock market data, which would be incredibly difficult and time consuming to organize and analyze. Not only that, but if we go about it in the wrong way, we might have biases for the importance of certain inputs, such as politics. Machine learning using a computer provides a much faster way to analyze and objectively observe inputs to produce a prediction as an output. With machine learning, we can see if the stock market is truly realistically predictable, or if our human-made predictions tend to be biased or unreliable.

I have worked with python a decent amount, both in this class and outside of school. I did plenty of research on machine learning in high school, and I have a general idea of how it works. I have tried creating a machine learning program on my own before, but I constantly got lost. This project, predicting the stock market, is one I have tried to do before, and I hope I will be able to finally do it this time.

I want to understand the kind of machine learning structure I should use and why, how to choose the inputs, and how exactly to create that system. I am also curious how I can translate this to other uses for this machine learning system.

# EXPLORATION

For the first milestone, I created a Jupyter Notebook, and analyzed preexisting code. The point of this was to learn and understand the basics of Random Forest algorithms, especially since we had never covered them in class. Luckily, I didn't have to start from scratch, and simply learned and wrote about the methods used in Random Forest [1]. 

The basics of the program was to run a prediction model in four basic steps. First, it takes the data from the csv file and splits it into training data and testing data [2]. Second, the model is given the training data, using decision trees to predict how the inputs of the training data lead to the outputs of the training data [3]. Third, the model is given the inputs from the test data to try and predict what the outcomes will be. Last, the predicted outcomes are compared with the actual outcomes, and we can give it an accuracy score to see how well it did.

In the end, the model had an accuracy score of 0.8, meaning it had correct predictions 80% of the time. Now that I had understood how this method worked, it was time to apply it to the stock market.

# PREDICTING THE STOCK MARKET

Yippee, the main chunk of the coding was already done for me! The important thing here was understanding and interpreting the code and its implications this time. Now that I understood how it should work, I can see the differences between the previous Notebook and this one. However, there was still one more new thing I had to learn: precision [4].

Precision is very similar to accuracy, with a distinct difference. Accuracy measures how often the prediction model is correct overall. Precision is used to measure how often the prediction model correctly predicts the success of a target variable. In this case, precision measured the amount of predicted upward days were actually upward days. Why use precision instead of accuracy? Well, I had the same question, and asked my best friend ChatGPT. Mathematically, accuracy gives false positives and false negatives equal weight. However, in the real world, false positives in the stock market are much more costly than false negatives. That is why we use precision, because reliability is more important than "correctness". 

The prediction model in the Notebook is being used to predict whether or not the next day's closing price will be higher than the current day's closing price. The outcome is represented by Target, with 1 meaning it will be higher and 0 meaning it will not. The variables used to predict this outcome (the predictor variables) are: Close, Volume, Open, High, and Low. We train the model with earlier observations than the outcomes it tries to predict because we are trying to see if past data can predict future data. Otherwise, in practice, we wouldn't be able to accurately or reliably predict the future (because we would need future data that doesn't exist yet).

The results of the model show that it can correctly predict the target class about 53.4% of the time, close to 50/50 random guessing. This shows that, at least when it comes to this data of the stock market, the model seems to struggle to predict if the closing price will be higher the next day. Also, an important factor that the precision score misses is the number of upward days that the model missed (false negatives). It can show the percent of correct predictions, and inherently, the percent of incorrect predictions (false positives), but there is still an opportunity cost from having false negatives. One simple improvement to the model overall is including a calculation for expected value to see if, even with false negatives and positives, we can still reliably make a profit.

# CONCLUSION

So, can you predict the stock market?

Well, it's not necessarily a "no", but even prediction models don't seem reliable for predicting the stock market. The precision of the model, even with various edits around the minimum number of trees, stayed around 0.54. In other words, the prediction model was only able to successfully predict upward days about 54% of the time, a little over 50%, the chances from completely random guessing.

The biggest limitation of this prediction model was that it relied on the assumption that the chosen inputs were sufficient for predicting the stock market. However, the stock market not only has wildly unpredictable external factors, the way it moves changes over time. In the end, this prediction method cannot reliably predict the stock market.

# REFERENCES, SOURCES, AND WEBSITES I LEARNED FROM

[1] https://www.geeksforgeeks.org/machine-learning/random-forest-algorithm-in-machine-learning/

[2] https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.head.html

[3] https://economics.yale.edu/sites/default/files/split-sample-17-06-30.pdf

[4] https://www.evidentlyai.com/classification-metrics/accuracy-precision-recall

[Final Notebook](ECON_3015A_Stock_Market_Final_Notebook.ipynb)
