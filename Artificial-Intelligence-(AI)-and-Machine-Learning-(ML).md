<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style> 
        body { 
            font-family: Arial, sans-serif; 
            background-color: #f4f4f9; 
            margin: 0; 
            padding: 20px;
        }
        h2 {
            color: #333;
            text-align: center;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin: 20px 0;
            background-color: #fff;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
        }
        th, td {
            padding: 15px;
            text-align: left;
        }
        th {
            background-color: #4CAF50;
            color: white;
            font-size: 16px;
            text-transform: uppercase;
        }
        tr:nth-child(even) {
            background-color: #f2f2f2;
        }
        tr:hover {
            background-color: #e9f5e9;
        }
        td a {
            color: #4CAF50;
            text-decoration: none;
            font-weight: bold;
        }
        td a:hover {
            text-decoration: underline;
        }
    </style>
</head>
<body>

<h2>Project Overview</h2>

<table>
    <thead>
        <tr>
            <th>Project Name</th>
            <th>Description</th>
            <th>Technologies Used</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td class="project-title">Natural Language Processing (NLP): Stock Sentiment Analysis</td>
            <td class="project-description">
                Designed and developed a Natural Language Processing (NLP) model to perform sentiment analysis on stock-related news articles, assessing their impact on stock prices. The model processed historical news data, categorizing sentiment polarity as positive, neutral, or negative. By aggregating sentiment scores weekly, the system identified trends in market sentiment, empowering financial analysts to make data-driven investment decisions and optimize strategies for improved client outcomes.
                <br><br>
                <a href="https://github.com/joyjitroy/Machine_Learning/blob/Machine_Learning/NLP_Stock_Sentiment_Analysis_Full_Code.ipynb">Stock Sentiment Analysis</a>
            </td>
            <td>Python, Pandas, NumPy, Gensim, Torch, Sentence Transformers, Scikit-learn, Hugging Face Hub</td>
        </tr>
        <tr>
            <td class="project-title">Computer Vision: Plant Seeding Classification</td>
            <td class="project-description">
                The agriculture industry is in urgent need of modernization, as manual tasks like checking plant growth and identifying different plants and weeds remain labor-intensive. Despite advancements in agricultural technology, workers still spend significant time on these tasks. Artificial Intelligence (AI) and Deep Learning have the potential to revolutionize the industry by reducing the need for manual labor in identifying plants, improving efficiency, and crop yields. This shift could free up workers for more strategic decision-making and lead to more sustainable agricultural practices over time.
                <br><br>
                The aim of this project is to build a Convolutional Neural Network (CNN) to classify plant seedlings into their respective categories.
                <br><br>
                <a href="https://github.com/joyjitroy/Machine_Learning/blob/Machine_Learning/Computer_Vision_Plant_Seedlings_Classification.ipynb">Plant Seedlings Classification</a>
            </td>
            <td>Python, TensorFlow, Keras, OpenCV</td>
        </tr>
        <tr>
            <td class="project-title">Artificial Neural Networks: Bank Customer Churn Prediction</td>
            <td class="project-description">
                Designed and developed a feed-forward Artificial Neural Network (ANN) classifier to predict customer churn for a bank, identifying at-risk customers who are likely to leave within the next 6 months. The ANN model analyzed customer data to determine key factors influencing churn decisions, enabling targeted retention strategies and informed service improvements to enhance customer satisfaction and loyalty.
                <br><br>
                <a href="https://github.com/joyjitroy/Machine_Learning/blob/Machine_Learning/Bank_Customer_Churn_Prediction_using_Artificial_Neural_Networks.ipynb">Bank Customer Churn Prediction</a>
            </td>
            <td>Python, TensorFlow, Keras, Pandas</td>
        </tr>
        <tr>
            <td class="project-title">Decision Tree Based Model: AllLife Bank Personal Loan Conversion Prediction</td>
            <td class="project-description">
                Developed a predictive model for AllLife Bank to identify high-probability liability customers for personal loan conversion. Utilized tree-based models (Decision Trees, Random Forest, Gradient Boosting) to analyze customer attributes and predict loan purchase likelihood. Insights from the model will inform targeted marketing campaigns to increase conversion rates.
                <br><br>
                <a href="https://github.com/joyjitroy/Machine_Learning/blob/Machine_Learning/AllLife_Bank_Personal_Loan_Campaign.ipynb">AllLife Bank Personal Loan Conversion Prediction</a>
            </td>
            <td>Python, scikit-learn, Pandas, Matplotlib</td>
        </tr>
        <tr>
            <td class="project-title">Classification Model: Thera Bank Credit Card Churn Prediction</td>
            <td class="project-description">
                Developed a classification model for Thera Bank to predict credit card churn and identify at-risk customers. Utilized ensemble learning techniques, combining multiple tree-based models (Random Forest, Gradient Boosting, XGBoost, etc.) to analyze customer data and predict the likelihood of churn. Insights from the model will inform targeted retention strategies to improve customer satisfaction and reduce churn rates.
                <br><br>
                <a href="https://github.com/joyjitroy/Machine_Learning/blob/Machine_Learning/Credit_Card_Users_Churn_Prediction.ipynb">Thera Bank Credit Card Churn Prediction</a>
            </td>
            <td>Python, scikit-learn, Pandas, XGBoost</td>
        </tr>
        <tr>
            <td class="project-title">Data Science: FoodHub Predictive Analysis</td>
            <td class="project-description">
                Analyzed data for FoodHub, a food aggregator company, to enhance customer experience. Investigated demand for different restaurants, order patterns, and customer ratings. Utilized Python to extract insights from the dataset, providing actionable recommendations to improve business outcomes and inform strategic decisions.
                <br><br>
                <a href="https://github.com/joyjitroy/Machine_Learning/blob/Machine_Learning/FoodHub%20Predictive%20Analysis.ipynb">FoodHub Predictive Analysis</a>
            </td>
            <td>Python, Pandas, NumPy, Matplotlib</td>
        </tr>
    </tbody>
</table>

</body>
</html>
