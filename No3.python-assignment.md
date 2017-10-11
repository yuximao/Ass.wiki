No1：
Pick any dataset from the dataset sheet in class sheet and make one prediction model using 
your imagination with Linear regression. Some examples are:
-
Predicting weather
-
Predicting salary according to age
You can also pick dataset of your own.

code：
import numpy as np
from sklearn.cross_validation import train_test_split
import matplotlib.pyplot as plt

from sklearn import datasets,linear_model


#Loading the dataset
dataset=datasets.load_boston()

x = dataset.data[:,np.newaxis,2]
#getting the data and response of the dataset

y=dataset.target

x_train,x_test,y_train,y_test=train_test_split(x,y,test_size=0.2)

#split the data for training and testing
model= linear_model.LinearRegression()
model.fit(x_train,y_train)

y_pred=model.predict(x_test)

# Plot the training points
plt.scatter(x_test, y_test,  color='black')
plt.plot(x_test, y_pred, color='blue', linewidth=3)

plt.xticks(())
plt.yticks(())

plt.show()
The result:
![](https://github.com/yuximao/Ass/blob/master/WIKI%20picture/p3-1.png)

No2:
Implement Kmeans clustering on customers.csv file provided into five clusters
code；
import csv
import numpy as np
import matplotlib.pyplot as plt
import random

def selectCentroids():

    return np.array([(random.uniform(0, 150), random.uniform(0, 100)) for i in range(5)])
def new_center(mu, cluster):
    keys =sorted(cluster.keys())
    newmu = np.array([(np.mean(cluster[k],axis = 0))for k in keys])
    #for k in keys:
    #    newmu.append(np.mean(cluster[k],axis = 0))
    return newmu

def matched(newmu, oldmu):
    return (set([tuple(a)for a in newmu]) == set([tuple(a)for a in oldmu]))

def cluster_content(X, centroids):
    cluster = {}
    for x in X:
        value = min([(i[0],np.linalg.norm(x - centroids[i[0]]))for i in enumerate(centroids)], key=lambda s:s[1])[0]
        try:
            cluster[value].append(x)
        except:
            cluster[value] = [x]
    return cluster

def plot_cluster(mu,cluster):
    color = 10 * ['r.','g.','k.','c.','b.','m.']
    for l in cluster.keys():
        for m in range(len(cluster[l])):
            plt.plot(cluster[l][m][0], cluster[l][m][1], color[l], markersize=10)

    plt.scatter(mu[:,0],mu[:,1],marker = 'x', s = 150, linewidths = 5, zorder = 10)
    plt.show()

x = []
with open('Customers.csv') as f:
    f_csv = csv.reader(f)
    headers = next(f_csv)
    for row in f_csv:
        x.append([int(row[3]),int(row[4])])

X = np.array(x)
print(X)

plt.scatter(X[:, 0], X[:, 1])
plt.show()
oldcentroids = selectCentroids()
newcentroids = selectCentroids()
cluster = cluster_content(X, oldcentroids)
plot_cluster(oldcentroids,cluster)
while not matched(newcentroids, oldcentroids):
    oldcentroids = newcentroids
    cluster = cluster_content(X, oldcentroids)
    plot_cluster(oldcentroids, cluster)
    newcentroids =new_center(oldcentroids,cluster)

The Result
![](https://github.com/yuximao/Ass/blob/master/WIKI%20picture/p3-2.png)

No3
Implement SVM classifica
tion, 
1)Choose one of the dataset using the datasets features in the scikit
-learn(you should not select the same dataset in the class)
2)Load the dataset
3)According to your dataset, split the data to 20% testing data, 80% training data(you can also 
use any other number)
4)Fit the model on the training data
5)First apply linear kernel
6)Apply the accuracy 
7)Then apply RBF kernel instead of linear
8)Report your view if changing the kernel affect the accuracy of your model

code:
import numpy as np
from sklearn import datasets, metrics
from sklearn.cross_validation import train_test_split
from sklearn import svm

diabetes = datasets.load_diabetes()
x = diabetes.data[:, np.newaxis, 2]
y = diabetes.target
x_train,x_test,y_train,y_test=train_test_split(x,y,test_size=0.2)


clf = svm.SVC(kernel='linear')
clf.fit(x, y)

y_pred=clf.predict(x_test)

print("Accuracy of linear kernel is:")
print(metrics.accuracy_score(y_test,y_pred))

newclf = svm.SVC(kernel='rbf')
newclf.fit(x, y)

y_pred_new=newclf.predict(x_test)

print("Accuracy of RBF kernel is:")
print(metrics.accuracy_score(y_test,y_pred_new))

The result；
![](https://github.com/yuximao/Ass/blob/master/WIKI%20picture/p3-3.png)

No4
Write a program  
Take Input of the project is
one text file. Use the simple approach below to summarize a text file:
-Read the file
-Using Lemmatization, apply lemmatization on the remaining words
-Using POS, remove all the verbs
-Calculate the word frequency of the remaining words
-Choose top five words that has been repeated most
-Go through the original text that you had in the file
-Find all the sentences with those most repeated words
-Extract those sentences and concatenate
-Enjoy the summarization

code；
import nltk
from __builtin__ import file
from nltk.tokenize import word_tokenize, wordpunct_tokenize,sent_tokenize
from nltk.corpus import wordnet as wn
from nltk.stem import SnowballStemmer
from nltk.tokenize import word_tokenize
from nltk.tag import pos_tag
from nltk.stem import WordNetLemmatizer
from nltk import word_tokenize, re
from nltk.util import ngrams
from collections import Counter
from nltk import pos_tag, ne_chunk
from nltk.tokenize import wordpunct_tokenize
import collections
import re, collections

lemmatizer=WordNetLemmatizer();

f = open("input.txt")
list=[]
word=[]
words=[]
files=[]
s=""
line = f.readline()

# top five words
def tokens(text):
    return re.findall('[a-z]+',text.lower())
a=tokens(file('input.txt').read())
counts=collections.Counter(a)
words =counts.most_common(5)

a=file("input.txt").read();
files=sent_tokenize(a)
filess=[word_tokenize(t) for t in files]
for i in files:
    for j in i.split(" "):
        if (j==words[0][0])or(j==words[1][0])or(j==words[2][0])or(j==words[3][0])or(j==words[4][0]):
            s=s+i+"\n";
            break;
print (s);

while line:
    # print line,
    list.append(line);
    line=f.readline();


for i in list:
    for word in i.split(" "):
        words.append(word);
        synsets = wn.synsets(word)
        # Lemmatizer
        lemmatizer.lemmatize(word)
        # POS
        sets= pos_tag(wordpunct_tokenize(word))
        for j in sets:
            if (j[1]=="VBZ"): del word;
            else: print (word);

result：
It is my python assignment.
My frend loves python better than math.
But i like math better.
Because math teacher is a beautiful lady.

I
am
yuximao.

It
my
python
assignment.
My
frend
loves
python
better
than
math.
But
i
like
math
better
Because
math
teacher
a
beautiful
lady.



