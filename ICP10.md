A. Description About the ICP:
This ICP is about analyzing and building a deep learning model using different hyperparameters and to build a deep learning model.

B. Objective:
The main objective of this ICP is to work on deep learning model by changing the hyperparameter values and compare the results with the original model.

C. Design Implementation:
First, before we make the to work well without any delay we have to change the runtime type into GPU. And then I have imported all the libraries to build this model. 

<img src="https://user-images.githubusercontent.com/77996454/114612951-c593cc80-9c70-11eb-829c-5d50ca1a038c.png" alt="alt text" width="700" height="350">


Next I have downloaded the Review data and read using the read_csv  file.

<img src="https://user-images.githubusercontent.com/77996454/114612957-c62c6300-9c70-11eb-929f-618145e16373.png" alt="alt text" width="700" height="350">
 

Next, I had dropped the unnecessary columns in the dataset and then calculated the polarity and performed the visualization graphs using matplot library.

<img src="https://user-images.githubusercontent.com/77996454/114612958-c62c6300-9c70-11eb-9002-51ef1a8135e6.png" alt="alt text" width="700" height="350">

<img src="https://user-images.githubusercontent.com/77996454/114612961-c62c6300-9c70-11eb-8c48-f565137b5b0c.png" alt="alt text" width="700" height="350">

<img src="https://user-images.githubusercontent.com/77996454/114612963-c6c4f980-9c70-11eb-94db-0136af302e33.png" alt="alt text" width="700" height="350">

Next step, in the data preprocessing stage, I have assigned the positive to the df_Positive, Negative to df_Negative, Neutral to df_Neutral, and then equally sampling the dataset to build the model.

<img src="https://user-images.githubusercontent.com/77996454/114612965-c6c4f980-9c70-11eb-886f-8bb3476cfcfa.png" alt="alt text" width="700" height="350">
 

Later, I have performed the text processing. In this stage, I had removed the stop words, punctuations and then converted the data to lower case and finally applied the method to column review text.
<img src="https://user-images.githubusercontent.com/77996454/114612967-c6c4f980-9c70-11eb-8bdb-fd84b0cc5ba6.png" alt="alt text" width="700" height="350">

<img src="https://user-images.githubusercontent.com/77996454/114612969-c6c4f980-9c70-11eb-8bae-b64000f35652.png" alt="alt text" width="700" height="350">


Visualizing the Text Review with Polarity Rating and applied the one-hot encoding on negative, neutral, and positive.
<img src="https://user-images.githubusercontent.com/77996454/114612969-c6c4f980-9c70-11eb-8bae-b64000f35652.png" alt="alt text" width="700" height="350">



Applied Train Test Split and vectorization.

 
<img src="https://user-images.githubusercontent.com/77996454/114612971-c6c4f980-9c70-11eb-8175-f93471cd8b6e.png" alt="alt text" width="700" height="350">

<img src="https://user-images.githubusercontent.com/77996454/114612975-c75d9000-9c70-11eb-993e-2f683419a8d4.png" alt="alt text" width="700" height="350">

Applied the frequency and inverse document frequency on the X_test and X_train

<img src="https://user-images.githubusercontent.com/77996454/114612978-c75d9000-9c70-11eb-88e0-36bf63e82a1c.png" alt="alt text" width="700" height="350">


Now, Building a deep learning model. I have selected the model as "sequential" and added 3 layers to the model with dropout values is 0.6 which means 60% of the information is getting dropped. And used the "Adam optimizer algorithm" with learning_rate=0.001. Added the early stopping with min mode and patience=2 means so that it will stop if the two consecutive 'val_loss' are increasing in order. Once done with the model building, Fitting the model.

<img src="https://user-images.githubusercontent.com/77996454/114612980-c75d9000-9c70-11eb-99b8-858100986600.png" alt="alt text" width="700" height="350">


Finally, calculated the Test accuracy and prediction of the model.

<img src="https://user-images.githubusercontent.com/77996454/114612981-c75d9000-9c70-11eb-99ea-457c38853572.png" alt="alt text" width="700" height="350">


A) Change the train/test ratio
I have changed the train/test ratios to 0.2/0.8 & 0.4/0.6 and observed the below changes in the test accuracy.
<img src="https://user-images.githubusercontent.com/77996454/114633713-0b5f8d80-9c8f-11eb-93e1-ad9cab02d628.png" alt="alt text" width="500" height="150">

	
                      Train     Test	Test Accuracy
Original	       70	30	0.927361
Changed values         80	20	0.89416
Changed values 2       60	40	0.8694


From the above table, we can say that the Test accuracy is more with the fewer Test data. If Test data is more, test accuracy is less.

B) Change the number of layers
I have added one more layer to the model and removed one to find the comparison with original values and found the below changes.

<img src="https://user-images.githubusercontent.com/77996454/114633715-0b5f8d80-9c8f-11eb-92f9-4f6c076cb84d.png" alt="alt text" width="500" height="150">

                    Layers    	Test Accuracy
Original	    3    	0.927
Changed values 1    4   	0.866
Changed values 2    2   	0.870


C) Change the Dropout ratio
I have changed the dropout ratio to 0.4 & 0.6 and observed the below changes in the test accuracy.
<img src="https://user-images.githubusercontent.com/77996454/114633712-0b5f8d80-9c8f-11eb-9200-0a4f37bb4f91.png" alt="alt text" width="700" height="350">

                    Drop out    Test Accuracy
Original	       0.5  	0.927
Changed values 1       0.4 	0.810
Changed values 2       0.6 	0.863


D) Reduce the sampling of negative and neutral tweets
I have modified the negative and neutral ratios to 6000 & 6500 and observed the below changes in the test accuracy.

<img src="https://user-images.githubusercontent.com/77996454/114633708-0ac6f700-9c8f-11eb-9049-a902d8d77c12.png" alt="alt text" width="700" height="350">


	                Negative  Neutral	Test Accuracy
Original	        8000	  8000	    0.927
Changed values 1	6000	  6000	    0.826
Changed values 2	6500	  6500	    0.863

E) Change the batch size
I have changed the batch size values to 250 & 300 and observed the below changes in the test accuracy.

<img src="https://user-images.githubusercontent.com/77996454/114633711-0b5f8d80-9c8f-11eb-9830-04f34d5a470b.png" alt="alt text" width="500" height="250">


                    Batch size    	Test Accuracy
Original	     256   	       0.927
Changed values 1     250	       0.866
Changed values 2     300  	       0.870

D. Video Link: Submitted in the code File

E. Conclusion:
1. What you have learned from the ICP - In this ICP, I have learned how to develop a deep learning model, finding the Accuracy, and build the model.

2. What the challenge you have faced - I didn't face any major challenges while doing the ICP.

