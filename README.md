# SMS Spam Detection Project

This is a small text classification project where I trained a model to detect whether a given SMS message is **spam** or **ham** (not spam).


## Dataset
The dataset I used is the [SMS Spam Collection Dataset](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) from the UCI Machine Learning Repository.  
It contains around **5,500 SMS messages** labeled as spam or ham.  


## What I did
- Loaded and cleaned the dataset (lowercased text, removed stopwords, etc.)
- Did some simple exploration (counted spam vs ham, checked common words)
- Trained a couple of models (Naive Bayes and Logistic Regression)
- Evaluated the models using accuracy, precision, recall, and F1-score
- Picked the one that performed better
- Added a prediction script so you can test custom messages
- Bonus: built a small Flask API to expose the model


## Run
1. Clone the repo:
   ```bash
   git clone https://github.com/bhalimi10/text-classification-project.git
   cd text-classification-project
