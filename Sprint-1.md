## Problem Selected

The main problem that our solution seeks to solve is the low visibility of the stores for anyone at the Universidad de Los Andes who does not know them previously. 

In the case of business owners this is a problem due to lack of visibility, lack of sales and lack of regular customers (loyalty) if their businesses are not already well known.

In the case of the Universidad de los Andes community is a problem due to not knowing all the purchase options that may have more affordable options if the people suffer from economic need. In addition, it is quite difficult to know all the commercial variety (gastronomy, stationery, electronics, etc) around the university. Finally, it is diffcult to locate businesses only by word of mouth, without a guide or reference.


## Proposed Solution

The solution we propose is called Senecard, it is a mobile application whose main Personas are business owners, students and professors (uniandina community in general).

The application seeks to provide a virtual space in which stores can publish their advertising and/or special discounts and that these publications can be easily seen by members of the University community, so that they can learn about the commercial offerings nearby and take advantage of discounts published in this space. For each store will be given the option to manage a virtual loyalty card in which “stamps” are accumulated for each purchase, each person belonging to the uniandina community can access a special discount defined by each store to reach a certain amount of stamps on their virtual loyalty card. In order to acquire these stamps when making a purchase, the seller must scan a QR code or that each member of the community has on their virtual Senecard or give the customer an only one use code to redeem the loyalty stamp. Additionally, the application will support the location of the stores by adding their address in each publication they make and putting the stores in the stores-list than can be consulted by the community to know what stores are associated with the app and its benefits.

