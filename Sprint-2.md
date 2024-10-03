## Business Questions to Implemented
| BQ Number | Type | Question | Explanation |
|:---------:|:----:|----------|-------------|
| BQ1 | 2 | What is the average QR code access time? | It's important that users have access to the QR festure of the application quickly enough or else they will become annoyed by it. |
## Analytics Pipeline

## Architectural Design Kotlin Team

The MVVM (Model-View-ViewModel) architecture pattern is widely used in Android development to separate concerns and create maintainable, testable, and modular applications. Here’s an explanation of how it’s implemented:

**Model**

The Model represents the data layer of the application. This layer is responsible for managing the app’s data and handling business logic. It typically interacts with databases, network services, and APIs.

 * Provides data to the ViewModel, usually via repositories.
 * Manages data operations such as CRUD (Create, Read, Update, Delete).
 * Fetches data from local storage or remote services like REST APIs, Firebase, etc.

![image](https://github.com/user-attachments/assets/11cfaf68-6c65-4998-9378-b3ef7ca5bd88)

In our case, we use differents Repositorys could fetch store data from a Firebase Firestore database.

## Architectural Design Flutter Team
The flutter team implemented the MVVM architectural pattern. The main purpose of using this pattern is to allow the team to make changes on business logic, database connection and interaction without having to makes changes (or at least not big changes) on the app views.

The folder organization ended up like this:


![image](https://github.com/user-attachments/assets/8c7eeee3-878c-4715-ba15-6a4c95661a8c)



The way the folders are arranged gives the team a most organized way to separate the different components and their responsibilities. Inside the "models" folder we have the components that define data classes directly related to the database, and where the data is transformed if needed. Also, in the "services" folder we are using a singleton to compact all the CRUD actions (get, put, update, delete) to interact with the database and its collections. Next, the "view_models" folder is where the data that is coming from the database is passed to the views. Finally, in the "views" folder is where we have all the components related to the UI/UX. 

The architecture can be seen better in this diagram:

## List of Implemented Features
| **Functionality**                                           | **Description**                                                                                                    |
|-------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| a.1 Functionality that uses at least one sensor in the phone | A feature that leverages the phone’s sensor (e.g., GPS, camera, etc.) to enhance user interaction.                  |
| b.1 Functionality that answers type 2 questions              | A feature designed to answer Type 2 business questions, focusing on direct user experience improvements.            |
| c.1 Functionality that is context-aware                      | A feature that adapts based on the user’s context, such as location or time, to provide relevant information.       |
| d.1 Functionality considered a smart feature                 | A smart feature that offers predictive or adaptive behaviors, making user experience more seamless or intuitive.     |
| e.1 Functionality that allows user authentication            | A feature that securely authenticates users, allowing them to log in or access personal features.                   |
| f.1 Functionality that uses external services                | A feature that interacts with external services, such as accessing APIs, cloud services, or back-end connections.    |

## Ethical Video