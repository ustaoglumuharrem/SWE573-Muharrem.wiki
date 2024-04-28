# MVP REPORT
## What is done(related to Requirements and infrastructure)?

### Completed Work (Requirements and Infrastructure):
* User Registration: Users can register to the system by providing their information.
* User Login: Users can log in to the system using the credentials they registered with.
* Profile Creation: Users have the ability to create and customize their profiles.
* Community Creation: Users can create their own communities within the system.
* Template Selection: Users can choose templates for how their community's content will be displayed.

User Requirements
* The user shall be able to create a profile by providing nickname,about:description,title/profession and photo of self.
* The user shall be able to register by providing a unique username and a unique password.
* When the user signs up the system, the system shall be able to allow users to visit public communities.
* The user shall be able to create a community by providing a unique name description,type(public/private) and privacy policy.
* The user shall be able to update a self created community by providing a unique name description,type(public/private) and privacy policy.
* The user shall be able to be anonymous
* The user shall be able to use post template of the joined community.


## Infrastructure

![infra drawio](https://github.com/ustaoglumuharrem/SWE573-Muharrem/assets/55581283/1c9917c9-ec6a-4aac-a6ee-e92ee587aaf0)





## Reflection about
### Implementation
In my project, I use the Model-View-Template pattern, which is a core architectural concept in Django.I start by defining the models, which involve setting up the data structures that will store all the necessary information in the database. These models are Python classes that Django uses to create database tables. Each model represents a specific set of data and includes fields that define the type of each piece of data, such as integers, strings, or dates. I ensure that each model accurately reflects the data requirements of my application. Once my models are set up, I move on to the views. In this part of the project, I write Python functions or classes that handle the business logic of my application. Each view retrieves data from the models based on the incoming web request and then processes that data to produce the appropriate output. I make decisions in the views about what data gets sent to the templates and often implement any necessary calculations or transformations here. Finally, I work on the templates. These are HTML files that also include Django's templating language, which allows me to add dynamic data into a static webpage. In the templates, I structure the HTML to present the data in a user-friendly format. I use placeholders within the templates that get replaced with actual data when a page is rendered. This separation allows me to easily adjust the look and feel of the web application without modifying the underlying business logic.

### Management Decision

![Başlıksız Diyagram-Sayfa -2 drawio](https://github.com/ustaoglumuharrem/SWE573-Muharrem/assets/55581283/17999108-e61a-4a64-8e8f-d982d36c6d04)


Initially, my system architecture strategy prioritized establishing the database first, followed by completing the backend, and then focusing on the frontend. However, I adjusted this approach to demonstrate some functional aspects of the system earlier, aligning with the MVP (Minimum Viable Product) goals. Additionally, I began developing the system using Django Rest Framework for the backend and React for the frontend. Significant progress has been made on the backend, which is evident from the main branch on GitHub. However, transitioning to frontend development with React proved challenging due to my limited experience in that area. This led to a substantial time loss, prompting me to reconsider and ultimately revise my infrastructure approach.



### Midcourse interventions

As part of the midcourse interventions for my project, I've decided on an infrastructure that leverages the Model-View-Template (MVT) pattern, allowing for a modular development approach. The process will progress module by module, starting with user registration, which is already completed. Subsequent modules will be developed in the following order: community, post, comment, notification, and search.


