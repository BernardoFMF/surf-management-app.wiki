# Architecture

The architecture of the developed system is described in this chapter, with its components illustrated in the following figure:

<div align="center" style="margin-bottom: 30px;">
    <div style="margin-bottom: 30px">
        <img src="https://github.com/BernardoFMF/surf-management-app/blob/main/docs/images_report/architecture.jpg" height="350px" alt="ESC logo" />    
    </div>
</div>


The system is divided into two parts. The server is the major one, and it’s in charge of implementing the system’s logic, storing data, and providing an HTTP API that offers a set of capabilities to potential customers. The other part of the system’s is a web application that serves as a client for the server application, allowing users to interact with it via a graphical interface.

This technique was adopted in order to accommodate the possibility of numerous types of user engagement, such as mobile or desktop applications. Clients do not need to maintain knowledge about the system or implement its logic in this way because these pieces are already available in the server.

A web application was chosen for the creation of a client application because it is compatible with a simple browser, which is what most club members use. It also allows to have just one implementation for it to be compatible with any operating system or device.

***

## Technologies

The server application, or backend, is an application that exposes a web API, and itwas developed using the Javascript programming language [4], the execution environmentNodeJS and uses the node-postgresmodule for database access as well as the Expressframework for HTTP requests. This API serves as the central point of contact for all clients, meaning that all clients (web, mobile, etc.) connect with the same server application.

Customers contact the different endpoints to access, change, or create the required resources, and here is also where all the system’s logic is implemented. An endpoint can be simplified as a pair consisting of a path and an HTTP method in which it the combination corresponds to a route in a server that will then carry out actions that correspond to its definition.

A PostgreSQL relational database was utilized to store the data for this application. This Database Management System (DBMS) was chosen because of past expertise with it and the simplicity with which it can be hosted on the Heroku platform.

The web application consists of a frontend application that aims to design a User Interface (UI) to access the resources made available by the backend. The client side was built with ReactJs, a framework that enables building high-performance responsive apps as it’s one of the most popular libraries for designing user interfaces. All views were designed using the Material-UI library to match design needs and industry standards.

This web application is an SPA (Single Page Application) [3], which means it just has one HTML document that renders different pages over the application’s lifespan, depending on the path specified or the user interaction. An SPA was chosen over an Multi Page Application because an SPA is faster since most of its resources are only loaded once.

To ensure well managed state of the frontend application, the use of a Redux store [14] was required, since Redux provides a subscription mechanism which can be used by any other code. That said, it is most useful when combined with a declarative view implementation that can infer the UI updates from the state changes, such as React or one of the similar libraries available.

Heroku was chosen as the platform to launch the app since it has built-in support for PostgreSQL based projects.