## List of all the implemented Features

* Implements Firebase authentication with email/password providers for secure access.

* Implements two different roles, uniandes member and business owner.

* Displays stores/advertisements information for the uniandes member and display in color or grayscale based on whether the store is open or closed at the current time.

* Display the loyalty cards information for the uniandes member depending of their purchases with the app (only kotlin).

* Implements a QR code generator to improve user interaction and facilitate access to uniandes member information.

* Uses the phone's camera of business owner as a sensor for the QR scanner functionality.

* Business owner Displays advertisements information of their store and edit functionality

* Uses Firebase Cloud Messaging (FCM) to send real-time push notifications to keep uniandes member informed about new advertisements of their relevant stores (only kotlin).

## List of all the implemented Business Questions for Sprint 3

| BQ Number | Type | Question | Explanation |
|:---------:|:----:|----------|-------------|
| BQ1 (JUAN) | 4 | What is the average number of people who shop in the stores on each day of the week? | This information is important because, in businesses like restaurants, reducing waste is essential to maximizing profits. By providing this insight, we can encourage them to maintain their presence on our app. |
| BQ2 (ALEJANDRO) | 4 | What are the most popular loyalty programs among users? | This BQ helps us identify which loyalty programs are most valued by users, allowing us to focus on the most effective advertisements so that each owner can take correctives if they want to do better. |
| BQ3 (JEFFERSON) | 3 | What is the average number of effective app entries triggered by notifications of new discounts and promotions? | By analyzing how often users open the app after receiving a notification about new discounts or promotions, we can understand how well these notifications capture users' attention and prompt them to interact with the app. A high average could indicate that notifications are well-targeted and relevant, motivating users to explore deals and engage with the app regularly. Conversely, a low average might suggest the need for more personalized or compelling notifications to enhance their impact and increase user retention. |
| BQ4 (Julian)| 2 | What is the average QR code access time? | It's important that users have access to the QR feature of the application quickly enough or else they will become annoyed by it. So this question allows the team to know if the qr render time is within the estimated times, and take action to improve the user qr experience if needed. |
| BQ5 (Andres Garcia)| 4 | What is the frequency of discount cards according to their types?| It is crucial for the business to understand which types of discount cards are most effective, as this knowledge will allow them to target their application marketing towards businesses that operate within the same market segment, thereby generating increased profits. |
| BQ6 (Andres Guerero)| 3 | Which core functionalities are not being used?| The metrics provided by this question allow us to recognize which features of the application are not used and eliminate or improve them to make them more attractive to users. |

## List of all the implemented Eventual Connectivity Strategies

### Kotlin

**Scenario 1**

| **Event Description** | The user wants to log in but has no internet connection. |
|:---------------------:|-|
| **System Response** | The system will show a message indicating that to log in they must connect to the internet. |
| **Possible Antipatterns** | #2 Stuck Progress Notification, #3 Non-informative message, #4 Non-existent response notification |
| **Caching/Retrieving Strategy** | #6 Generic fallback |
| **Storage Type** | N/A |
| **Stored Data Type** | N/A |
| **Rationale** | This strategy is appropriate because a user shouldn't be able to log in without accessing the authentication services. |

**Scenario 2**

| **Event Description** | The user wants to register but has no internet connection. |
|:---------------------:|-|
| **System Response** | The system will show a message indicating that to register they must connect to the internet. |
| **Possible Antipatterns** | #2 Stuck Progress Notification, #3 Non-informative message, #4 Non-existent response notification |
| **Caching/Retrieving Strategy** | #6 Generic fallback |
| **Storage Type** | N/A |
| **Stored Data Type** | N/A |
| **Rationale** | This strategy is appropriate because a user shouldn't be able to log in without accessing the authentication services. |

**Scenario 3**

| **Event Description** | The uniandes member wants to see the stores and advertisements recommendend/complete list and detail but has no internet connection. |
|:---------------------:|-|
| **System Response** | The system will still show the restaurant lists but using old locally saved data. |
| **Possible Antipatterns** | #2 Stuck Progress Notification, #3 Non-informative message, #4 Non-existent response notification, #5 Unavailable Functionality after Connection Recovery |
| **Caching/Retrieving Strategy** | #3 Network falling back to cache |
| **Storage Type** | Firebase cache |
| **Stored Data Type** | Restaurant Documents, Advertisement Document, User Document |
| **Rationale** | Given that the the stores and advertisements recommendend/complete list and detail list is unlikely to change and the information rarely expires, it is logical to show this public-locally saved data for the business owner when there is no connectivity. |

**Scenario 4**

