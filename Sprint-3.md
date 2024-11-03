## List of all the implemented Features

* Implements Firebase authentication with email/password providers for secure access.

* Implements two different roles, uniandes member and business owner.

* Displays stores/advertisements information for the uniandesm member and display in color or grayscale based on whether the store is open or closed at the current time.

* Display the loyalty cards information for the uniandes member depending of their purchases with the app.

* Implements a QR code generator to improve user interaction and facilitate access to uniandes member information.

* Uses the phone's camera of business owner as a sensor for the QR scanner functionality.

* Uses Firebase Cloud Messaging (FCM) to send real-time push notifications to keep uniandes member informed about new advertisements of their relevant stores.

## List of all the implemented Business Questions

| BQ Number | Type | Question | Explanation |
|:---------:|:----:|----------|-------------|
| BQ1 (JUAN) | 4 | What is the average number of people who shop in the stores on each day of the week? | This information is important because, in businesses like restaurants, reducing waste is essential to maximizing profits. By providing this insight, we can encourage them to maintain their presence on our app. |
| BQ2 (ALEJANDRO) | 4 | What are the most popular loyalty programs among users? | This BQ helps us identify which loyalty programs are most valued by users, allowing us to focus on the most effective advertisements so that each owner can take correctives if they want to do better. |
| BQ3 (JEFFERSON) | 3 | What is the average number of effective app entries triggered by notifications of new discounts and promotions? | By analyzing how often users open the app after receiving a notification about new discounts or promotions, we can understand how well these notifications capture users' attention and prompt them to interact with the app. A high average could indicate that notifications are well-targeted and relevant, motivating users to explore deals and engage with the app regularly. Conversely, a low average might suggest the need for more personalized or compelling notifications to enhance their impact and increase user retention. |

## List of all the implemented Eventual Connectivity Strategies

### Kotlin

**Scenario 1**

| **Event Description** | The user wants to log in but has no internet connection. |
|:---------------------:|-|
| **System Response** | The system will show a message indicating that to log in they must connect to the internet. |
| **Possible Antipatterns** | #2 Stuck Progress Notification, #3 Non-informative message, #4 Non-existent response notification, #5 Unavailable Functionality after Connection Recovery |
| **Caching/Retrieving Strategy** | #2 Network only |
| **Storage Type** | N/A |
| **Stored Data Type** | User Document |

**Scenario 2**

| **Event Description** | The user wants to register but has no internet connection. |
|:---------------------:|-|
| **System Response** | The system will show a message indicating that to register they must connect to the internet. |
| **Possible Antipatterns** | #2 Stuck Progress Notification, #3 Non-informative message, #4 Non-existent response notification, #5 Unavailable Functionality after Connection Recovery |
| **Caching/Retrieving Strategy** | #2 Network only |
| **Storage Type** | N/A |
| **Stored Data Type** | User Document, Store Document |

**Scenario 3**

| **Event Description** | The uniandes member wants to see the restaurant and advertisements recommendend list in the homescreen but has no internet connection. |
|:---------------------:|-|
| **System Response** | The system will still show the restaurant lists but using old locally saved data. |
| **Possible Antipatterns** | #2 Stuck Progress Notification, #3 Non-informative message, #4 Non-existent response notification, #5 Unavailable Functionality after Connection Recovery |
| **Caching/Retrieving Strategy** | #3 Network falling back to cache |
| **Storage Type** | Firebase cache |
| **Stored Data Type** | Restaurant Documents, Advertisement Document, User Document |

**Scenario 4**

| **Event Description** | The uniandes member wants to see the restaurant and advertisements recommendend list for the first time but has no internet connection. |
|:---------------------:|-|
| **System Response** | The system will show a message indicating that the user should connect to the internet to initiate their experience with the app.|
| **Possible Antipatterns** | #2 Stuck progress bar, #4 Lost content, #3 Non-informative message |
| **Caching/Retrieving Strategy** | #6 Generic fallback |
| **Storage Type** | App's stored files with texts and icons. |
| **Stored Data Type** | Strings and XML |

**Scenario 5**

