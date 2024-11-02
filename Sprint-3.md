## List of all the implemented Features

* Uses the phone's camera as a sensor for the QR scanner functionality.

* Measures time taken to scan or generate QR codes, storing data in the database for analysis.

* Displays store information in color or grayscale based on whether the store is open or closed at the current time.

* Implements a QR code generator to improve user interaction and facilitate access to business information and campaigns.

* Implements Firebase authentication with multiple providers (email/password, Google, Facebook, Microsoft) for secure access.

* Uses Firebase Cloud Messaging (FCM) to send real-time push notifications to keep users informed and engaged.

* This functionality will be implemented in the business Owner role and it will allow to see al current advertaisements for the businees and the posibility of creating new ones.

## List of all the implemented Business Questions

| BQ Number | Type | Question | Explanation |
|:---------:|:----:|----------|-------------|
| BQ1 (JUAN) | 4 | What is the average number of people who shop in the stores on each day of the week? | This information is important because, in businesses like restaurants, reducing waste is essential to maximizing profits. By providing this insight, we can encourage them to maintain their presence on our app. |
| BQ2 (ALEJANDRO) | 4 | What are the most popular loyalty programs among users? | This BQ helps us identify which loyalty programs are most valued by users, allowing us to focus on the most effective advertisements so that each owner can take correctives if they want to do better. |
| BQ3 (JEFFERSON) | 3 | What is the average number of effective app entries triggered by notifications of new discounts and promotions? | By analyzing how often users open the app after receiving a notification about new discounts or promotions, we can understand how well these notifications capture users' attention and prompt them to interact with the app. A high average could indicate that notifications are well-targeted and relevant, motivating users to explore deals and engage with the app regularly. Conversely, a low average might suggest the need for more personalized or compelling notifications to enhance their impact and increase user retention. |

## List of all the implemented Eventual Connectivity Strategies

### Kotlin

| **Event Description** | The user wants to create a uniandes member or business owner account and has fill the form with their information but has no internet connection, a generic fallback is shown |
|:---------------------:|-|
| **System Response** |  The system will show a message indicating that the user should connect to the internet to initiate their experience with the app. |
| **Possible Antipatterns** | #2 Stuck progress bar, #4 Lost content, #3 Non-informative message |
| **Caching/Retrieving Strategy** | #6 Generic fallback |
| **Storage Type** | Caching |
| **Stored Data Type** | User Sign Up Document |

---

| **Event Description** | The user wants to create a uniandes member or business owner account and has fill the form with their information but has no internet connection, a generic fallback is shown but then the device recovers connection. |
|:---------------------:|-|
| **System Response** | The system will show a message indicating that the registration was successful. |
| **Possible Antipatterns** | #7 Unavailable functionality after connection recovery |
| **Caching/Retrieving Strategy** | #2 Network only |
| **Storage Type** | Firestore NoSQL Document DB, Firebase Storage file system |
| **Stored Data Type** | Restaurant Documents, User Document, Image files |

---

| **Event Description** | The uniandes member wants to see their QR Code but has no internet connection. |
|:---------------------:|-|
| **System Response** | The system will still show the QR Code using locally saved data. |
| **Possible Antipatterns** | #4 Lost content, #2 Stuck progress bar, #3 Non-informative message |
| **Caching/Retrieving Strategy** | #3 Network falling back to cache |
| **Storage Type** |  |
| **Stored Data Type** | User Document |


### Flutter

| **Event Description** | The uniandes member wants to see the restaurant and advertisements recommendend list in the homescreen but has no internet connection. |
|:---------------------:|-|
| **System Response** | The system will still show the restaurant lists but using old locally saved data. |
| **Possible Antipatterns** | #4 Lost content, #2 Stuck progress bar, #3 Non-informative message |
| **Caching/Retrieving Strategy** | #3 Network falling back to cache |
| **Storage Type** |  |
| **Stored Data Type** | Restaurant Documents, Advertisement Document, User Document, Image files |

---

| **Event Description** | The uniandes member wants to see the restaurant and advertisements recommendend list for the first time but has no internet connection. |
|:---------------------:|-|
| **System Response** | The system will show a message indicating that the user should connect to the internet to initiate their experience with the app.|
| **Possible Antipatterns** | #2 Stuck progress bar, #4 Lost content, #3 Non-informative message |
| **Caching/Retrieving Strategy** | #6 Generic fallback |
| **Storage Type** | App's stored files with texts and icons. |
| **Stored Data Type** | Strings and XML |

---

| **Event Description** | The uniandes member wants to see the restaurant and advertisements recommendend list for the first time but has no internet connection, a generic fallback is shown but then the device recovers connection. |
|:---------------------:|-|
| **System Response** | The system will reload the screen when detecting connectivity. |
| **Possible Antipatterns** | #7 Unavailable functionality after connection recovery |
| **Caching/Retrieving Strategy** | #2 Network only |
| **Storage Type** | Firestore NoSQL Document DB, Firebase Storage file system |
| **Stored Data Type** | Restaurant Documents, Advertisement Document, User Document, Image files |

---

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

The kotlin app uses 2 concurrency strategies, multithreading and coroutines. Coroutines are blocks of code that run concurrently, which avoids blocking the main thread. However, they are also not bound to any thread, which allows developers to delegate them or parts of them to other threads and take advantage of the benefits of multithreading. Android/Kotlin has 3 threads where coroutines can be delegated, the Main thread which is in charge of painting the UI and managing user and external events, the IO thread which is optimized for actions such as network calls or retrieving information from the disk, and the Default thread which is a heavy thread for long running tasks. We can change coroutines from threads by using the Dispatchers class in the coroutine creator launch function. By using all this previously mentioned concepts, we can improve performance significantly and develop tasks concurrently.

/ TO DO

### Flutter

The Flutter application uses Futures as its multithreading/concurrency strategy. Futures allow the app to continue its main process while another process happens simultaneously.

/ TO DO


## Caching Strategy

As mentioned before in the section a, we created a new functionality apart from the ones we already had in sprint 2 for this requirement. This new functionality is the advertaismentes view for business Owners. The benefits of implementing cache in this functionality comes mainly from loading the business owner profile image and the advertaismentes iamges into the cache so that if they are needed again during a session the app is capable of retrieving it without going to the backend and thus making it faster

## Ethics Video

The video was uploaded in the next link: [Ethics Video Link](www.google.com)