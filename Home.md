# Welcome to the video-analytics wiki!

## Goal - Video Data Analytics

* ML algorithm will be used to detect object as a person using transfer learning (Video 30 frames/sec - 60 rows are generated every second)
* Download the datasets with video data and label
* Create a python service which will overlay the text on the video frame
* Once we achieve the accuracy and performance - Create a docker which can be deployed to cloud platform
* Save it to the database
* Create a dashboard with KPI metrics


## Yolo V5 Architecture

Yolo V5 is a family of object detection architectures and models pretrained on the COCO datasets, and represents Ultralytics open-source research into future vision AI methods, incorporating lessons learned and best practices evolved over thousands of hours of research and development

## Executive Summary

* Major components include, trained model, COCO weights and configs, dataset, Yolo v5 library and computer vision library running on a pytorch environment.
* Input is video mp4 format, output is video mp4 with labels identifying person class with prediction score
* Source code, data and models will be stored in GitHub
* Using Pytorch to load the data and computer vision lib to show the video
* Lifecycle of model is as shown in the architecture
* If the KPI metrics needed performance is bad then we can retrain the model
* Retrained model will be considered good if the prediction score is 95% or above 
* Retrained model will be stored in GitHub
* Weights and Biases dashboard will be used to monitor the permanence of the model
* Python, Pytorch and CV libraries on cloud provider platform with GPU capabilities
* Estimated cost - 1 person, 2-3 weeks that includes training and testing