| **Event Description** | The uniandes member wants to see their QR Code but has no internet connection. |
|:---------------------:|-|
| **System Response** | The system will still show the QR Code using locally saved data. |
| **Possible Antipatterns** | #4 Lost content, #2 Stuck progress bar, #3 Non-informative message |
| **Caching/Retrieving Strategy** | #3 Network falling back to cache |
| **Storage Type** |  |
| **Stored Data Type** | User Document |

### Flutter

**Scenario 1**

| **Event Description** | The uniandes member wants to see the restaurant and advertisements recommendend list in the homescreen but has no internet connection. |
|:---------------------:|-|
| **System Response** | The system will still show the restaurant lists but using old locally saved data. |
| **Possible Antipatterns** | #4 Lost content, #2 Stuck progress bar, #3 Non-informative message |
| **Caching/Retrieving Strategy** | #3 Network falling back to cache |
| **Storage Type** |  |
| **Stored Data Type** | Restaurant Documents, Advertisement Document, User Document, Image files |

**Scenario 2**

| **Event Description** | The uniandes member wants to see the restaurant and advertisements recommendend list for the first time but has no internet connection. |
|:---------------------:|-|
| **System Response** | The system will show a message indicating that the user should connect to the internet to initiate their experience with the app.|
| **Possible Antipatterns** | #2 Stuck progress bar, #4 Lost content, #3 Non-informative message |
| **Caching/Retrieving Strategy** | #6 Generic fallback |
| **Storage Type** | App's stored files with texts and icons. |
| **Stored Data Type** | Strings and XML |

**Scenario 3**

| **Event Description** | The uniandes member wants to see the restaurant and advertisements recommendend list for the first time but has no internet connection, a generic fallback is shown but then the device recovers connection. |
|:---------------------:|-|
| **System Response** | The system will reload the screen when detecting connectivity. |
| **Possible Antipatterns** | #7 Unavailable functionality after connection recovery |
| **Caching/Retrieving Strategy** | #2 Network only |
| **Storage Type** | Firestore NoSQL Document DB, Firebase Storage file system |
| **Stored Data Type** | Restaurant Documents, Advertisement Document, User Document, Image files |

**Scenario 4**

| **Event Description** | The uniandes member wants to see their QR Code but has no internet connection. |
|:---------------------:|-|
| **System Response** | The system will still show the QR Code using locally saved data. |
| **Possible Antipatterns** | #4 Lost content, #2 Stuck progress bar, #3 Non-informative message |
| **Caching/Retrieving Strategy** | #3 Network falling back to cache |
| **Storage Type** |  |
| **Stored Data Type** | User Document |

## Local Storage Strategy

## Multi-Threading/Concurrency Strategy

### Kotlin

The Kotlin app utilizes a single concurrency strategy: coroutines. Coroutines are code segments that execute concurrently, which prevents blocking the main thread. They aren’t tied to any particular thread, giving developers the flexibility to assign them, or portions of them, to other threads, thereby leveraging multithreading benefits. Android/Kotlin offers three primary threads for coroutine delegation: the Main thread, responsible for rendering the UI and managing user interactions and external events; the IO thread, optimized for tasks like network requests and disk data retrieval; and the Default thread, intended for resource-intensive, long-running operations. We can switch coroutine execution between threads by using the Dispatchers class in the coroutine launch function. Applying these strategies can significantly boost performance by enabling concurrent task execution.

In this app, only Dispatchers.IO is used, as coroutines handle data retrieval from the network, specifically from the Firebase database. In the accompanying image, functions initiate a coroutine on the IO thread for use in the home Uniandes member screen. The viewModelScope object is also shown, which ensures that all coroutines are tied to the view model's lifecycle.

![image](https://github.com/user-attachments/assets/c391fb44-f52e-4995-b629-e506f80c114e)


### Flutter

The Flutter application uses Futures as its multithreading/concurrency strategy. Futures allow the app to continue its main process while another process happens simultaneously.

/ TO DO


## Caching Strategy

As mentioned before in the section a, we created a new functionality apart from the ones we already had in sprint 2 for this requirement. This new functionality is the advertaismentes view for business Owners. The benefits of implementing cache in this functionality comes mainly from loading the business owner profile image and the advertaismentes iamges into the cache so that if they are needed again during a session the app is capable of retrieving it without going to the backend and thus making it faster

## Ethics Video

The video was uploaded in the next link: [Ethics Video Link](www.google.com)