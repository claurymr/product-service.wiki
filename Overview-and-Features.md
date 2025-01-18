## Overview
The Product Service is a RESTful API designed to manage product entries and their price history. It provides endpoints to create, read, update, and delete product data, as well as read product price history. 

This solution uses Docker for containerization, making it easy to run on macOS, Linux, and Windows.

## Features
- Create new products
- Retrieve product details by Id
- Update existing products
- Delete products
- List all products
- List products by category
- List price history of products

## API Endpoints

### Create a Product
- **URL:** `/products`
- **Method:** `POST`
- **Authorization:** `Bearer`
- **Request Body:**
    ```json
    {
        "name": "Product Name",
        "description": "Product Description",
        "price": 100.00,
        "category": "Category Name",
        "sku": "Sku Code"
    }
    ```
- **Response: 201 Created**
    ```Guid
    "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"
    ```

### Get All Products
- **URL:** `/products`
- **Method:** `GET`
- **Authorization:** `Bearer`
- **Response: 200 Ok**
    ```json
    [
        {
            "id": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
            "name": "Product Name",
            "description": "Product Description",
            "price": 100.00,
            "currency": null,
            "category": "Category Name",
            "sku": "Sku Code"
        },
        {
            "id": 2,
            "name": "Another Product",
            "description": "Another Description",
            "price": 200.00,
            "currency": null,
            "category": "Category Name",
            "sku": "Sku Code"
        }
    ]
    ```

### Get a Product by Id
- **URL:** `/products/{id}`
- **Method:** `GET`
- **Authorization:** `Bearer`
- **Response: 200 Ok**
    ```json
    {
        "id": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
        "name": "Product Name",
        "description": "Product Description",
        "price": 100.00,
        "currency": null,
        "category": "Category Name",
        "sku": "Sku Code"
    }
    ```

### Get a Product by Category
- **URL:** `/products/categories/{category}`
- **Method:** `GET`
- **Authorization:** `Bearer`
- **Response: 200 Ok**
    ```json
    {
        "id": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
        "name": "Product Name",
        "description": "Product Description",
        "price": 100.00,
        "currency": null,
        "category": "Category Name",
        "sku": "Sku Code"
    }
    ```

### Update a Product
- **URL:** `/products/{id}`
- **Method:** `PUT`
- **Authorization:** `Bearer`
- **Request Body:**
    ```json
    {
        "name": "Updated Product Name",
        "description": "Updated Product Description",
        "price": 150.00,
        "category": "Category Name",
        "sku": "Sku Code"
    }
    ```
- **Response: 204 NoContent**


### Get Price History by Product Id
- **URL:** `/pricehistories/{productId}`
- **Method:** `GET`
- **Authorization:** `Bearer`
- **Response: 200 Ok**
    ```json
    [
        {
            "id": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
            "productId": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
            "productName": "Product Name",
            "productSku": "Sku Code",
            "oldPrice": 90.00,
            "newPrice": 100.00,
            "currency": "USD",
            "action": "Increased",
            "timestamp": "2023-10-01T12:00:00Z"
        },
        {
            "id": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
            "productId": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
            "productName": "Another Product",
            "productSku": "AnotherSkuCode",
            "oldPrice": 180.00,
            "newPrice": 200.00,
            "currency": "USD",
            "action": "Increased",
            "timestamp": "2023-10-02T12:00:00Z"
        }
    ]
    ```

### Delete a Product
- **URL:** `/products/{id}`
- **Method:** `DELETE`
- **Authorization:** `Bearer`
- **Response: 204 NoContent**