| **Event Description** | The uniandes member wants to see their QR Code but has no internet connection. |
|:---------------------:|-|
| **System Response** | The system will still show the QR Code using locally saved data. |
| **Possible Antipatterns** | #4 Lost content, #2 Stuck progress bar, #3 Non-informative message |
| **Caching/Retrieving Strategy** | #3 Network falling back to cache |
| **Storage Type** |  |
| **Stored Data Type** | User Document |
| **Rationale** | Given that the qr code list is unlikely to change and the information rarely expires, it is logical to show this public-locally saved data for the uniandes member when there is no connectivity.  |

**Scenario 5**

| **Event Description** | The business owner wants to see their store’s advertisements but has no internet connection. |
|:---------------------:|:-------------------------------------------------------------------------------------------------:|
| **System Response** | The system will display the advertisements list using previously cached data. |
| **Possible Antipatterns** | #2 Stuck progress notification, #3 Non-informative message, #4 Non-existent response notification, #5 Unavailable functionality after connection recovery |
| **Caching/Retrieving Strategy** | #3 Network falling back to cache |
| **Storage Type** | Advertisement Document |
| **Stored Data Type** | Advertisement details, images |
| **Rationale** | Given that advertisements typically don’t change rapidly, it’s logical to display cached data, allowing business owners to view advertisements even when offline. |

**Scenario 6**

| **Event Description** | The business owner wants to view their store’s advertisements for the first time but has no internet connection. |
|:---------------------:|:--------------------------------------------------------------------------------------------------:|
| **System Response** | The system will show a message indicating that the user should connect to the internet to load content initially. |
| **Possible Antipatterns** | #2 Stuck progress bar, #4 Lost content, #3 Non-informative message |
| **Caching/Retrieving Strategy** | #6 Generic fallback |
| **Storage Type** | Not Applicable |
| **Stored Data Type** | None |
| **Rationale** | Since no cached data is available, a message will guide the business owner to connect to the internet to load content, ensuring a friendly experience despite the lack of connectivity. |

**Scenario 7**

| **Event Description** | The business owner attempts to scan a QR code but has no internet connection. |
|:---------------------:|:--------------------------------------------------------------------------------------------------:|
| **System Response** | The system will prevent the scan from proceeding and display a popup message informing the user that an internet connection is required to use the QR scanner. |
| **Possible Antipatterns** | #2 Stuck progress notification, #3 Non-informative message, #5 Unavailable functionality after connection recovery |
| **Caching/Retrieving Strategy** | No caching applicable for QR scanning due to real-time server dependency |
| **Storage Type** | Not applicable |
| **Stored Data Type** | None |
| **Rationale** | The QR scanner requires real-time server validation, so without connectivity, the app cannot complete the scan. Displaying a clear message prevents user frustration and sets the expectation that scanning is only available online. |

**Scenario 8**

| **Event Description** | The business owner attempts to view the landing page but has no internet connection. |
|:---------------------:|:--------------------------------------------------------------------------------------------------:|
| **System Response** | The system will display the cached version of the landing page, allowing access to stored information, but features requiring a connection (e.g., live updates) will not be available. |
| **Possible Antipatterns** | #2 Stuck progress notification, #3 Non-informative message, #5 Unavailable functionality after connection recovery |
| **Caching/Retrieving Strategy** | #3 Network falling back to cache |
| **Storage Type** | User Document, Store Document |
| **Stored Data Type** | Cached landing page content (static elements, images, announcements) |
| **Rationale** | Since the landing page contains static information that can be cached, offline access to this view allows users to continue navigating without requiring a connection. The system informs users if certain live features are unavailable offline. |

**Scenario 9**

| **Event Description** | The business owner attempts to edit an advertisement but has no internet connection. |
|:---------------------:|:--------------------------------------------------------------------------------------------------:|
| **System Response** | The system will prevent editing from proceeding and display a popup message informing the user that an internet connection is required to edit advertisements. |
| **Possible Antipatterns** | #3 Non-informative message, #5 Unavailable functionality after connection recovery |
| **Caching/Retrieving Strategy** | No caching applicable for editing due to real-time server dependency |
| **Storage Type** | Not applicable |
| **Stored Data Type** | None |
| **Rationale** | View for first time the advertisements requires an active internet connection to sync changes with the server. Displaying a message clarifies the need for connectivity and prevents confusion when attempting to view offline. |

### Flutter

**Scenario 1**

| **Event Description** | The Uniandes member opens the QR code screen when offline |
|:---------------------:|-|
| **System Response** | Checks local storage for previously generated QR, if found, displays the QR code from storage; if not found, shows error message "No internet available to generate the QR code" with offline icon and enables a "Try Again" button.|
| **Possible Antipatterns** | #5 Non-existent response notification, #3 Non-informative message |
| **Caching/Retrieving Strategy** | Network only (for first generation),Cache then network (for subsequent views) |
| **Storage Type** | Flutter.3.a - SharedPreferences for storing user ID persistently |
| **Stored Data Type** | The user ID string for qr generation |
| **Rationale** | The QR code is generated by using the logged user ID. Using SharedPreferences is ideal for this small, critical piece of data that needs to persists between sessions and does not require frequent updates. Network validation for initial generation ensures security. |

