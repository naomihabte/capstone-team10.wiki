Welcome to the capstone-team10 wiki!

## How Each Member Contributed

** All members contributed to approximately 10 hours per week, depending on circumstances and project deadlines.

| Amani                                 | Kaveri                                        | Naomi                                             | Mariya                                                | Average time per week per member/ hour |
|---------------------------------------|-----------------------------------------------|----------------------------------------------------|--------------------------------------------------------|-----------------------------------------|
| **Worked on OpenCTI Integration service + rss feed source repo**              | **Worked on the rest-api repository**         | **Worked on the front-end**                       | **Worked on the front-end**                            |                                         |
| Meeting with the client              | Meeting with the client                        | Meeting with the client                            | Meeting with the client                                | 1                                       |
| Meetings with the team               | Meetings with the team                         | Meetings with the team                             | Meetings with the team                                 | 1.5                                     |
| Integrated OpenCTI into the project  | Updated tables in the database                | Handled communication with client                  | Handled project management (Jira + Confluence)         | 8 (total for this row and everything below)                                      |
| Carried out OpenCTI research         | Created endpoints for communication with front-end | Created new features in the front-end UI       | Created new features in the front-end UI               |                                         |
| Updated tables in the database       | Created report generation in the backend      | Connected endpoints with the back-end              | Connected endpoints with the back-end                  |                                         |
|                                      |                                               | Updated existing UI components                     | Updated existing UI components                         |                                         |


---

## Individual Contributions
| Amani                                                      | Kaveri                                                                 | Naomi                                                                                       | Mariya                                                              |
|------------------------------------------------------------|------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| Added a new repository to handle OpenCTI feed              | Added an endpoint to get articles per article-type                     | Added a feature to allow users to set articles as article-of-note                           | Added light/dark mode options to the application                   |
| Cleaned up data from OpenCTI                               | Added an endpoint to get all articles categorised by article-type for any timeframe | Connected endpoints for updating article view-count and fetching the most-viewed articles | Created page for report creation                                   |
| Integrated OpenCTI information into existing database tables | Added a table to keep track of article view counts and articles-of-note | Connected endpoints for setting article-of-note and retrieving these articles               | Updated translations between French and English                    |
| Created new tables to store additional data from OpenCTI   | Added endpoints to manage articles-of-note and retrieve them           | Connected endpoint for viewing articles                                                     | Connected endpoint for viewing articles                            |
| Corrected bug in front-end code                            | Added endpoints to manage article view counts and retrieve them        | Connected endpoint for getting reports                                                      | Created a drag-and-drop feature to add articles to a report        |
| Lead the docker set up and integration between all services                                                           | Endpoint for report deletion                                           | Created a feature for previewing reports before generation                                  | Added a settings menu                                              |
| Researched Open cti thoroughly for documentation                                                           | Endpoint for report-generation and previewing and viewing             | Added login and logout functionality                                                        |                                                                      |



---

## Summary of Issues We Had to Consider and Resolve

- Creating new mockups on Paper and Figma based on updated client requirements: The whole project is all about satisfying the clients, so we took our time designing multiple mockups (low and high fidelity) to capture the desired features and prioritize accordingly. 
- Updating and adding new UI features to match new designs  
- Integrating OpenCTI with the project to pull cybersecurity articles: Time was spent to try to make open cti a standalone service like any other one that is being used. OpenCti is a start up product and they don't have extensive documentation on options to run an open cti instance or documentation to their graphql api. For instance, we had to go through thousands of lines of code in their graphql schema to just get the query that we need for our purposes.
- Understanding current project: Since this project is a continuation of another group's efforts, understanding the existing code and the architecture was a challenge and took some time. But it was a great learning opportunity.  
- Creating backend endpoints to serve the data required by the front-end  
- Creating a backend report-generation process based on front-end data  

---

## Have We Achieved What We Planned for This Term?

We believe that we achieved most of what we had planned for this term.  
Our main goals were:
- Handling OpenCTI integration with the project  
- Making the UI more functional thanks to robust backend endpoints

These goals were mostly achieved as reflected in the contribution tables above.

One feature was not fully implemented: the report-generation system.  
The backend was completed, but front-end integration was still in progress when the code freeze began.

An unexpected challenge was the additional time needed to redesign mockups and integrate new UI features.  
Some new requirements (such as supporting different user roles) were started but not completed.  
We plan to continue working on these during the next term and over the summer.

---

## Plans for the Next Semester

- Implement a large language model (LLM) to analyze article contents  
- Use the LLM to extract insights and trends for analysts  
- Develop a chatbot for summarization and article recommendations  
- Finalize and fully integrate the report-generation feature  
- Further refine the UI and connect additional features to the backend  
- Implement role-based access controls for different user types (admins, analysts, general users)
- Deploy on AWS

---

## Documents/Links

- Meeting minutes 21st/27th January: https://docs.google.com/document/d/1wydWhVIFM7Lwd35Aw71mPJxOS5-dzcQmBN03ZKCVhTc/edit?usp=sharing
- Meeting minutes 6th February: https://docs.google.com/document/d/1rbxDOO1Dv90FxrqjD7O_OtkIbJloq8Ayg11g9goroCI/edit?usp=sharing
- Meeting minutes 13 February: https://docs.google.com/document/d/1tVkYum7_xfoeTZO26QWq8aK_iIf5xEQo9EgZCZTlLAU/edit?usp=sharing
- Meeting minutes 20 February: https://docs.google.com/document/d/1sYTXNWytcxrP0RE90Fng4twAEmFQkhD5ipwjgg_QT9M/edit?usp=sharing
- Meeting minutes 27 February: https://docs.google.com/document/d/1aabSLCTWTUF_cg2ldolk9QpRFFcLmCb4D1Wc4J5W2C0/edit?usp=sharing
- Meeting minutes 13 March: https://docs.google.com/document/d/10fG0MC_fjh9Zz4Yqze8dlO7LU5CkJR-uessAGaE-GkM/edit?usp=sharing
- Meeting minutes 6th March: https://docs.google.com/document/d/1f6d7FQNwvHCHMzg1Gxe7P2np5lr4vcp7ddtjkQWyOAA/edit?usp=sharing

- Confluence: https://capstone-t25.atlassian.net/wiki/spaces/C2/overview
