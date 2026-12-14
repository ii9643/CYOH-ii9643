# CYOH-ii9643
Choose Your Own Hypothesis Assignment

Question: The questions being posed in this assigned and I attempted to answer is 

- Did a change happened between intended and actual candidate for a respondent?

This had used permutation testing to test how overall distribution of pre and post election candidate choice changes, randomly shuffling the answers together (the columns "intended_presidential_candidate" and "actual_presidential_candidate") to get a reference distribution model.

- What is the confidence interval in the difference seen between a person's intended candidate and actual candidate?

- How does median age change when looking at respondents who had kept their intended candidate and those who had changed their candidate choice?

- How does median age change when looking at party identification?

and these two used bootstrapping technique, performing 10,000 resampling to estimate the median age and get a confidence interval that breaks down into party identity.

Hypothesis:

For permutation testing:

Null hypothesis: There’s no significant difference in people’s intended and actual candidates

and the alternative hypothesis is that there is a significant difference in people's intended and actual candidate choice


For the bootstrapping, we are looking for a confidence interval on the difference in people choice's, as well as looking at people's median age when looking at people who had changed their intended candidate and actual candidate


Data Source: 

The original survey ANES (American National Election Survey) from the National Science Foundation is a time series study that looked at voting patterns and behaviors of people  before and after the elections. This study has been produced consistenly since 1948, and they perform the survey in two batches: pre-election survey had been taken between the dates of August 3rd through November 5th of 2024, and a post-election surveys were taken from November 7th through Februrary 17th of 2025. 

The survey guide had stated that most people had done the interview online, with some doing it over video, by mobile phone or face-to-face. The exact breakdown between modes of interview will be shown below.

Column were named with non-descriptive names like "V240001" representing respondants' unique ID. I selected and changed all the important column that will be relevant for the exercise.



Findings:

Permutation test shows that there is a signifcant difference in pre and post candidate selection, but that this difference is minimal at best. The bootstrapping shows a narrow confidence interval around the estimate, and there is little uncertainty in the difference seen. Even with the data saying theres a significant difference, I would say with a difference this small that a surveyor's initial choice in a candidate stay reletively the same after the election.



