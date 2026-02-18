# Audiobooks-Repurchase-Prediction
Audio Books Repurchase Predictive Deep Learning Model

## Project Overview:
End-to-End Deep Learning Model training, validation and testing for predicting customers behavior against repurchasing audiobooks.

## Data License and Attribution:
This data was offered by the 365DataScience.com team as a part of the Deep Learning with TensorFlow 2 Course.

## Files:
1. requirements.txt:
    * Libraries used in pre-preocessing and model training and required to be downloaded before executing the code locally.
1. Audiobooks_data.csv:
    * Original Dataset.
1. 01- EDA_and_Preprocessing.ipynb:
    * Preprocessing and EDA notebook.
1. 01- data.npz:
    * Preprocessed Data tensor.
1. 02- Deep Learning Prediction Model.ipynb:
    * Deep Learning Model Implementation, Compiling, Training, Validating and Testing Notebook.
1. 01- EDA_and_Preprocessing.html:
    * Preprocessing and EDA in HTML Format.
1. 02- Deep Learning Prediction Model.html:
    * Deep Learning Model Implementation, Compiling, Training, Validating and Testing in HTML Format.
  

## Datasets Description:
1. ID -> int (Categorical-Ordinal):
    * Customer ID.
1. Book Length Overall (mins) -> float (Numerical-Continuous):
    * Sum of Audiobooks Lengths listened by the customer - in Minutes.
1. Book Length Average (mins) -> float (Numerical-Continuous):
    * Average of Audiobooks Lengths listened by the customer - in Minutes.
1. Price Overall -> float (Numerical-Continuous):
    * Sum of Audiobooks Prices purchased by the customer - in US-Dollars.
1. Price Average -> float (Numerical-Continuous):
    * Average of Audiobooks Prices purchased by the customer - in US-Dollars.
1. Review -> bool:
    * Whether the customer assigned a review or not.
1. Review 10/10 -> float (Categorical-Ordinal):
    * Average of reviews assigned by the customer from 0 to 10 (0 Not Satisfied at all & 10 Totally Satisfied).
1. Minutes Listened -> float (Numerical-Continuous):
    * Total numbers of minutes listened by the customer.
1. Completion -> float (Numerical-Continuous):
    * The completion ratio of Audo-Books listened by the customer.
1. Support Requests -> int (Numerical-Discrete):
    * Number of Support Requests opened by the customer.
1. Last Visited minus Purchase Date -> int (Numerical-Discrete):
    * Number of Days between Purchase Date and Last Visit Date.
1. Targets -> bool:
    * Whether the customer repurchased or not.

## Process:
### A. Pre-processing & EDA:
1. Data Wrangling.
1. Data Assessing:
    * Assessing Datatypes.
    * Assessing Missing Values.
    * Assessing Duplicates.
    * Checking the Distribution of columns.
    * Checking for Outliers.
1. Balancing Data.
1. Shuffling Data.
1. Splitting Data into 80% Train, 10% Validation & 10% Test.
1. Splitting Data into Inputs & Targets.
1. Standardizing Data.
1. Saving Data into a Tensor (npz file).

### B. Deep Learning Prediction Model:
1. Loading Data.
1. Building Model.
1. Compiling Model.
1. Fitting Model.
1. Fine Tuning.
1. Testing Model.

## Libraries Used:
1. numpy=2.2.5
1. pandas=2.3.3
1. scikit-learn=1.7.2
1. tensorflow=2.20.0
1. matplotlib=3.10.8
1. seaborn=0.13.2

## Model Evaluation:
The model was able to predict repurchase behavior with accuracy of 79.68%.

## Conclusion:
* Marketing Efficiency: The model ensures that approximately 80% of ads and offers are targeted at customers likely to repurchase.
* Cost Reduction: Drastically reduces wasted marketing budget on the 21% of non-returning customers.
* Business Impact: Optimizes advertising spend by focusing resources solely on high-potential customers rather than a broad, indiscriminate approach.
* Model Accuracy 

