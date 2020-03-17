# Sparkify, don't Churnify!

![](https://github.com/bobbymander/sparkify/blob/master/churn2.jfif)

Sparkify, the fictional music streaming service, needs our help.  They want to survive and grow so in order to do that they need to reduce their customer's churn.  Using our data science expertise, we can help them predict which customers will churn and which ones will not.  Knowing this ahead of time will allow the company to present offers to the in jeopardy customers in an effort to retain them.  Sparkify has given us a rich data set of events for its users so that we may learn how to perform this prediction.

The data is organized by events, one for each row, along with 18 pieces of information for each event.  Most of this data we will not need for our prediction, but we focused in on a few key areas:
* gender
* location
* page type
* timestamp
* user id

Using this per event data, we were able to construct some indicative features with which we can predict the churn:
* Thumbs Up total:  measure of user stickiness.  the user is enjoying the service.
* Thumbs Down total:  possible measure of user stickiness and displeasure if recommendations are not working well.
* Add to Playlist total:  also a measure of user stickiness as they are taking the time to construct playlists.
* Add Friend total:  a superior measure of user stickiness due to the network effect.  If a user's friends are using the service, churn is much less probable.
* Error total:  a possible indicator of dissatisfaction if the user is experiencing errors.
* Next Song count per day for last 7 days:  has the user slowed down their song playing frequency recently?
* Next Song count per hour bucket:  what kind of user is this based on his song playing pattern throughout the day?

Computing the above data considering the large size was a challenge.  Spark was certainly up to the task.  Once constructed, our next obstacle was which classification algorithm should we use to perform the prediction?  We tried many, many models including logistic regression, SVC, K Neighbors, MLP, Decision Tree, and Random Forest.  We also used Grid Search for hyperparameter tuning for each promising model.  Grid Search was efficient and ridiculously straightforward to setup and execute.

In the end we found that the Decision Tree classifier worked best and was able to achieve a 0.60 F1 score with 67% precision and 55% recall.  Using our model Sparkify will be able to target those customer's who are likely to churn and potentially retain them using specialized offers for them.  More music for everyone is a great thing!