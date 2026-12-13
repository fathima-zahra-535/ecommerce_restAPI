# E-Commerce REST API

A beginner-friendly E-Commerce REST API developed using Python and Flask. This project provides endpoints to retrieve, create, update, and delete product information.

## Technologies Used
- Python
- Flask
- JSON
- REST API

## Features
- Retrieve all products
- Retrieve a product by ID
- Add new products
- Update existing products
- Delete products

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/products` | Retrieve all products |
| GET | `/products/{product_id}` | Retrieve a product by ID |
| POST | `/products` | Create a new product |
| PUT | `/products/{product_id}` | Update a product |
| DELETE | `/products/{product_id}` | Delete a product |

## Installation and Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/fathima-zahra-535/ecommerce_restAPI.git
   ```

2. Navigate to the project folder:
   ```bash
   cd ecommerce-api
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Run the application:
   ```bash
   python app.py
   ```

5. Open the API in your browser:
   `http://127.0.0.1:5000/products`

## Data Storage

Product information is stored in a local JSON file (`products.json`).

## Project Purpose

This project was developed as part of practical Python development training to gain experience in backend development and REST API operations.