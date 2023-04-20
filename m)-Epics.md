# Epic 1 - Setup
This epic deals with all actions regarding the basic setup of the project. This includes the choice of technologies as well as the creation of a basic code skeleton containing these technologies and chosen frameworks. In addition, basic build pipeline and deployment platform needs to be chosen and provided.

### User Story 1: Frontend Setup
As a frontend developer, I want to work with a clean and lightweight skeleton which already contains all relevant technologies needed.

**Acceptance Criteria:**

* Frontend web framework included
* Test frameworks included
* Style frameworks included

### User Story 2: Backend Setup
As a backend developer, I want to work with a clean and lightweight skeleton which already contains all relevant technologies needed.

**Acceptance Criteria:**

* Backend web framework included
* Test frameworks included

### User Story 3: CV Setup
As a computer vision developer, I want to work with a clean and lightweight skeleton which already contains all relevant technologies needed.

**Acceptance Criteria:**

* CV framework included
* CV script returns stubbed data

# Epic 2 - Basics
This epic contains the basic functions of the app, as well as the interaction of the individual components. This serves as a basis to properly integrate deployment and E2E testing.


### User Story 1: Make a Photo
As a User, I want to make a Photo with the camera and upload the photo to the Server.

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
* (tbd)

### User Story 5: Integrate E2E Testing

As a software developer, I want to implement E2E testing for my application so that I can detect issues that may arise from the interaction of different components of my application. 

**Acceptance Criteria:**
* The E2E testing framework should be integrated with the CI/CD pipeline so that the tests are run automatically whenever changes are made to the codebase.
* E2E test the functionalities of this Epic

### User Story 6: C4 Diagrams

As a software engineer, I want to create C4-diagrams for our software project, so that I can easily communicate the system architecture to other team members and stakeholders

**Acceptance Criteria:**
*  The C4-diagram should accurately reflect the current state of the software system architecture.

### User Story 7: Clean and well-documented code for easy maintenance and understanding.
As a software developer, I want clean and well-documented code so that I can easily understand it and maintain it in the future.

**Acceptance Criteria:**

* The code should follow best practices for naming conventions, indentation, and formatting.
* All code should have meaningful comments that explain its purpose and functionality.
* The code should be modular and easy to read, with clear separation of concerns.
* There should be no unused code or redundant comments.
* The documentation should be up-to-date, including the project overview, installation guidelines, APIs, and any other relevant information.
* The code should be tested thoroughly, with clear and concise test cases that cover all possible scenarios.
* The code should be peer-reviewed to ensure compliance with these requirements.

# Epic 3 - Results
The CV script can parse documents and returns the corresponding contents (stubbed or low accuracy). The backend validates the content and stores it in the database. The backend sends a corresponding success/failure message to the frontend, which the frontend displays to the user. The backend makes the scanned entries available to the frontend (CRUD).

### User Story 1: Receive feedback after scanning an exam cover page
As a user, I want to be able to scan an exam cover page and receive instant feedback regarding success / failure of the scanning process.

**Acceptance Criteria:**

* User is able to scan exam cover page
* User receives success / failure message after submitting an image
* E2E Frontend tests regarding user feedback are passed

### User Story 2: Review scanning results
As a user, I want to be able to review all scanned exam cover pages. 

**Acceptance Criteria:**

* User has access to a list-like webpage containing all scans for a certain exam
* User can choose between different exams which then leads to an overview of all scanned pages

### User Story 3: Availability of scanned data
As a frontend developer, I want to have access to all data related to already made scans

**Acceptance Criteria:**

* Backend provides a route which delivers exam data retrospectively
* Route is stable

### User Story 4: Clean and well-documented code for easy maintenance and understanding.
As a software developer, I want clean and well-documented code so that I can easily understand it and maintain it in the future.

**Acceptance Criteria:**

* The code should follow best practices for naming conventions, indentation, and formatting.
* All code should have meaningful comments that explain its purpose and functionality.
* The code should be modular and easy to read, with clear separation of concerns.
* There should be no unused code or redundant comments.
* The documentation should be up-to-date, including the project overview, installation guidelines, APIs, and any other relevant information.
* The code should be tested thoroughly, with clear and concise test cases that cover all possible scenarios.
* The code should be peer-reviewed to ensure compliance with these requirements.

# Epic 5 - Settings & Export
Settings are added in the frontend. Incorrect entries can be corrected from the frontend. The backend saves corrections. The exam entries are displayed as a list in the frontend. It is also possible to determine for which examination the scans are uploaded.The backend can generate an Excel file from the entries for a check. 

### User Story 1: Edit scores manually and retrospectively
As a user, I want to be able to manually edit the exam task scores in digital format.

**Acceptance Criteria:**

* User has access to input fields containing the scores
* User is able to edit & update these scores manually

### User Story 2: View the scans retrospectively
As a user, I want to be able to view all scans retrospectively and to view the image made once again.

**Acceptance Criteria:**

* User has access to images representing the scans
* User can download these images
* Images are stored in a list-like view which contains all scanned cover pages

### User Story 3: Export data into excel
As a user, I want to export all scanned data into an excel file

**Acceptance Criteria:**

* User can export data with one simple click
* Export works stable and for all different kinds of score combinations correctly

# Epic 6 - Closing
Finalize technical report, bug fixes, user tests