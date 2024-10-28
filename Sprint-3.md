# Wiki Sprint 3
## a. List all the features that you will delivering this sprint(including those that you already had in Sprint 2).

| Functionality                                           |
|---------------------------------------------------------|
| a.1 Functionality that uses at least one sensor in the phone |
| b.1 Functionality that answers type 2 questions              |
| c.1 Functionality that is context-aware                      |
| d.1 Functionality considered a smart feature                 |
| e.1 Functionality that allows user authentication            |
| f.1 Functionality that uses external services                |


## b. Specify whatare your BQs for this sprint.

## c. Specify what is your eventual connectivity strategy(ies).
### Eventual Connectivity Scenario 1 and Strategy.
The first scenario we will handle is the Network falling back to cache, this is described as always trying to get the most recent information from backend but in case this is not posible the app defaults to an older version of the information until connectivy resumes.

The strategy we decided to use to fulfill this scenario is the Pull (on user demand). This is becasue we want to make as few calls to back end as possible during launch in order for users to not get frustrated.

### Eventual Connectivity Scenario 2 and Strategy?????
## d. Specify what is your local storage strategy(ies).

## e. Specify what is your multi-threading strategy(ies).

## f. Specify what is your caching strategy(ies)
As mentioned before in the section a, we created a new functionality apart from the ones we already had in sprint 2 for this requirement. This new functionality is the advertaismentes view for business Owners. The benefits of implementing cache in this functionality comes mainly from loading the business owner profile image and the advertaismentes iamges into the cache so that if they are needed again during a session the app is capable of retrieving it without going to the backend and thus making it faster