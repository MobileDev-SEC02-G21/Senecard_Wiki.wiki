# Microptimizations
## Kotlin
Juan Serrano:

One of the most critical features of our app is the QR scanner. However, it has historically required the most refactoring to ensure it remains efficient and doesn't cause the app to crash due to performance issues. Despite the extensive revisions made, the QR scanner still presents some challenges in this latest version.
![image](https://github.com/user-attachments/assets/bcd7fa99-3a71-46cd-85ff-cda30d1d0020)
As shown in the image, there is a noticeable CPU spike when the QR scanner functionality is in use. This spike occurs during the sequence of opening the scanner, processing the input, and transitioning to the success view. Once the success view is reached, the app proceeds to update the database. While database updates used to cause efficiency problems, these were resolved during Sprint 3, and the performance in this area is now much more stable.

With the main performance bottleneck identified, we can now explore potential micro-optimizations to enhance the QR scanner's performance.

# New Features
## Kotlin

# Business Questions
## Kotlin