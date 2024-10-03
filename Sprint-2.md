## Business Questions to Implemented
| BQ Number | Type | Question | Explanation |
|:---------:|:----:|----------|-------------|
| BQ1 | 2 | What is the average QR code access time? | It's important that users have access to the QR feature of the application quickly enough or else they will become annoyed by it. Jefferson Hernandez|
| BQ2 | 4 | What are the most and the least consulted stores in the app? | The information provided by this question is valuable for the businesses that are associated with the application. Alejandro Hernández|
| BQ13 | 5 | What is  the average app usage time? | The reason behind doing this question is to determine if the app is working correctly and if the user is satisfied with it.  This is a Type 5 question because it includes components of both Type 1 and Type 2 questions AG|
| BQ?? | 4 | What is the distribution of the clicked advertisements and which are the most clicked? |This question focuses on analyzing user interaction with advertisements in the app, particularly how often they are clicked. The distribution of clicks across different ads will help businesses understand which ads are performing better in terms of user engagement. Note: This is a new business question we formulated to tackle a new indetified need. Juan Serrano|
| BQ5 | 1 | Which are the schedules of opening and closing of the stores of the app|Questions that seek descriptive data or basic information. In this case, it involves obtaining information about operating hours, which is essential for understanding the business's functionality and how it relates to the users of the application. Andres Garcia |
| BQ6 | 4 | Which are the stores have the best ranking in the app and which is the distribution of the store ranking | To identify the stores with the best ranking in the app and their distribution, we will analyze user ratings and reviews. This will help us determine the top-performing stores based on customer satisfaction and loyalty. Understanding the ranking distribution will reveal how many stores fall into different performance categories, guiding marketing strategies and supporting improvements for lower-ranked stores. Julián Rivera |

## Analytics Pipeline
Analytics pipeline notebook:(Question 1: Juan Serrano, Question 2: Andres Garcia, Question 3: Jefferson Hernandez)
https://github.com/MobileDev-SEC02-G21/Senecard_Analytics/blob/main/Analytics_Senecard/Analytics_Senecard/Analytics_Senecard.ipynb