**Scenario 2**

| **Event Description** | The Uniandes member regains internet connection while in QR screen after seeing an offline error |
|:---------------------:|-|
| **System Response** | Automatically attempts QR generation, updates UI with new QR if generation succeeds, Stores new QR data in local storage and updates connection status indicator.|
| **Possible Antipatterns** | Unavailable Functionality after Connection Recovery, Stuck Progress Notification |
| **Caching/Retrieving Strategy** | Cache, falling back to network |
| **Storage Type** | Flutter SharedPreferences |
| **Stored Data Type** | User ID string for QR generation |
| **Rationale** | Upon connection recovery, automatic regeneration provides good user experience while maintaining local storage ensures future offline availability. The small data size and critical nature of the QR code makes SharedPreferences a pretty neat storage solution for this scenario. |

**Scenario 3**

| **Event Description** | The Uniandes member attempts to use "See All" buttons in Offers Page while offline .|
|:---------------------:|-|
| **System Response** | "See All" buttons show disabled state and displays toast message "No internet connection available" when clicked. It maintains current view without navigation, and keeps current data display if previously cached.|
| **Possible Antipatterns** | Non-informative message, Non-existent response notification, Unavailable Functionality after Connection Recovery|
| **Caching/Retrieving Strategy** | Network falling back to cache |
| **Storage Type** | Flutter Cache Manager |
| **Stored Data Type** | Store Documents, Advertisement Documents - Strings representing images and data |
| **Rationale** | Disabling navigation buttons when offline prevents user frustration from attempted navigation to empty pages while maintaining visibility of the action for when connection returns. Toast message provides clear feedback about why the action is unavailable. |

**Scenario 4**

| **Event Description** | he Uniandes member regains internet connection while in Offers Page |
|:---------------------:|-|
| **System Response** | "See All" buttons automatically re-enable. Silently attempts to fetch fresh data in background and updates UI with new data if fetch succeeds. No interruption to current view during update. |
| **Possible Antipatterns** | Stuck Progress Notification, Non-informative message |
| **Caching/Retrieving Strategy** | Cache then network |
| **Storage Type** | Flutter Cache Manager |
| **Stored Data Type** | Store Documents, Advertisement Documents - Strings representing images and data |
| **Rationale** | Automatic re-enabling of functionality provides seamless recovery while background data refresh ensures users have access to the most current information without disrupting user experience. |

**Scenario 5**

| **Event Description** | The Uniandes member regains internet connection while in Offers Page |
|:---------------------:|-|
| **System Response** | "See All" buttons automatically re-enable. Silently attempts to fetch fresh data in background and updates UI with new data if fetch succeeds. No interruption to current view during update. |
| **Possible Antipatterns** | Stuck Progress Notification, Non-informative message |
| **Caching/Retrieving Strategy** | Cache then network |
| **Storage Type** | Flutter Cache Manager |
| **Stored Data Type** | Store Documents, Advertisement Documents - Strings representing images and data |
| **Rationale** | Automatic re-enabling of functionality provides seamless recovery while background data refresh ensures users have access to the most current information without disrupting user experience. |

**Scenario 6**

| **Event Description** | The Uniandes member opens Offers Page with no internet and no previously cached data. |
|:---------------------:|-|
| **System Response** | Shows "No stores available" and "No advertisements available" messages, disables "See All" buttons, shows offline status indicator and maintains app responsiveness. |
| **Possible Antipatterns** | Non-informative message, Non-existent response notification |
| **Caching/Retrieving Strategy** | Network only (first load requirement) |
| **Storage Type** | Flutter Cache Manager |
| **Stored Data Type** | Store Documents, Advertisement Documents - Strings representing images and data |
| **Rationale** | First-time loading requires network connection due to the essential nature of initial data. Clear error states and disabled navigation prevent user confusion while maintaining app usability until connection is available. |

**Scenario 7**

| **Event Description** | The store owner wants to edit the restaurant's profile but has no internet connection. |
|:---------------------:|-|
| **System Response** | The system will show a message indicating that the owner needs connection to edit the profile. |
| **Possible Antipatterns** | #4 Lost content, #3 Non-informative message |
| **Caching/Retrieving Strategy** | #3 Network falling back to cache |
| **Storage Type** | N/A |
| **Stored Data Type** | N/A |

**Scenario 8**

