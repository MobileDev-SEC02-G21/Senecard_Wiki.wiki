## List of all the implemented Features

* Implements Firebase authentication with email/password providers for secure access.

* Implements two different roles, uniandes member and business owner.

* Displays stores/advertisements information for the uniandes member and display in color or grayscale based on whether the store is open or closed at the current time.

* Display the loyalty cards information for the uniandes member depending of their purchases with the app (only kotlin).

* Implements a QR code generator to improve user interaction and facilitate access to uniandes member information.

* Uses the phone's camera of business owner as a sensor for the QR scanner functionality.

* Business owner Displays advertisements information of their store and edit functionality

* Uses Firebase Cloud Messaging (FCM) to send real-time push notifications to keep uniandes member informed about new advertisements of their relevant stores (only kotlin).



# Value Proposition Justification
Senecard offers a comprehensive platform that bridges the gap between local businesses and the Universidad de Los Andes community, addressing visibility challenges for merchants and access issues for students and faculty. Through its implemented features—such as virtual loyalty cards, QR-based discount validation, and an accessible store catalog—the app enhances the shopping experience for users while promoting customer retention for merchants.

The app's freemium revenue model, which includes subscription-based premium features and transaction-based fees, ensures scalability and profitability by monetizing both user engagement and commercial activity. Implemented business questions, like tracking user engagement and discount redemption rates, provide actionable insights for merchants to refine their promotional strategies. Collected data further supports personalized marketing and enhances the user experience by tailoring recommendations and offers.

Ultimately, Senecard delivers value by fostering a more interconnected commercial ecosystem, offering students and faculty affordable and convenient shopping options while enabling local businesses to expand their customer base and grow sustainably.

# Micro-Optimizations

## Kotlin

### QR Scanner Business Owner (Juan Serrano)

One of the most critical features of our app is the QR scanner. However, it has historically required the most refactoring to ensure it remains efficient and doesn't cause the app to crash due to performance issues. Despite the extensive revisions made, the QR scanner still presents some challenges in this latest version.
![image](https://github.com/user-attachments/assets/cdc5b352-d785-4fbf-a064-3a445c7edff6)




As shown in the image, there is a noticeable CPU spike when the QR scanner functionality is in use. This spike occurs during the sequence of opening the scanner, processing the input, and transitioning to the success view. Once the success view is reached, the app proceeds to update the database. While database updates used to cause efficiency problems, these were resolved during Sprint 3, and the performance in this area is now much more stable.

With the main performance bottleneck identified, we can now explore potential micro-optimizations to enhance the QR scanner's performance:

---

#### 1. Dialog Lazy Initialization
- **Problem**:  
  Dialogs (loadingDialog, informationDialog, and errorDialog) are eagerly created during onCreate(), consuming memory even if they are never used.
  
- **Solution**:  
  Use lazy initialization to create dialogs only when they are accessed for the first time. This reduces memory usage and avoids unnecessary initialization.

---

#### 2. Cache Camera Initialization
- **Problem**:  
  The initializeCamera() method may be called multiple times if permissions are repeatedly requested or the lifecycle methods are triggered, leading to redundant operations.

- **Solution**:  
  Introduce a flag (isCameraInitialized) to track if the camera is already initialized, ensuring the method executes only once.

---

#### 3. Optimize Repeating Tasks with Lifecycle Awareness
- **Problem**:  
  The startRepeatingConnectionCheck() loop continues running even when the activity is paused, leading to unnecessary resource consumption.

- **Solution**:  
  Use lifecycle.repeatOnLifecycle(Lifecycle.State.STARTED) to ensure the loop runs only when the activity is in the foreground, pausing automatically when the activity is inactive.

---

#### 4. Minimize UI Updates in Dialog Management
- **Problem**:  
  Dismissing dialogs in onPause() without checking their visibility can result in redundant operations or potential errors.

- **Solution**:  
  Add checks to confirm whether dialogs are showing before attempting to dismiss them, reducing unnecessary UI operations and ensuring stability.

---
final state of performance
![image](https://github.com/user-attachments/assets/bcd7fa99-3a71-46cd-85ff-cda30d1d0020)
As shown in the picture, the performance has improved significantly, particularly because we no longer see the spike to 100% CPU usage that was a major concern in the original version. This improvement confirms that the QR scanner is no longer the most resource-intensive component of the business owner views. 

# New Features

## Business Owner
We as a group decided to implement the functionality and views required for Edit Business Owner profile and will be using local storage for the eventual connectivity strategy

---

# Business Questions

## Juan Serrano
BQ15 (Type 4):
Question: What is the optimal size of loyalty cards (e.g., 5 stamps, 10 stamps) for maximizing user engagement across different store categories?
Explanation: This question analyzes which loyalty card configurations encourage the highest participation and redemption rates based on the category of the store. Understanding these trends allows businesses to tailor their loyalty programs to align with user preferences and behaviors, increasing the effectiveness of the loyalty system and driving repeat visits to their stores.
