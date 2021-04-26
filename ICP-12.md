A. Description About the ICP: This ICP leaned me the implementation of text data to train the model for text generation,  RNN  with including LSTM which is known for time series data.

B. Objective: The main objective of this ICP is to implement a LSTM time series and predicting the train model.

C. Design Implementation: First, I have imported all the libraries to build the model.
<img src="https://user-images.githubusercontent.com/77996454/116140166-ef071c00-a6a4-11eb-9401-d044797304e7.png" alt="alt text" width="4080" height="250">

<img src="https://user-images.githubusercontent.com/77996454/116140899-fc70d600-a6a5-11eb-8c63-bff4f23cba58.png" alt="alt text" width="1040" height="250">
 
Next step is to split the data into training and test sets to avoid overfitting and to be able to investigate the generalization ability of our model. The target value to be predicted is going to be the close stock price value.

<img src="https://user-images.githubusercontent.com/77996454/116141507-c54ef480-a6a6-11eb-990c-bf639f6cddd1.png" alt="alt text" width="1040" height="250">

To normalize the data before model fitting. This will boost the performance. You can read more here for the Min-Max Scaler. We have now reshaped the data into the following format (#values, #time-steps, #1 dimensional output). Now, it’s time to build the model. We will build the LSTM with 50 neurons and 4 hidden layers. Finally, we will assign 1 neuron in the output layer for predicting the normalized stock price. We will use the MSE loss function and the Adam stochastic gradient descent optimizer.

<img src="https://user-images.githubusercontent.com/77996454/116142315-c46a9280-a6a7-11eb-8e93-e015830bd290.png" alt="alt text" width="1040" height="250">

<img src="https://user-images.githubusercontent.com/77996454/116142317-c5032900-a6a7-11eb-89f6-f18519cf6594.png" alt="alt text" width="1040" height="250">

<img src="https://user-images.githubusercontent.com/77996454/116142319-c5032900-a6a7-11eb-9047-befc72dbdf3c.png" alt="alt text" width="1040" height="250">

Next reshaping the dataset for test data and predicting the values

<img src="https://user-images.githubusercontent.com/77996454/116143436-25df3100-a6a9-11eb-8574-787ac093e521.png" alt="alt text" width="1080" height="250">

<img src="https://user-images.githubusercontent.com/77996454/116144268-23310b80-a6aa-11eb-9f3e-9a5858115f11.png" alt="alt text" width="1040" height="250">

visualizing the graph can clearly see that our model performed very good. It is able to accurately follow most of the unexcepted jumps/drops however, for the most recent date stamps, we can see that the model expected (predicted) lower values compared to the real values of the stock price.

<img src="https://user-images.githubusercontent.com/77996454/116144992-b10cf680-a6aa-11eb-8a48-e405e61db2e8.png" alt="alt text" width="1080" height="300">

D. Video Link: Submitted in Code file. 

E. Conclusion:

What you have learned from the ICP - In this ICP, I have learned how to build a LSTM time series and predicting the values for dataset with RNN. 

what challenges you have faced - I did not face any challenges while doing the ICP.


