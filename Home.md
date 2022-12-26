Welcome to the Classification-of-Bearings-Using-ML wiki!


# PROBLEM STATEMENT

DESIGN AND DEVELOPMENT OF A VISION BASED INSPECTION SYSTEM BASED ON DEEP LEARNING FOR CLASSIFICATION OF ROLLER BEARINGS.

## LITERATURE SURVEY
A literature Survey is a comprehensive summary of previously published research on a specific topic. It plays an important role in understanding and working on the topic by gathering additional information as possible. It also helps us to think outside of the box and build solutions that are not very generic. A good literature Survey can guarantee a proper research question is raised and tests whether the most appropriate framework is chosen or not.

##  2.1 Relevant Technologies –Techniques and sensor technology used

###  2.1.1 Modeling: 
The initial stage of the prototype building involves modeling using toolchains like MATLAB and Solidworks, where we can build, integrate and simulate various parts and assemblies of our prototype. This phase helps analyze the model's behavior in a real-world environment, optimizing and customizing the model concerning various aspects.

### 2.1.2 Hardware and software requirements:
 Hardware components include a microcontroller or microprocessor to control the entire mechanism, standard connectors that help in the flow of control, sensors to extract data, a suitable prototype body, a locomotive mechanism, etc. Software toolchains like MATLAB, Solidworks, Proteus, and Gazebo are required to implement various concepts like Image Processing, Bioinformatics, Signal Processing, Fuzzy Logic, Neural Networks, Statistics, and Machine Learning to achieve the required conditions of the client. 6

 ### 2.1.3 Neural Network: 
Neural Networks are efficient in building pre-trained models and optimized algorithms to design and implement  both shallow and deep neural networks. With the help of Neural Networks it is possible for classification, clustering, dimensionality reduction, regression, time-series forecasting, and dynamic system modeling with control. Deep learning networks involve convolutional neural networks (ConvNets, CNNs), directed acyclic graph (DAG) network topologies, and encoders for image classification, clustering, and feature learning.. It is possible to visualize intermediate layers and activations, change network architecture, and continuously monitor training progress. 

 ### 2.1.4 Image processing:
 Image processing helps build an efficient machine-learning model, making our prototype efficient and intelligent. Using computer vision Technology, we can use ‘RGB’ color coding to classify the images. 


 ### 2.1.5 Machine Learning: 
Machine learning concepts include techniques like reinforcement learning that help our solution to be able to make decisions and perform actions in the absence of human interference based on past rewards. We can optimize the performance using different algorithms

