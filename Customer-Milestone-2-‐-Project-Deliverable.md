# Introduction
This is the second milestone report of the Group 7 of bounswe2024. This group of CMPE352 Introduction to Software Engineering Course intends to build a software called Artifact which semantically browses for any painting existing in exhibitions or museums as well as enabling users to create their own paintings and interact with each other with their art talent. The contributed members of this project are: 
- [Asım Dağ](./Asım-Dağ)
- [Deniz Bilge Akkoç](./Deniz-Bilge-Akkoc)
- [Eren Pakelgil](./Eren-Pakelgil)
- [Hanaa Zaqout](./Hanaa-Zaqout)
- [Mert Cengiz](./Mert-Cengiz)
- [Mustafa Ocak](./Mustafa-Ocak)
- [Oğuz Hekim](./Oguz-Hekim)
- [Dağlar Eren Tekşen](./Daglar1500)
- [Abdulsamet Alan](./Abdulsamet-Alan)

# 1. Executive Summary
## 1.1) Summary of Project and Current Status
Artifact is a social media platform that will make finding the paintings and sharing art works with others easier. It’s main domain is paintings and the project not only uses Wikidata as main data source but also gives users a platform to share their paintings with each other. So main objective is connecting everyone with every painting.

In order to achieve this, we have designed and right now developing an app which is open to both guest users who are looking for any art piece that they saw in museums and registered users who wants to share their art. The app currently allows users to semantically search and browse informations related to any art work by their names, genres, artists, even movements! The registered users also will be able to post their works with users and link them with related paintings.

Currently, we are able to register and login to the system, make necessary operations in the database regarding to register and login, and make searches with the name, genre, and movement about paintings, which return images. The home, login, register, and seaarch pages are all available in both the Web and the Mobile version, which at the end connected to the same backend system. Our system is Dockerized and deployed right now.

For us, some students who respect the effort put into any work of art, there should be better niche platforms to inspire people. Everyone should be able to search and see every painting that ever created and value the exertion. So here we are to solve this!

## 1.2) The Status of Implementation
TODO: URL to the GitHub code repository and the specific release tag \
TODO: URL to the deployed application using Docker. Instructions for building and deploying the application using Docker