| **Event Description** | The store owner wants to see his/hers restaurant's advertisements list in the homescreen but has no internet connection. |
|:---------------------:|-|
| **System Response** | The system will still show the restaurant lists but using old locally saved data. |
| **Possible Antipatterns** | #2 Stuck Progress Notification, #3 Non-informative message, #4 Non-existent response notification, #5 Unavailable Functionality after Connection Recovery |
| **Caching/Retrieving Strategy** | #3 Network falling back to cache |
| **Storage Type** | Firebase cache |
| **Stored Data Type** | Advertisement Document |

**Scenario 9** Andres Guerrero

| **Event Description** | The user wants to log in but has no internet connection. |
|:---------------------:|-|
| **System Response** | The system will show a message indicating that to log in they must connect to the internet ("No Se pudo completar la acción, porque no existe conexión a internet,\n conectesé e intenté de nuevo." |
| **Possible Antipatterns** | #2 Stuck Progress Notification, #3 Non-informative message, #4 Non-existent response notification |
| **Caching/Retrieving Strategy** | #6 Generic fallback |
| **Storage Type** | N/A |
| **Stored Data Type** | N/A |
| **Rationale** | This strategy is appropriate because a user shouldn't be able to log in without accessing the authentication services. |

**Scenario 10** Andres Guerrero

| **Event Description** | The user wants to register but has no internet connection. |
|:---------------------:|-|
| **System Response** | The system will show a message indicating that to log in they must connect to the internet. |
| **Possible Antipatterns** | #2 Stuck Progress Notification, #3 Non-informative message, #4 Non-existent response notification |
| **Caching/Retrieving Strategy** | #6 Generic fallback |
| **Storage Type** | N/A |
| **Stored Data Type** | N/A |
| **Rationale** | 	This strategy is appropriate because a user shouldn’t be able to register without accessing the authentication services. |


**Scenario 11** Andres Guerrero

| **Event Description** | The user wants to register his store but has no internet connection. |
|:---------------------:|-|
| **System Response** | The system will show a message indicating that to log in they must connect to the internet. |
| **Possible Antipatterns** | #2 Stuck Progress Notification, #3 Non-informative message, #4 Non-existent response notification |
| **Caching/Retrieving Strategy** | #6 Generic fallback |
| **Storage Type** | N/A |
| **Stored Data Type** | N/A |
| **Rationale** | 	This strategy is appropriate because a user shouldn’t be able to register his store without accessing the authentication services. |


**Scenario 12** Andres Guerrero

| **Event Description** | The user wants to register the Schedule of his store but has no internet connection. |
|:---------------------:|-|
| **System Response** | The system will show a message indicating that to log in they must connect to the internet. |
| **Possible Antipatterns** | #2 Stuck Progress Notification, #3 Non-informative message, #4 Non-existent response notification |
| **Caching/Retrieving Strategy** | #6 Generic fallback |
| **Storage Type** | N/A |
| **Stored Data Type** | N/A |
| **Rationale** | 	This strategy is appropriate because a user shouldn’t be able to register the Schedule of his store without accessing the authentication services. |

### Using `connectivity_plus` for Eventual Connectivity in the login (on flutter) by Andres Guerrero

The app incorporates the `connectivity_plus` package to detect internet availability, ensuring that actions requiring a network connection, such as signing in, are attempted only when there is a stable connection. Eventual connectivity is essential in mobile apps as users may have fluctuating internet access, and managing this gracefully improves user experience.

![WhatsApp Image 2024-11-04 at 11 46 00 PM](https://github.com/user-attachments/assets/0642f6ec-05c4-4dd2-aab7-49d731e890ed)

#### Example of Eventual conectivuty in `_signInUser` Method with Connectivity Check (login By Andres Guerrero)

```dart
Future<void> _signInUser(BuildContext context) async {
    if (_formKey.currentState?.validate() ?? false) {
        // Check internet connection
        var connectivityResult = await Connectivity().checkConnectivity();
        if (connectivityResult == ConnectivityResult.none) {
            // Show connection error dialog if there is no internet
            showErrorConectionDialog(context);
            return;
        }

        final email = emailController.text;
        final password = passwordController.text;

        // Show loading popup
        showLoadingDialog(context);

        try {
            // Attempt to sign in using Firebase Auth
            final user = await _firebaseAuthService.signInWithEmailAndPassword(email, password, context);

            if (user != null) {
                SnackbarHelper.showSnackBar("Logged In Successfully");
                emailController.clear();
                passwordController.clear();
            } else {
                showErrorDialog(context);
            }
        } catch (e) {
            // Show sign-in error dialog
            showErrorDialog(context);
        }
    }
}
```

#### Step-by-Step Breakdown

1. **Connection Check with `connectivity_plus`**:
   - Before attempting login, `_signInUser` uses `connectivity_plus` to check the internet connection status. The line `await Connectivity().checkConnectivity()` returns the current connectivity state.
   - If there’s no connection (`ConnectivityResult.none`), the method calls `showErrorConectionDialog`, a function that notifies the user that they need internet access to proceed. This avoids unnecessary sign-in attempts that would fail without a connection.

2. **User Login Attempt**:
   - Once connectivity is confirmed, the method proceeds with the login attempt using Firebase Authentication (`signInWithEmailAndPassword`). The use of `Future` allows this network-dependent task to run asynchronously, keeping the app responsive.
   - If the sign-in is successful, the method provides feedback by clearing the input fields and showing a success message. Otherwise, it shows an error dialog.

3. **Eventual Connectivity Advantage**:
   - With `connectivity_plus`, the app monitors network status and prevents actions like login from failing silently due to lack of internet. This approach supports eventual connectivity by ensuring the app only attempts network tasks when connectivity is available, thus enhancing reliability and user experience.


In mobile applications, it’s common for users to have unstable or intermittent connections. The `connectivity_plus` package lets your app check the network status in real-time, allowing you to handle internet-dependent features more gracefully. By integrating these checks, you ensure that login attempts (or other network actions) are only made when the conditions are favorable, thus aligning with the principles of eventual connectivity and improving robustness.



## Local Storage Strategy

### Kotlin

Analysis of the QR Code Implementation in the Application
The QR code storage implementation in the Android application is structured across several classes, each with a specific purpose that integrates to provide robust and efficient functionality. Below are the key components of the code analyzed in detail:

### 1. Overall Structure
The code is organized into multiple classes:

ActivityQRCodeUniandesMember: This is the main activity that handles the user interface for generating and displaying the QR code.
ViewModelQRCodeUniandesMember: This class manages the business logic and data interaction, acting as an intermediary between the user interface and data storage.
ViewModelQRCodeUniandesMemberFactory: This class is responsible for creating instances of the ViewModel, allowing for the necessary context injection.
### 2. Use of SharedPreferences
User ID storage is managed through SharedPreferences, allowing the data to persist even if the application is closed or the device is rebooted. This choice is appropriate since the user ID is a small piece of data that does not require a more complex storage system:

Advantages:
Simplicity: SharedPreferences is easy to implement and use.
Persistence: It ensures that data remains accessible across application sessions.
The saveUserId method stores the user ID in SharedPreferences, while getUserId retrieves it when there is no Internet connection.

### 3. QR Code Generation and Handling
The ViewModelQRCodeUniandesMember class is responsible for generating the QR code using the ZXing library. The generateQRCode method creates the QR code from the user ID:

Error Handling: Exception handling is implemented to manage failures during QR code generation, notifying the user of any errors via a LiveData object that is observed in the activity.

Caching: Once the QR code is generated, it is saved in the cache using the saveQRCodeToCache method, which converts the bitmap to a Base64 format for storage in SharedPreferences. This allows the QR code to be available even without an Internet connection.

### 4. Connectivity Check
The ActivityQRCodeUniandesMember class includes an isInternetAvailable method that checks for an active Internet connection before attempting to generate the QR code. This method uses ConnectivityManager to determine network status:

Importance: This approach ensures that the initial QR code generation is performed with valid data, which enhances both security and user experience.
### 5. Data Flow and Observers
The MVVM design pattern is applied correctly, where the activity observes changes in the ViewModel:

qrCodeBitmap: A LiveData object that notifies the user interface when the QR code has been generated and is ready to be displayed.
error: A LiveData object that informs the user interface of any errors that occur during generation.
This separation of concerns maintains a clear distinction between presentation logic and business logic.

### 6. User Experience and Error Handling
The implementation prioritizes user experience:

Toast Notifications: These are used to inform users about the status of operations, such as if the user ID cannot be retrieved.
Scenario Handling: It manages various scenarios, such as lack of Internet connectivity and QR code generation failures, ensuring that users understand what is happening.
### 7. Conclusion and Final Considerations
The QR code storage implementation in this Android application is a solid example of applying software design principles such as MVVM, separation of concerns, and efficient data and connectivity management.

Some final considerations include:

Scalability: While this solution is adequate for storing a single user ID, if more data needs to be stored in the future, it may be beneficial to consider a local database like Room.
Security: While SharedPreferences is convenient, it is essential to implement additional measures to secure sensitive data, such as user IDs, against unauthorized access.
In summary, this implementation effectively utilizes SharedPreferences and the MVVM pattern to create a smooth and reliable user experience, ensuring that users can access their QR codes efficiently, even when offline.

![image](https://github.com/user-attachments/assets/5d9952c8-6832-4a04-b2dd-43ae9d72ba80)
![image](https://github.com/user-attachments/assets/3cc5333f-3d65-4514-8c75-351d8c49f6e4)
![image](https://github.com/user-attachments/assets/8fa39aad-0899-435a-bc2f-7fbeb7b17d90)
![image](https://github.com/user-attachments/assets/3348b317-ff8d-4944-8746-bced7a3f9888)
![image](https://github.com/user-attachments/assets/1463d470-c474-4c4b-b414-e8a4b21274ff)
![image](https://github.com/user-attachments/assets/88b4420b-ec1d-4b7b-9cf1-1f1e980e996f)



### Flutter

The QR code storage implementation in our Flutter app uses SharedPreferences as its core storage solution. SharedPreferences is a lightweight, key-value storage system that's perfect for small pieces of data that need to persist across app sessions. In our case, we're storing just the user ID that's needed to generate the QR code, making SharedPreferences an ideal choice over more complex storage solutions. Our QR code system employs a "Network only, then Cache" storage strategy. This means that the first time a user needs their QR code, the app requires an internet connection to validate and generate it, storing the user ID in SharedPreferences only after successful network validation.

Our implementation follows a singleton pattern through the QRStorageService class. This means there's only ever one instance of the storage service running in the app, preventing any potential conflicts when accessing the stored data. The service provides three main operations: storing a user ID, retrieving it, and clearing it when needed (like during a refresh operation).
It is implemented in the QrPageViewModel, which acts as a link between the storage service and the UI. When a user first opens the QR screen, the view model checks if we already have a stored user ID. If it is, then it can generate the QR code immediately, even if the user is offline. If we don't have a stored ID, we first check for an internet connection. This network check is crucial - we want to ensure the first QR generation happens with valid network connectivity to maintain security.
One key implementation is its offline-first approach. Once the user ID is generated and stored, the app can display the QR code anytime, regardless of network connectivity. This is particularly useful in places with spotty internet connection, like some areas of the university campus. Users can still access their QR codes purchase purposes, even if they're temporarily offline.
Error handling is another key aspect of our implementation. The system gracefully handles various scenarios: no internet during first generation, storage failures, and refresh attempts while offline. Users receive clear, meaningful messages about what's happening and why certain actions might not be available.
The whole system is also memory-efficient. SharedPreferences keeps the data in memory for quick access while also persisting it to disk, and we're only storing a simple string (the user ID). This minimal storage footprint means our QR functionality adds negligible overhead to the app's overall resource usage.
This storage solution has proven particularly effective for our use case because:

- It provides instant access to the QR code after initial generation
- It works reliably offline once the initial setup is complete
- It persists app restarts and even phone reboots
- It's secure enough for our purposes while being simple to implement and maintain
- It integrates smoothly with our app's state management through the ViewModel pattern

The implementation might seem simple at first glance, but it elegantly solves several complex problems: offline access, data persistence, and state management, all while maintaining a smooth user experience.

<img width="552" alt="image" src="https://github.com/user-attachments/assets/3c8ce3e5-4d9b-4c18-9f28-1accae2cf6df">
<img width="549" alt="image" src="https://github.com/user-attachments/assets/76f4ec49-c331-43e8-86f3-d6d54cd72a95">
<img width="639" alt="image" src="https://github.com/user-attachments/assets/293ff8d5-e028-4d1c-a5b2-377c48da364f">
<img width="649" alt="image" src="https://github.com/user-attachments/assets/a861003a-8a63-4041-85fd-5a0a6e01ee22">
<img width="647" alt="image" src="https://github.com/user-attachments/assets/93c49cad-8869-4cfa-96c9-c179a1306cee">



## Multi-Threading/Concurrency Strategy

### Kotlin

The Kotlin app relies on a single concurrency strategy: coroutines. Coroutines allow code to run concurrently without blocking the main thread, making it possible to handle tasks in the background seamlessly. Coroutines aren’t bound to any specific thread, giving developers the flexibility to run them on different threads as needed to optimize performance. In Android/Kotlin, coroutines can be assigned to one of three main dispatchers: the Main thread, which manages the UI and user interactions; the IO thread, optimized for tasks like network requests and disk data operations; and the Default thread, designed for CPU-intensive, long-running operations.

In this app, only Dispatchers.Default is used, as coroutines handle compute-heavy tasks that require considerable processing power. This approach helps ensure that long-running tasks are handled efficiently without overloading the main thread. The viewModelScope object is also used here, binding all coroutines to the lifecycle of the view model, so they are automatically canceled when the view model is cleared. This keeps the app’s resource use efficient while allowing concurrent task execution for better performance.

![image](https://github.com/user-attachments/assets/b43dda47-7b7a-4e1c-bf54-e4791f462fef)


### Flutter



### Concurrency Strategy Using `Future` 

Handling asynchronous operations is crucial in mobile app development, especially in apps that rely on network connections for key functions like authentication and data synchronization with cloud databases (such as Firebase in this case). Flutter provides the `Future` type, which enables tasks to be executed asynchronously without blocking the user interface (UI), thereby enhancing the overall user experience.

#### What is a `Future`, and Why is a good concurrency strategy ?

A `Future` in Dart is a promise that a value or error will be obtained at some point in the future. `Future` is fundamental in Flutter because it allows tasks to be executed in parallel without interrupting the UI’s execution. Instead of pausing the app to wait for a slow operation (such as fetching data from the network), Flutter continues running other tasks while the asynchronous operation completes in the background.

By implementing `Future` in an app, the user experience is kept smooth, particularly during long or uncertain tasks (for example, waiting for a Firebase response).

#### Key Reasons for Using `Future` in the Concurrency Strategy of this Application

1. **Smooth Interaction with the UI**:
   - One of the biggest advantages of `Future` is that it allows resource-intensive tasks to run in the background while the UI remains interactive. In other words, login, authentication, and Firestore synchronization can all take place without causing the UI to freeze.

2. **Efficient Handling of Network-Dependent Operations**:
   - Authentication and data queries in Firebase are network-dependent and may have unpredictable response times. Using `Future`, these tasks run in parallel with the user’s interaction and only complete when a result is available, whether successful or not.

3. **Scalability and Maintenance**:
   - By implementing `Future`, more asynchronous tasks can be added in the future without the need to restructure the app. Additionally, Flutter enables error handling within `Future`, which is essential for the stability and error management capability of the app in a real-world environment.

4. **Performance Optimization**:
   - The app can manage multiple network requests and Firebase queries concurrently. This reduces the perceived wait time for the user and improves overall efficiency, as processing cycles aren’t wasted waiting for a single response before executing other tasks.


![WhatsApp Image 2024-11-04 at 11 49 03 PM](https://github.com/user-attachments/assets/fd562e6a-66f6-4b08-87f0-ac3dc85a25bd)

### Example in code of `_selectTime` and `_saveSchedule` Methods with `Future` for Concurrency on registerownerStoreHorario_screen.dart

In Flutter, `Future` is an essential tool for handling asynchronous tasks, enabling concurrent operations without blocking the main UI thread. The following methods, `_selectTime` and `_saveSchedule`, both use `Future` to ensure that time-intensive tasks can run in the background while maintaining a smooth, responsive user interface.

#### 1. `_selectTime` Method

```dart
Future<void> _selectTime(BuildContext context, String day, bool isOpening) async {
    final TimeOfDay? picked = await showTimePicker(
      context: context,
      initialTime: isOpening ? _openingTimes[day]! : _closingTimes[day]!,
    );

    if (picked != null) {
      setState(() {
        if (isOpening) {
          _openingTimes[day] = picked;
        } else {
          _closingTimes[day] = picked;
        }
      });
    }
}
```

- **Purpose**: The `_selectTime` method allows the user to pick opening and closing hours for each day.
- **Role of `Future`**: This method uses a `Future` to handle the time selection dialog (`showTimePicker`) asynchronously. When the user interacts with the time picker, `await` pauses the function’s execution, waiting for the user’s input. Meanwhile, other parts of the UI remain responsive. The `Future<void>` return type is used because the function performs a task without returning a value, focusing solely on updating the app’s state.
- **Concurrency Benefit**: By using a `Future`, the time selection occurs concurrently with other app processes, preventing UI blocking. This ensures that the app remains responsive, even as the user interacts with time selection.

#### 2. `_saveSchedule` Method

```dart
Future<void> _saveSchedule() async {
    Map<String, List<int>> schedule = {};

    _openingTimes.forEach((day, openingTime) {
      final closingTime = _closingTimes[day];
      schedule[day.toLowerCase()] = [
        openingTime!.hour,
        closingTime!.hour,
      ];
    });
    showLoadingDialog(context);
    // The rest of the method for saving data follows...
}
```

- **Purpose**: The `_saveSchedule` method compiles the selected opening and closing hours and saves them to Firebase.
- **Role of `Future`**: Here, `Future` is used to handle potentially time-consuming actions, such as fetching or saving data to Firebase. By declaring this method as `async`, we can use `await` for network-dependent actions, like saving data, without freezing the UI. 
- **Concurrency Benefit**: The use of `Future` allows `_saveSchedule` to handle database interactions in the background. This enables the app to show a loading dialog while waiting for Firebase responses. When data saving is complete, the dialog closes, and the user receives feedback. Concurrency here ensures that the app is not blocked during database operations, providing a smoother experience.


## Caching Strategy

### kotlin

To enhance the experience for business owners using our app, we’ve implemented a comprehensive caching strategy across all current views. This feature focuses on ensuring offline accessibility, allowing users to view key data and navigate within the app even when they lose internet connection.

Here’s how the caching strategy works:

Data Caching Across Views: Each time a business owner accesses a view (such as the Advertisements section), the app saves essential information locally on the device. This includes details such as advertisement images and content. With this setup, if a user loses connection, the app can still display previously accessed data, allowing for a continuous browsing experience without needing to reconnect.

Displaying Cached Information Offline: In cases where connectivity is lost, the app will load the cached data for any view that the user previously accessed. This allows business owners to review important information, like their current advertisements, even in offline mode. Cached data provides a reliable fallback, keeping the experience as consistent as possible.

Access Restriction for Online-Dependent Features: For functionalities that require internet (like the QR scanner), the app performs a quick connectivity check before proceeding. If there’s no connection, the app prevents access to these features and displays a “No Connection” message. This informs the user that they’ll need to reconnect to use these online-dependent functionalities, ensuring clarity and avoiding frustration from attempting actions that won’t succeed offline.

This strategy ensures business owners have access to essential cached data while guiding them with prompts when they attempt online-only features in offline scenarios. Future updates will introduce additional optimizations to make the app faster and more efficient.t they’ll need to reconnect to use these online-dependent functionalities, ensuring clarity and avoiding frustration from attempting actions that won’t succeed offline.

This strategy offers a stable and predictable experience by giving business owners access to cached data while restricting network-dependent functions in offline scenarios.

### Flutter
To enhance the experience for business owners using our app, we’ve implemented a comprehensive caching strategy across all current views. This feature focuses on ensuring offline accessibility, allowing users to view key data and navigate within the app even when they lose internet connection.

Here’s how the caching strategy works:

Data Caching Across Views: Each time a business owner accesses a view (such as the Advertisements section), the app saves essential information locally on the device. This includes details such as advertisement images and content. With this setup, if a user loses connection, the app can still display previously accessed data, allowing for a continuous browsing experience without needing to reconnect.

Displaying Cached Information Offline: In cases where connectivity is lost, the app will load the cached data for any view that the user previously accessed. This allows business owners to review important information, like their current advertisements, even in offline mode. Cached data provides a reliable fallback, keeping the experience as consistent as possible.

Access Restriction for Online-Dependent Features: For functionalities that require internet (like the QR scanner), the app performs a quick connectivity check before proceeding. If there’s no connection, the app prevents access to these features and displays a “No Connection” message. This informs the user that they’ll need to reconnect to use these online-dependent functionalities, ensuring clarity and avoiding frustration from attempting actions that won’t succeed offline.

This strategy ensures business owners have access to essential cached data while guiding them with prompts when they attempt online-only features in offline scenarios. Future updates will introduce additional optimizations to make the app faster and more efficient.t they’ll need to reconnect to use these online-dependent functionalities, ensuring clarity and avoiding frustration from attempting actions that won’t succeed offline.

This strategy offers a stable and predictable experience by giving business owners access to cached data while restricting network-dependent functions in offline scenarios.
#### Community Caching
Our application implements a robust caching strategy through the CacheService class, focusing on maintaining data availability during offline scenarios and optimizing the user experience. The implementation primarily handles two main data types: Stores and Advertisements.

The CacheService class (cache_service.dart) serves as the central component for all caching operations, implementing:
- Singleton pattern to ensure a single cache instance across the application
- SharedPreferences for persistent local storage
- Standardized cache keys and duration settings
- Error handling and logging mechanisms

**Storage implementation**

<img width="515" alt="image" src="https://github.com/user-attachments/assets/c36a22c1-1085-45ec-8937-5c1d1d1bda74">

**Offline Data Persistence**

The application maintains offline accessibility through:

- Automatic caching of stores and advertisements data.
- Regular cache updates every hour.
- Preservation of data structure integrity during storage and retrieval.

**Connectivity Management**
The system includes comprehensive connectivity handling:

- Real-time connectivity monitoring via ConnectivityService
- Automatic fallback to cached data during offline scenarios
- Smart data refresh when connectivity is restored

**Viewmodel integration**
The MainPageViewModel integrates caching through:

- Automatic cache updates during data fetches.
- Seamless switching between live and cached data.
- Periodic background cache refreshes.


**Offline Experience**

1. Data Availability

The application ensures continuous data access by:

- Maintaining a local copy of critical data.
- Implementing automatic cache updates.
- Providing fallback mechanisms for offline scenarios.

2. Feature Restrictions

During offline mode:

- Network-dependent features are gracefully disabled.
- Users receive clear feedback about connectivity status.

**Performance Optimizations**

1. Cache Management

- Regular cleanup of outdated cache entries.
- Efficient data serialization and deserialization.
- Minimal memory footprint through selective caching.

2. Data Synchronization

- Background synchronization when connectivity is restored.
- Intelligent update scheduling to minimize network usage.
- Conflict resolution for data consistency.

## Ethics Video

The video was uploaded in the next link: [Ethics Video Link](https://youtu.be/RnY-BbiTF-c?si=YADFFGrqxNWfb9z0)