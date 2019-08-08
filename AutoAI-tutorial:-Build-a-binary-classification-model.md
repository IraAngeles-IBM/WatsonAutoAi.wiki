This tutorial guides you through training a model to predict whether or not a customer is likely to buy a tent from an outdoor equipment store. In this tutorial, you will create an AutoAI experiment in IBM Watson Studio to build a model that analyzes your data and selects the best model type and estimators to produce, train, and optimize pipelines, which are model candidates. After reviewing the pipelines, you will save one as a model, deploy it, then test it to get a prediction.

# Prerequisite

## Create a project in Watson Studio

Sample data
Download the sample training data file to your local computer from here: [GoSales.csv](https://github.com/IraAngeles-IBM/WatsonAutoAi/blob/master/GoSales.csv) external link

The sample data is structured: in rows and columns, and saved in a .csv file.

You can view the sample data file in a text editor or spreadsheet program:

![Preview of training data](https://github.com/IraAngeles-IBM/WatsonAutoAi/blob/master/sample_data.png)

**Feature columns**

Feature columns are columns that contain the attributes on which the machine learning model will base predictions. In this historical data, there are four feature columns:

* GENDER: Customer gender
* AGE: Customer age
* MARITAL_STATUS: “Married”, “Single”, or “Unspecified”
* PROFESSION: General category of the customer’s profession, such “Hospitality” or “Sales”, or simply “Other”

**What do you want to predict?**

You will be asked to choose the column label representing the values your model will predict.

In this tutorial, the label column is the IS_TENT column:

* IS_TENT: Whether or not the customer bought a tent

The model built in this tutorial will predict whether a given customer is likely to purchase a tent.

## Steps overview

This tutorial presents the basic steps for building and training a machine learning model using model builder in Watson Studio:

1. [Build and train the model](https://github.com/IraAngeles-IBM/WatsonAutoAi/wiki/Step-1:-Build-and-train-the-model)
2. [Deploy the trained model](https://github.com/IraAngeles-IBM/WatsonAutoAi/wiki/Step-2:-Deploy-the-trained-model)
3. [Test the deployed model](https://github.com/IraAngeles-IBM/WatsonAutoAi/wiki/Step-3:-Test-the-deployed-model)
