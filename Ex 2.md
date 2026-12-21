# EXPERIMENT 2
 
## Study on Node.js, MongoDB, Express.js and Angular – Installation Process, Purpose and Connection in Web Development
 
### 1. Aim

To study the installation process, purpose and working of Node.js, MongoDB, Express.js and Angular, and understand how these technologies are connected in full stack web development.
 
### 2. Introduction

The MEAN stack is a popular full stack JavaScript technology stack used to develop dynamic web applications.
 
MEAN stands for:

- M – MongoDB

- E – Express.js

- A – Angular

- N – Node.js
 
These technologies work together to develop complete web applications.
 
### 3. Installation Process
 
**1. Node.js**
 
Purpose:

Node.js is a JavaScript runtime environment that allows JavaScript code to execute outside a web browser. It is mainly used for server-side development.
 
Installation:

1. Visit https://nodejs.org/

2. Download the suitable version of Node.js.

3. Run the installer and complete the installation.

4. Open the terminal and verify the installation.
 
Commands:

```bash

node -v

npm -v

```
 
**2. MongoDB**
 
Purpose:

MongoDB is a NoSQL database that stores data in flexible, JSON-like documents. It is used to store and manage application data.
 
Installation:

1. Visit https://www.mongodb.com/try/download/community

2. Download MongoDB Community Server for Windows.

3. Run the installer.

4. Complete the installation and configure the database service.

5. MongoDB Compass can also be installed to view and manage databases graphically.
 
MongoDB Atlas is another option that provides cloud-based database hosting.
 
**3. Express.js**
 
Purpose:

Express.js is a lightweight web framework for Node.js. It is used to create servers, handle HTTP requests, define routes and develop REST APIs.
 
Installation:

1. Create a project folder.

2. Open the folder in Visual Studio Code.

3. Open the terminal.

4. Initialize a Node.js project.

5. Install Express.js.
 
Commands:

```bash

mkdir express-project

cd express-project

npm init -y

npm install express

```
 
**4. Angular**
 
Purpose:

Angular is a frontend web development framework used to build dynamic, interactive and single-page web applications.
 
Installation:

1. Install Node.js and npm.

2. Open the terminal.

3. Install Angular CLI.

4. Create a new Angular project.

5. Run the application.
 
Commands:

```bash

npm install -g @angular/cli

ng version

ng new my-angular-app

cd my-angular-app

ng serve --open

```
 
### 4. How These Technologies Connect in Web Development
 
The four technologies work together as follows:
 
1. Angular creates the frontend interface that users interact with.

2. Angular sends HTTP requests to the backend.

3. Node.js provides the runtime environment for the backend.

4. Express.js handles requests and processes application logic.

5. Express.js communicates with MongoDB to store or retrieve data.

6. The backend sends the response to Angular.

7. Angular displays the received information to the user.
 
### 5. Architecture of MEAN Stack
 
```text

        USER

          |

          v

    ANGULAR FRONTEND

          |

       HTTP Request

          |

          v

    NODE.JS + EXPRESS.JS

       BACKEND SERVER

          |

          v

       MONGODB

        DATABASE

          |

       Data Response

          |

          v

    NODE.JS + EXPRESS.JS

          |

       HTTP Response

          |

          v

    ANGULAR FRONTEND

          |

          v

    DISPLAY TO USER

```
 
### 6. Advantages of MEAN Stack
 
- Uses JavaScript and TypeScript technologies across the stack.

- Supports dynamic web application development.

- MongoDB provides flexible data storage.

- Express.js simplifies backend development.

- Angular supports reusable components.

- Node.js supports asynchronous request handling.
 
### 7. Applications
 
- E-commerce websites.

- Online booking systems.

- Student management systems.

- Social networking websites.

- Real-time web applications.
 
### 8. Result
 
Thus, the installation process, purpose and connection of Node.js, MongoDB, Express.js and Angular in full stack web development were studied successfully.
Node.js — Run JavaScript Everywhere
Node.js® is a free, open-source, cross-platform JavaScript runtime environment that lets developers create servers, web apps, command line tools and scripts.
 
