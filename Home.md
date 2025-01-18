# Product Service

Welcome to the Product Service Wiki!

## Overview
The Product Service is a RESTful API designed to manage product entries and their price history. It provides endpoints to create, read, update, and delete product data, as well as read product price history. 

This solution uses Docker for containerization, making it easy to run on macOS, Linux, and Windows.

> **Warning:** This solution is part of the Inventory Management System and should be ran together with the rest of the services. The whole system is composed of the following components:
> - [API Gateway](https://github.com/claurymr/store-api) <--- Complete setup instructions can be found here (in Wiki).
> - [Inventory Auth Service](https://github.com/claurymr/inventory-auth-service)
> - [Product Service](https://github.com/claurymr/product-service) (this repository)
> - [Inventory Service](https://github.com/claurymr/inventory-service)

The service will be available at `http://localhost:8080` or `https://localhost:8081`.
