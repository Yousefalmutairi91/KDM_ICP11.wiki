Welcome to the KDM_ICP11 wiki!

## a. Description about the ICP
This ICP is about using the Autoencoder and the Convolutional Neural Network (CNN) model on the cifer10 dataset.

I learned how to use the neural network library (Keras) and implemented the CNN model in a cifar10 dataset.

## b. Objective 
The Objective of this ICP is to learn how the Autoencoder and CNN model works and do more practice by using a different dataset.


## c. Design/ implementation (include screenshots with explanations)

I've Imported the cifar10 Dataset from the Keras and changed the ENCODING_SIZE to 128.
![](https://github.com/Yousefalmutairi91/KDM_ICP11/blob/main/Screenshots/0.png)

I reduced and expanded the input_size data. 
![](https://github.com/Yousefalmutairi91/KDM_ICP11/blob/main/Screenshots/2.png)

Using the Plot function to figure the x_test and decoded images of the data.
![](https://github.com/Yousefalmutairi91/KDM_ICP11/blob/main/Screenshots/3.png)

Normalize and Reshape the images. Also, I've increased the num_filter to 12 and the filter_size to 6
![](https://github.com/Yousefalmutairi91/KDM_ICP11/blob/main/Screenshots/4.png)

Building the model and compile it.
![](https://github.com/Yousefalmutairi91/KDM_ICP11/blob/main/Screenshots/5.png)

Model's summary
![](https://github.com/Yousefalmutairi91/KDM_ICP11/blob/main/Screenshots/6.png)

This chart is to show the Accuracy and Val Accuracy
![](https://github.com/Yousefalmutairi91/KDM_ICP11/blob/main/Screenshots/7.png)

Prediction:
![](https://github.com/Yousefalmutairi91/KDM_ICP11/blob/main/Screenshots/8.png)


## d. [Video link](https://drive.google.com/file/d/1MlMc52KFW9sEE1UFcgpgjnQ46Mh28ghr/view?usp=sharing)


## e. Conclusion
I have successfully implemented the ICP11! I learned how to use the neural network library (Keras) and implemented the CNN model on a cifar10 dataset. Also, I believe that this is my first time working on the API as we did here with TensorFlow.