## Context Canvas
![Context Canvas drawio (1)](https://github.com/user-attachments/assets/cffd6526-d7e1-4a8d-8d54-7bba30846c59)

## Functional scenarios
|**Role**                    |**Scenario**                               |
|----------------------------|-------------------------------------------|
| Business Owner | As a business owner I want to create and publish promotions or dicounts on Senecard so that I can reach more people and attract more customers from the Uniandina community.|
| Business Owner | As a business owner I want to give a customer a loyalty stamp using a QR code so that the process is quick, easy and without errors. |
| Business Owner | As a business owner I want to view a summary of loyalty stamps issued and the loyalty card discount redeemed so that I can easily monitor customer engagement. |
| Student | As a student I want to search for store nearby the campus and see their current promotions so I can use dicounts that interest me. |
| Professor | As a professor I want to easily access and manage my digital loyalty cards so I can know when I am elegible for discounts. |
| Uniandina Community Member | As a Uniandina community member I want to receive notifications when my favourite stores publish discounts.|

## Quality Scenarios

| **Scenario Name**             | Low Memory Scenario                   |
|-------------------------------|---------------------------------------|
|**Quality Attributes Involved**| Performance, Resilience |
|**App Status And Context**     | The app is running on a user's phone with multiple other apps open, and the device is low on memory.|
|**Changes in the context**     | The user attempts to open the loyalty card feature to see their stamps. |
|**System Reaction**            | The app should handle low memmory by freeing up non-essential resources so it can maintain resposiveness without crashing or significantly slowing down. |

| **Scenario Name**             | Low Luminosity Scenario               |
|-------------------------------|---------------------------------------|
|**Quality Attributes Involved**| Accesibility, Ussability |
|**App Status And Context**     |The app is being used outdoors in bright sunlight, making it difficulto for users to read the screen.|
|**Changes in the context**     | The user tries to scan a QR code to redeem a loyalty stamp. |
|**System Reaction**            | The app should detect the low visibility context and adjust the contrast or brightness of the UI elements to ensure QR codes remain readable. |

| **Scenario Name**             | High data load scenario.              |
|-------------------------------|---------------------------------------|
|**Quality Attributes Involved**| Scalability, Performance |
|**App Status And Context**     | The app is synchronizing a large amount of data, such as loyalty card updates and promotional offers, during peak usage hours.|
|**Changes in the context**     | A large amount of users upload their loyalty card activity at the same time, resulting on a heavy load on the server. |
|**System Reaction**            | The app should implement efficent data batching and queuing mechanisms to manage high loads of data, and ensure that data synchronization is smooth without causing the server to overload or to have delays. |

| **Scenario Name**             | Eventual Connectivity scenario          |
|-------------------------------|-----------------------------------------|
|**Quality Attributes Involved**| Availability, Usablity, Resilience. |
|**App Status And Context**     | Users are in locations with intermitent internet connectivity.|
|**Changes in the context**     | The user attempts to view available discounts while the connections is unstable. |
|**System Reaction**            | The app should cache recent data and allow the user to perform basic functions offline. Once connected again, the app should automatically sync data with the server.|

| **Scenario Name**             |Security Scenario of User Authentication |
|-------------------------------|-----------------------------------------|
|**Quality Attributes Involved**| Security, Usability. |
|**App Status And Context**     | A user is logging into the app from a public Wi-Fi network.|
|**Changes in the context**     | The user enters their credentials to access their account. |
|**System Reaction**            | The app should ensure secure communication over public networks by using HTTPS and additional encryption for sensitive data.  |

| **Scenario Name**             |App startup delay                       |
|-------------------------------|----------------------------------------|
|**Quality Attributes Involved**| Performance, usability |
|**App Status And Context**     | A user is launching the app for the first time after a significant update.|
|**Changes in the context**     | The user experencies a dealy during the app's startup process. |
|**System Reaction**            | The app should display a progress indicator during startup  and provide informative messages about the loading process. It should also launch as quickly as possible by optimizing initialization to reduce wait times for the user.  |

## Updated VD Map
![VD map (1)](https://github.com/user-attachments/assets/4d43e523-29f3-4bf0-9e7a-60e5081e425d)
## Business Questions

| BQ Number | Type | Question | Explanation |
|:---------:|:----:|----------|-------------|
| BQ1 | 1 | Which features or functions of the application exceed the expected average time? |  This question aims to identify which features or functions of the application are taking longer than the expected average time to execute. Understanding which functions exceed the average expected time can help identify problem areas in the application that may be negatively impacting user experience. This allows developers to focus on optimizing those functions to improve efficiency and user satisfaction.|
| BQ2 | 1 | How many users download the application per month? | Monthly download numbers are a direct indicator of the application's popularity and market penetration. A steady or growing number of downloads suggests that the app is attracting new users, which is crucial for business growth.|
| BQ3 | 2 | What is the average QR code access time? | It's important that users have access to the QR festure of the application quickly enough or else they will become annoyed by it. |
| BQ4 | 2 | which are the most used tabs in the application? | This measurement is useful in order to know which tabs are to be made more accesible for the user i.e putting them closer to the user's area of reachability or putting them in certain order. |
| BQ5 | 2 | What are the most common user journeys when searching for nearby stores? | This measurement would describe the most common user journeys inside the app and match them with personas so that we can make the best changes in the interface thus making all personas able to find their most used paths easily|
| BQ6 | 2 |What are the most popular loyalty programs among users? | This will track what users tend to consider a good loyalty program, allowing us to first show them offers that match the characteristics of already successful ones and thus make it easier to find good deals|
| BQ7 | 3 | What do business owners prefer to give the loyalty stamp: with QR, or a temporary code? | The metrics returned by this question allow us to recognize which of the features of the application for the delivery of loyalty stamps are being used the most and in case we recognize that some of them are not being used, we can eliminate them or improve them. |
| BQ8 | 3 | What is the average number of app entries triggered by notifications of new discounts and promotions? | By analyzing how often users open the app after receiving a notification about new discounts or promotions, we can understand how well these notifications capture users' attention and prompt them to interact with the app. A high average could indicate that notifications are well-targeted and relevant, motivating users to explore deals and engage with the app regularly. Conversely, a low average might suggest the need for more personalized or compelling notifications to enhance their impact and increase user retention. |
| BQ9 | 3 | Which core functionalities are not being used? | The metrics provided by this question allow us to recognize which features of the application are not used and eliminate or improve them to make them more attractive to users. |
| BQ10 | 3 | Which approach is better for guiding users to the store: redirecting them to Google Maps, or developing an interactive map within the app or website? | This question is important because it allows us to compare which functionalities are easiest for users to understand and use |
| BQ11 | 4 | What are the most and the least consulted stores in the app? | The information provided by this question is valuable for the businesses that are associated with the application; since the most frequented ones can be kept informed so that they can make decisions that make the most of the situation; and the less consulted stores can be more active within the application and make decisions that make the uniandina community more interested in their businesses. These two options deal with a monetary exchange for information. |
| BQ12 | 4 | What is the average number of people who shop in the stores on each day of the week? |This information is important because, in businesses like restaurants, reducing waste is essential to maximizing profits. By providing this insight, we can encourage them to maintain their presence on our app.|
| BQ13 | 5 | What is  the average app usage time? | The reason behind doing this question is to determine if the app is working correctly and if the user is satisfied with it.  This is a Type 5 question because it includes components of both Type 1 and Type 2 questions| |
| BQ14 | 5 | What are the users' buying patterns? |The purpose of this business question is to determine if there is a trending type of product that can be showcased in multiple stores. The goal is to provide valuable information so these businesses can offer products that are currently in demand, thereby enhancing the app's importance for them| |

## Business Model Canvas

## Contributions

* Jefferson Hernandez's contributions.
   * hola
   * hola2

## Video of Reflection

Link to Youtube Video: