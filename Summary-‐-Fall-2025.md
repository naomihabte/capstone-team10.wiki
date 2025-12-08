During the final presentation we ran out of time, so we couldn't present the chatbot feature that Kaveri worked on, here is a small demonstration that we wanted to present: https://docs.google.com/file/d/1kxiFEo8J3nAPQkSXB-hPZaeNicIMHImC/preview
## How Each Member Contributed

**All members contributed to approximately 10 hours per week, depending on circumstances and project deadlines.**

| Amani                                 | Kaveri                                        | Naomi                                             | Mariya                                                | Average time per week per member/ hour |
|---------------------------------------|-----------------------------------------------|----------------------------------------------------|--------------------------------------------------------|-----------------------------------------|
| **Worked on getting the front end's CI/CD pipeline ready + rest api features + front end + openCti integration features**              | **Worked on the rest-api, webscrapper, summarizer repositories**         | **Worked on the front-end**                       | **Worked on the front-end**                            |                                         |
| Meeting with the client              | Meeting with the client                        | Meeting with the client                            | Meeting with the client                                | 1                                       |
| Meetings with the team               | Meetings with the team                         | Meetings with the team                             | Meetings with the team                                 | 1.5                                     |
| Fixed bugs related to report Search on the front end and the rest api| Webscraper work                | Added python email micro service                   | Handled various frontend bugs and enhancements        | 8 (total for this row and everything below)                                      |
| Researched the open cti support for the proxy server, tested it using a man in the middle proxy and confirmed with the client         | Summarization work | Added new features in the front-end       | Created new features in the front-end UI               |                                         |
| Added report creation, deletion and view features on the front end with necessary adjustment to the rest api and the dbs     | Unit testing      | Created endpoints in the back-end              | Added frontend tests                 |                                         |
|  Contributed to the python email service                                     |                                               | Updated existing UI components                     | Updated existing UI components                         |                                         |
| Lead the team's technical decisions when it comes to services integrations, requirements' clarification and design decisions


---

## Individual Contributions
| Amani                                                      | Kaveri                                                                 | Naomi                                                                                       | Mariya                                                              |
|------------------------------------------------------------|------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| Made the CI/CD pipeline on the front end ready by updating libraries, removing deprecated and unused ones, upgrading the Node.js and fixing code statically to make the lint tool succeed           | Fixed existing unit tests and added new tests                     | Added a new repository to handle sending created reports via email                           | Added logo customization to website                   |
| Focused on getting the reportSearch functional by updating both front end and the rest api, tried making the components reusable and avoided code duplication on the front end, while making the rest api endpoint robust against malformed and/or malicious inputs                              | Added a container locally hosted llm model | Implemented user authentication & user roles | Fixed bugs pertaining to logo, settings, code                                 |
| Updated the reports' fetching on the front end by respecting a reactive programming approach, as well as made changed reports' UI appearance to be more user friendly | Updated webscrapper to extract full article content | Added a feature to manually add articles/incidents and have them be ingested by the system accordingly               | Updated translations between French and English                    |
| Worked on creating the report's functionality both on front end and on the rest api as well as adding articles to a specific report and viewing them.    | Added a container and endpoint for batch summarization           | Added the following features (front end & backend): favourites page, favourite articles per users and the tag functionality (this is an organizational feature for favourite articles)                                                   | Added frontend tests                            |
| Added and updated front end and rest api tests on the features I worked on and ensured the passing of the CI/CD pipeline on pushes to important repos such as the front end one (crh-Cyber ReportHub-Site) and the rest api (crh-rest-api)                          | Updated rest-api repo to connect to ollama model | Implemented the front end chatbot page as well as other front end implementations (organizing articles by dates, article pagination, etc.)                                                       | Added UI enhancements such as popups, colour standardization, stable navbar, user-friendly report dates       | 
| Made the emailing functionality operational by sending to real emails and removed dependance on MailHog by updating the crh-email-service as well as the global docker file to take this change into account, and the front end and the rest api service                                                           | Added embedding creation for article content                                           | Added coverage tests for front end and rest api                                  | Fixed dark mode                                    |
| Because of the complexity of adding E2E tests to the project because of the multiple services being used, took a time at least every sprint to pull information from all services and test the flow of all available use cases, created jira tickets and assigned them to the responsible person of the feature 
| Upgraded the open cti instance used to its latest version, made appropriate research on adding the proxy server, and confirmed with the client who is using a corporate proxy that it is working
| Updated the project's installation instructions on the readMe, and assisted the team with any installation issues they might be facing, advised the team on some design decisions and clarified the requirements with both the customer and the team


---

## Achievements / Summary of Issues We Had to Consider and Resolve

- Updating and adding new UI features to match new designs  
- Creating backend endpoints to serve the data required by the front-end  
- Creating a backend report-generation process based on front-end data  
- Corrected unit tests and added new tests
- Added container for locally hosted ollama model
- Added container for summarization of articles
- Handled user authentication
- Dark/Light mode
- Support for English and French across website
- Support for manually adding articles
- Support for proxy server integration for the open cti instance
- Update to the general set up process of the project to account for the changes in different services

---

## Have We Achieved What We Planned for This Term?

We believe that we achieved most of what we had planned for this term. 
 
Our goals were mostly achieved as reflected in the contribution tables above.

The report generation process works for the unrestricted template only. The restricted one is available as a front end UI but the appropriate db weren't implemented yet.

Moreover, the chatbot is still in its early stages, and not fully up to production standards. Performance could  be improved by using a more powerful model and increasing CPU power.

---

## Challenges encountered

- Lack of CPU power: Integrating and connecting with llm models was challenging as it took a long amount of time for responses. Compromises had to be made and less 'powerful' models were used which provided less accurate responses.
- Web scraping challenge: The full content could not be extracted from all sources, which prevented summaries for those articles to be generated.
- Difficulty working on tasks simultaneously: Some tickets depended on each other, and thus the work had to be planned in advance to ensure future tickets would not be held up.
- The workload from other courses prevented us to add features we deemed interesting for our capstone.
---
## Handover Plan

- Update all documentation for seamless transition with the client.
- Have a final meet with the client to share final status of project.

---

## Lessons learned

- Web scraping: It is not always successful because not all websites support that, and some extraction methods do not work across all sites.
- Requirements are important: Clearly understanding requirements could’ve saved us a lot of time. In our case, ambiguous/missing requirements lead to re-work and last minute implementations.
- Cascading requirements: The effects of small changes needed to be analyzed extensively.
Example: One front end requirement change could lead to multiple new tickets concerning the databases and the rest api. 
- Project Management: Git branches, merge conflicts and updated jira tickets/ documentation. 
- Time management: Learning which tickets should be prioritized.


---
## Documents/Links

- Confluence: https://capstone-t25.atlassian.net/wiki/spaces/C2/overview
