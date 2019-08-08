This tutorial guides you through training a model to predict whether or not a customer is likely to buy a tent from an outdoor equipment store. In this tutorial, you will create an AutoAI experiment in IBM Watson Studio to build a model that analyzes your data and selects the best model type and estimators to produce, train, and optimize pipelines, which are model candidates. After reviewing the pipelines, you will save one as a model, deploy it, then test it to get a prediction.

# Prerequisite

## Create a project in Watson Studio

Sample data
Download the sample training data file to your local computer from here: GoSales.csv external link

The sample data is structured: in rows and columns, and saved in a .csv file.

You can view the sample data file in a text editor or spreadsheet program:

Preview of training data

`GENDER	AGE	MARITAL_STATUS	PROFESSION	IS_TENT	PRODUCT_LINE	PURCHASE_AMOUNT`
`M	27	Single	Professional	TRUE	Camping Equipment	144.78`
`F	39	Married	Other	FALSE	Outdoor Protection	144.83`
`F	39	Married	Other	FALSE	Outdoor Protection	137.37`
`F	56	Unspecified	Hospitality	FALSE	Personal Accessories	92.61`
`M	45	Married	Retired	FALSE	Golf Equipment	119.04`
`M	45	Married	Retired	FALSE	Golf Equipment	123.76`
`F	39	Married	Other	FALSE	Outdoor Protection	142.23`
`F	49	Married	Other	FALSE	Golf Equipment	105.96`
`F	49	Married	Other	FALSE	Golf Equipment	109.21`
`M	47	Married	Retired	FALSE	Golf Equipment	117.58`
`M	47	Married	Retired	FALSE	Golf Equipment	115.03`
`M	21	Single	Retail	FALSE	Personal Accessories	112.03`
`F	66	Married	Other	FALSE	Golf Equipment	108.11`
`F	35	Married	Professional	FALSE	Golf Equipment	152.95`
`M	20	Single	Sales	TRUE	Mountaineering Equipment	124.66`

Feature columns

Feature columns are columns that contain the attributes on which the machine learning model will base predictions. In this historical data, there are four feature columns:

* GENDER: Customer gender
* AGE: Customer age
* MARITAL_STATUS: “Married”, “Single”, or “Unspecified”
* PROFESSION: General category of the customer’s profession, such “Hospitality” or “Sales”, or simply “Other”

**What do you want to predict?**

You will be asked to choose the column label representing the values your model will predict.

In this tutorial, the label column is the IS_TENT column:

IS_TENT: Whether or not the customer bought a tent
The model built in this tutorial will predict whether a given customer is likely to purchase a tent.

Steps overview
This tutorial presents the basic steps for building and training a machine learning model using model builder in Watson Studio:

Build and train the model
Deploy the trained model
Test the deployed model
Step 1: Build and train the model
1.1 Specify basic model details
From the Assets page of your project in Watson Studio, click Add to project and choose AUTOAI EXPERIMENT.
In the page that opens, fill in the basic fields:
Specify a name and optional description for your new model.
Confirm that the IBM Watson Machine Learning service instance that you associated with your project is selected in the Machine Learning Service section.
Click Create.
1.2 Add training data
Upload the training data file, GoSales.csv, from your local computer by dragging the file onto the data panel or by clicking browse and then following the prompts.

1.3 Train the model
Choose IS_TENT as the column to predict. AutoAI analyzes your data and determines that the IS_TENT column contains True/False information, making this data suitable for a binary classification model. The default metric for a binary classification is ROC/AUC. 
Choosing a prediction column
Click Run experiment. As the model trains, you will see an infographic that shows the process of building the pipelines. 
Building model pipelines
For a list of estimators available with each machine learning technique in AutoAI, see: AutoAI implementation detail

1.4 Choose a pipeline
Once the pipeline creation is complete, you can view and compare the ranked pipelines in a leaderboard. 
Pipeline leaderboard

Choose Save model from the action menu for Pipeline 1. This saves the pipeline as a Machine Learning asset in your project.

Step 2: Deploy the trained model
Before you can use your trained model to make predictions on new data, you must deploy the model.

You can deploy the model from the model details page. You can access the model details page in one of these ways:

Clicking on the model name in the notification displayed when you save the model.
Open the Assets page for the project containing the model and click the model name in the Machine Learning Model section.
From the model details page:

Click the Deployments tab.
Click Add Deployment.
In the page that opens, fill in the fields:
Specify a name for the deployment.
Select “Web service” as the Deployment type.
Click Save.
After you save the deployment, click on the deployment name to view the deployment details page.

Step 3: Test the deployed model
You can test the deployed model from the deployment details page:

On the Test tab of the deployment details page, enter the following test data.
{"input_data":[{
        "fields": ["GENDER","AGE","MARITAL_STATUS","PROFESSION","PRODUCT_LINE","PURCHASE_AMOUNT"],
        "values": [["M",27,"Single", "Professional","Camping Equipment",144.78]]
}]}
Note that the test data replicates the data fields for the model with the exception of the prediction field.

Click Predict to predict whether a customer with the entered attributes is likely to buy a tent. The resulting prediction indicates that a customer with the attributes entered has a very high probability of purchasing a tent. 
Tent model prediction
