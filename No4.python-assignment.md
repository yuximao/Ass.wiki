In this assignment, I Implement the Logistic regression. The data set is the MNISET,which is simple computer vision data set. Then I just training the model.
  Firstly, I just import the tensorflow: 

import tensorflow as tf

  Then, I need to input the MNIST data set:

from tensorflow.examples.tutorials.mnist import input_data
mnist = input_data.read_data_sets("MNIST_data/", one_hot=True)

  Then create the variable

x = tf.placeholder(tf.float32, [None, 784])
W = tf.Variable(tf.zeros([784, 10]))
b = tf.Variable(tf.zeros([10]))

  Then, we need a line to define the model:

y = tf.nn.softmax(tf.matmul(x, W) + b)

  So now we have our model here. Then we need to training it.
  The cross-entropy will help a lot. To implement it, we need to create a new placeholder:

y_ = tf.placeholder(tf.float32, [None, 10])

  Then implement the cross-entropy function:

cross_entropy = tf.reduce_mean(-tf.reduce_sum(y_ * tf.log(y), reduction_indices=[1]))

  Take TensorFlow to train it, launch the model in InteractiveSession, Then create an operation to initialize the         variables:

train_step = tf.train.GradientDescentOptimizer(0.5).minimize(cross_entropy)
sess = tf.InteractiveSession()
tf.global_variables_initializer().run()

  Then we can training it. Lets try 500 times:

for _ in range(500):
    batch_xs, batch_ys = mnist.train.next_batch(100)
    sess.run(train_step, feed_dict={x: batch_xs, y_: batch_y

  To know if our model is good efficiency, we just evaluating it.
  We use tf.argmax here. It will return the booleans value and we let true=1, false=0, find the mean value. So taht we can know the efficiency:

correct_prediction = tf.equal(tf.argmax(y,1), tf.argmax(y_,1))
accuracy = tf.reduce_mean(tf.cast(correct_prediction, tf.float32))
print(sess.run(accuracy, feed_dict={x: mnist.test.images, y_: mnist.test.labels}))

  Then, we get the result:

![](https://github.com/yuximao/Ass/blob/master/WIKI%20picture/p4r.png)