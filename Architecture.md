# Architecture

The architecture of the developed system is described in this chapter, with its components illustrated in the following figure:

![General Architecture](https://github.com/BernardoFMF/surf-management-app/blob/main/docs/images_report/architecture.jpg)

The system is divided into two parts. The server is the major one, and it’s in charge of implementing the system’s logic, storing data, and providing an HTTP API that offers a set of capabilities to potential customers. The other part of the system’s is a web application that serves as a client for the server application, allowing users to interact with it via a graphical interface.

This technique was adopted in order to accommodate the possibility of numerous types of user engagement, such as mobile or desktop applications. Clients do not need to maintain knowledge about the system or implement its logic in this way because these pieces are already available in the server.

A web application was chosen for the creation of a client application because it is compatible with a simple browser, which is what most club members use. It also allows to have just one implementation for it to be compatible with any operating system or device.