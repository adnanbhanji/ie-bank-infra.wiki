# Software Requirements Specifications 
# IE Bank Corp. 


## Introduction

![unnamed (7)](https://github.com/adnanbhanji/ie-bank-infra/assets/81592934/aaa8fc34-b9e9-47d6-8072-0f26bdd16788)

Welcome to the documentation of the bank account management system, a project I led as a member of the IT development department at IE Bank Corp. This initiative was driven by the need to enhance our banking services and improve the user experience.

Upon receiving the directive from our IT director, I embarked on the development of a web application to accommodate new features, which our business analysts requested. These features include a homepage accessible from the root URL and the ability for users to specify the country when creating a new bank account.

In addition to these feature additions, there was a need to address the technical debt in the project. This involved writing a Software Requirements Specification document, implementing unit and functional tests for the backend API code, adopting GitHub Flow as our version control strategy, setting up Azure Application Insights for monitoring, and deploying a User Acceptance Testing (UAT) environment.

This documentation outlines the journey I undertook to implement these changes, offering insights into the development process and the solutions I put in place. Thank you for joining me on this journey into the world of banking technology. 

## Constraints

Standard Constraints
- Azure Resource Deployment: The project adheres to Microsoft Azure's deployment schemas and cloud-native application best practices. GitHub Actions orchestrates resource deployment on Azure, necessitating strict adherence to Azure's prescribed formats. Additionally, deploying resources to Azure sometimes proved challenging due to high traffic periods, resulting in resource deployment failures. This situation led to delays in the development process and necessitated resource management strategies to optimise deployment.

Time and Budget Constraints
- Project Deadline: The project has a firm delivery date set for October 15th at 11:59 pm. We are also limited by the resource group assigned to the developers.

Tech Stack Constraints (backend, frontend, infrastructure)
- The project relies on a diverse set of technologies for various components that I have never interacted with including flask for the backend, PostgreSQL employed for persistent data storage. Vue.js to build webpages and manage user interactions on the front end. Azure Bicep to manage the infrastructure - ie: deploying essential resources on the Azure cloud platform, and lastly Github for version control and to host the code, and Github Actions automating the Azure resources. The adoption of a new technology stack, including all the technologies mentioned above, introduced a learning curve. While this constraint demanded time and effort to acquire new skills, it ultimately expanded my knowledge and skill set.


## General System Description

In this section, the bank account management system, its key features, the technology stack, the architecture design, and environment setup will be discussed.  

1. System

System Components:
- The major components of the bank account management system include the backend, frontend, and infrastructure. The frontend, developed in Vue.js, comprises a homepage and two buttons – One for creating and viewing accounts and another for testing the backend connection. In the local environment, the database relies on SQLite, while the hosted development environment employs PostgreSQL. Additionally, a testing environment, which will be explained further, is integral to our system. The connection between the frontend and backend is managed through specific configuration files, such as .env.local. The workflow file in our version control system (GitHub) is set up to automatically deploy code to Microsoft Azure each time a code push occurs.

Data Flow
- The data flow in the system begins when a client accesses the homepage via the system's URL. Here, they encounter two buttons – one for creating/viewing accounts and another for testing the connection with the backend. When creating an account, the user inputs their name, currency, and country. As soon as this information is submitted, it is processed and stored in the database, then reflected in the frontend interface, providing real-time visibility of account additions.

User Roles
- Stakeholders in the system include end-users who create and manage accounts, bank administrators responsible for viewing accounts, and the IT director of the bank. The current version of the system lacks strong user permissions, such as login features, but it is planned to implement these capabilities in future iterations.

Integration Points
- The system is integrated with Microsoft Azure through GitHub. GitHub Actions workflows are configured to automatically trigger deployments to Azure each time code is committed and pushed to the repository. This tight integration streamlines the development and deployment process.

Technology Stack
- The system employs a diverse technology stack to fulfil its various requirements. Flask serves as the backend framework, with PostgreSQL utilised for persistent data storage. The frontend is built using Vue.js, enabling the creation of interactive web pages and user interfaces. Infrastructure management is facilitated by Azure Bicep, streamlining the deployment of essential resources on the Azure cloud platform. Version control and code hosting are managed through GitHub, while GitHub Actions automates Azure resource management.

Security Measures
- Security is a paramount concern, particularly when handling sensitive data like user passwords. To safeguard this information, the use of GitHub secrets and variables has been implemented. This approach enhances data security and privacy by ensuring that sensitive details remain confidential.

Scalability
- For the development and UAT (User Acceptance Testing) environments, monitoring has been established to gain insights into the performance of the web application. Additionally, content and query optimization,  caching, load balancing, and database indexing for performance and optimization techniques will be incorporated to enhance the system's scalability and overall responsiveness.

2. System Architecture design

High level architecture
- Our bank account management system combines the classic client-server model with a modern microservices approach for a flexible, efficient, and user-centric platform.
- Client-Server Model: The Vue.js frontend handles user interaction, while the Flask backend manages business logic and data, ensuring a seamless user experience.
- Microservices: Components like Vue.js, Flask, and Azure Bicep follow a microservices approach, offering modularity and scalability for independent development and rapid adaptation to changing banking requirements.

Component Diagram

![unnamed](https://github.com/adnanbhanji/ie-bank-infra/assets/81592934/9846f8b0-83c8-4f71-a5ef-ac0d7195a0c9)


Communication Protocols
RESTful API: Vue.js frontend communicates with Flask backend through RESTful APIs for user interactions. The library being used for easing this process is the Axios library as it makes HTTP requests very easy allowing seamless communication between frontend and backend. To test individual connections, POSTMAN was used for GET, POST, DELETE, and PUT requests respectively. 

3. Release strategy & environments design

Release Strategy:
- The application adheres to a Continuous Integration/Continuous Deployment (CI/CD) model, efficiently executed through GitHub actions. This approach ensures that the latest updates are seamlessly deployed to the Azure cloud. Any code modifications pushed to the repository trigger corresponding updates to Azure resources. The release strategy encompasses three key phases:

- Development Phase: In this phase, code is developed, incorporating new features. 
Code Review: To progress to the next stage, a pull request review is essential, so changes can be approved by an authorised user. Furthermore, the code undergoes various automated tests to meet quality and functionality standards. (in UAT environment)
Deployment: The workflows are designed to automatically deploy everything from github to Azure Cloud.

Environments:
- Local Environment: This environment is tailored for feature development to work on new functionalities locally.
- Development Environment: This environment is designed for deploying code to the cloud with resource limitations to mimic real-world conditions.
- User Acceptance Testing Environment: This environment serves the purpose of testing the application at a production-like level, without exposing it to actual users. Notably, it leverages more robust Azure resources compared to the Development Environment, and goes through tests 

## Functional requirements

Existing Features:
- Users should be able to create accounts.
- Functionality to view the list of bank accounts
- Users should have the ability to test the connection between the frontend and backend.
- The system supports querying for a specific user given their UID.
- The system supports updating for a specific user given their UID.
- The system supports deletion for a specific user given their UID.

New features: 
- Users should be able to create accounts with country identification.
- Users should be directed to homepage
- CI/CD - Monitoring and Insights

## Interface requirements

- User Registration Interface: The system should provide a user-friendly and intuitive registration interface for bank customers to create accounts. It should include input fields for name, currency, and country, along with clear instructions and error messages. Built with Vue, styled with CSS.

- Account Viewing Interface: The interface for bank administrators to view accounts should be well-organised, displaying account details in a structured manner. 

- Database Interface: Backend communicates directly with PostgreSQL database for read, update, create, and delete operations.

- Azure Cloud Interface: All necessary application resources are hosted in Azure, facilitating management via Azure CLI or Azure portal.

- GitHub Interface: Application code is hosted on GitHub with separate repositories for different components, offering version control, code reviews, and automated deployment through GitHub Workflows.

- Connection Testing Button: The frontend should include a visible and user-friendly button for users to initiate a connection test with the backend. Feedback should be provided promptly, indicating the status of the connection.

- RESTful API: Backend API serves as the bridge between frontend and backend, handling requests and responses through Flask and SQLAlchemy for account functionalities.

## Non-functional requirements

1. System maintenance and support

Main

- Monitoring: The CI/CD process incorporates monitoring using Azure Insights and Azure Monitoring. This allows real-time tracking of system performance and helps in identifying and resolving issues promptly.

- Security: Robust security practices are ensured through comprehensive unit and functional testing. Automated testing verifies the system's security, functionality, and reliability at each deployment phase.

- GitHub Secrets: Sensitive data and credentials are stored securely using GitHub secrets, adding an extra layer of security to protect critical information.

- Efficiency: Regular system updates and deployments are streamlined and expedited through automated workflows. This promotes efficiency and minimises downtime during maintenance and updates.

Supporting

- Documentation: Comprehensive and up-to-date documentation supports all aspects of the system. It serves as a valuable resource for both development and maintenance activities, promoting system transparency and ease of understanding.

These non-functional requirements contribute to the system's performance, security, efficiency, and maintainability, ensuring a robust and well-managed bank account management system.

## Software modelling

1. Use Case and Sequential model

Accessing the homepage:

- Users initiate their interaction with the IE Bank system by accessing the homepage. From there, they have the option to navigate to either the Skull or Accounts component. When clicking on the Skull component, the system loads database information onto the website. Alternatively, when selecting the Accounts component, the system retrieves user information through its API and displays all database users for the user's review. Regardless of the chosen component, the postcondition is that the user is presented with the homepage, ready to proceed with their banking activities.

![unnamed (1)](https://github.com/adnanbhanji/ie-bank-infra/assets/81592934/68aac17f-134f-4213-b264-ad52e880bc03)

Accessing skull -> 

![unnamed (8)](https://github.com/adnanbhanji/ie-bank-infra/assets/81592934/b694cf8a-472e-4cde-95ee-fd62240a1ed1)

Accessing Account -> 

![unnamed (9)](https://github.com/adnanbhanji/ie-bank-infra/assets/81592934/d05d35a9-7d20-4e82-ab16-7014b345aeff)


Adding Account: 

- In the "Add New Account" use case, users add a new account by following a straightforward process. They begin on the accounts page, where they click the "Add Account" component. This action triggers the display of a user-friendly form. After filling in the required details, the frontend sends a request to the backend via its API for account creation. Upon successful addition, the backend provides a confirmation code. The frontend, in turn, fetches an updated list of all user accounts from the backend and presents it to the user. The postcondition is that the new account is successfully added and visible in the user's account list.

![unnamed (2)](https://github.com/adnanbhanji/ie-bank-infra/assets/81592934/aa9cd001-12d6-4e39-abbc-1947b68dddc3)

![unnamed (10)](https://github.com/adnanbhanji/ie-bank-infra/assets/81592934/b734605b-d964-4995-bdff-63e30e79aa6f)

![unnamed (11)](https://github.com/adnanbhanji/ie-bank-infra/assets/81592934/44e2321a-be97-4f30-a4b0-d63cfd803821)


Edit Account Name:

- In the "Editing an Account's Name" use case, users can modify the name of an existing account with ease. They start by selecting the "Edit" component associated with the account they wish to update. Subsequently, a form is presented for the user to input the new name. The system includes validation to ensure the provided name is valid. Upon successful validation, the frontend automatically updates the name and dispatches a request to the backend. The backend, in turn, executes the name update via its API. The postcondition is that the account's name is efficiently and accurately modified within the system.


![unnamed (3)](https://github.com/adnanbhanji/ie-bank-infra/assets/81592934/5e8103af-354e-4e1c-b0b1-78ae2977306c)
	
Editing Name to adnan b_3 ->

![unnamed (12)](https://github.com/adnanbhanji/ie-bank-infra/assets/81592934/fc1ad53a-2d23-4fda-b1b5-2a1cac3660a0)

After editing ->

![unnamed (13)](https://github.com/adnanbhanji/ie-bank-infra/assets/81592934/388d532d-76d4-49f9-ad90-28d8cc2cefa0)


Delete Account:

- In the "Delete an Account" use case, users can delete existing account with ease. They start by selecting the "Delete" component associated with the account they wish to delete. Subsequently, account is deleted. Upon success, the frontend automatically deletes the account from the table and dispatches a request to the backend. The backend, in turn, executes the delete update via its API.

Before Deleting -> 

![unnamed (13)](https://github.com/adnanbhanji/ie-bank-infra/assets/81592934/388d532d-76d4-49f9-ad90-28d8cc2cefa0)

After deleting -> 

![unnamed (14)](https://github.com/adnanbhanji/ie-bank-infra/assets/81592934/85a5a0e5-dbae-4b86-956f-adfab4dcf0c2)



2. Class model

The class model offers a deeper understanding of the sole existing class within the application, specifically, the Account class. As depicted in the image below, this class comprises six distinct attributes:


![unnamed (4)](https://github.com/adnanbhanji/ie-bank-infra/assets/81592934/b860eaf4-7646-4368-a469-cb0cf2f992fd)


![unnamed (5)](https://github.com/adnanbhanji/ie-bank-infra/assets/81592934/758bf3ef-e25b-4439-8c9f-0b13dd2a55bc)


3. Database modelling

Database modelling is the process of creating a structured representation of a database. It involves designing the database schema, which defines how data is organised and how different data entities are related to each other. Typical examples are ER diagrams with types of data. The diagram above applies again as the class diagram has the same attributes. 

![unnamed (6)](https://github.com/adnanbhanji/ie-bank-infra/assets/81592934/e90ea289-c2c7-48b1-a3c8-3614a37716e3)


## Software Quality Assurance (SQA) requirements

1. Test plan

Software Quality Assurance (SQA) requirements are a set of criteria and standards that ensure the quality and reliability of software during its development and deployment. SQA encompasses various processes, practices, and activities aimed at identifying and addressing software defects, improving software performance, and aligning the software product with established quality standards. One of the key aspects of SQA requirements is testing. We have developed Functional and unit tests as shown below.

Newly added tests:

Functional testing

Delete Account Test:
- In this test, a Flask application is used to delete an account from the '/accounts' page using a DELETE request. The test checks the validity of the response. It begins by creating an account with sample data and proceeds to delete that account. The assert statement verifies that the response status code is 200, indicating a successful deletion operation.

Update Account Test:
- This test focuses on updating an existing account by making a PUT request to the '/accounts' page. It validates the response's correctness. Initially, an account is created with predefined information. Following this, the account's name is modified to "Jane Smith." The test ensures the response status code is 200, indicating a successful update.

Get Account by ID Test:
- This test evaluates the ability to retrieve an account by its ID using a GET request to the '/accounts' page. The response's validity is checked throughout the test. An account is initially created with sample data. Subsequently, the test requests the account with ID 1. The assert statement confirms that the response status code is 200, affirming the successful retrieval of the specified account.

Unit testing

Deactivate Account Test:
- This unit test evaluates the __deactivate__ method in the Account model. It creates a new account with specified attributes and subsequently calls the __deactivate__ method. The test checks if the method correctly sets the account's status to "Inactive" and confirms that the expected status change has occurred.

Account Representation Test:
- This unit test focuses on the __repr__ method in the Account model. It initialises a new account with predefined attributes and then verifies if the __repr__ method is defined accurately. The test confirms that the representation of the account object matches the expected format, including the unique account number enclosed in angle brackets.
