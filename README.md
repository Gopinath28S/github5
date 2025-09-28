fake-job-detection
Fake Job Detection This project focuses on detecting fake job postings using machine learning techniques. It involves preprocessing job listing data, extracting features, training classifiers, and evaluating their performance.

📁 Dataset The dataset used is fake_job_postings.csv, which contains real and fake job listings. Columns include title, location, company profile, description, requirements, and more.

🛠️ Tools & Libraries Used Python

Pandas, NumPy

Matplotlib, Seaborn

Scikit-learn

WordCloud

📊 Steps Performed Data Loading and Inspection

Data Cleaning

Dropping unnecessary columns

Handling missing values

Feature Engineering

Merging text fields into one

TF-IDF Vectorization

Visualization

Class distribution

Word clouds for real and fake jobs

Model Training

Logistic Regression

Random Forest

Evaluation

Accuracy, classification report, confusion matrix

📈 Output Both Logistic Regression and Random Forest models are trained and tested. Their performance is evaluated using accuracy and confusion matrices. Word clouds give insight into common words in fake and real job posts.
