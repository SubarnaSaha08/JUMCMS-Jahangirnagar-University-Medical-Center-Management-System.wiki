# What does Software Design Pattern mean?


# Model View Controller (MVC)
## Author
``Subarna Saha``, ``Shabrina Akter Shahana``

## Introduction
A popular software architecture pattern that divides an application into three interrelated components - Model, View, and Controller - is called the **Model-View-Controller (MVC)** design pattern. Because the concerns are separated, it is simpler to design, test, and maintain the program because each component can develop alone without being tightly coupled to other features. Nowadays, MVC is widely used in desktop software, mobile apps, and web applications. It was first developed for desktop applications.

## Overview of MVC Components
![MVC_design_pattern](Resources/Images/MVC_design_pattern.png)

### Model
The application's business logic or essential data are represented by the model. It oversees the system's logic, rules, and data directly. Since the Model is not dependent on the user interface (UI), modifications made to the UI will not have an impact on how the Model handles data.
#### Responsibilities:
Manage the application's data.
Handle business logic and database interaction.
Notify the View of any changes to the data.
#### Example:
In an e-commerce app, the Model would manage data related to products, orders, and users. It may handle CRUD operations (Create, Read, Update, Delete) and business logic like calculating prices.
### View
The View represents the presentation layer of the application. It is responsible for rendering the data from the Model in a format suitable for interaction by the user. The View listens to updates from the Model and reflects those updates by refreshing the user interface accordingly.
#### Responsibilities:
Display data to the user.
Update UI when notified by the Model.
Do not handle business logic.
#### Example:
In a blogging platform, the View could be a webpage that displays the content of blog posts, comments, and user profiles, updating dynamically as the data changes.

### Controller
The Controller acts as an intermediary between the Model and the View. It processes user input, manipulates the Model, and updates the View accordingly. The Controller retrieves the data from the Model and sends it to the View for presentation.
#### Responsibilities:
Handle user input (e.g., clicking a button, submitting a form).
Update the Model based on input.
Decide which View to display in response to user actions.
#### Example:
In a social media app, when a user posts a comment, the Controller handles the input, updates the Model (adding the comment to the database), and refreshes the View to display the new comment.

## MVC Workflow
**User Input**: The user interacts with the View by performing an action, such as clicking a button or entering data in a form.

**Controller Processing**: The Controller receives the input from the View, processes the input, and decides what action to take. It may involve querying or updating the Model.

**Model Interaction**: If the Controller needs to modify data, it will interact with the Model, which performs the necessary operations (e.g., querying a database, performing calculations).

**View Update**: The Model notifies the View of any changes, and the View is updated to reflect the current state of the Model.

**Repeat**: The cycle repeats as the user continues interacting with the application.

## Advantages of MVC
- **Separation of Concerns**: By separating the application into three components, MVC promotes modularity. Each component (Model, View, and Controller) is independent, making it easier to manage, maintain, and test the application.
- **Reusability**: Since the View and Model are independent, the same Model can be reused for different Views. This makes it easy to implement multiple user interfaces (e.g., desktop, web, mobile) using the same business logic.
- **Maintainability**: Code changes in one component, such as UI updates, do not affect the other parts of the application. This makes maintaining and updating the application more manageable.
- **Parallel Development**: Multiple developers can work on different components of the application at the same time (e.g., one on the UI and another on the business logic).

## Disadvantages of MVC
- **Complexity**: The separation of concerns, while beneficial, can lead to complexity in small applications where the MVC structure may seem like over-engineering.

- **Overhead**: MVC introduces additional layers of abstraction, which may result in extra boilerplate code. Managing the communication between the Model, View, and Controller can add overhead.
- **Learning Curve**: For beginners, understanding the interactions between the three components may be challenging, especially for new developers unfamiliar with design patterns.

## Compatibility of MVC with Django
The MVC design pattern is considered perfect for Django because Django inherently follows a very similar architectural pattern called MTV (Model-Template-View), which closely aligns with the principles of MVC. Here’s why MVC suits Django:

