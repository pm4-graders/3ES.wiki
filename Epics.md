# Epic 2 - Basic flow from Scanner to CV-Script
This epic contains the basic functions of the app, as well as the interaction of the individual components. This serves as a basis to properly integrate deployment and E2E testing.

### User Story 1: Make a Photo
As a User, I want to make a Photo with the camera and upload the photo to the Server. The photo needs to be saved on the server for further processing

**Acceptance Criteria:**
* User can use his Phone Camera to take a photo
* The Photo gets uploaded to the backend
* Unit Tests 

### User Story 2: Upload the Photo
As a frontend developer, I want to call a backend-route to upload the photo. I want to receive a response, if the upload worked properly

**Acceptance Criteria:**
* Frontend Developer knows how to use the interface to the Backend
* The backend saves the photo and creates a database entry
* The Backend sends a response
* Unit Tests 

### User Story 3: Pass the Photo to the CV script
As a Backend developer, I want to pass an image file to the CV-Script. The CV Script will give me some fetched results. Right now, I don't care if the results are correct

**Acceptance Criteria:**
* Backend Developer knows how to use the interface to the CV-script
* Backend Developer can call the CV-script and get the result
* Unit Tests 

### User Story 4: Automating the Deployment Process
As a developer, I want the deployment process to be automated so that I can focus on developing new features and fixing bugs rather than spending time compiling and testing code.

**Acceptance Criteria:**
* All tests pass before the build is considered successful
(tbd)