![pipelineDiagram](https://github.com/user-attachments/assets/d5f6d9f4-7ccf-4727-a697-c9284537ce32)


This analytics pipeline aims to connect to a Firebase Firestore database and analyze data related to the advertisements of the Senecard app. The process begins by installing and configuring the Firebase connection using the firebase-admin library. Then, the application is authenticated using a credentials file (key.json), and the Firestore client is initialized to interact with the database. Once connected, a query is made to obtain the distribution of clicks on the advertisements, identifying which ads received the most clicks. Finally, the retrieved data is processed for visualization, providing better insight into the performance of the ads in terms of user interactions.

## Architectural Design Kotlin Team

The MVVM (Model-View-ViewModel) architecture pattern is widely used in Android development to separate concerns and create maintainable, testable, and modular applications. Here’s an explanation of how it’s implemented:

**Model**

The Model represents the data layer of the application. This layer is responsible for managing the app’s data and handling business logic. It typically interacts with databases, network services, and APIs.

 * Provides data to the ViewModel, usually via repositories.
 * Manages data operations such as CRUD (Create, Read, Update, Delete).
 * Fetches data from local storage or remote services like REST APIs, Firebase, etc.

![image](https://github.com/user-attachments/assets/11cfaf68-6c65-4998-9378-b3ef7ca5bd88)

In our case, we use differents Repositorys could fetch store data from a Firebase Firestore database.

**View**

The View represents the UI (User Interface) part of the architecture. It’s responsible for displaying the data and responding to user inputs.

Responsibilities:

* Subscribes to changes in the ViewModel (through LiveData, for example).
* Displays the data to the user (in TextViews, RecyclerViews, etc.).
* Sends user actions (like button clicks) to the ViewModel for processing.

![image](https://github.com/user-attachments/assets/99872bb6-5110-4235-a51a-828c5c83432b)

In out case, for each view we have one Activity that represents the View with a .xml file. and each activity have one viewModel that use to make de logic presentation.

**ViewModel**

The ViewModel acts as a mediator between the View and the Model. It holds the logic to prepare and transform the data for the View and responds to UI events, but it does not directly reference the View (promoting separation of concerns).

Responsibilities:

* Exposes data to the View via LiveData or StateFlow, which automatically updates the UI when the data changes.
* Handles user interactions by processing UI events and passing them to the Model when necessary.
* Contains the logic of how to fetch or update the data but doesn’t contain UI logic.
* Maintains UI-related data even during configuration changes like screen rotations.

As I mentioned before each activity have their ViewModel class.


***


**The patterns that we use:**

**Pattern Singleton**

The Singleton pattern is a design pattern that ensures a class has only one instance throughout the lifetime of the application and provides a global point of access to this instance. It's commonly used in cases where exactly one instance of a class is needed to coordinate actions or manage resources.

In the proyecto, FirebaseClient is implemented using the Singleton pattern. In the FirebaseClient class:

* The class provides access to Firebase services (FirebaseAuth, FirebaseFirestore, and FirebaseStorage) through its auth, firestore, and storage properties.

* Since the class follows the Singleton pattern, only one instance of FirebaseClient exists during the entire app's lifecycle.

* Whenever we need to access Firebase services, we can do so via FirebaseClient.instance, and the same instance will be used globally throughout the app.

In the context of Firebase services, using the Singleton pattern is a good idea because:

* Single Point of Access: You want to ensure that there is only one instance of Firebase services being used across the application, avoiding unnecessary resource consumption and improving performance.

* Consistency: By having a single instance of FirebaseAuth, FirebaseFirestore, and FirebaseStorage, you ensure that all parts of the app are using the same Firebase services, which avoids potential issues with multiple connections or inconsistent states.

* Ease of Use: The Singleton pattern simplifies the process of accessing Firebase services by providing a single, global point of access (FirebaseClient.instance).

**Pattern Observer**

The Observer pattern is a key part of the MVVM (Model-View-ViewModel) architecture, particularly in the interaction between the View and ViewModel layers. This pattern ensures that changes in the state of the ViewModel are automatically reflected in the View, making it ideal for implementing dynamic and responsive user interfaces.

The Observer pattern is a behavioral design pattern in which an object (called the subject) maintains a list of observers (or listeners) that are automatically notified of any state changes in the subject. The goal is to enable a one-to-many dependency between objects so that when the subject changes, all observers are updated without the need for explicit method calls.

In the context of MVVM:

* The ViewModel is the subject that holds the data and business logic.
* The View is the observer that reacts to changes in the ViewModel.

**Pattern Repository**

The Repository pattern is a design pattern that mediates between the domain logic (business logic) and data access layers of an application by providing a collection-like interface to access data. In simpler terms, it acts as a middle layer responsible for abstracting the logic required to interact with a data source (e.g., databases, APIs) and provides a clean interface for the business logic to retrieve or manipulate data.

How the Repository Pattern Works
In the context of our apps the each entity have a repository class, the Repository pattern is implemented to handle interactions with Firebase Firestore. The pattern abstracts away the underlying data access logic (such as querying, adding, or updating documents) so that other layers of the application (like the ViewModel or Use Cases) don't need to know about the specifics of how the data is stored or retrieved.

**Pattern DTO**

In our project, we have implemented the DTO (Data Transfer Object) pattern to streamline the interaction between the different layers of the application, specifically between the backend services and the user interface. Let me explain how it works in our app and why we chose this approach.

Our app handles various entities such as Advertisement, Store, and User, each of which holds important information stored in Firebase. While these entities are rich in detail and include all the necessary data to fully represent an object in the system, exposing this entire structure to the user interface or external clients is neither efficient nor secure.

For example, an Advertisement entity in our app might contain references to other entities like Store, with additional business logic that we don't want to expose directly. Sending these entities as-is to the UI would lead to several issues, such as:

* Security risks: Exposing sensitive or unnecessary data.
* Performance overhead: Transferring more data than required, leading to higher network and resource consumption.
* Tight coupling: Directly exposing domain models to the UI would make it harder to change the system over time.

**Adapter Pattern**

In our project, we can implement the Adapter pattern to create an abstraction layer between Firebase and the rest of the application. The goal of this pattern is to convert Firebase's specific APIs and data formats into a general interface that can be easily consumed by our repositories and view models without worrying about Firebase-specific details.

For example, we could create an interface like `DatabaseService` that defines common methods like `getUserById` or `savePurchase`. The `FirebaseAdapter` would implement this interface, encapsulating the logic for interacting with Firebase, such as handling Firestore queries and authentication. This way, the repositories (e.g., `RepositoryUser`, `RepositoryStore`) would interact with `DatabaseService` instead of Firebase directly, making the code more modular and adaptable to future changes, such as switching to another database service without affecting the entire system.


**Architecture Diagram**

![Movile Arquitecture Sprint2 drawio (1)](https://github.com/user-attachments/assets/2941f4b7-8f61-42d2-9af3-12f6e79048fb)


## Architectural Design Flutter Team

The flutter team implemented the MVVM architectural pattern. The main purpose of using this pattern is to allow the team to make changes on business logic, database connection and interaction without having to makes changes (or at least not big changes) on the app views.

The folder organization ended up like this:


![image](https://github.com/user-attachments/assets/8c7eeee3-878c-4715-ba15-6a4c95661a8c)



The way the folders are arranged gives the team a most organized way to separate the different components and their responsibilities. Inside the "models" folder we have the components that define data classes directly related to the database, and where the data is transformed if needed. Also, in the "services" folder we are using a singleton to compact all the CRUD actions (get, put, update, delete) to interact with the database and its collections. Next, the "view_models" folder is where the data that is coming from the database is passed to the views. Finally, in the "views" folder is where we have all the components related to the UI/UX. 

The ViewModel also follows the Observer pattern, so it is informed of every change in the fetch data so it can pass the most up-to-date data to the View. Also, the model files follows the repository pattern.


**Pattern Observer**

The Observer pattern is a key part of the MVVM (Model-View-ViewModel) architecture, particularly in the interaction between the View and ViewModel layers. This pattern ensures that changes in the state of the ViewModel are automatically reflected in the View, making it ideal for implementing dynamic and responsive user interfaces.

The Observer pattern is a behavioral design pattern in which an object (called the subject) maintains a list of observers (or listeners) that are automatically notified of any state changes in the subject. The goal is to enable a one-to-many dependency between objects so that when the subject changes, all observers are updated without the need for explicit method calls.

In the context of MVVM:

* The ViewModel is the subject that holds the data and business logic.
* The View is the observer that reacts to changes in the ViewModel.


**Pattern Repository**

The Repository pattern is a design pattern that mediates between the domain logic (business logic) and data access layers of an application by providing a collection-like interface to access data. In simpler terms, it acts as a middle layer responsible for abstracting the logic required to interact with a data source (e.g., databases, APIs) and provides a clean interface for the business logic to retrieve or manipulate data.

How the Repository Pattern Works In the context of our apps the each entity have a repository class, the Repository pattern is implemented to handle interactions with Firebase Firestore. The pattern abstracts away the underlying data access logic (such as querying, adding, or updating documents) so that other layers of the application (like the ViewModel or Use Cases) don't need to know about the specifics of how the data is stored or retrieved.

In the context of Firebase services, using the Singleton pattern is a good idea because:

Single Point of Access: You want to ensure that there is only one instance of Firebase services being used across the application, avoiding unnecessary resource consumption and improving performance.

Consistency: By having a single instance of FirebaseAuth, FirebaseFirestore, and FirebaseStorage, you ensure that all parts of the app are using the same Firebase services, which avoids potential issues with multiple connections or inconsistent states.

Ease of Use: The Singleton pattern simplifies the process of accessing Firebase services by providing a single, global point of access (FirebaseClient.instance).

The architecture can be seen better in this diagram:


![Architecture diagram](https://github.com/user-attachments/assets/69589462-0a15-4a47-bf4d-8088c128650a)


## List of Implemented Features
| **Functionality**                                           | **Description Kotlin**                                                                                                    |**Description Flutter**                                                                                                    |
|-------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| a.1 Functionality that uses at least one sensor in the phone | Kotlin: We decide to use the phone camera as the sensor and implemented it in the QR scanner functionality   | We decide to use the phone camera as the sensor and implemented it in the QR scanner functionality |
| b.1 Functionality that answers type 2 questions              | Kotlin: We developed the Business Question related to average time required to scan a QR  code and implemented it with the success and failure result screens of the QR scanner code | We developed a time-tracking system to measure the render time of the QR generation feature. Once the measure has been taken, then the data is pushed (put) in the features collection in the database|
| c.1 Functionality that is context-aware                      | Implementing a context-aware functionality involves displaying store information in color or grayscale based on the store's open or closed status. This feature requires accessing the exact time when the user opens the app and comparing it to the store's operating hours. If the store is open, its details will appear in color, indicating availability. If the store is closed, the information will be shown in grayscale. This dynamic approach enhances user experience by providing real-time feedback on store availability, ensuring that users can easily identify which stores are open at the moment.  | So we developed a functionality that takes the mobile current time (hour and minute) and the schedule time from the stores database, so it can analyze if the current time is within the open time of the store. If the current time is out the work schedule of the store, then the store's name in the UI change its color to pin that the store is closed. |
| d.1 Functionality considered a smart feature                 | We will implement a QR code generator because it offers quick access to information, encourages interactivity with our marketing campaigns, is user-friendly, and can be applied across various fields. Additionally, it allows for data analysis and is eco-friendly by reducing paper use. This implementation will enhance our engagement with users and streamline our processes. | We developed a system that gives the business owner a simple report of all the sells that they have made through the day. The sells info comes from the database. |
| e.1 Functionality that allows user authentication            | Implementing authentication functionality with Firebase involves integrating multiple authentication methods. The challenge includes managing user login through four different providers: email/password, Google, Facebook, and Microsoft. Each method requires setting up Firebase Authentication for the respective providers, handling OAuth flows for Google, Facebook, and Microsoft, and ensuring seamless integration into the app's user interface. | We developed a log-in and sing-up system. It asks the user to use an email and to fulfill some requirements to accept their password. Once the user has singed-up, the log-in process is verified using the log-in data from the database. |
| f.1 Functionality that uses external services                | To enhance communication with the users of our application, we will implement Firebase Cloud Messaging (FCM). This tool will allow us to send push notifications efficiently and effectively, ensuring that our users receive important updates, promotional messages, and reminders directly on their devices. FCM facilitates real-time message delivery, improving user interaction and engagement with our platform.  |To enhance communication with the users of our application, we will implement Firebase Cloud Messaging (FCM). This tool will allow us to send push notifications efficiently and effectively, ensuring that our users receive important updates, promotional messages, and reminders directly on their devices. FCM facilitates real-time message delivery, improving user interaction and engagement with our platform.

## Ethical Video

[video Ethics ](https://www.youtube.com/watch?v=gwVatBJ5zEw&t=59s&ab_channel=Andr%C3%A9sGuerrero)