## 1.3) The Status of Deliverables
| Deliverable | Progress | Link |
| :---: | :---: | :---: | 
| Responsibility Assignment Matrix | Delivered and Completed | [RAM](./Responsivity-Assignment-Matrix-(RAM)) |
| Updated Project Plan | Delivered and Completed  | [Project Plan (Updated)](./Project-Plan) |
| Class Diagram | Delivered and Completed  | [Class Diagram](./Class-Diagram-v2) |
| Use-Case Diagram | Delivered and Completed  | [Use-Case Diagram](https://github.com/bounswe/bounswe2024group7/blob/issue%2360-add-wikidata-queries/UseCaseDiagram.pdf) |
| Sequence Diagrams | Delivered and Completed  | [Sequence Diagrams](./Sequence-Diagrams) |
| Customer Milestone Report | Delivered and Completed  | [Second Milestone Report](./Customer-Milestone-2-‐-Project-Deliverable) |

## 1.4) Meeting Notes Regarding to this Milestone
| Meeting Number | Link |
| :---: | :---: |
| Meeting 8 | [Meeting Notes - 8](./Meeting-Notes-%238)|
| Meeting 9 | [Meeting Notes - 9](./Meeting-Notes-%239) |
| Meeting 10 | [Meeting Notes - 10](./Meeting-Notes-%2310) |
| Meeting 11 | [Meeting Notes - 11](./Meeting-Notes-%2311) |
| Meeting 12 | [Meeting Notes - 12](./Meeting-Notes-%2312) |

## 1.5) Challenges as a Group
As the organisational problems are mostly overcome until the [First Customer Milestone](./Customer-Milestone-1-‐-Project-Deliverable), the time between these two customer milestone, we have faced only one challenge in the implementation phase which is lack of information about the libraries and frameworks that we need to use. In order to progress, we have determined two ways: making specific researches followed by trying to run the code, and letting experienced members to guide the unexperienced ones. 

Similarly, learning Mermaid Chart was a challenging issue as we had limited time for the designing phase according to our [Project plan](https://github.com/bounswe/bounswe2024group7/wiki/Project-Plan). The strategy for this situation was reading some example chart codes in Mermaid Chart to imitate for our cases. Moreover, our [diagrams](./Class-Diagram-v2) [had](./Sequence-Diagrams) [some](https://github.com/bounswe/bounswe2024group7/blob/issue%2360-add-wikidata-queries/UseCaseDiagram.pdf) errors; after the meeting with the TA, we have fixed most of them.

## 1.6) Evaluation of Tools Used in the Project
### 1.6.1) Github
Github is the platform that where every information regarding to our group and the project. All plans, researches, personal pages, templates, and the meeting notes are put on Github but nowhere else (Their draft might be stored on Discord). Responsibilities of the contributing group members are stored in Github Issues. Moreover, our [Project](https://github.com/bounswe/bounswe2024group7/wiki/https://github.com/bounswe/bounswe2024group7/projects?query=is%3Aopen) is available for our Project. Additionally, in the the implementation phase, brances and pull requests are learned and efficiently used to manage the code implemented different members of the group.
### 1.6.2) Discord
Discord is the main meeting platform of [Group 7](https://github.com/bounswe/bounswe2024group7/wiki/). Apart from the General CMPE352 Discord server, a group-specific server is created in order to separate unrelated topics discussed alogside the group. During meetings, pages for suggestions, or any unavailability of speaking and hearing are written in their separate channels. Additionally, drafts of Agenda Items and Action Items are also stored on Discord. Similar to Whatsapp, Discord is not suitable for long-term plans, as it is not a platform that users are available very often, but information could be missed unlike Github even in Github, users are available very often, also.
### 1.6.3) Whatsapp
Whatsapp is the secondary platform used for urgent issues such as determining the meeting hours on Sundays and caaling for members to meetings. As Whatsapp is not suitable for long-term plans, it is not preferred that much. A few non-critical problems are missed on Whatsapp; therefore, the importance of not using Whatsapp for long-term plans is learned again by experience.
### 1.6.4) ProjectLibre
This tool is used to update the [Project Plan](https://github.com/bounswe/bounswe2024group7/wiki/Project-Plan) only. The ease of use to form a plan to manage the team is learned from this tool as proven not only making the plan, but also updating it.
### 1.6.5) Figma
Figma is only used to create a model that includes attributes and relations betwwen entities, but not a ER diagram, but instead an informal model, which helped to create a database, which manages the entire project of the team in an aspect.
### 1.6.6) Visual Studio Code
Git version management is preferred to control the versions and the branches in the implementation phase. Since Visual Studio Code has a Git extension, branching, pulling, pushing operations could be performed in a graphical interface, which is more beginner-friendly, we have decided to use it to code this built-in syntax highlighted coding environment.

## 1.7) Evaluation of Processes Used in the Project
### 1.7.1) Team Meetings
### 1.7.2) Separations of Responsibilities
### 1.7.3) Implementation

# 2. Contributions of Contributing Members
## 2.1) Deniz Bilge Akkoç
### 2.1.1) Contribution Descriptions
### 2.1.2) Challenges
## 2.2) Abdulsamet Alan
### 2.2.1) Contribution Descriptions
### 2.2.2) Challenges
## 2.3) Mert Cengiz
### 2.3.1) Contribution Descriptions
| Number | Contribution Description | Link |
| :---: | :---: | :---: |
| 1 | Creating a Database Table to Implement The Database Tables Easier | [Table](https://github.com/bounswe/bounswe2024group7/issues/38)|
| 2 | Adding the Database Entities to the Backend Part by Django | [Database Tables](https://github.com/bounswe/bounswe2024group7/issues/55)|
| 3 | Enabling the Wikidata Search Feature for Artifact | [Wikidata Search Feature](https://github.com/bounswe/bounswe2024group7/issues/60) |
| 4 | Implementing and Improving SPARQL Queries for Better Search Feature | [SPARQL Queries](https://github.com/bounswe/bounswe2024group7/issues/79)|
| 5 | Forming a Branch Having our Database Model in Django Using Git Commands | [Branch issue#55](https://github.com/bounswe/bounswe2024group7/tree/issue%2355-create-database-models) |
| 6 | Forming a Branch Having our Searching Feature in Django Using Git Commands | [Branch issue#60](https://github.com/bounswe/bounswe2024group7/tree/issue%2360-add-wikidata-queries) |
| 7 | Creating a Pull Request for the Branch Containing the Database Model | [Pull Request](https://github.com/bounswe/bounswe2024group7/pull/59) |
| 8 | Creating a Pull Request for the Branch Containing the Database Model | [Pull Request](https://github.com/bounswe/bounswe2024group7/pull/61) |
### 2.3.2) Challenges
1. Finding necessary information in SPARQL was a great challenge due to the lack of information in both the group members and the Web. By trying example queries and with the help of the groupmates, many information regardless of the necessity is returned as results of queries. Right now, we are able to return results, but in order to return only the necessary operation, extraction in SPARQL is planned by manipulating the first lines of SPARQL queries.
2. Until learning the Mermaid Chart syntax completely, creating diagrams was tough. Our first diagram that we drew was the [First Version of Class Diagram (Not The Last Version!)](./Class-Diagram), and we had no information about how to show the interactions on Mermaid Chart. After dealing with many hours with trial-and-error, the class diagram was ready.
## 2.4) Asım Dağ
### 2.4.1) Contribution Descriptions
### 2.4.2) Challenges
## 2.5) Oğuz Hekim
### 2.5.1) Contribution Descriptions
### 2.5.2) Challenges
## 2.6) Mustafa Ocak
### 2.6.1) Contribution Descriptions
### 2.6.2) Challenges
## 2.7) Eren Pakelgil
### 2.7.1) Contribution Descriptions
### 2.7.2) Challenges
## 2.8) Hanaa Zaqout
### 2.8.1) Contribution Descriptions
### 2.8.2) Challenges