- ### Separation of Concerns
Django strictly adheres to the separation of concerns, a key principle of MVC. In Django, the components are designed to manage different parts of the application independently, just like in MV:
Model: Handles the data and business logic. Django’s ORM (Object-Relational Mapping) allows you to define the data models and interact with databases without writing SQL.
Template (equivalent to the View in MVC): Manages how data is presented to the user. Templates in Django define the HTML structure and are responsible for displaying the data passed by the View.
View (equivalent to the Controller in MVC): Acts as a controller by handling user requests, interacting with the Model, and returning the appropriate template response to the user.
- ### Modular Structure
Django, following an MVC-like structure, makes the application modular. Developers can easily:
Change or update the user interface (Template) without altering the data or business logic (Model).
Modify the data layer (Model) without affecting the user interface (Template). 
Improve or extend business logic (View) independently of the rest of the system.
This makes Django ideal for building scalable, maintainable applications.

- ### URL Routing in Views
In Django, Views handle the logic associated with user requests. URL routing maps URLs to specific view functions (which act as controllers in MVC), making it easy to manage how data flows in response to different user actions.

- ### Built-in Admin Interface
Django's admin interface is directly tied to the Model component, making it easy to interact with the database without manually writing data management views. This tight coupling between the Model and the interface is a perfect example of how Django uses the principles of MVC for efficient management of data.

## References
[MVC Design Pattern](https://www.geeksforgeeks.org/mvc-design-pattern/)

# Command Query Responsibility Segregation (CQRS)


# Entity Boundary Control (EBC)

The **Entity-Boundary-Control (EBC)** pattern is an architectural pattern primarily used in object-oriented design to improve the separation of concerns in software systems. It is widely used in business applications to structure components for maintainability, scalability, and testing. This pattern divides the system into three main components: **Entities, Boundaries, and Controllers**.

Here’s a breakdown of the EBC pattern:

## Entities:

* Entities represent the core business logic or data structures of the system. They encapsulate data and behavior related to the business domain.  
* They typically don't depend on other system components like user interfaces or databases.  
* Examples: Customer, Order, Product, etc.

## Boundaries:

* Boundaries are responsible for handling interactions between the system and external actors (such as users or other systems).  
* They define how data enters and leaves the system. This can be through APIs, user interfaces, or any external input/output mechanisms.  
* Boundaries are often designed to shield the core entities from external complexities.  
* Examples: UI forms, REST controllers, API gateways, etc.

## Controllers:

* Controllers manage the flow of the application by coordinating interactions between entities and boundaries.  
* They contain logic for invoking operations on entities and handling responses to boundaries.  
* Controllers should not contain business logic themselves but delegate to entities or services.  
* Examples: Business logic controllers, service controllers, or workflow engines.

## Pros

* **Less Coupling:** Components don’t depend on each other directly, making it easier to change or fix parts of the system without affecting everything else.  
    
* **Easier to Expand:** You can add new features or components without disrupting the existing ones.  
    
* **Flexible:** You can easily add or change how events are handled without messing with the main logic of the application.  
    
* **Works in the Background:** Events can be processed without making the user wait, which can make the app feel faster.  
    
* **Clear Flow:** The way data and actions move through the system can be easier to follow, especially in complex setups.

## Cons

* **More Complex:** Setting up an event system can make the overall system more complicated, especially for smaller projects.  
    
* **Harder to Debug:** It can be tough to track down issues since events might not follow a straightforward path.  
    
* **Extra Work:** Sometimes, handling events can slow things down a bit, depending on how it's set up.  
    
* **Too Many Events:** If not designed well, you might end up with too many events, which can make the system confusing.  
    
* **Dependency on Events:** Even though components are loosely connected, they might still rely too much on specific events, which can limit flexibility.



# Decision about selection of design pattern



