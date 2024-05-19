# Introduction
This is the third milestone report of the Group 7 of bounswe2024. This group of CMPE352 Introduction to Software Engineering Course intends to build a software called Artifact which semantically browses for any painting existing in exhibitions or museums as well as enabling users to create their own paintings and interact with each other with their art talent. The contributed members of this project are: 
- [Abdulsamet Alan](https://github.com/bounswe/bounswe2024group7/wiki/Abdulsamet-Alan)
- [Deniz Bilge Akkoç](https://github.com/bounswe/bounswe2024group7/wiki/Deniz-Bilge-Akkoc)
- [Mert Cengiz](https://github.com/bounswe/bounswe2024group7/wiki/Mert-Cengiz)
- [Asım Dağ](https://github.com/bounswe/bounswe2024group7/wiki/Asım-Dağ)
- [Oğuz Hekim](https://github.com/bounswe/bounswe2024group7/wiki/Oguz-Hekim)
- [Eren Pakelgil](https://github.com/bounswe/bounswe2024group7/wiki/Eren-Pakelgil)
- [Mustafa Ocak](https://github.com/bounswe/bounswe2024group7/wiki/Mustafa-Ocak)
- [Hanaa Zaqout](https://github.com/bounswe/bounswe2024group7/wiki/Hanaa-Zaqout)
- [Dağlar Eren Tekşen](https://github.com/bounswe/bounswe2024group7/wiki/Daglar1500)


# 1. Executive Summary
## 1.1) Summary of Project and Current Status
Artifact is a social media platform that will make finding the paintings and sharing art works with others easier. It’s main domain is paintings and the project not only uses Wikidata as main data source but also gives users a platform to share their paintings with each other. So main objective is connecting everyone with every painting.

Currently, one is able to register with a username, e-mail, and a password (These e-mails are not neccessarily be valid, and password is not checked for strength right now). Similarly, a user that has already registered is able to log in with his/her username and password. Regardless of being registered or not, one can make searches related to the title, creator, genre, and art movement fields. The results are related to what is written in the search bar. A registered user can create a post with the search results. It is not possible to upload an image and create a post with that image, or create a post without image. One can like or comment on a post, but cannot open any bookmark collection. Users have a profile page, but there is no administrator page that can perform the features of an administrator. The performance of a system is not optimized as described in [requirements](https://github.com/bounswe/bounswe2024group7/wiki/Requirements). 

## 1.2) Basic Functionality of the Application
## 1.2.1) Mobile
This is login page. User can login with username and password
![4d1a9474-8d6a-464f-99de-b44c0a8d66a2](https://github.com/bounswe/bounswe2024group7/assets/72755120/db8b3269-f1d5-47b9-8649-ae748529cfe3)

This is the feed that shows the posts of followed people
![18891d65-9d4e-4b23-aae2-3d79d99bcc3f](https://github.com/bounswe/bounswe2024group7/assets/72755120/00688c7a-1775-4c02-bfbc-1df511ce2bad)

This is the page to create posts. Users can create posts by title, description, image url and label.
![0014ce9a-91a2-49ea-986c-6999990ba707](https://github.com/bounswe/bounswe2024group7/assets/72755120/495994dd-7244-4c46-bcca-748305586414)

This is user profile. User can see their posts.
![4bc1f738-59a2-4101-a769-afcc9b5fb26c](https://github.com/bounswe/bounswe2024group7/assets/72755120/999f3cf7-5b9b-4402-87b3-2bdf167043e6)


## 1.2.2) Web
Users can search for a painting
![8e4fffce-a8b0-4457-b2b7-ff20b412ed37](https://github.com/bounswe/bounswe2024group7/assets/72755120/e472ab0c-fe5e-46eb-bf30-8183cb35c875)
![a42e260f-5b55-4894-b4e7-e7aa138504fb](https://github.com/bounswe/bounswe2024group7/assets/72755120/7f6b2413-0418-4827-8a83-5571a6fa996b)
![5c899264-6ba6-495a-b874-82361f224b0a](https://github.com/bounswe/bounswe2024group7/assets/72755120/f04aa631-7636-4b18-9b4d-75e671b3bf47)
![006296cc-a391-46c8-a9b4-7705ad1b5911](https://github.com/bounswe/bounswe2024group7/assets/72755120/1ae19fd4-9770-498b-8af8-0a564346fcdc)

This is login page. User can login with username and password
![83fe649b-e57d-4774-b5d6-ca60c3052a77](https://github.com/bounswe/bounswe2024group7/assets/72755120/1995432f-ae85-4dc2-bd4d-2fa66ec273b6)
Users can comment on a painting
![19634d87-9afe-431c-b649-373020484c4d](https://github.com/bounswe/bounswe2024group7/assets/72755120/775a841f-ad08-4434-a18f-de2e8ca899ba)

And these comments will be displayed under the post.
![4b688f6f-092c-492c-b7df-72424e903890](https://github.com/bounswe/bounswe2024group7/assets/72755120/fa2a87a9-2c98-4ff1-a7bd-5f77fa81da85)

Users can like a post.
![0245063c-923f-4423-9719-5f0bab6bf117](https://github.com/bounswe/bounswe2024group7/assets/72755120/7f8615d1-d46a-4fd7-9cf5-a622dfc595d2)




## 1.3) The Status of Implementation
### 1.3.1 Github Code Repository
Our Github code repository could be achieved via this [link](https://github.com/bounswe/bounswe2024group7)
### 1.3.2 Release
We have completed the deliverables for the Customer Milestone 3. The release tag for the application is can be seen from the link: [Group7-Practice-App-Release-v0.2](https://github.com/bounswe/bounswe2024group7/releases/tag/v0.3)
### 1.3.3 Deployment
We have deployed the backend and frontend applications to Google Cloud Platform service `Cloud Run`. The required commands can be seen in the `readme.md` files in frontend and backend folders. Cloud Build simply builds the images using the `Dockerfile` included in the folders. 

**The deployment URLs are:**\
Artifact Backend Application - https://artifactbackend-yslcfqdwna-oa.a.run.app/ \
Artifact Frontend Application - https://frontend-yslcfqdwna-oa.a.run.app/

We used Google Cloud CLI to deploy our applications to Cloud Run. We couldn't create a CI/CD pipeline for the autonomous build, test and the deployment of the application because of the insufficient permissions.

### 1.3.4 APK for Mobile Application
The link of the APK file for mobile application could be achieved via this link:

### 1.3.5 The Documented API
OpenAPI 3 documentation is accessible [here](https://github.com/bounswe/bounswe2024group7/blob/main/artifact_api_doc.yaml) as a yaml file. You can view the documentation in a nice UI by opening the file in this [website](https://editor.swagger.io).

### 1.3.6 The Final SRS

The final version of our SRS can be achieved via [here](https://github.com/bounswe/bounswe2024group7/wiki/Requirements)
### 1.3.7 The Final Design Diagrams
* Class Diagrams: [Class Diagrams](https://github.com/bounswe/bounswe2024group7/wiki/Class-Diagram) 
* Use-Case Diagrams: [Use-Case Diagrams](https://github.com/bounswe/bounswe2024group7/blob/issue%2360-add-wikidata-queries/UseCaseDiagram.pdf) 
* Sequence Diagrams: [Sequence Diagrams](https://github.com/bounswe/bounswe2024group7/wiki/Sequence-Diagrams) 
### 1.3.8 The Project Plan and Responsibility Assignment Matrix (RAM)
* Project Plan is achievable via this [link](https://github.com/bounswe/bounswe2024group7/wiki/Project-Plan) 
* RAM could be achieved via this [link](https://github.com/bounswe/bounswe2024group7/wiki/Responsivity-Assignment-Matrix-(RAM))
### 1.3.9 The Meeting Notes
| Meeting Number | Link | Description
| :---: | :---: | :---: |
| Meeting 13 | [Meeting Notes - 13](https://github.com/bounswe/bounswe2024group7/wiki/Meeting-Notes-%2313)| The priorities are determined. Remaining work is distributed among the members. |

## 1.4) Instructions for Building and Deploying the Application using Docker
Our application contains three folders: artifact_backend, artifact_frontend and artifact_mobileApp. 
### Build Locally
To build and run the whole app locally, follow these steps in the project root folder:

**Prerequisites**
* Docker
* docker-compose

**Build the Docker Images**

`docker-compose build --no-cache`

**Run the Container**

`docker-compose up`

This will initialize the backend app in `localhost:8080`, the frontend app in `localhost:3000` and the mobile app in `localhost:8081`. Before building and starting the app, don't forget to create an .env file by filling the fields in .env.example accordingly.

### Deployment
* You can find the deployment steps for frontend app [here](https://github.com/bounswe/bounswe2024group7/blob/main/frontend/README.md)
* You can find the deployment steps for backend app [here](https://github.com/bounswe/bounswe2024group7/blob/main/artifact_backend/README.md)

## 1.5) Information to Test The Application
In addition to the users below, one is able to sign up and use the information when logging in the application also.
### Information 1
1. Username: Daglar
2. Password: 12345
### Information 2
1. Username: EmilyArtista
2. Password: 12345
### Information 3
1. Username: ArtfulSoul22
2. Password: 12345
### Information 1
1. Username: VibrantBrush
2. Password: 12345
### Information 2
1. Username: ArtisticJennifer
2. Password: 12345
### Information 3
1. Username: CreativeJohnDoe
2. Password: 12345
### Information 3
1. Username: InkSplashMike
2. Password: 12345


## 1.6) Challenges as a Group and Lessons Learned
The lack of time to add many features to our application was the only challenge for our group. After the Second Customer Milestone, we had to parse the search results on front-end and mobile parts, while adding the creating post feature with likes and comments and improving our semantic search feature with new end-points. Luckily, we were able to distribute our contributing members so that the remaining work reduced so fast. On the other hand, lack of knowledge about unit testing challenged as there were limited time to learn it.

We have learned that unit testing during implementation phase and before sending every pull request is essential to control the functionality of the application and makes easier to track the progress. In future, we are going to make sure that every pull request is unit tested. Additionally, it is learned that obeying plans strictly is essential for continous development, and our intention is to obey what we have planned so far in upcoming projects.


# 2. Contributions of Contributing Members
## 2.1) Deniz Bilge Akkoç
### Most Important Issues
1. [Improve Semantic Search Feature](https://github.com/bounswe/bounswe2024group7/issues/79)
2. [Creating a Feedpage](https://github.com/bounswe/bounswe2024group7/issues/106)
3. [Render Search Results In PostCard For Mobile App](https://github.com/bounswe/bounswe2024group7/issues/104)
### Most Important PRs
1.[Issue#106 access profile page via feed page ](https://github.com/bounswe/bounswe2024group7/pull/112)
2.[Issue#104 render search results in postcard for mobile app ](https://github.com/bounswe/bounswe2024group7/pull/105)
3.[Issue#75 improve semantic search feature #89](https://github.com/bounswe/bounswe2024group7/pull/89)
### Wiki Documentation
Personal Wiki Page is [here](https://github.com/bounswe/bounswe2024group7/wiki/Deniz-Bilge-Akkoc)
### Descriptions of Third-Party APIs and The API Functions That Implemented
I helped sql commands during semantic search part and changed them according to our purpose. 

### Descriptions of Unit Tests
This unit test is for the first semantic search we implemented that checks for query result than checks semantic search returns of that query result.
```python
import unittest
from unittest.mock import MagicMock
from your_module_name import related_search, get_painting_sparql, get_movement_sparql, get_genre_sparql, generate_combinations, find_paintings

class TestArtQueries(unittest.TestCase):
    
    def test_generate_combinations(self):
        words = ["word", "test"]
        combinations = generate_combinations(words)
        expected_combinations = ["word test", "word Test", "Word test", "Word Test"]
        self.assertEqual(combinations, expected_combinations)

    def test_get_painting_sparql(self):
        # You may mock the SPARQLWrapper class and its methods to isolate the unit test.
        # Replace `your_module_name` with the actual module name
        with patch('your_module_name.SPARQLWrapper') as mock_sparql:
            mock_query = MagicMock()
            mock_query.queryAndConvert.return_value = {"results": {"bindings": [{"itemLabel": {"value": "Test Painting"}}]}}
            mock_sparql.return_value = mock_query
            results = get_painting_sparql("test")
            self.assertEqual(results[0]["itemLabel"]["value"], "Test Painting")

    # Add similar tests for get_movement_sparql, get_genre_sparql, and find_paintings

    def test_related_search(self):
        # Mock the functions get_painting_sparql, get_movement_sparql, and get_genre_sparql
        with patch('your_module_name.get_painting_sparql') as mock_painting,\
             patch('your_module_name.get_movement_sparql') as mock_movement,\
             patch('your_module_name.get_genre_sparql') as mock_genre:
            mock_painting.return_value = [{"creator": {"value": "Q123"}}]
            mock_movement.return_value = [{"creator": {"value": "Q456"}}]
            mock_genre.return_value = [{"creator": {"value": "Q789"}}]
            results = related_search("test")
            self.assertEqual(len(results), 3)  # Assuming each function returns one result for this test case

if __name__ == '__main__':
    unittest.main()

```

### Description of Other Significant Work (Docker Configurations, AWS, Database, or Framework Adjustments)
I didnt make any contribution in this part.
### Challenges Faced During the Implementation and Corresponding Solutions
We couldnt put mobile feed part to the under of the bottom navigation tab no matter how much we tried so added it to the upper part of mobile and pinned it there. We were searching every combination of a query such as mona lisa and mOnA liSa used to return same result so I implemented a search filter just to change first letter of each word to get faster results


## 2.2) Abdulsamet Alan
### Most Important Issues

1. [Create Post Functionality for Web Application](https://github.com/bounswe/bounswe2024group7/issues/115)
2. [Add Like, Unlike and Comment on a Post Functionalities](https://github.com/bounswe/bounswe2024group7/issues/122)
3. [Migrate Cloud SQL Database and Deploy the Application](https://github.com/bounswe/bounswe2024group7/issues/124)

### Most Important PRs

1. [Entire frontend application](https://github.com/bounswe/bounswe2024group7/pull/121)
2. [Initialization of the Frontend](https://github.com/bounswe/bounswe2024group7/pull/44)

### Wiki Documentation

Personal Wiki Page is [here](https://github.com/bounswe/bounswe2024group7/wiki/Abdulsamet-Alan)

### Descriptions of Third-Party APIs and The API Functions That Implemented

I have completed the frontend application by myself so didn't have a chance to work on the API integrations.

### Descriptions of Unit Tests

Didn't write any unit tests in order to make the deployments keep up with the demo.

### Description of Other Significant Work (Docker Configurations, AWS, Database, or Framework Adjustments)

I have deployed the Backend and Frontend to the Google Cloud Platform. Created the Cloud MySQL Database and connected it to our backend (Made updates on both backend and cloud). Improved backend response objects for almost every endpoint with Oğuz Hekim in order to make the integration with Frontend application easier. I have created a smooth and seamless data retrieval and query invalidation on the frontend. Any request sent to backend affects the frontend immediately. Login and Signup features are working without an error. The system notifications to the users are working in almost every backend request.

I also implemented post data retrieval, post creation and improved the context management of our Mobile Application with Hanaa Zaqout. 

### Challenges Faced During the Implementation and Corresponding Solutions

I have faced a great challenge while trying to deploy the application to the cloud. Our backend and frontend were not ready to deploy to the cloud so I made sure that they are and also our database was behind from the current local database. I have connected to the cloud database via SSH-Tunnel and run the commands to migrate the database manually.

Also, creating the context and query client was hard because it requires so much starter code to make everything work. I haven't sleep the night before the demo to be sure that everything works fine,

## 2.3) Mert Cengiz
### Most Important Issues
1. [Improve Semantic Search Feature](https://github.com/bounswe/bounswe2024group7/issues/79)
2. [Make API Calls From Mobile Application](https://github.com/bounswe/bounswe2024group7/issues/95)
3. [Access Profile Page via Feed Page](https://github.com/bounswe/bounswe2024group7/issues/108)
### Most Important PRs
1. [Improve Semantic Search Feature](https://github.com/bounswe/bounswe2024group7/pull/89)
2. [Mobile with API Call and Dockerized](https://github.com/bounswe/bounswe2024group7/pull/97)
3. [Access Profile Page via Feed Page](https://github.com/bounswe/bounswe2024group7/pull/112)
### Wiki Documentation
Wiki documentation of Mert Cengiz is available [here](https://github.com/bounswe/bounswe2024group7/wiki/Mert-Cengiz)
### Descriptions of Third-Party APIs and The API Functions That Implemented
Collaborating with Eren Pakelgil, we have integrated the third party Wikidata API, which is the basis of the whole search feature in Artifact. Any user makes a search via providing a text, and this API searches in Wikidata in context of image URL, creator, art movement, and genre with the help of SPARQL, using Python as an endpoint for that query language. The call transcript of this third-party API is the text that is provided to search, and the response is the search result cards that are related paintings of that text.
### Descriptions of Unit Tests
At first, the database connection is checked whether we are able to connect to our database from the backend, or not. If there is a connection, the test becomes successful; otherwise, it fails.
```python
def test_database_connection(self):
        self.assertTrue(connection.connection is not None)
```
As the second test, all models are tried to set into dummy data. If any model in our database cannot create a database table with given data , this test directly fails. In real case, this type of data will occur, and we want to be sure that our tables are working.
```python
 def setUp(self):
        self.image = Image.objects.create(url = "https://upload.wikimedia.org/wikipedia/commons/e/ec/Mona_Lisa%2C_by_Leonardo_da_Vinci%2C_from_C2RMF_retouched.jpg")
        self.profile = Profile.objects.create(username = "db_akkoc", bio = None, profile_picture = None, followers = None)
        self.post = Post.objects.create(profile = self.profile, title = "The Starry Night", content = "What a wonderful image!", image = self.image) 
        self.collection = Collection.objects.create(name = "Cubist Paintings", profile = self.profile, posts = self.post)
        self.like = Like.objects.create(post = self.post, profile = self.profile)
        self.comment = Comment.objects.create(post = self.post, profile = self.profile, content = "I love Cubism!")
        self.label = Label.objects.create(name = "Cubist Oil", type = "system", material = "oil paint", genre = "Cubism", is_own_artwork = False)
```
Finally, we are testing whether the attributes are set correctly in database tables. It is done by checking every single attribute of each table one-by-one. If any data is not equal to what initially set already, the related test directly fails. Otherwise, the test becomes successful.
```python
def test_image(self):
        image = Image.objects.get(url="https://upload.wikimedia.org/wikipedia/commons/e/ec/Mona_Lisa%2C_by_Leonardo_da_Vinci%2C_from_C2RMF_retouched.jpg")
        self.assertEqual(image.url, "https://upload.wikimedia.org/wikipedia/commons/e/ec/Mona_Lisa%2C_by_Leonardo_da_Vinci%2C_from_C2RMF_retouched.jpg")
    
    def test_profile(self):
        profile = Profile.objects.get(username="db_akkoc")
        self.assertEqual(profile.bio, None)
        
    def test_post(self):
        post = Post.objects.get(profile=Profile.objects.get(username="db_akkoc"))
        self.assertEqual(post.title, "The Starry Night")
        self.assertEqual(post.content, "What a wonderful image!")
        self.assertEqual(post.image, Image.objects.get(url="https://upload.wikimedia.org/wikipedia/commons/e/ec/Mona_Lisa%2C_by_Leonardo_da_Vinci%2C_from_C2RMF_retouched.jpg"))
    
    def test_collection(self):
        collection = Collection.objects.get(name="Cubist Paintings")
        self.assertEqual(collection.profile, Profile.objects.get(username="db_akkoc"))
        self.assertEqual(collection.posts, Post.objects.get(profile=Profile.objects.get(username="db_akkoc")))

    def test_like(self):
        like = Like.objects.get(post=Post.objects.get(profile=Profile.objects.get(username="db_akkoc")))
        self.assertEqual(like.profile, Profile.objects.get(username="db_akkoc"))

    def test_comment(self):
        comment = Comment.objects.get(post=Post.objects.get(profile=Profile.objects.get(username="db_akkoc")))
        self.assertEqual(comment.profile, Profile.objects.get(username="db_akkoc"))
        self.assertEqual(comment.content, "I love Cubism!")


    def test_label(self):
        label = Label.objects.get(name="Cubist Oil")
        self.assertEqual(label.type, "system")
        self.assertEqual(label.material, "oil paint")
        self.assertEqual(label.genre, "Cubism")
        self.assertEqual(label.is_own_artwork, False)
```
### Description of Other Significant Work (Docker Configurations, AWS, Database, or Framework Adjustments)
The Dockerfile of the mobile application is introduced via setting the working directory in the container, copying the current directory contents into the container at `/usr/src/app`, installing any needed packages specified in `package.json`, exposing the port on 8081, and providing starting commands. Similarly, the mobile application is containerised, and hence integrated with the other parts of the project by adding building directory, volumes, ports, environment, and `.env` file into `docker-compose.yml` file. After these updates, the mobile application is able to request and receive information from database, and use real data instead of mock ones while enjoying the benefits of Dockerisation.
### Challenges Faced During the Implementation and Corresponding Solutions
While collaborating with Eren Pakelgil in improving semantic search feature, even though I have enabled to reach the results with their labels instead of their QID's with introducing the labeling service in SPARQL, handling properties starting with both lowercase and capital letters was a challenge for us. Eren has suggested to use REGEX in our semantic search part, at first it seems to be so slow, but then improved it by asynchronus functions and trying only the first letters with two cases.

## 2.4) Asım Dağ
### Most Important Issues
1. [Implementing new search method](https://github.com/bounswe/bounswe2024group7/issues/117)
2. [Improve search time delay using asynchronous functions](https://github.com/bounswe/bounswe2024group7/issues/111)
3. [Discussing About the Order of Priority Among Tasks](https://github.com/bounswe/bounswe2024group7/issues/91)
### Most Important PRs
[All the functionalities for semantic searching part are in this PR](https://github.com/bounswe/bounswe2024group7/pull/120)
For this pr, we had a meeting with Mustafa Ocak around 6-7 hours straight. The commits, development and every discussion about what could be better has made in this pr and thats why I couldn't seperate my commits as I intended. I'm aware that this is not the best practice but after such a hard work, we wanted to finish everything in time and make it work as soon as possible.

### Wiki Documentation
This is the [link](https://github.com/bounswe/bounswe2024group7/wiki/Asım-Dağ) to my wikipage.
### Descriptions of Third-Party APIs and The API Functions That Implemented
I implemented endpoint of the search funtion with Mustafa. In the initial approach, we used sparql's api and implemented a direct approach like searching for all possible matchings. But the frontend part was taking so much time. So we had to make it work faster. In order to do this, I implemented asynchronous functionality. The search function first returns the paintings asynchronously and after that, searchs for others to return the related results. This gives the frontend enough time to render the initial results and then results keeps coming after rendering.
In order to implement such asynchronous functions, I used 2 libraries in python:
1. asyncio
2. aiohttp
Aiohttp helped me implement the ClientSession. The asyncio helped to implement await functionality. 

### Descriptions of Unit Tests
Due to the asynchronous nature of the functions I implemented and the time limits, I could not generate proper unit tests. 

### Description of Other Significant Work (Docker Configurations, AWS, Database, or Framework Adjustments)
In the backend part, the dockerfile could not initialize the database as expected due to the missing migrations. I investivated about what could be the cause and realised that Django holds the migrations data in the generated database. So if we dont delete the records for migrations, the newly generated migrations stays with the same ids and could not be applied. I changed the database records to imply the changes.
Also there was a problem in new profile creation process and I gave some ideas about what could be the solution.

### Challenges Faced During the Implementation and Corresponding Solutions
Starting to use a new framework in a short amount of time was a challenge for most of the team like me. Also semantic search was a totally new concept for me and I had no prior experience. So implementing such a functionality was a real challenge for me. It took so much time at our initial solution to find the relevant data. Performance optimization was fun to work on but still a challenging one.
All of them should be completed in short time and most of the time I was in sick leave. It was so challenging for me to work in such a tough time.

## 2.5) Oğuz Hekim
### Most Important Issues
1. [Creating post, like, comment, profile, image endpoints](https://github.com/bounswe/bounswe2024group7/issues/63)
2. [Linking some of the models and created additional endpoints based on the request from frontend and mobile team](https://github.com/bounswe/bounswe2024group7/issues/113)
3. [Unit testing profile, post and comment serializers](https://github.com/bounswe/bounswe2024group7/issues/125)
### Most Important PRs
1. [All the endpoints I created are in this PR](https://github.com/bounswe/bounswe2024group7/pull/103)
2. [Unit tests for profile, post and comment serializers are in this PR](https://github.com/bounswe/bounswe2024group7/pull/126)
3. [Restructring backend project for new endpoints](https://github.com/bounswe/bounswe2024group7/pull/94)
### Wiki Documentation
This is the [link](https://github.com/bounswe/bounswe2024group7/wiki/Oguz-Hekim) to my wikipage.
### Descriptions of Third-Party APIs and The API Functions That Implemented
I implemented endpoints of these models :
* Profile
* Post
* Comment
* Like
* Bookmark
* Label
* Image

The functionality of these endpoints are not limited to get and post methods for the mentioned models. There are also endpoints such as following/unfollowing users liking/unliking posts etc. Based on the feedbacks from frontend and mobile team, I revised the endpoints and changed or detailed some response objects and models. The development process for these endpoints can be tracked at [issue#63](https://github.com/bounswe/bounswe2024group7/issues/63), [issue#113](https://github.com/bounswe/bounswe2024group7/issues/113) and [PR#103](https://github.com/bounswe/bounswe2024group7/pull/103). The endpoints can be comprehensively examined in the [API Documentation](https://github.com/bounswe/bounswe2024group7/blob/main/artifact_api_doc.yaml).
### Descriptions of Unit Tests
Because of time limitations, I could not finish all the unit tests for the endpoints I mentioned above. I wrote unit tests for the serializers of Profile, Post and Comment models. This can be tracked at [issue#125](https://github.com/bounswe/bounswe2024group7/issues/125) and [PR#126](https://github.com/bounswe/bounswe2024group7/pull/126). Here is a code snippet for testing comment serializer. First, we set up the test class by preparing test data.
```python
def setUp(self):  
    # Create test data  
    self.user = User.objects.create(username='testuser')  
    self.profile = Profile.objects.get(username=self.user)  
    self.image = Image.objects.create(url='example.com/image.jpg')  
    self.post = Post.objects.create(title='Test Post', content='Test Content', profile=self.profile, image=self.image)  
    self.comment = Comment.objects.create(post=self.post, profile=self.profile, content='Test Comment')  
    self.serializer = CommentRetrieveSerializer(instance=self.comment)
```
Now that the data is ready we can write our tests. I check two things. First of all, comment serializer must contain the attributes that are expected from it.
```python
def test_contains_expected_attributes(self):  
    data = self.serializer.data  
    self.assertEqual(set(data.keys()), {'id', 'content', 'profile', 'created_at', 'updated_at', 'post'})
```
Then we can check if the values of the attributes of serializer are the same as Comment object created in setUp function.
```python
def test_contains_expected_data(self):  
    data = self.serializer.data  
    excluded_fields = ['created_at', 'updated_at']  
    for key, value in data.items():  
        if key not in excluded_fields:  
            if key == 'profile':  
                self.assertEqual(value['username'], self.profile.username.username)  
            elif key == 'post':  
                self.assertEqual(value, self.post.id)  
            else:  
                self.assertEqual(value, getattr(self.comment, key))
```

### Description of Other Significant Work (Docker Configurations, AWS, Database, or Framework Adjustments)
I almost always used undockerized version and my local database while developing the endpoints for convenience. Other team members took care of dockerization, deployement etc. 
### Challenges Faced During the Implementation and Corresponding Solutions
Learning a new framework in a short amount of time was definitely a challenge for me. Also, anticipating what kind of data client-side would want from the endpoints was challenging at first. But after clarifying and communicating, it became much easier.

## 2.6) Mustafa Ocak
### Most Important Issues
1. [Improve search time delay using asynchronous functions](https://github.com/bounswe/bounswe2024group7/issues/111)
2. [Implementing new search method](https://github.com/bounswe/bounswe2024group7/issues/117)
3. [Creating Unit Test for Search Methods](https://github.com/bounswe/bounswe2024group7/issues/127)
### Most Important PRs
[PR](https://github.com/bounswe/bounswe2024group7/pull/120)
For the search part we had long work session with Asım, around 6 consecutive hours of work. Near the end of the work I had a bug for the query parameters of sparql and could not solved it, Asım debugged it and solved, and thanks to him code did work, that is why Asım created PR. Unfortunately we could not divide the whole searching part to smaller issues, I am certainly aware that it is wrong and not the best way to work collaboratively, but time constraint lead us to this mistake. 
### Wiki Documentation
This is the [link](https://github.com/bounswe/bounswe2024group7/wiki/Mustafa-Ocak) to my wikipage.

### Descriptions of Third-Party APIs and The API Functions That Implemented
I implemented endpoint of the search funtion with Asım. We started with naive approach to the seraching part using sparql api, we searched all possible outputs for the given keywords, but as expected it lasted too long. To make it faster, Asım suggested using making the searching part asynchronous because we had different queries for a single search. The search function first returns the paintings asynchronously and after that, searchs for others to return the related results. This saved the searching part a lot of time, around 60-70%.

2 libraries beside sparql, in python:
1. asyncio for async approach.
2. aiohttp for client session

### Descriptions of Unit Tests
With Asım, we tried to make some unit tests that at least runs correctly on the queries and response however the async nature of the code made it difficult and unit testes did not run correctly.
```python
@pytest.mark.asyncio
async def test_get_paintings_by_creator():
    session = AsyncMock()
    creator_id = "Q123"
    creator_label = "Some Artist"

    mock_response = {
        "results": {
            "bindings": [
                {
                    "itemLabel": {"value": "Some Painting"},
                    "image": {"value": "http://example.com/somepainting.jpg"},
                    "creatorLabel": {"value": "Some Artist"},
                    "creator": {"value": "http://www.wikidata.org/entity/Q123"},
                    "genreLabel": {"value": "Some Genre"},
                    "materialLabel": {"value": "Some Material"}
                },
                {
                    "itemLabel": {"value": "Another Painting"},
                    "image": {"value": "http://example.com/anotherpainting.jpg"},
                    "creatorLabel": {"value": "Some Artist"},
                    "creator": {"value": "http://www.wikidata.org/entity/Q123"},
                    "genreLabel": {"value": "Another Genre"},
                    "materialLabel": {"value": "Another Material"}
                }
            ]
        }
    }

    mock_consolidated_response = mock_response['results']["bindings"]

    with patch("your_module_name.fetch_sparql", return_value=mock_response) as mock_fetch_sparql:
        with patch("your_module_name.consolidate_art_data", return_value=mock_consolidated_response) as mock_consolidate_art_data:
            results = await get_paintings_by_creator(session, creator_id, creator_label)

    assert results is not None
    assert isinstance(results, list)
    assert all(isinstance(result, dict) for result in results)
    for result in results:
        assert "itemLabel" in result
        assert "image" in result
        assert "creatorLabel" in result
        assert "creator" in result
        assert "genreLabel" in result
        assert "materialLabel" in result

@pytest.mark.asyncio
async def test_get_paintings_by_creator_empty_result():
    session = AsyncMock()
    creator_id = "Q123"
    creator_label = "Some Artist"

    mock_response = {
        "results": {
            "bindings": []
        }
    }

    with patch("your_module_name.fetch_sparql", return_value=mock_response) as mock_fetch_sparql:
        with patch("your_module_name.consolidate_art_data", return_value=mock_response['results']["bindings"]) as mock_consolidate_art_data:
            results = await get_paintings_by_creator(session, creator_id, creator_label)

    assert results == []
```
### Description of Other Significant Work (Docker Configurations, AWS, Database, or Framework Adjustments)

Despite I did not manage the docker part, I helped my friends on docker configuration when docker did not work properly, helped them to debug. Other than that I did not worked on this part.

### Challenges Faced During the Implementation and Corresponding Solutions
I started to learn backend with this project and had not enough experience to start a such collaborative project, also learning a new framework in the area I have never worked on made it  challenging for me. In the development process wikidata sparql queries was hard due to parameters. Making the the search 'semantic' made it harder due to increase in the number of queries, splitting and joining the results. Especially showing the search result on frontend part, standardizing the search results was also hard. After achieving this goals, we had another problem which is slow search, the search process was not fast enough for an user, so we made all those work with async approach again, debugging this part was also hard for me because of async functions. And the last challenge was approach of deadline, time constraint made me a bit panic but tried to handle as much as I can.

## 2.7) Eren Pakelgil
### Most Important Issues
1. [Improve Semantic Search Feature](https://github.com/bounswe/bounswe2024group7/issues/79) 
2. [Render Search Results In PostCard For Mobile App](https://github.com/bounswe/bounswe2024group7/issues/104)
3. [Create SearchResult and PostView component For Frontend](https://github.com/bounswe/bounswe2024group7/issues/98)
### Most Important PRs
1. [Issue#98 frontend post and search](https://github.com/bounswe/bounswe2024group7/pull/100)
2. [Issue#104 render search results in postcard for mobile app](https://github.com/bounswe/bounswe2024group7/pull/105) 
3. [Issue#106 access profile page via feed page](https://github.com/bounswe/bounswe2024group7/pull/112)
### Wiki Documentation
This is the [link](https://github.com/bounswe/bounswe2024group7/wiki/Eren-Pakelgil) to my wikipage.
### Descriptions of Third-Party APIs and The API Functions That Implemented
Collaborating with Mert Cengiz, we have integrated the third party Wikidata API, which is the basis of the whole search feature in Artifact. We have created python API functions that fetches results from Wikidata API based on the painting name, genre name, movement name, creator name along with a related search function that operates in a semantic way. The call transcript of this third-party API is the text that is provided to search, and the response is the JSON objects including item label, genre label, material label, creator label and image fields which later will be rendered in according search result cards.
### Descriptions of Unit Tests
I've created a unit test for the sign up and login views of the backend but unfortunately an error has occurred therefore we didn't include it in the released version of our repo. For this reason, I'm not including it in here.
### Description of Other Significant Work (Docker Configurations, AWS, Database, or Framework Adjustments)
Even though Mert Cengiz and I created the initial models for our ORM model and database, I wasn't involved with containerizing the database and connecting the ports in the docker compose. Other team members took care of dockerization and deployment. 
### Challenges Faced During the Implementation and Corresponding Solutions
While collaborating with Mert Cengiz in improving semantic search feature, handling properties starting with both lowercase and capital letters was a challenge for us. At first, I implemented REGEX to address this issue that works in a case insensitive way while looking for the matches where entered keyword is enclosed with a non alphabetic character in both ends ([^a-zA-Z]). Even though it returned a wide range of results, it introduced a significant overhead to the search functionality therefore we worked on converting it to the form where case insensitivity is only applied to the space-separated words of the query keyword with Deniz Bilge Akkoç. This was a faster approach if not the fastest yet the finalized version was implemented by Asım Dağ and Mustafa Ocak with an asyncronous manner which completely solved the issue for us.
While working on the mobile part, I came across a problem where bottom tab navigator was overflowed in the browser display by the above content even though I applied fixed display to the tab contanier and scrollable view to the upper content. Expo did not open our mobile app for a while and therefore we couldn't reach the accurate mobile display of the app which slowed down the progress of our mobile app significantly.
## 2.8) Dağlar Eren Tekşen
### Most Important Issues
1. [Mockup Scenerios](https://github.com/bounswe/bounswe2024group7/issues/119)
2. [Mock data search and enter the data](https://github.com/bounswe/bounswe2024group7/issues/118)

### Wiki Documentation
Wiki documentation of Dağlar Eren Tekşen is available [here](https://github.com/bounswe/bounswe2024group7/wiki/Daglar1500)
### Descriptions of Third-Party APIs and The API Functions That Implemented
Considering the endpoints that the backend people has done, I began to search for material in order to use in profiles, posts, comments etc. By the help of the Postman tool, I came up with 7 profiles with username and password. Then, I patched the other fields which are profile photo and bio. 
Then, I came up with two scenerios:
1. The user, Daglar, sees an Edward Hopper painting shared by InkSplashMike, comments on the post and learns more about the painter. He posts a bunch of Edward Hopper paintings.
2. The user, CreativeJohnDoe, sees The Starry Night painting shared by ArtisticJennifer at MoMA in New York, comments and learn about the museum. Then, he visits the museum and posts the paintings over there.
### Descriptions of Unit Tests
There is no unit tests for mock data and scenerios. The data is in the database and can be viewed.
### Description of Other Significant Work (Docker Configurations, AWS, Database, or Framework Adjustments)
I always used undockerized version and my local database while developing the mock data for convenience. Other team members took care of dockerization, deployement etc.
### Challenges Faced During the Implementation and Corresponding Solutions
I have difficult time about finding paintings. Then, I thought of scenerios first. That makes easier to find paintings the users posted.

## 2.9) Hanaa Zaqout
### Most Important Issues
1. [Create Post Cards for Mobile App](https://github.com/bounswe/bounswe2024group7/issues/92)
2. [Create Add Post Page for Mobile App](https://github.com/bounswe/bounswe2024group7/issues/109)
3. [Document Demo Tips](https://github.com/bounswe/bounswe2024group7/issues/90)
### Most Important PRs
1. [Add Label, Comment, and PostCard Components. Add and Navigate to PostViewPage](https://github.com/bounswe/bounswe2024group7/pull/96) 
2. [Render Search Results in PostCard for Mobile App](https://github.com/bounswe/bounswe2024group7/pull/116)
3. [Access Profile Page via Feed Page](https://github.com/bounswe/bounswe2024group7/pull/112)
### Wiki Documentation
Wiki documentation of Hanaa Zaqout is available [here](https://github.com/bounswe/bounswe2024group7/wiki/Hanaa-Zaqout)
### Descriptions of Third-Party APIs and The API Functions That Implemented
I did not make any contribution in this part.
### Descriptions of Unit Tests
The test ensures that the frontend of the React Native mobile app correctly passes data to the PostViewPage component through the route params ensuring data flow between different mobile components. It sets up a mock route object containing sample post data, renders the PostViewPage component with this mock route object, and then asserts that specific text elements representing the post details are present in the rendered component.
```js
import React from 'react';
import { render } from '@testing-library/react-native';
import PostViewPage from '../PostViewPage';

describe('PostViewPage', () => {
  it('renders post details correctly', () => {
    const mockRoute = {
      params: {
        post: {
          imageURL: 'https://upload.wikimedia.org/wikipedia/commons/1/1c/Office-at-night-edward-hopper-1940.jpg',
          title: 'Office at Night',
          creator: 'Edward Hopper',
          material: 'Oil',
          genre: 'Portrait',
        },
      },
    };

    const { getByText } = render(<PostViewPage route={mockRoute} />);

    expect(getByText('Office at Night')).toBeTruthy();
    expect(getByText('Edward Hopper')).toBeTruthy();
    expect(getByText('Oil')).toBeTruthy();
    expect(getByText('Portrait')).toBeTruthy();
  });
    it('renders default post details when post object is not provided', () => {
    const { getByText } = render(<PostViewPage />);
    // post object not provided
    expect(getByText('')).toBeTruthy();
    expect(getByText('')).toBeTruthy(); 
    expect(getByText('')).toBeTruthy(); 
    expect(getByText('')).toBeTruthy(); 
    expect(getByText('')).toBeTruthy(); 
  });
});
```
### Description of Other Significant Work (Docker Configurations, AWS, Database, or Framework Adjustments)
I was focused mainly on frontend development for the mobile app. I used Docker to connect frontend to backend but faced laptop freezing issues. Also, I looked into integrating backend endpoints for storing data from AddPost interface into the database with Samet.
### Challenges Faced During the Implementation and Corresponding Solutions
Eren noticed the bug that ViewPostPage was showing in wrong unexpected places while navigating through the mobile application. I solved this bug by handling the navigation param in the app correctly. Also, I spent some time debugging data flow in the application. When clicked at postCard, data from postCard is expected to be passed and shown on PostViewPage but it was not. I solved the problem using route params in postViewPage. Moreover, we faced bug in mobile app that navgation tap was not showing properly and was covered by other components in the page. I suggested to place navigation tap at the top if the page (last moment solutions). Our semantic search was slow, and we were discussing how to improve it. I discussed with Deniz Bilge on three possible approaches: asynchronous methods, loops, and regex. Deniz and the rest of the team dedicated additional time to implementing these solutions based on our discussions. 
# 3. Honour Code Statements
## Deniz Bilge Akkoç

Related to the submission of all the project deliverables for the project of the CMPE 352 course, during the 2024 Spring semester, reported in this report, I, Deniz Bilge Akkoç, declare that:

- I am a student in the Computer Engineering program at Boğaziçi University and am registered for the CMPE 352 course during the 2024 Spring semester.

- All the material that I am submitting related to my project (including but not limited to the project repository, the final project report, and supplementary documents) have been exclusively prepared by myself.

- I have prepared this material individually without the assistance of anyone else with the exception of permitted peer assistance which I have explicitly disclosed in this report.
## Abdulsamet Alan

Related to the submission of all the project deliverables for the project of the CMPE 352 course, during the 2024 Spring semester, reported in this report, I, Abdulsamet Alan, declare that:

- I am a student in the Computer Engineering program at Boğaziçi University and am registered for the CMPE 352 course during the 2024 Spring semester.

- All the material that I am submitting related to my project (including but not limited to the project repository, the final project report, and supplementary documents) have been exclusively prepared by myself.

- I have prepared this material individually without the assistance of anyone else with the exception of permitted peer assistance which I have explicitly disclosed in this report.

## Mert Cengiz

Related to the submission of all the project deliverables for the project of the CMPE 352 course, during the 2024 Spring semester, reported in this report, I, Mert Cengiz, declare that:

- I am a student in the Computer Engineering program at Boğaziçi University and am registered for the CMPE 352 course during the 2024 Spring semester.

- All the material that I am submitting related to my project (including but not limited to the project repository, the final project report, and supplementary documents) have been exclusively prepared by myself.

- I have prepared this material individually without the assistance of anyone else with the exception of permitted peer assistance which I have explicitly disclosed in this report.

## Oğuz Hekim

Related to the submission of all the project deliverables for the project of the CMPE 352 course, during the 2024 Spring semester, reported in this report, I, Oğuz Hekim, declare that:

- I am a student in the Computer Engineering program at Boğaziçi University and am registered for the CMPE 352 course during the 2024 Spring semester.

- All the material that I am submitting related to my project (including but not limited to the project repository, the final project report, and supplementary documents) have been exclusively prepared by myself.

- I have prepared this material individually without the assistance of anyone else with the exception of permitted peer assistance which I have explicitly disclosed in this report.

## Eren Pakelgil

Related to the submission of all the project deliverables for the project of the CMPE 352 course, during the 2024 Spring semester, reported in this report, I, Eren Pakelgil, declare that:

- I am a student in the Computer Engineering program at Boğaziçi University and am registered for the CMPE 352 course during the 2024 Spring semester.

- All the material that I am submitting related to my project (including but not limited to the project repository, the final project report, and supplementary documents) have been exclusively prepared by myself.

- I have prepared this material individually without the assistance of anyone else with the exception of permitted peer assistance which I have explicitly disclosed in this report.

## Dağlar Eren Tekşen

Related to the submission of all the project deliverables for the project of the CMPE 352 course, during the 2024 Spring semester, reported in this report, I, Dağlar Eren Tekşen, declare that:

- I am a student in the Computer Engineering program at Boğaziçi University and am registered for the CMPE 352 course during the 2024 Spring semester.

- All the material that I am submitting related to my project (including but not limited to the project repository, the final project report, and supplementary documents) have been exclusively prepared by myself.

- I have prepared this material individually without the assistance of anyone else with the exception of permitted peer assistance which I have explicitly disclosed in this report.

## Hanaa Zaqout

Related to the submission of all the project deliverables for the project of the CMPE 352 course, during the 2024 Spring semester, reported in this report, I, Hanaa Zaqout, declare that:

- I am a student in the Computer Engineering program at Boğaziçi University and am registered for the CMPE 352 course during the 2024 Spring semester.

- All the material that I am submitting related to my project (including but not limited to the project repository, the final project report, and supplementary documents) have been exclusively prepared by myself.

- I have prepared this material individually without the assistance of anyone else with the exception of permitted peer assistance which I have explicitly disclosed in this report.


## Mustafa Ocak

Related to the submission of all the project deliverables for the project of the CMPE 352 course, during the 2024 Spring semester, reported in this report, I, Mustafa Ocak, declare that:

- I am a student in the Computer Engineering program at Boğaziçi University and am registered for the CMPE 352 course during the 2024 Spring semester.

- All the material that I am submitting related to my project (including but not limited to the project repository, the final project report, and supplementary documents) have been exclusively prepared by myself.

- I have prepared this material individually without the assistance of anyone else with the exception of permitted peer assistance which I have explicitly disclosed in this report.