## Architectural layout
![image](https://user-images.githubusercontent.com/54441613/209541003-1bf3182d-3e2e-412c-b177-dd8318c35c00.png)

## Flow chart 
![image](https://user-images.githubusercontent.com/54441613/209541049-6d66e64c-31cd-4ecb-8b1e-d27ec07c7bdc.png)
 

## Block Diagram
![image](https://user-images.githubusercontent.com/54441613/209541086-2d357681-1fac-4668-b6ea-b577b0045293.png)


# Algorithm For Building Quality Inspection Of Bearings


The following steps are taken to build the model

### 1.Start


### 2.  Importing Libraries: 
tensorflow and opencv , these libraries have inbuilt functions and are built under   machine learning framework. 



### 3.  Preparing dataset:
The dataset is taken from kaggle.com and it contains 9000 images of which 7000 are used for training and    2000 are used for testing. The size of a image is 300*300 pixels.



### 4.  Building of the model: 
Convolutional neural network is used to train the model , the training has many neurons that are connected to other neurons, these neurons will be assigned with weights and biases. Normally the assignment of weights is done with the help of many inbuilt functions like activation function etc. Relu sigmoid functions are used to reduce the result to be in the range of 0 to 1, like this many functions are used , the network basically contains a lot of hidden layers. 



### 5.  Analyzing the model: 
The number of times the model needs to be trained was set to 10 .ie EPOCHS After the training the accuracy that we got is around 99%. 



### 6. Testing the model:
The testing can be done by manual placing of images into the model ie. Specifying the path. This model can be imported further and can be used in other devices. Testing accuracy was around 90%. 



### 7.  Stop

SOFTWARE
Engineering design tools are usually software applications and supporting services that are majorly used for the creation of infrastructure and plant physical assets in engineering labs. All phases of this engineering work are used for the design, construction, turnover, and initial operations and maintenance of industrial facilities and infrastructure.

from tensorflow.keras.preprocessing.image import ImageDataGenerator , load_img ,img_to_array
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Activation, Dropout, Flatten, Dense, Conv2D, MaxPooling2D
from tensorflow.keras.callbacks import EarlyStopping
from sklearn.metrics import classification_report,confusion_matrix

my_data_dir = '../input/real-life-industrial-dataset-of-casting-product/casting_data/'
train_path = my_data_dir + 'train/'
test_path = my_data_dir + 'test/'

image_shape = (300,300,1)
batch_size = 32 

prediction = model.predict(img.reshape(-1,300,300,1))
if (prediction<0.5):
    print("def_front")
    cv2.putText(pred_img, "def_front", (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0, 255, 0), 2)
else:
    print("ok_front")
    cv2.putText(pred_img, "ok_front", (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0, 255, 0), 2)
  
plt.imshow(pred_img,cmap='gray')
plt.axis('off')
plt.show()


prediction = model.predict(img1.reshape(-1,300,300,1))
if (prediction<0.5):
    print("def_front")
    cv2.putText(pred_img1, "def_front", (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0, 255, 0), 2)
else:
    print("ok_front")
    cv2.putText(pred_img1, "ok_front", (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0, 255, 0), 2)
    
plt.imshow(pred_img1,cmap='gray')
plt.axis('off')
plt.show()

# SOFTWARE

Engineering design tools are usually software applications and supporting services that are majorly used for the creation of infrastructure and plant physical assets in engineering labs. All phases of this engineering work are used for the design, construction, turnover, and initial operations and maintenance of industrial facilities and infrastructure.

## CODE

from tensorflow.keras.preprocessing.image import ImageDataGenerator , load_img ,img_to_array

from tensorflow.keras.models import Sequential

from tensorflow.keras.layers import Activation, Dropout, Flatten, Dense, Conv2D, MaxPooling2D

from tensorflow.keras.callbacks import EarlyStopping

from sklearn.metrics import classification_report,confusion_matrix

my_data_dir = '../input/real-life-industrial-dataset-of-casting-product/casting_data/'

train_path = my_data_dir + 'train/'

test_path = my_data_dir + 'test/'


image_shape = (300,300,1)

batch_size = 32 


prediction = model.predict(img.reshape(-1,300,300,1))

if (prediction<0.5):

    print("def_front")

    cv2.putText(pred_img, "def_front", (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0, 255, 0), 2)

else:

    print("ok_front")

    cv2.putText(pred_img, "ok_front", (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0, 255, 0), 2)

  
plt.imshow(pred_img,cmap='gray')

plt.axis('off')

plt.show()



prediction = model.predict(img1.reshape(-1,300,300,1))

if (prediction<0.5):

    print("def_front")

    cv2.putText(pred_img1, "def_front", (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0, 255, 0), 2)

else:

    print("ok_front")

    cv2.putText(pred_img1, "ok_front", (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0, 255, 0), 2)

    
plt.imshow(pred_img1,cmap='gray')

plt.axis('off')

plt.show()





# Result
Our prototype works on RaspberryPi 3 model B microprocessor. The initial code was modified by libraries from TensorFlow and Keras.Initial testing included manually feeding a test image that belonged to a classification class through code.
The test case was successful in identifying the specific class of bearing classification the image belonged to, and the appropriate result was displayed as shown in the image below. 

![image](https://user-images.githubusercontent.com/54441613/209541184-7b16c1ed-2c23-4865-8a54-19c4eae0c722.png)

### Figure 6.2 Identification Of Defective Bearing 

In the second test case, an input image was fed to the ML model to analyze and classify. The input image belonged to the classification class ‘OK(Non-Defective)’. The test case was successful in identifying the defective bearing and the appropriate result was displayed as shown the figure below


![image](https://user-images.githubusercontent.com/54441613/209541211-d8660b56-6a6b-46ae-8d32-88655a689933.png)

### Figure 6.3 Identification Of Non Defective Bearing 



# Prototype of Quality Inspection Of Bearings

![image](https://user-images.githubusercontent.com/54441613/209541250-c42cf462-9d75-4cdc-ba2d-569ac04ae5fe.png)

![image](https://user-images.githubusercontent.com/54441613/209541269-3102a2cc-41e8-4871-a1de-785fe2d62194.png)

![image](https://user-images.githubusercontent.com/54441613/209541281-53dc0aaf-50f2-4c53-8579-b5325c47a59b.png)



# Videos of Working Prototype



https://user-images.githubusercontent.com/54441613/209541407-21f74ff2-f1e7-412f-a395-cc14dc8d5b28.mp4

https://user-images.githubusercontent.com/54441613/209541428-18bceb77-8360-4035-bd87-e42e85b7f87d.mp4



