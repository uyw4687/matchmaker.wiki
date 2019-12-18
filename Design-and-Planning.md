# Matchmaker Design and Planning Document

## Document Revision History
_Rev. 1.0 2019-10-19 - initial version_sprint2 <br>
_Rev. 2.0 2019-12-17 - Final version

## System Architecture
![architecture](https://user-images.githubusercontent.com/14370645/71005246-ae010e00-2126-11ea-8851-cd3214ac3a2a.png)![TechStack](https://user-images.githubusercontent.com/15064156/71002400-8f007d00-2122-11ea-941c-21218361937a.png)


### Model - Django
This is Django model diagram. The following diagram was drawn using the **MySQL Workbench**.
![ER-Diagram](https://user-images.githubusercontent.com/15064156/71003482-66798280-2124-11ea-9fda-250e88da9aae.png)


### View - React
Brief view relationship is as following
![ui](https://user-images.githubusercontent.com/15064156/71002408-9031aa00-2122-11ea-83c4-109b6ee28dbb.png)

0. Header
​
   - Subcomponent to all pages
   - Show `Logo` link
   - When `Logo` link is clicked, go to home page
   - Show the `Sign In` button when the user is not logged in
   - Show `Sign Out`, `Profile` buttons when the user is logged in
   - When the `Sign In` or `Profile` button is clicked, go to each page of them
   - When the `Sign Out` button is clicked, make the user signed outbutton
​
1. SignIn page (/signin)
​
   - Get `email`, `password` as input
   -  If `email` and `password` are valid,make the user signed in and go to `Home` page
   - When `Sign Up` button is clicked, go to `SignUp` page
​
2. SignUp page (/signup)
​
   - Get `email`, `password`, `password confirmation`, `username`, `first name`, `last name`, `phone number`, `gender`, `birthdate` as input
   - When `Sign Up` button is clicked, go to `Home` page
​
3. Home page (/home)
​
   - Show `New Match` and `Hot Match` links
   - Show `Recommended Match` links and `Create Match` button if the user is logged in
   - When `Match` links are clicked, go to `MatchDetail` page
   - When the `Create Match` button is clicked, go to `MatchCreate` page
​
4. MatchCreate page (/match/create)
​
   - Get `title`, `category`, `location`, `time`, `restrict`, `interval`, `additionalInfo` as input
   - When `Create` button is clicked, go to `MatchDetail` page
​
5. MatchDetail page (/match/:id)
​
   - Show `title`, `category`, `location`, `time`, `restrict`, `interval`, `additionalInfo`, and `username` of host user
   - Show the `Join` button if the user is logged in but not an attendee of the Match.
   - When the `Join` button is clicked, the user becomes an attendee and now he can see `Enter Chatroom` button
   - Show `Enter Chat Room` button if the user is an attendee of the Match
   - When `Enter Chat Room` button is clicked, go to `ChatRoom` page
   - Show the `Edit` button if the user is the host of the Match
   - When `Edit` button is clicked, go to `MatchEdit` page
​
6. MatchEdit page (/match/:id/edit)
​
   - Show original `title`, `category`, `location`, `time`, `restrict`, `interval`, `additionalInfo` value of the Match
​
   - Get `title`, `category`, `location`, `time`, `restrict`, `interval`, `additionalInfo` as input
   - When `Confirm` button is clicked, apply all changes and go to `MatchDetail` page
   - When `Revert` button is clicked, discard all changes and go to `MatchDetail` page
   - When `Delete` button is clicked, delete current match
​
7. MatchSearch page (/match/search)
​
   - Show all `Match` links and `search` button
   - Get `category`, `location`, `time`, `keyword` as input
   - When the `search` button is clicked, show only `Match` links which are in the search result
   - When `Match` links are clicked, go to `MatchDetail` page
​
8. Profile page (/profile/:id)
​
   - Show `username`, `profilePicture`, `email`, `phoneNumber`, `categoryId`
   - Show `Match` links and their `time`, `location` in calendar form
   - Show `Edit` button if the profile is the user's
   - When `Edit` button is clicked, go to `ProfileEdit` page
​
9. ProfileEdit page (/profile/:id/edit)
​
   - Show original `emailPublic`, `schedulePublic`, `interestPublic`, `phonePublic`, `categoryId` value of the user
   - Get new `emailPublic`, `schedulePublic`, `interestPublic`, `phonePublic`, `categoryId` as input
   - Show `Change Password` button
   - When `Change Password` button is clicked, the user can input new password in `Change Password` pop-up
   - When `Save` button is clicked, go to `Profile` page
​
10. ChatRoom page (/match/:id/chatroom)
​
    - Show `Chat`

### Controller - Redux
We actually use the flux pattern with Redux. But in abstraction, the dispatcher and middleware can be treated as a controller of MVC pattern. This is the flow with API between view and model

![Controller](https://user-images.githubusercontent.com/14370645/71006768-3bddf880-2129-11ea-98c1-c137e6b5ccbe.png)


### Deployment


***

## Design Details
### Frontend Design![components](https://user-images.githubusercontent.com/41810398/70927654-bbf55700-2072-11ea-8fa9-2a707a042720.jpg)
### Frontend Components
#### Containers
1. Home
   - componentDidMount()
     - calls getNewMatches(),  getHotMatches(), getRecommendedMatches().
     - updates state of store by dispatching actions.
   - onClickCreate()
     - redirects to ''/match/create".
   - onClickMatch(number)
     - redirects to "/match/:id" .
2. Header
   - onClickSignOut()
     - dispatches SIGN_OUT action to UserReducer by calling signOut().
   - onClickSignIn()
     - redirects to "/signin".
   - onClickMyPage()
     - redirects to "/profile/:id".
   - onClickMatchMaker()
     - redirects to "/home".
3. SignIn
   - onClickSignIn()
     - dispatches SIGN_IN action to UserReducer by calling signIn().
     - redirects to "/home" with successful dispatching.
   - onClickSignUp()
     - redirects to "/signup"
   - validateForm()
     - validates email and password in state.
     - returns true if values of state is valid. else, returns false.
   - handleInputXXXChange()
     - XXX is mapped with state. (email and password)
     - updates state when called by components which are passed this method to, as prop.
4. SignUp
   - onClickSignUp()
     - dispatches SIGN_UP action to UserReducer by calling signUp().
     - redirects to "/home" with successful dispatching.
   - validateForm()
     - validates state.
     - returns true if values of state are valid. else, returns false.
   - handleInputXXXChange()
     - XXX is mapped with state. (email, password, ...)
     - updates state when called by components which are passed this method to, as prop.
5. MathchDetail
   - onClickEdit()
     - redirects to "/match/:id/edit".
   - onClickCancel()
     - redirects to previous page.
   - onClickJoin()
     - dispatches JOIN_MATCH action to MatchReducer by calling joinMatch().
     - redirects to "/match/:id/chat" with successful dispatching.
   - onClickQuit()
     - dispatches QUIT_MATCH action to MatchReducer by calling quitMatch().
   - onClickUser()
     - redirects to "/profile/:id".
6. MatchCreate
   - componentDidMount()
     - dispatches GET_CURRENT_USER action to UserReducy by calling getCurrentUser().
     - updates state of store by dispatching actions.
   - onClickCreate()
     - dispatches CREATE_MATCH action to MatchReducer by calling CreateMatch().
     - redirects to "/match/:id" with successful dispatching.
   - validateForm()
     - validates state.
     - returns true if values of state are valid. else, returns false.
   - handleLocationSearch()
     - updates state when called by LocationPopUp which are passed this method to, as prop.
   - handleInputXXXChange()
     - XXX is mapped with state. (matchName, matchThumbnail, ...)
     - updates state when called by components which are passed this method to, as prop.
7. MatchEdit
   - methods with a duplicated name with MatchCreate have the same functionality if not mentioned.
   - componentDidMount()
     - dispatches GET_CURRENT_USER action to UserReducy by calling getCurrentUser().
     - updates state of store by dispatching actions.
     - redirects to previous page user is not host of match.
   - onClickConfirm()
     - dispatches CHANGE_MATCH_INFO action to MatchReducer by calling changeMatchInfo().
     - redirects to "/match/:id" with successful dispatching.
   - isHost()
     - return true if currentUser.idUser == matchInfo.hostUserId.


#### Components
1. forms
   - SignInForm, SignUpForm, MatchForm
     - XXX in handleXXXInputChange() and inputXXXHandler() are mapped with non-function props.
     - handleXXXInputChange() lifts inputs up to container by calling inputXXXHandler().
     - handleXXXInputChange() are called when inputs are changed
   - LocationPopUp
     - handleLocationChange() lifts data up to container by calling locationHandler().
     - handleLocationChange() is called when state of the map is changed.
     - map is interconnected with Google Maps API.
2. buttons
   - MatchDetailHostButton, MatchDetailGuestButton, MatchDetailAnonymousButton
     - onClickXXX() are props passed by container.
     - onClickXXX() are called when user click button with corresponding name
3. informations
   - MatchDetailInfo, MatchSimpleInfo
     - props are passed by container.
   - MatchThumbnail
     - onClickMatch() is optional prop.
     - handleClickThumbnail() calls onClickMatch() when user click thumbnail if onClickMatch() is passed.
4. Navbars
   - NavBarAnonymous, NavBarSignedIn
     - onClickXXX() are props passed by container.
     - onClickXXX() are called when user click button with corresponding name

#### Reducers
1. UserReducer

   | API               |       GET        |   POST   | PUT  | DELETE | PATCH |
   | :---------------- | :--------------: | :------: | :--: | :----: | :---: |
   | api/user/signin   |        X         | SIGN_IN  |  X   |   X    |   X   |
   | api/user/signout  |        X         | SIGN_OUT |  X   |   X    |   X   |
   | api/user/signup   |        X         |CREATE_USER|  X   |   X    |   X   |
   | api/user/:id      |     GET_USER     |    X     |  X   |   X    |EDIT_USER|
   | api/user/:id/interest |    X	 | EDIT_INTEREST |  X   |   X    |   X   |

2. MatchReducer

   | API                     |          GET          |      POST       |        PUT        |    DELETE    |    PATCH     |
   | :---------------------- | :-------------------: | :-------------: | :---------------: | :----------: | :----------: |
   | api/match               |           X           |  CREATE_MATCH   |         X         |      X       |      X       |
   | api/match/:id           |       GET_MATCH       |EDIT_MATCH|         X         | X |      X       |
   | api/match/:id/join      |           X           |   JOIN_MATCH    |         X         |  QUIT_MATCH  |      X       |
   | api/match/new           |    GET_NEW_MATCH    |        X        |         X         |      X       |      X       |
   | api/match/hot           |    GET_HOT_MATCH    |        X        |         X         |      X       |      X       |
   | api/match/recommend/:id | GET_RECOMMEND_MATCH |        X        |         X         |      X       |      X       |
   | api/match/search        |   SEARCH_MATCH   |        X        |         X         |      X       |      X       |
   | api/match/nlp           |           X           |  SEND_NLP_TEXT  |         X         |      X       |      X       |


### Frontend Relations
![component_relation](https://user-images.githubusercontent.com/41810398/70926838-25746600-2071-11ea-9d30-01783f4e9c8b.jpg)

- Lines mean dataflow.
- props correspond with the giver's data with the corresponding name.

### Frontend - View Change
![view change](https://user-images.githubusercontent.com/41810398/70924836-8dc14880-206d-11ea-94b7-fe306b752384.jpg)

### Frontend - Reducer
![react-redux](https://user-images.githubusercontent.com/41810398/70923791-cfe98a80-206b-11ea-82a5-7253acc7f897.jpg)

### Backend Design
Below are API endpoints for our application:

|API                 |GET    |POST   |PUT|DELETE|PATCH|
|:-------------------|:-----:|:-----:|:-----:|:-----:|:-----:|
|api/user/signin     |X|Provide an access key|X|X|X|
|api/user/signout    |X|Discard an access key|X|X|X|
|api/user/signup     |X|Add a new user|X|X|X|
|api/user/:id        |Get user detail(profile)|X|X|X|Edit profile|
|api/user/:id/interest |X|Edit interest|X|X|X|
|api/match           |X|Create new match|X|X|X|
|api/match/:id       |Match detail|X|Edit match|Delete match|X|
|api/match/:id/join  |X|Join match|X|Quit match|X|
|api/match/new       |New matches|X|X|X|X|
|api/match/hot       |Hot matches|X|X|X|X|
|api/match/recommend |Recommended matches|X|X|X|X|
|api/match/search    |Search Result|X|X|X|X|
|api/match/nlp       |X|Get NLP result|X|X|X|

***

## Implementation Plan
Our implementation plan is to follow the agile process and make a working demo at every sprint.  
We will implement basic features in sprint 2, 3. As we progress into further sprints, we will implement other complex features.  
Actually, we had to study backend before implementing it in sprint 2. So we will implement some simple features without backend in sprint 2. The backend of this features will be implemented in sprint 3.  
Every member of the team will be in charge of each feature below. One member will implement frontend, backend, and test for each feature.  
Dependency specifies features that must be implemented before the feature is implemented.

| **Feature**                    | **Page**                    | **Difficulties** | **Time(Days)** | **Sprints** | **Assignee** | **Challenge**                          | **Dependency**                      |
| ------------------------------ | --------------------------- | ---------------- | -------------- | ----------- | ------------ | -------------------------------------- | ----------------------------------- |
| Sign  up                       | Sign  up                    | 2                | 1              | 2,3         | 제해성       |                                        |                                     |
| Sign  in                       | Login                       | 2                | 1              | 2,3         | 김기웅       |                                        |                                     |
| Sign  out                      | -  (Header)                 | 1                | 0.5            | 2,3         | 김대은       |                                        |                                     |
| Create  a Match                | Create  Match               | 2                | 1              | 2,3         | 옥선교       |                                        |                                     |
| Edit  a Match                | Edit  Match               | 2                | 1              | 2,3         | 옥선교       |                                        |                                     |
| Join  a Match                  | Match  Detail               | 2                | 1              | 2,3         | 김대은       |                                        | Create  a Match                     |
| Search  for a Match            | Search  Match               | 2                | 2              | 3           | 김대은              |                                        | Create  a Match                     |
| Chat                           | Chatroom                    | 4                | 3              | 4,5         | 제해성        | Chat  API Integration                  | Join  a Match                       |
| Calendar                       | Profile                     | 3                | 2              | 4           | 제해성       |                                        | Join  a Match                       |
| Interest  based recommendation | Home                        | 3                | 2              | 4           | 제해성        |                                        | Join  a Match                       |
| ML-based  auto-classification  | Home                        | 4                | 3              | 5           | 옥선교       | NLP  API integration                   | Join  a Match                       |
| Google  Maps                    | Match  Detail, Search Match | 3                | 3              | 4,5         | 제해성        | Geo  Query API, Google Maps API Integration | Join  a Match,  Search  for a Match |


***

## Testing Plan
### Unit & Functional Testing
Every component, reducer, and module should be tested. We will test React-Redux with Jest and Enzyme, and Django with Python unit test.
For unit testing, our goal of code coverage is 80 percent.
For functional testing, We should cover all APIs and check security issues.

### Acceptance & Integration Testing 
For Acceptance testing, we will use Mocha because it supports for executing asynchronous test scenarios. Our goal is testing all user stories written in the Requirements and Specification document.
For integration testing, we will use Travis CI for the integration test.