# PAC LEARNING MODULE CALCULATOR
## TECHNICAL MANUAL
### by Felipe Lopes

This document can be downloaded
[Technical Manual PAC Learning Module Calculator EN.pdf](https://github.com/felipeservicos/PacLearningModuleCalculator/files/11928765/Technical.Manual.PAC.Learning.Module.Calculator.EN.pdf)


## MOTIVATION

With an increasing number of machine learning algorithms emerging, it is important to pay attention to learning capacity. Large volumes of data and misdimensioning of an algorithm can result in significant project costs, team time, reengineering, and training failures.

In order to help mitigate these problems, the PAC Learning Module Calculator has been developed, which can suggest effective machine learning algorithms for your project.

This application was created with the aim of enhancing already known techniques of sample complexity. The main objective is to provide decision support on the machine learning algorithm to be used.

By analyzing the dataset characteristics, it is possible to understand the potential learning capacity as well as the minimum samples required for effective training of a specific model. Essentially, in PAC Learning (Probably Approximately Correct Learning), it allows for generalization of error through mathematical and statistical treatments. It is an object of study in information theory that allows, even without specific knowledge of the algorithm, to obtain the complexity of a given sample. The idea behind PAC Learning is to apply the concept of Vapnik Chervonenkis dimension, Haussler's theorem, and Rademacher noise absorption.

The idea is for other developers and researchers to reuse, modify, and evolve this application for other ML algorithms as research on the topic advances.

## TECHNOLOGIES USED

The application is divided into FRONTEND and BACKEND.

**### In the Frontend:**

It is a decision support dashboard.

Vue.js was used as the JavaScript framework and material design components for the graphical elements.

Basically, the frontend consumes two endpoints to obtain information: "/runSimulations" and "/lowerBoundsSamplesBetweenAccuracyAndReliability".

The dashboard is a fork of an existing template under the MIT license available at: https://github.com/creativetimofficial/vue-material-dashboard
**Credits: creativetimofficial**

The dashboard was modified to meet the core module that performs the calculations was commited in this repository: https://github.com/felipeservicos/vue-material-dashboard

**### In the Backend:**

It is the core module called PAC Learning Calculator, designed with the intention of allowing code reuse.

SpringBoot Framework and Java JDK 17 were used. The application works by providing REST services. Two endpoints were created in its controller: "/runSimulations" and "/lowerBoundsSamplesBetweenAccuracyAndReliability".

The repository with the entire source code of the application is located at: https://github.com/felipeservicos/PacLearningModuleCalculator

Installation instructions for local installation can be found at: https://github.com/felipeservicos/PacLearningModuleCalculator/wiki/Installation-Instructions

A user manual is available at: https://github.com/felipeservicos/PacLearningModuleCalculator/wiki/Users-Manual

## ARCHITECTURE MODEL

The software aims to separate its components into layers, following the Domain-Driven Design (DDD) approach, focusing precisely on the application domain. It is executed from a single FatJar file. Once executed, the application provides REST APIs to be consumed. The organization is shown in the figure below: 

![image](https://github.com/felipeservicos/PacLearningModuleCalculator/assets/42394525/837f2da7-d73f-4a66-a78a-72af3d422cb9)

As you can see, in addition to the "test" package for unit tests, the "controller," "infrastructure," "model," and "service" packages are present.

Below is the PAC Learning Module calculator with its expanded packages, showing the files that each one comprises:
![image](https://github.com/felipeservicos/PacLearningModuleCalculator/assets/42394525/f2328e09-6ae1-4bb5-b3b6-a6715ef93532)

## CLASS DIAGRAM
![Documentação](https://github.com/felipeservicos/PacLearningModuleCalculator/assets/42394525/adea3539-7374-4e9e-9c49-2d2a58c1cca3)


## FUNCTIONAL MODEL

### SERVICE PACKAGE

As shown in the above figure, we can notice an interface called "IPACLearningCalculator" in the "service" package, which has two methods:

- One that estimates the VCDim (Vapnik Chervonenkis dimension)
- One that calculates the minimum sample size using Haussler's theorem.

All service classes in the project's service package implement this interface. Each service class represents a machine learning algorithm.

Below is the contract of the interface:

![image](https://github.com/felipeservicos/PacLearningModuleCalculator/assets/42394525/93be78af-367e-40ec-ad6d-ef90ffe46e45)

### MODEL PACKAGE

In model, there are 2 classes and an ENUM, namely:

CalculatorModelBuilder → As a best practice, a parameter builder design pattern was implemented, modeled to allow the addition and customization of any attribute and correct object assembly. This class is also responsible for calculating the VCDims for each algorithm.

MachineLearningModelEnum → An ENUM that holds the names of the algorithm models. Currently, there are four: LINEAR_REGRESSION, RANDOM_FOREST, SVM, NEURAL_NETWORK.

SpecsModel → A class used to encapsulate the calculated results: Algorithm type, VCDim, and minimum samples. Once encapsulating the results, it can return these calculations in a request.

### CONTROLLER PACKAGE

In the controller, there is only one class, PACLearningController, which is responsible for handling requests and returning a JSON response.

At the root of the project, there is the "PacLearningModuleCalculatorApplication" class, which is the starting class of any Spring Boot application.


### REQUEST FLOW IN "/runSimulations"

This API calculates the minimum quantities of VCDims for each machine learning algorithm and returns a list of "SpecsModel".

- The controller receives the request with the data.
- A CalculatorModelBuilder object is instantiated with the input data.
- Each service object for each ML type is instantiated, passing the builder as a parameter.
- The instantiated service object calls a method to estimate the VCDim.
- The instantiated service object calls a method to estimate the number of samples.


### REQUEST FLOW IN "/lowerBoundsSamplesBetweenAccuracyAndReliability"

This API, given the ML algorithm model, an accuracy and reliability range, calculates the minimum samples for each value in the interval. It returns a matrix of sample distribution.

- The controller receives the request with the data.
- A CalculatorModelBuilder object is instantiated with the input data.
- A service object for the chosen algorithm is instantiated, passing the builder as a parameter.
- The instantiated service object calls a method to estimate the VCDim for each value in the interval, accumulating it in a vector.
- The instantiated service object calls a method to estimate the number of samples for each value in the interval, accumulating it in a vector.


## USE CASES

**### Scenario 1:**

A data scientist can use this software to reduce the number of trainings in their model, thus reducing costs.

For this scenario, the scientist would only need to run the application according to the installation documentation and then consult the user manual and follow the step-by-step usage recommendations. Both the installation and user manuals are available in this repository.

**### Scenario 2:**

A researcher can reuse the software and enhance it by adding other functionalities and ML algorithms.

For this scenario, the researcher could fork this repository, then run the application according to the installation documentation, consult the user manual, and follow the step-by-step usage recommendations. Over time, they can implement their solutions in the code and even suggest a pull request to this repository, contributing to the advancement of this open-source solution. The technical, installation, and user documentation are available in this repository.


## EXAMPLES OF PROBLEMS/RESTRICTIONS IN SOFTWARE USAGE

**### Scenario 1:**

A user who is not familiar with the functioning of basic ML algorithms may have difficulty using this software and entering the necessary data, causing errors in sample dimensioning and complexity.

For this scenario, the user would need to read more about the mentioned algorithms in this document and seek to better understand the app for optimal use.

**### Scenario 2**

A data scientist may not yet be familiar with their dataset and extract only a few features for the model or input strongly dependent variables, reducing the degree of error generalization in the application.

For this scenario, the scientist can study the dataset more thoroughly, extract the maximum number of features, and express more characteristics of the model.

# **FUNCTIONAL REQUIREMENTS**

**[RF001]** Estimate the Vapnik Chervonenkis dimension for each machine learning model

The system should calculate the VCDims based on the provided inputs.

**[RF002]** Calculate the minimum sample size for a specific machine learning algorithm

The system should calculate the minimum samples required for each ML algorithm.

**[RF003]** Calculate the sample distribution given a range of accuracy and confidence for a specific machine learning algorithm

The system should calculate the sample distribution matrix based on the algorithm type and interval.

# **NON-FUNCTIONAL REQUIREMENTS**

**[NF001]** The system requires at least 1GB of RAM to run.
