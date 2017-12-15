# Introduction
RNN LSTM and CNN are all belongs to artificial neural networks. RNN and CNN are two different neural networks and LSTM is a special RNN. We always need to use them in machine learning study. And i will test hem all with same data set, find which one have the best efficiency.



# Objectives
1.Implement the Text classification with RNN model with new data set
2.Implement the Text classification with LSTM model with new data set
3.Compare results of CNN, RNN and LSTM for text classification, find which model is best for text classification based on the results



# Workflow
Firstly, i find a new data set. I find a short paragraph from a book and delete some punctuation that was not be support.
Then run the new data set with CNN, find the result.
Then run the new data set with LSTM, get the result.
Then change it to the RNN and run again and then just open the tensorboard. The result of both them with shows at the same graph, so than we can easier to compare them.
Then, i find the acc of CNN was close 1, which was very strange. So i change the data set to the huge number and run again all of them. This times the result was more exactly.



# Datasets
The data set was a lecture from Harry Potty.First time, i try to use a very small paragraph from the book as my data set, then i get the result. Then i want to try what will happen if the data set was very huge. So i try to use a big paragraph, but then i  find that RNN don`t support some special punctuation like quotation. Then i just delete the special punctuation and copy the short paragraph many time so that i get a huge data set. 



# Parameters
In the project, we have two parameters, loss and acc. The loss means how many important point we lost, the more small this number was, the more efficiency our project have. And acc was kind like the accuracy rate of our model. The max is “1” and more close to 1 means our model was more efficiency. This two parameters will show when we run the project. And we can also use these two parameters make the tensorboard graph so that we can know and compare them easily.



# Evaluation & Discussion
As the result, the tensorboard graph was here. The Orange line was LSTM, the Blue line was RNN and the result picture was the CNN`s result. They all use the same data set, so we can compare the acc and loss and then we will know which one is better:
First times i use a short data set:
![](https://github.com/yuximao/Ass/blob/master/WIKI%20picture/sort1.png)

![](https://github.com/yuximao/Ass/blob/master/WIKI%20picture/sort2.png)

The CNN result:
![](https://github.com/yuximao/Ass/blob/master/WIKI%20picture/short3.png)

Then, to make the result more precise, i try a longer data set and run again:

![](https://github.com/yuximao/Ass/blob/master/WIKI%20picture/long1.png)

![](https://github.com/yuximao/Ass/blob/master/WIKI%20picture/long2.png)



The CNN result was not 100% this time:
![](https://github.com/yuximao/Ass/blob/master/WIKI%20picture/long3.png)




# Conclusion
As the result, the CNN was the best choice. From the tensorboad graph we know that RNN and SLTM has the similar acc and loss. The SLTM has less loss than RNN, so it was better than RNN. But each time CNN always the best one. For the short data, the acc of CNN even close to 1. And for accurately i use the big data second time, but CNN`s acc still height than 0.5, SLTM and RNN never more than 0.5 acc. So the CNN are the best choice.