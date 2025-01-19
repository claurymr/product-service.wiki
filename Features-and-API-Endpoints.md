## Features
- Create new products
- Retrieve product details by Id
- Update existing products
- Delete products
- List all products
- List products by category
- List price history of products

> The service will be available at `http://localhost:8080` or `https://localhost:8081`.

## API Endpoints

### Create Product
- **URL:** `/products`
- **Method:** `POST`
- **Authorization:** `Bearer`
- **Request Body:**
    ```json
    {
        "name": "string",
        "description": "string",
        "price": "decimal",
        "category": "string",
        "sku": "string"
    }
    ```
- **Response: 201 Created**
    ```Guid
    "uuid"
    ```

### Get All Products
- **URL:** `/products`
- **Method:** `GET`
- **Authorization:** `Bearer`
- **Response: 200 Ok**
    ```json
    [
        {
            "id": "uuid",
            "name": "string",
            "description": "string",
            "price": "decimal",
            "currency": null,
            "category": "string",
            "sku": "string"
        },
        {
            "id": "uuid",
            "name": "string",
            "description": "string",
            "price": "decimal",
            "currency": null,
            "category": "string",
            "sku": "string"
        }
    ]
    ```

### Get Product by Id
- **URL:** `/products/{id}`
- **Method:** `GET`
- **Authorization:** `Bearer`
- **Response: 200 Ok**
    ```json
    {
        "id": "uuid",
        "name": "string",
        "description": "string",
        "price": "decimal",
        "currency": null,
        "category": "string",
        "sku": "string"
    }
    ```

### Get Product by Category
- **URL:** `/products/categories/{category}`
- **Method:** `GET`
- **Authorization:** `Bearer`
- **Response: 200 Ok**
    ```json
    {
        "id": "uuid",
        "name": "string",
        "description": "string",
        "price": "decimal",
        "currency": null,
        "category": "string",
        "sku": "string"
    }
    ```

### Update Product
- **URL:** `/products/{id}`
- **Method:** `PUT`
- **Authorization:** `Bearer`
- **Request Body:**
    ```json
    {
        "name": "string",
        "description": "string",
        "price": "decimal",
        "category": "string",
        "sku": "string"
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
            "id": "uuid",
            "productId": "uuid",
            "productName": "string",
            "productSku": "string",
            "oldPrice": "decimal",
            "newPrice": "decimal",
            "currency": "string",
            "action": "ActionType",
            "timestamp": "datetime"
        },
        {
            "id": "uuid",
            "productId": "uuid",
            "productName": "string",
            "productSku": "string",
            "oldPrice": "decimal",
            "newPrice": "decimal",
            "currency": "string",
            "action": "ActionType",
            "timestamp": "datetime"
        }
    ]
    ```
    #### ActionType
    - **Entry** = 0 = "entry"
    - **Increased** = 1 = "increased"
    - **Reduced** = 2 = "reduced"
    - **Exit** = 3 = "exit"

### Delete Product
- **URL:** `/products/{id}`
- **Method:** `DELETE`
- **Authorization:** `Bearer`
- **Response: 204 NoContent**


