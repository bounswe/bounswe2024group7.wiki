# Introduction
This is the third customer milestone report of the Group 7 of bounswe2024. This group of CMPE451 Project Development in Software Engineering Course intends to build a software called Fitness Fact which brings people wishing to dive into the fitness world with professional trainers and dieticians. The contributed members of this project are: 
- [Abdulsamet Alan](https://github.com/bounswe/bounswe2024group7/wiki/Abdulsamet-Alan)
- [Asım Dağ](https://github.com/bounswe/bounswe2024group7/wiki/As%C4%B1m-Da%C4%9F)
- [Deniz Bilge Akkoç](https://github.com/bounswe/bounswe2024group7/wiki/Deniz-Bilge-Akkoc)
- [Eren Pakelgil](https://github.com/bounswe/bounswe2024group7/wiki/Eren-Pakelgil)
- [Hanaa Zaqout](https://github.com/bounswe/bounswe2024group7/wiki/Hanaa-Zaqout)
- [Mert Cengiz](https://github.com/bounswe/bounswe2024group7/wiki/Mert-Cengiz)
- [Mustafa Ocak](https://github.com/bounswe/bounswe2024group7/wiki/Mustafa-Ocak)
- [Oğuz Hekim](https://github.com/bounswe/bounswe2024group7/wiki/Oguz-Hekim)

# 1. Group Milestone Report
## 1.1 Executive Summary
### 1.1.1 Summary of The Project Status
### 1.1.2 Status of Deliverables
### 1.1.3 Final Release Notes
### 1.1.4 Changes Made or Planned Based on Previous Milestones
### 1.1.5 Reflections Related to Final Milestone Demo and Lessons Learned 
### 1.1.6 What Could Have Been Done Differently at the Start of The Project
## 1.2 Progress Based on Teamwork
### 1.2.1 Status Of Requirements
### 1.2.2 API Endpoints
The updated API Documentation Wikipage can be accesed [here](https://github.com/bounswe/bounswe2024group7/wiki/API-Documentation). This page contains descriptions of each endpoint. For more detailed info such as request and responses, you can open [OpenAPI specification file](https://github.com/bounswe/bounswe2024group7/blob/main/backend/fitnessfact.yaml) in [Swagger Editor](https://editor.swagger.io).

We also have a Postman Workspace to use the enpoints. You can use [this workspace](https://www.postman.com/science-cosmologist-43761281/group7-workspace/request/jjzd1p9/create-training-program) to send requests to the API. In order to make calls with Postman, first select the environment as `prod` in the top right corner. This will send the requests to our deployed API at `http://165.227.166.132:30002/`. 

Follow these steps to test the API using Postman:

#### 1. Register a User

- Select `register` under the **Authentication** collection.
- In the **Body** tab, you will see an example request body. Change the details here but keep the role as `TRAINEE`.
- Send the request. 
- **Response:** You will receive a token in the response. Save this token for authentication in further requests.

#### 2. Join a Training Program

- Select `join training program` under the **Training Program** collection.
- Go to the **Header** tab and set the value of `x-session-token` to the token obtained from the `register` response.
- Keep the URL as `{{base_url}}/api/training-programs/11/join`.
- Send the request.
- **Response:** You will receive a response object with tracking details, such as `completedAt` and `completionPercentage`.

#### 3. Complete an Exercise

- Select `complete exercise` under the **Training Program** collection.
- Go to the **Header** tab and set the value of `x-session-token` to the token obtained from the `register` response.
- Keep the URL as `{{base_url}}/api/training-programs/11/workout-exercises/26/complete`.
- In the **Body** tab, you can enter the number of reps you did for each set. You can modify the values in the array or leave them as is.
- Send the request.
- **Response:** You will receive a similar response as the previous step, but some of the tracking elements, such as `completionPercentage` and `completedAt`, for the first exercise will be updated.

#### 4. Get Exercise Progress

- Select `get exercise progress` under the **Exercise** collection.
- Go to the **Header** tab and set the value of `x-session-token` to the token obtained from the `register` response.
- Keep the URL as `{{base_url}}/api/exercises/651/progress`.
- Send the request.
- **Response:** In the `progress` field of the response, you will see an array of `completedDate` and `completedCount` pairs. The `completedCount` should equal the sum of the reps you did in each set in the previous step.

### 1.2.3 Links to The Code in the Project Repository For Each User Interface Design
### 1.2.4 Screenshots of All Implemented Web and Mobile Interfaces
### 1.2.5 The Work Completed Towards Applying W3C Standards
### 1.2.6 Scenario Encompassing All Core Functionalities of The Project

## 1.3 Individual Documentation
### 1.3.1 Abdülsamet Alan - Group 7 - Frontend
#### 1.3.1.1 Responsibilities
#### 1.3.1.2 Main Contributions (Code-Related / Management-Related Significant Issues)
#### 1.3.1.3 Pull Requests
#### 1.3.1.4 Unit Tests
#### 1.3.1.5 Additional Information

### 1.3.2 Asım Dağ - Group 7 - Backend
#### 1.3.2.1 Responsibilities
#### 1.3.2.2 Main Contributions (Code-Related / Management-Related Significant Issues)
#### 1.3.2.3 Pull Requests
#### 1.3.2.4 Unit Tests
#### 1.3.2.5 Additional Information

### 1.3.3 Deniz Bilge Akkoç - Group 7 - Frontend
#### 1.3.3.1 Responsibilities
#### 1.3.3.2 Main Contributions (Code-Related / Management-Related Significant Issues)
#### 1.3.3.3 Pull Requests
#### 1.3.3.4 Unit Tests
#### 1.3.3.5 Additional Information

### 1.3.4 Eren Pakelgil - Group 7 - Android
#### 1.3.4.1 Responsibilities
#### 1.3.4.2 Main Contributions (Code-Related / Management-Related Significant Issues)
#### 1.3.4.3 Pull Requests
#### 1.3.4.4 Unit Tests
#### 1.3.4.5 Additional Information

### 1.3.5 Hanaa Zaqout - Group 7 - Frontend
#### 1.3.5.1 Responsibilities
#### 1.3.5.2 Main Contributions (Code-Related / Management-Related Significant Issues)
#### 1.3.5.3 Pull Requests
#### 1.3.5.4 Unit Tests
#### 1.3.5.5 Additional Information

### 1.3.6 Mert Cengiz - Group 7 - Android
#### 1.3.6.1 Responsibilities
#### 1.3.6.2 Main Contributions (Code-Related / Management-Related Significant Issues)
#### 1.3.6.3 Pull Requests
#### 1.3.6.4 Unit Tests
#### 1.3.6.5 Additional Information

### 1.3.7 Mustafa Ocak - Group 7 - Backend
#### 1.3.7.1 Responsibilities
#### 1.3.7.2 Main Contributions (Code-Related / Management-Related Significant Issues)
#### 1.3.7.3 Pull Requests
#### 1.3.7.4 Unit Tests
#### 1.3.7.5 Additional Information

### 1.3.8 Oğuz Hekim - Group 7 - Backend
#### 1.3.8.1 Responsibilities
#### 1.3.8.2 Main Contributions (Code-Related / Management-Related Significant Issues)
#### 1.3.8.3 Pull Requests
#### 1.3.8.4 Unit Tests
#### 1.3.8.5 Additional Information

# 2. Project Artifacts
## 2.1 User Manual
## 2.2 System Manual
## 2.3 Other Artifacts
1. **[Software Requirements Specification (SRS)](https://github.com/bounswe/bounswe2024group7/wiki/Requirements-of-the-New-Project)**
2. **[Use-Case Diagram](https://github.com/bounswe/bounswe2024group7/wiki/Use-Case-Diagram)**
2. **[Class Diagram](https://github.com/bounswe/bounswe2024group7/wiki/Class-Diagram)**
3. **[UML Sequence Diagrams](https://github.com/bounswe/bounswe2024group7/wiki/UML-Sequence-Diagrams)**
3. **[User Scenarios and Mock-ups](https://github.com/bounswe/bounswe2024group7/wiki/Use-Case-Scenarios)**
4. **[The Project Plan](https://github.com/bounswe/bounswe2024group7/wiki/Project-Plan)**
5. **Unit Tests**

# 3. Software Package
The deployed pre-release including the related `.apk` file is [available](https://github.com/bounswe/bounswe2024group7/releases/tag/customer-presentation-3) on GitHub.
<details>
<summary>
Web Frontend Deploy Link
</summary>

http://165.227.166.132:30001/
</details>
<details>
<summary>
Backend Deploy Link
</summary>

http://165.227.166.132:30002/
</details>