# App-Store-Data-Analysis
#Dataset: Apple App Store dataset sourced from Kaggle. 
#Project type: Self-directed Power BI analysis and dashboard development. 
#Objective: Practice data modeling, visualization, interactive filtering, and analytical storytelling.


Mobile App Store Analysis

Overview:

This project analyzes data from 7,197 applications in the Apple iOS App Store to explore application popularity, user ratings, genres, application versions, and selected app characteristics.

The analysis focuses on three main areas:

Application and genre performance
User ratings and review volume
The relationship between ratings and factors such as supported languages, supported devices, and price

⸻

1. Application and Genre Performance

Among the applications analyzed, Facebook had the highest total review volume, with approximately 30 million reviews and an average user rating of 3.0.

At the genre level, Social Networking had the highest total review volume, while Games was the largest genre by number of applications, with approximately 3,862 applications.

The first dashboard examines the relationship between applications, genres, application versions, review volume, and user ratings.

User Ratings Across Latest Application Versions

The first chart compares the average user ratings of the latest versions of applications with the highest review volumes.

The Games genre is prominent in this comparison because of the large number of applications it contains. Within Social Networking, the latest version of WhatsApp Messenger received a high average rating compared with the other applications shown.

However, the results also demonstrate that the rating of an application’s latest version does not necessarily correspond to its overall review volume or historical popularity.

Total Review Volume by Application

Facebook has the highest total review volume among the applications in the dataset, followed by other highly reviewed applications such as Instagram and Clash of Clans.

An important observation is that review volume and average rating do not necessarily move together. An application can have a very large number of reviews without having the highest average rating. Therefore, popularity, as measured by review volume, should not be interpreted as an indicator of user satisfaction.

Top Application Genres by Average User Rating

The dashboard also compares genres according to their average user ratings.

This comparison shows that genres differ in their average ratings, while the number of applications and the amount of review activity vary considerably between genres.

Genre Performance

The genre-performance visual compares average ratings with total review volume and allows the results to be explored through slicers.

Filtering the dashboard to Social Networking shows that Facebook and Pinterest account for a substantial share of the review activity within the genre. This suggests that the overall performance of some genres can be strongly influenced by a small number of highly reviewed applications.

When filtering to Photo & Video, Instagram becomes the dominant application in terms of review volume. This provides another example of how an individual application can have a strong influence on the overall review activity of its genre.

The same pattern can be observed in other genres. For example, within the Reference genre, Bible has a particularly high average rating, although its review volume is considerably lower than that of the largest applications in the dataset.

Overall, the slicer analysis demonstrates that genre-level results can sometimes be driven disproportionately by a few applications.

⸻

2. Factors Associated With User Ratings

The second dashboard examines whether user ratings appear to be related to:

Number of supported languages
Number of supported devices
Application price

Scatter plots were used to investigate these relationships.

Supported Languages

The distribution of applications across supported languages does not show a clear relationship between the number of supported languages and average user rating.

Applications with both relatively few and relatively many supported languages can receive high or low ratings.

Supported Devices

The same pattern appears when examining supported devices.The data points are widely distributed, and there is no obvious relationship between the number of supported devices and average user rating.

Price

The relationship between application price and average user rating is also unclear. Although the trend line suggests some direction in the relationship, the observations are widely dispersed and there are relatively few applications at higher price levels.

Therefore, based on this exploratory analysis, price alone does not appear to be a strong explanation for differences in user ratings.

Overall Finding

The three scatter plots do not show a clear relationship between user ratings and the number of supported languages, supported devices, or application price.

These factors may influence the user experience in individual cases, but the visual analysis suggests that they do not independently explain differences in average user ratings within this dataset.

⸻

Conclusion

This analysis shows that application popularity and user satisfaction are not necessarily the same thing.

Facebook has the largest review volume, while other applications and genres achieve higher average ratings. The genre analysis also shows that a small number of highly reviewed applications can substantially influence the overall review activity of a genre.

The analysis of supported languages, devices, and price does not reveal clear relationships with user ratings. This suggests that other factors not examined in this project may play a more important role in determining user satisfaction.

Overall, the project demonstrates how Power BI can be used to move from descriptive statistics to comparative and exploratory analysis, using interactive dashboards, slicers, and multiple visualizations to investigate patterns within app-store data.
