# What is deep learning? 
<img src="https://user-images.githubusercontent.com/19599458/159597495-0d6483f5-e4af-476b-8ee6-feca7a1ec1f8.png" width="400" height="400">

- by [wikipedia](https://en.wikipedia.org/wiki/Deep_learning)

Deep Learning is no more than Neural Networks with more than one layers

# Why deep learning comparing to machine learning？
<img src="https://user-images.githubusercontent.com/19599458/159597991-5f3575a4-cac1-499d-aa95-06ec4f76a42a.png" width="400" height="400">

 - Slide by [Andrew Ng](https://www.slideshare.net/ExtractConf)

Deep Learning usually has higher accuracy than traditional learning algorithm

# Applications of Deep Learning
1. Natural Language Processing and Speech Recognition
> * Google Assistant
> * Amazon Echo 
> * Apple Siri
2. Image Classification and Instance Segmentation
> * Classification
> * Classification + Localization 
> * Object Detection / Multiple Instance Detection
> * Instance Segmentation
3. Image Generation
4. Human Pose Estimation 
> * Multi-person human pose estimation from video
5. Deep Reinforcement Learning
> * Alpha Go

# Two Main Architectures For Deep Learning
> 1. Convolutional Neural Network (CNN) applied to Computer Vision field
> 2. Recurrent Neural Network (RNN) applied to Natural Language Processing field

# Image Classification
What is the challenging for Image Classification?
1. Semantic gap (computer sees images as a grid of numbers between [0,255], usually RGB channels 8 bit, Grayscale 14 bit)
2. Viewpoint
3. Lighting conditions
4. Deformation
5. Occlusion (target object hide from some other objects)
6. Background clutter (e.g animals and ground have same color)
7. Intraclass variation

Traditional Machine Learning Approach is based on:
1. create a large dataset of images with corresponding annotation (target label, usually use one-hot encoding)
2. train a classifier using machine learning
3. evaluate the classifier on unseen image

<img width="652" alt="image" src="https://user-images.githubusercontent.com/19599458/159604720-67c7cc1b-7683-4cee-90d4-ede7d9b7e547.png"> -by Mathias Unberath EN.601.482

**Challenge**: 
1. Images exhibit lots of variation
2. Template assumption is difficult to justify
(we need higher-level representation of images via feature extraction, However, feature engineering needs strong domain knowledge)

Several Loss functions for classification: 

<img width=700 height = 50 alt="image" src="https://user-images.githubusercontent.com/19599458/159606024-d6b3cfc0-b5df-491e-9981-4de35a43dd6f.png">

1. SVM (Support Vector Machine) loss: 

<img width="214" alt="image" src="https://user-images.githubusercontent.com/19599458/159609912-81337b15-2ffa-4765-8fae-24ef0808883c.png">

2. Softmax loss:
<img width="307" alt="image" src="https://user-images.githubusercontent.com/19599458/159609660-b3266bd4-616e-4247-a074-4b05c5ab2142.png">

**Is loss function enough to find the best weight W?**

No, We need regularization! 

<img width="466" alt="image" src="https://user-images.githubusercontent.com/19599458/159610395-d5803985-31b7-4a14-8ec0-cb5d67dbd87d.png">

Some Regularization Strategy:
1. L1 / L2 norm
2. Dropout 
3. Batch normalization
4. Stochastic Depth
5. etc


