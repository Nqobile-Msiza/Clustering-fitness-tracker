🏃‍♀️ Fitness Tracker Data Clustering

📌 Overview

This project applies K-Means clustering to classify users based on their daily step count and nightly sleep hours using synthetic fitness tracker data. The goal is to demonstrate how unsupervised machine learning can be used to identify distinct user activity groups, such as active, moderately active, and least active individuals.

The project was completed as part of CMPG 313 Assignment 3 and explores the use of NumPy, scikit-learn, and Matplotlib for data generation, clustering, and visualization.

🧠 How It Works

1. Data Generation
Three synthetic clusters are created using random uniform distributions:

Active: 8,000–12,000 steps, 7–9 hours sleep

Moderately Active: 5,000–8,000 steps, 6–7.5 hours sleep

Least Active: 2,000–5,000 steps, 5–6.5 hours sleep

Cluster sizes are randomly chosen between 100 and 1,000 (in steps of 100).

2. Clustering
K-Means (with n_clusters=3) is applied to group users based on their step and sleep data.

The algorithm assigns each user to one of three clusters.

3. Visualization
Scatter plots are generated before and after clustering to visualize the groupings.

Colors represent cluster assignments after K-Means.

4. Analysis
Average steps and sleep hours are calculated for each generated cluster and each K-Means cluster.

Observations are made about how well the algorithm separated the groups.

🚀 Getting Started

Prerequisites
Make sure you have Python 3.x installed along with the required libraries:

bash
pip install numpy pandas matplotlib scikit-learn
Running the Script
Clone the repository:

bash
git clone https://github.com/your-username/fitness-clustering.git
cd fitness-clustering
Run the script:

bash
python fitness_clustering.py
The script will output:

Average statistics for the generated clusters

A scatter plot of the raw data

K-Means clustering results with averages

A colored scatter plot showing the clusters

📊 Example Output

Generated Data Averages (Before Clustering):

Cluster	Users	Avg Steps	Avg Sleep
Active	400	10083.79	7.98
Moderately Active	1000	6473.12	6.75
Least Active	500	3541.96	5.77
K-Means Cluster Averages (After Clustering):

Cluster	Users	Avg Steps	Avg Sleep
Cluster 0	579	3756.87	5.90
Cluster 1	965	6664.44	6.81
Cluster 2	356	10312.37	7.97
Visualizations
Before Clustering: Unlabeled scatter plot of all users.

After Clustering: Color-coded scatter plot showing K-Means groupings.

🔍 Observations

Step count was the primary distinguishing factor between clusters.

Sleep hours showed some overlap, indicating that steps contributed more to the separation.

K-Means successfully identified three distinct groups corresponding to activity levels.

🚀 Future Enhancements

Add real-world fitness tracker datasets

Include additional features like heart rate, calories burned, or distance walked

Evaluate clustering quality using metrics like silhouette score

Build a simple dashboard to visualize user segments interactively

📝 Conclusion

This project successfully demonstrates the use of K-Means clustering to segment users based on physical activity and sleep patterns. It highlights how unsupervised learning can be applied in health and fitness applications to better understand user behavior and tailor recommendations.




