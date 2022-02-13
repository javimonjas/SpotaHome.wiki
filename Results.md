# DATA SCIENTIST TECHNICAL EXERCISE RESULTS

## 1.- Validate Rules of DOE
### 1.1 Validate: A user may be assigned to only one variant. There should be no events for the same user in different variants.
 * There are 38 users with web logs in both groups
 * **Treatment** : I have eliminated all these users from the final table.
### 1.2 Test: A booking request always has a revenue greater than zero.
* There are 16 users that made booking request with revenue equal to NaN
* There are 20 users that made booking request with revenue equal to 0
* **Treatment**: I have eliminated all these users from the final table.
### 1.3 Test: A user can perform only one booking request.
Once the observations that do not meet the above conditions have been cleared, there are no users who makes multiple booking request.

## 2.- Modelization Table
For statistical purposes the modelling table "df_clean0_group" is have been defined at user level, summarizing the raw access log o website. Resulting in a table conposed of #1638 id_users, it contains the following new variables:
- booking request: the user_id has realized a booking request
- visit_Num: num. iterations (web visit)
- max_datetime: last datetime interaction
- revenue: sum revenue

## 3.- Descriptive Analysis
Before start to answer the questions, i did a descriptive análisis of the:
- detail table: df_clean0
- summarize table (id_user): df_clean0_group

## 4.- Questions
### 4.1 ¿What is the uplift or downlift in the treatment group, if there’s any? Is it statistically significant at 95% or 99% level? Indicate the kind of test performed and p-value.
* percentage of customer that made a booking request is 20.757
* to test whether there is a statistical relationship between booking and variant I decided to use logistic regression.
* **Result:** 
    *       Control group is significative at 95% level (we can reject Logistic Regression HO), but we cant reject the at 99% (we fail to reject H0)
    *       The results shows that users who are in the control group(variant="A") are 1,36 times (ODDS Ratio) more likely to make a booking request than users in the treatment group

### 4.2 Revenue per user
* For analyze the revenue i have selected the ANOVA technique.
* I have tested anova models with city and city & variant interaction as block effects and discarded them.
* The "variant" is very significative, it helps to explain the revenue. This is the final one way ANOVA model
* To test and measure the influence between the variant classes, i've used Tukey´s experimental control error test 
* Tukey's test show that the difference between the control & treatment group is 152.88 Euros, with a confidence upper than 99%
* For validate the conclussion reached i've tested the ANOVA assumptions
  -       errors distruited normal : checked at 95% confidence.
  -       homogeinity between groups: checked at 99% confidence
  -       independence observaions: Garantized by design 

## 5. What would be your recommendation to stakeholders regarding rolling out or rolling back the experiment?
If we combine the results of the two experiments we can conclude that price increase is the right strategy  (61,83 euros vs 47.72)
- Despite penalizes booking request
    - 1.3 times (ODDS RATIO)  
    - 17% conversion rate in Treatment Group vs 23% Control Group
- It implies a high revenue difference between groups (76% of revenue increase)

-The fixed cost is included in the first part (control group), so apply this increase could be very profitable.

## 6.-  Kernel density Plot
* Both distributions are located in very differents revenue values, there is only a little overlapping between their tails
* the control group has a more light tail (that is, more concentrated)
* Treatment group has a light left sckewed distribution.

## 7.-Can you determine the “average” revenue per booking request in each variant, with a confidence interval of 95%? (e.g. “352.25 euros +/- 22.3 euros” , or “[329.95, 375.55] euros”). Choose an appropriate distribution as assumption.

i've supposed that the revenue follow a normal distribution in each group

**RESULTS**

Revenue 95%

| Group | LCI | Average |UCI|
|--|--|--|--|
| Control Group | 197.54 | 199.23 |200.93|
| Treatment Group | 349.91 | 352.12 |354.33|

## 8.- Finally, determine what was the percentage increase of the fees in treatment group. It is a reliable determination?
* The treatment group increased its fees by 77%, this increase is out of all logical business margins, but in this data its works ;)






