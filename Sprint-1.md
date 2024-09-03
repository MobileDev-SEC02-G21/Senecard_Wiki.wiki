aqui vamos a hacer cosas magicas 📦 📟 
# Functional scenarios
|**Role**                    |**Scenario**                               |
|----------------------------|-------------------------------------------|
| Business Owner | As a business owner I want to create and publish promotions or dicounts on Senecard so that I can reach more people and attract more customers from the Uniandina community.|
| Business Owner | As a business owner I want to give a customer a loyalty stamp using a QR code so that the process is quick, easy and without errors. |
| Business Owner | As a business owner I want to view a summary of loyalty stamps issued and the loyalty card discount redeemed so that I can easily monitor customer engagement. |
| Student | As a student I want to search for store nearby the campus and see their current promotions so I can use dicounts that interest me. |
| Professor | As a professor I want to easily access and manage my digital loyalty cards so I can know when I am elegible for discounts. |
| Uniandina Community Member | As a Uniandina community member I want to receive notifications when my favourite stores publish discounts.|

# Quality Scenarios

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
