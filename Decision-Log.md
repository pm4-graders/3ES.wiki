In the following, the most notable and important decisions the project team has taken are recorded chronologically:

<details>
  <summary>2023-03-24 - Branching</summary>
 
  ---
  # Branching
  ## Context and Problem Statement
  With many engineers working in the same code-base, it's important to have a strategy for how individuals work together, thus a decision has to be made 
  how the development workflow will look like and how branches are created, removed and merged.
  ## Considered Options
  * Trunk-based Development
  * Continuous Integration
  * Feature Branches
  ## Decision Outcome
  Chosen option: **Feature Branches**, because 
  in feature branch development, individual engineers or teams of engineers do not merge their branch until a feature is complete. By working on a 
  separate branch, developers can avoid breaking the main development branch, reducing the risk of conflicts and bugs. In addition, feature branching 
  allows developers to work on different features and issues simultaneously without interfering with each other's work. This approach enables greater 
  flexibility and can result in faster feedback and higher productivity. Finally, by isolating new features on separate branches, developers can test and 
  validate changes in a controlled environment, reducing the risk of affecting other parts of the codebase.
  
  ---
</details>

<details>
  <summary>2023-03-24 - Repository Structure</summary>

  ---
  # Repository Structure 
  ## Context and Problem Statement
  Because the project at hand will be made up from different subparts like frontend, backend and cv algorithms, the decision must be made if these subparts 
  should be separated into their individual repositories or if all components should be developed and maintained in a single repository.
  ## Considered Options
  * One single repository
  * Three separate repositories
  ## Decision Outcome
  Chosen option: **One single repository**, because 
  this will heavily simplify the development and especially the testing workflow. Different team members will work on different subparts of the project 
  and a variety of repositories makes it more difficult to let the subcomponents communicate with each other when progress is not equal among the 
  repositories.

  ---
</details>

<details>
  <summary>2023-03-09 - Backend Technology</summary>

  ---
  # Backend Technology 
  ## Context and Problem Statement
  A main technology has to be chosen for the backend part of the application.
  ## Considered Options
  * PHP Symfony
  * PHP Laravel
  * PHP Slim
  * ExpressJS
  * Ruby on Rails
  * Python Flask
  * Java Spring
  ## Decision Outcome
  Chosen option: **Python Flask**, because 
  Python is a programming language all team members are familiar with.

  ---
</details>

<details>
  <summary>2023-03-09 - Database Technology</summary>

  ---
  # Database Technology 
  ## Context and Problem Statement
  A main technology has to be chosen for the database of the application.
  ## Considered Options
  * PostgreSQL
  * MySQL
  * MariaDB
  * MSQL
  * SQLite
  * NoSQL Solutions
  ## Decision Outcome
  Chosen option: **SQLite**, because 
  the application does neither need concurrent operations nor stored procedures or any other heavily complex database functionality. Instead, attributes 
  like portability, low overhead, extensibility and the ease of use have made the difference for this decision. The project at hand targets a small, 
  lightweight application, which is why a lightweight database solution seems to be an excellent fit.  

  ---
</details>

<details>
  <summary>2023-03-09 - Frontend Technology</summary>

  ---
  # Frontend Technology 
  ## Context and Problem Statement
  A main technology has to be chosen for the frontend part of the application.
  ## Considered Options
  * React
  * Angular
  * VueJS
  * Svelte
  * jQuery
  ## Decision Outcome
  Chosen option: **VueJS**, because 
  for this technology, there is already professional know-how and experience available in the team

  ---
</details>

<details>
  <summary>2023-03-09 - Computer Vision Technology</summary>

  ---
  # Computer Vision Technology 
  ## Context and Problem Statement
  A main technology has to be chosen for the computer vision part of the application.
  ## Considered Options
  * OpenCV
  * SimpleCV
  * TensorFlow
  * Keras
  * Matlab
  ## Decision Outcome
  Chosen option: **TensorFlow**, because 
  it is the most all-encompassing library regarding machine learning, neural networks and computer vision.

  ---
</details>

<details>
  <summary>2023-03-02 - Project Management Tool</summary>

  ---
  # Project Management Tool 
  ## Context and Problem Statement
  To execute a project successfully, project management tools are needed to track issues and progress and to distribute work among team members.
  ## Considered Options
  * GitHub Projects
  * Trello
  * ClickUp
  * Nifty
  ## Decision Outcome
  Chosen option: **GitHub Project**, because 
  this tool provides an amazing kanban board which perfectly aligns with the content of the module "Software Project 4". In addition, GitHub Projects is 
  linkable with GitHub repositories and corresponding project issues. Both arguments are reason enough to give GitHub the go-ahead.

  ---
</details>
