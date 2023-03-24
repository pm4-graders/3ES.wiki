In the following, the main objectives of the project along with functionalities supporting these goals are described:

### Objectives

The overall main objective of the application this project aims to develop is found in **time savings** for schools. Hence, this goal must be put in the foreground all the time. In the end, each feature of the application contributes to this main target in some way or another. If there are no time savings, the application will loose its raison d'etre. 
The aspired time savings can only be achieved if the targeted product ensures the following sub-objectives:
1. Smooth and error-free scanning process
2. Fast and secure data management
3. Simple and appealing user experience   
  
Therefore, the project team will prioritize features and adjustments supporting these goals.

### Functional overview

To deliver a product which accomplishes the objectives set, some key features / functionalities need to be implemented:  

##### Frontend
- Scanning of images  
- Sending image blobs to web server
- Receiving feedback from web server
- Display feedback from web server to user
- Providing an appealing user interface

##### Backend
- Accept and memorize image blobs   
- Transform recognized image data into digital format
- Transform memorized exam results into an aggregated format
- Call computer vision algorithm 
- Receive scores in digital format
- Execute verification of results by comparing the sum of all scores with checksum
- Inform user if recognition of image data is likely error-prone

##### Computer Vision  
- Recognize hand-written digits on exam cover sheet
- Return digits in digital format
- Return alert if the recognition security is below a certain threshold