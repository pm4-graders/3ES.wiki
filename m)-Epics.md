# Epic 2 - Basic flow from Scanner to CV-Script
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


# Epic 3 - Results Parsing
The CV script can parse documents and returns the corresponding contents (stubbed or low accuracy). The backend validates the content and stores the content in the database. The backend sends a corresponding success/failure message to the frontend, which the frontend displays to the user.

# Epic 4 - Entries management
The backend makes the scanned entries available to the frontend (CRUD).
These are displayed as a list in the frontend. It is also possible to determine for which examination the scans are uploaded.

CV script improves...

# Epic 5 - Manage Settings and generate Excel
Settings are added in the frontend. Incorrect entries can be corrected from the frontend. The backend saves corrections. The backend can generate an Excel file from the entries for a check.

# Epic 6 - Finish
Finalise technical report, bug fixes, user tests