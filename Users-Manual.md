# PAC LEARNING MODULE CALCULATOR
# USER MANUAL
# by Felipe Lopes

This manual can be downloaded below:
[PAC Learning Module Calculator EN.pdf](https://github.com/felipeservicos/PacLearningModuleCalculator/files/11926913/PAC.Learning.Module.Calculator.EN.pdf)

There is a DEMO [HERE](http://35.237.251.62:8080/#/dashboard)


## INTRODUCTION

With an increasing number of machine learning algorithms emerging, it is important to pay attention to learning capacity. Large volumes of data and misdimensioning of an algorithm can result in significant project costs, team time, reengineering, and training failures.

In order to help mitigate these problems, the PAC Learning Module Calculator has been developed, which can suggest effective machine learning algorithms for your project.

## WHAT TO EXPECT FROM THIS APPLICATION?

This application allows interested users in machine learning, researchers, and data scientists to determine minimum samples from a dataset for specific algorithms, as well as understand the Vapnik Chervonenkis dimension of the dataset by suggesting certain algorithms for your dataset.

## WHAT DATA DO I NEED TO PROVIDE?

Basically, the application's dashboard requests dataset characteristics and uses them in two instances:

    • By requesting information in section 1 (Green) and clicking "SEND!"
Once the information is submitted, minimum sample sizes and their VCDims (Vapnik Dimensions) will be calculated, along with a chart displaying all suggested models.

    • By requesting information in section 2 (Orange) and clicking "CALCULATE".Once the information is submitted, all probability distributions of the sample will be calculated based on the provided range and ML type.

Regarding the characteristics that need to be provided in section 1, the following can be highlighted:

    • Features: How many features are relevant for your model?
    • Target Accuracy: What level of accuracy are you aiming for?
    • Target Confidence: What level of confidence are you aiming for?
    • Tree/Forest Depth: The depth of a potential tree or forest of trees for obtaining an approximate number for random forest, even if such an algorithm is not used. This would be for comparative purposes only.
    • Number of Layers and Neurons: The number of layers and neurons for obtaining an approximate number for neural networks, even if such an algorithm is not used. This would be for comparative purposes only.

Regarding the characteristics that need to be provided in section 2, the following can be highlighted:

    • Range: The desired range for confidence and accuracy.
    • Algorithm: The desired type of machine learning for calculating the probabilities.

## PERFORMING A STEP-BY-STEP SIMULATION

### 1 - To begin, fill in the data below according to your dataset. Here, I suggest example values:

![image](https://github.com/felipeservicos/PacLearningModuleCalculator/assets/42394525/7ac4365a-303d-4118-8cda-4af05714a825)

### 2 – Click in “SEND!”

![image](https://github.com/felipeservicos/PacLearningModuleCalculator/assets/42394525/a558c03e-754b-4864-8fbf-4b9111b6cacd)


### 3 – The Dashboard will display the results as below

![image](https://github.com/felipeservicos/PacLearningModuleCalculator/assets/42394525/819e2c2a-2067-4f8f-afde-efa8ab0c0f00)



### 4 –To calculate the probability distribution in Table 2, choose the type of algorithm and fill in the range of interest and click on “CALCULATE”. Remembering that a range of 20, for example, will lead to a matrix with confidence intervals and accuracy from 99% to 80%.

![image](https://github.com/felipeservicos/PacLearningModuleCalculator/assets/42394525/be712f48-0c3c-4939-bd7a-5f8df24e7957)


### 5 – Ok! Its all! You can already get insights about your datasets!

![image](https://github.com/felipeservicos/PacLearningModuleCalculator/assets/42394525/c7b46e8d-c636-42ba-bd22-7ba81e43c991)


## **LICENSING AND WARRANTIES**

**This application is purely experimental and open source.**

**It can be used as decision support by anyone, but it disclaims any responsibility for its use in commercial projects.**

**It was developed with the intention of helping advance research in machine learning.**


