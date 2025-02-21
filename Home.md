**Corrosion Rate Prediction Using Machine Learning**
***


**Project Overview**

This project aims to develop a predictive model for estimating the corrosion rate of metals based on key environmental parameters such as temperature, pH, salinity, and exposure time. By leveraging machine learning techniques, the model assists in material selection and maintenance planning within industrial applications.
***


**Technologies Used**

* _Programming Language_: Python

* _Libraries_: Pandas, Scikit-Learn, Matplotlib, Seaborn

* _Machine Learning Models_: Linear Regression, Random Forest Regressor

***

**Dataset**

The dataset includes:

* _Features_: Temperature, pH, Salinity, Exposure Time

* _Target Variable_: Corrosion Rate (mm/year)

* _Dataset Sources_:[NIMS Corrosion Data Sheet (CoDS)](https://pmc.ncbi.nlm.nih.gov/articles/PMC7476538/)
                  [Mendeley Corrosion Database](https://data.mendeley.com/datasets/jfn8yhrphd/1)

***

**Project Workflow**

* _Data Preprocessing_: Handling missing values, selecting relevant features, and applying scaling techniques.

* _Model Training:_ Implementation of Linear Regression and Random Forest Regressor models.

* _Evaluation_: Performance assessment using Mean Absolute Error (MAE), Mean Squared Error (MSE), and R² Score.

* _Results Analysis_: Comparison of model performance, with Random Forest achieving an R² score exceeding 0.9.
***


**Results and Insights**

* The Random Forest Regressor demonstrated superior predictive accuracy compared to Linear Regression.

* Feature importance analysis indicated that temperature and salinity had the highest influence on corrosion rate predictions.
***


**How to Run the Project**

To set up and run this project, follow these steps:

_Clone the Repository_:

git clone [https://github.com/rishika-shresth/corrosion-prediction](https://github.com/rishika-shresth/corrosion-prediction)

_Install the required dependencies_:

pip install pandas scikit-learn matplotlib seaborn

_Execute the Python script_:

python corrosion_prediction.py

_Repository Link_

For more details and access to the project files, visit the GitHub repository:https://github.com/rishika-shresth/corrosion-prediction

***
