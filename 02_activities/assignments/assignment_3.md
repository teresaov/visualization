# Data Visualization

## Assignment 3: Final Project

### Requirements:
- We will finish this class by giving you the chance to use what you have learned in a practical context, by creating data visualizations from raw data. 
- Choose a dataset of interest from the [City of Toronto’s Open Data Portal](https://www.toronto.ca/city-government/data-research-maps/open-data/) or [Ontario’s Open Data Catalogue](https://data.ontario.ca/). 
- Using Python and one other data visualization software (Excel or free alternative, Tableau Public, any other tool you prefer), create two distinct visualizations from your dataset of choice.  
- For each visualization, describe and justify: 
    > What software did you use to create your data visualization?
    #I used JASP because I typically analyze csv files using this software and I am familiar with the workings 

    > Who is your intended audience? 
    #My intended audience is leadership for a community-based non-profit organization that works with unhoused individuals
    #I work at a non-profit organization, and I found this data particularly interesting, and the results coincides with what we were finding in our work with eviction prevention to support unhoused individuals. 

    > What information or message are you trying to convey with your visualization? 
    #I am trying to convey the high frequency of individuals returning to shelters during the cold months (Jan-March)
    #therefore, needing a contingency plan to support individuals experiencing homelessness particularly in high needs months

    > What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 
    #I wanted the viz to be colourful, clear and easy to understand
    #Working at a non-profit, leadership and frontline workers may have varying levels of data literacy, and I wanted the viz to be minimalist and straightforward. 
    #I would have liked to add more information regarding the purpose/intention and implications, but I did not know how to add it via Python or JASP. Typically I would upload the graph to Canva to add aethetic changes. 
    
    > How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 
    #With python I tried different way and codes to show the information and step-by-step of what I did, I also added comments to increase the reprodubility
    #With JASP, I uploaded the CSV file, ran descriptives for the 2026 timeline that I chose, created the bar plot, and specified the axes titles. The reproducibility is a little lower for this data viz unless I shared detailed notes about what I did. 
    
    > How did you ensure that your data visualization is accessible?  
    #You can see on Python that I tried different ways to make sure that the data was shown in a clear way, and not to have it overwhelming, that's why I chose one year to showcase, rather than the time period between 2018-2026. 
        #I also added markers and gridlines to help make the datapoints stand out more 
        # I also categorized/aggregated the dates per month for both Python and JASP so that the points were not singular for each date, making it more digestable for the audience. 
    #I noticed that with using JASP that it was far less customizable, and would be used a starting point, but not as a final viz that I would use to convey the information with the intended audience. 

    > Who are the individuals and communities who might be impacted by your visualization?  
    #The inviduals and communities that might be impacted by this viz would be non-profit community-based organizations and leadership, frontline mental health workers, unhoused individuals and potentially families of the unhoused individuals in Ontario. 

    > How did you choose which features of your chosen dataset to include or exclude from your visualization? 
    #I wanted my viz to tell a story, at first I thought it would be through the demonstration of the population groups (i.e. refugees, youth, families etc) that were experiencing shelter use. But the data was not showing up clearly in a way that made sense to convey to the audience. Therefore, I wanted to look at a potential trend, and I chose months to look at first, and a pattern showed up that coincided with my real experience. 

    > What ‘underwater labour’ contributed to your final data visualization product?
    #I am not too sure what this question is asking. 
    #But in terms of things that I had to do manually, I had to change the labels on the JASP visual manually, since it only reflects the specific variables. For Python I had to distinguish the months from the date variable as well. 

- This assignment is intentionally open-ended - you are free to create static or dynamic data visualizations, maps, or whatever form of data visualization you think best communicates your information to your audience of choice! 
- Total word count should not exceed **(as a maximum) 1000 words** 
 
### Why am I doing this assignment?:  
- This ongoing assignment ensures active participation in the course, and assesses the learning outcomes: 
* Create and customize data visualizations from start to finish in Python
* Apply general design principles to create accessible and equitable data visualizations
* Use data visualization to tell a story  
- This would be a great project to include in your GitHub Portfolio – put in the effort to make it something worthy of showing prospective employers!

### Rubric:

| Component         | Scoring  | Requirement                                                                 |
|-------------------|----------|-----------------------------------------------------------------------------|
| Data Visualizations | Complete/Incomplete | - Data visualizations are distinct from each other<br>- Data visualizations are clearly identified<br>- Different sources/rationales (text with two images of data, if visualizations are labeled)<br>- High-quality visuals (high resolution and clear data)<br>- Data visualizations follow best practices of accessibility |
| Written Explanations | Complete/Incomplete | - All questions from assignment description are answered for each visualization<br>- Explanations are supported by course content or scholarly sources, where needed |
| Code              | Complete/Incomplete | - All code is included as an appendix with your final submissions<br>- Code is clearly commented and reproducible |

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 -  2026-06-16`
* The branch name for your repo should be: `assignment-3`
* What to submit for this assignment:
    * A folder/directory containing:
        * Two distinct data visualizations (for example, PNGs, PDFs, or screenshots)
        * Two Markdown files answering all questions for each visualization (including a link to your dataset in both files)
        * One Python file contains the complete code and visualization, and another file (with or without code) contains the visualization.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/visualization/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-3`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via our Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
