## CMPINF 0010 FINAL -- BEST NEIGHBORHOOD PROJECT
###### By Avery Fee, Corey Davis, and Ahmed Abuharba
---

### INTRO
Defining the "best neighborhood in Pittsburgh" is a murky concept. What particularly does "best" mean? To us, it meant measuring our neighborhoods in the metric of access and comfort. For our datasets, we chose the datasets of income, total neighborhood population, and enrollment, to best represent the access to resources that each neighborhood has.

### METRIC

Our group chose 3 indicators: population enrolled in school, household income, and neighborhood area. We then decided to order them in terms of most to least important so that they will be used when assessing the best neighborhood in the city. School enrollment was the most important indicator, followed by income, then neighborhood area – we considered these all important, but to different degrees when comparing neighborhood data.

For household income, we used the aggregate household income dataset, which sums the income of all households by neighborhood in 2015 inflation-adjusted dollars. We used this dataset to gain an insight to the average household income in each of the neighborhoods in Pittsburgh. We then combined this with a dataset of each neighborhood's total population so that we could find a rough estimate of the average income per household, which gave us a better grasp of each area's actual wealth. Our group also looked at two other datasets: one with the enrollment rates of kindergarten through graduate school aged residents, and another with general information on each neighborhood's area and geography.

These factors all contributed to our final decision; which neighborhood ranks the highest in **comfort and access** — our metric for measuring "bestness".

---

### ARGUMENT

One feature we looked at to decide best neighborhood in Pittsburgh was the school enrollment rate by neighborhood. To utilize this dataset, we took the amount of enrolled citizens in school in each neighborhood, and divided that amount by total population. We also chose to disqualify Oakland, as that is where Pitt's campus is, and would naturally attract more students. Here is the final graph we created.

<img src="https://public.flourish.studio/visualisation/31110584/thumbnail" width="100%" alt="chart visualization" />

In this graph, as shown, the top 5 neighborhoods in Pittsburgh with the highest enrollment rates are Terrace Village, Bluff, Squirrel Hill, Homewood North, and the Central Business District. The most enrolled neighborhood in Pittsburgh is Terrace Village, making it a strong candidate for one of the best neighborhoods in Pittsburgh. Between the average income graph, and the enrollment percentage graph, the Central Business District appears twice, solidifying it as another strong candidate for one of the best neighborhoods.

Following the examination of household income data, neighborhoods were ranked from highest to lowest aggregate household income. The top five neighborhoods by aggregate household income were Squirrel Hill South ($659,886,300), Shadyside ($605,635,700), Squirrel Hill North ($577,467,500), Brookline ($366,945,900), and Point Breeze ($314,958,500).

<img src="https://public.flourish.studio/visualisation/31091350/thumbnail" width="100%" alt="chart visualization" />

###### Note: We apologize that the graph does not have an adequate width for the number of labels. The platform we used to visualize the data keeps adjustment features behind a paywall.


These findings suggest that the total household income is relatively high in Shadyside, Squirrel Hill North, and Squirrel Hill South. A drawback to using this particular set of data was that it took total income and not mean income per household into account. This leads to the fact that more populated neighborhoods naturally have higher totals. The distinction between these two is important when talking about different neighborhoods. In order to use this dataset, we combined it with a table of neighborhood population, then used a formula column to get each neighborhood's average income per estimated four-person household. Although, of course, not every household in every neighborhood is exactly four people, but an assumption like this gets us a much closer estimation of average income than the aggregate data.

<img src="https://public.flourish.studio/visualisation/31091787/thumbnail" width="100%" alt="chart visualization" />

As shown here, when run through these calculations, we now find that the neighborhood with the highest average household income is, by far, the Strip District, with an average annual income of almost five hundred thousand between about 187 households. This makes the Strip District a strong contender for the best neighborhood in Pittsburgh, followed up by Allegheny West, North Shore, Point Breeze, and the Central Business District.
We used income as one of three factors to choose the best neighborhood, but not as the only factor. Since that was our group's second most important criterion, these findings support our conclusion while still giving school enrollment a larger impact on our final decision. 

As a lesser factor in our consideration of Pittsburgh's best neighborhood, we also looked at the size of each neighborhood and used this to calculate how much space was available for development. More space means more room for public facilities, housing, and other resources. More space also reduces the risk of a claustrophobic or chaotic atmosphere within the neighborhood which some residents could find uncomfortable.

<img src="https://public.flourish.studio/visualisation/31094254/thumbnail" width="100%" alt="chart visualization" />

The graph is sorted by size, which leaves Squirrel Hill, Brookline, Lincoln-Lemington-Belmar, Hays, and Carrick as our top five candidates in terms of physical space. 

To make our final decision, we started with enrollment in school, as that was our top priority. We took our top candidates from that category and compared how well they did in other areas. The top two neighborhoods with high enrollment percentages *and* estimated income were the Central Business District and Northern Squirrel Hill. Finally, we looked at physical space, where Squirrel Hill has almost double the amount of the Business District. Since Squirrel Hill has an enrollment rate of more than fifty percent, has nearly double the amount of space, and only makes about four thousand less in average household income than the Central Business District, we determined that Northern Squirrel Hill was our winner for Best Neighborhood in Pittsburgh.

---

### PROJECT CONCLUSIONS

Working on this project, I learned quite a bit about time management, as well as working with data in spreadsheets, and understanding the CSV format. In this project, I helped a fair amount with planning, and learned how to sort through a spreadsheet, as well as hosting the repository on GitHub where we stored our datasets. Something I wished I could have done better is communication, as I was often unavailable to meet with my group due to time constraints with my other courses. I am happy with our results, but we could have done better. --Corey

The great thing about working on this project was learning how data can be used to make comparisons between neighborhoods and uncover trends that would otherwise go unnoticed. I found that it is important to think about what a dataset is actually measuring, for example, aggregate household income is not an indicator of the wealth of the average household. Overall I learned that data can be powerful for making comparisons, but you need to be careful about what conclusions you draw from it. --Ahmed

I learned a lot about working with data, spreadsheets, formulas, and graphs through this project. I was also able to practice coordinating group work and communication. I spent a lot of time sending emails and messages between group members and making sure everyone's individual pieces flowed smoothly into a singular finished markdown. My one regret is not being able to find certain pieces of information, such as age ratios in each neighborhood, in order to get more accurate estimates — but learning how to problem solve and try to get as close as possible was definitely an important and valuable step during the project. --Avery
