## **Outline:** 

Our project is the Cybersecurity Threat News Automatic Report Generation. It is an application that collects cybersecurity news from OpenCTI, extracts information from the articles there, scrapes a list of reputable sources for security related news, extracts IOCs (IPs, domains, Hashes, etc), and then produces reports. Our goal for this capstone is primarily to make the front end of the current web app more intuitive, user friendly and responsive to different screen sizes. The web app should allow analysts to sign up and sign in, and get security related information to the organization they are interested in, they should be able to manage and generate reports efficiently with important insight and have it sent to them by email. An AI powered chatbot helps the analysts analyze the content. The tool would be an excellent resource for cybersecurity analysts in order to detect threats rapidly, and act proactively to protect their organization infrastructure.

**Team members and their roles:**

Mariya Frolova  300264691  [mfrol096@uottawa.ca](mailto:mfrol096@uottawa.ca)  Project Manager/Developer

Naomi Habte  300228315  [nhabt020@uottawa.ca](mailto:nhabt020@uottawa.ca)  Business Analyst/Developer

Amani Louendriz  300218319  [aloue024@uottawa.ca](mailto:aloue024@uottawa.ca)  Co-Project Manager/Architect/Developer

Kaveri Yeten  300237057  [kyete062@uottawa.ca](mailto:kyete062@uottawa.ca)  QA Analyst/Developer


## Objectives

**Benefit to customer: **

Completing this project will provide many benefits to the customer by completing the finishing touches to the optimization, streamlining, and automating of the report generation process and giving the customer a perfectly usable and user-friendly website that matches their expectations of the final product.

**Key things accomplished:**
* User-friendly frontend
* Integration of an AI powered Chatbot
* Capability to generate reports of a certain email template
* Integration of the OpenCTI platform

**Criteria for success:**
* Seamless integration of the front end with the back end, ensuring smooth functionality across all features.
* Fully functional, visually appealing, and responsive front-end pages that adapt to various screen sizes.
* Successful implementation of an AI-powered chatbot capable of assisting analysts with insights and analysis.
* User-friendly front-end 
* Integration of OpenCTI relational database architecture

Expected/anticipated architecture: 

**Frontend:**
* Web framework (Angular) 
* Integration of visualization libraries  (TailwindCSS, or radixUI)
* Authentication system implemented

**Backend:**
* Python & Java
* Swagger (for RestAPI) to handle communication with the frontend
* Integration with OpenCTI for relational database architecture to store and manage IOCs (Indicators of Compromise)

**Database:**
Relational & non-relational databases for storing user data, reports, and analytics. (MongoDB, Postgres)

**Cloud Deployment:**
* Hosted on AWS using EC2 for backend servers and S3 for static content (frontend assets, reports)
* Secure deployment pipelines using AWS CodePipeline or CI/CD tools like GitHub Actions.

**Anticipated risks:**
* Team members have limited experience in cybersecurity and AWS deployment
* A lot of documentation needs to be caught up on since it is the continuation of a project

**Legal and social issues:**
* System must meet legal standards for cybersecurity
* Accessibility of the website
* AWS deployment must adhere to cloud security standards and legal agreements

**Initial plans for first release:**
* Development of key front-end pages, including the Home page and Reports page, with a focus on design and functionality.
* Basic user authentication (sign-up and sign-in functionality).
* Static content hosting on AWS S3 for the first iteration.
* Integration of a lightweight backend API to support the first release features (e.g., managing reports).
* Basic CI/CD pipeline.
