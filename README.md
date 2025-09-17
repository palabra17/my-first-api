My First FastAPI Server
This project is a simple, lightweight REST API server built with Python using the FastAPI framework. It serves as a beginner-friendly introduction to building web services, handling HTTP requests, and managing data with a basic, in-memory database.

The purpose of this project is to demonstrate foundational skills in backend development, including API design, request handling, and code organization.

Features 
Create Notes: Send a POST request to /notes/ to add new notes.

List Notes: Send a GET request to /notes/ to retrieve all stored notes.

Interactive Documentation: The server automatically generates interactive API documentation at the /docs endpoint, making it easy to test and understand the available endpoints.

Technologies Used 
Python: The core programming language.

FastAPI: A modern, fast, and high-performance web framework for building APIs.

Uvicorn: A lightning-fast ASGI server that runs the FastAPI application.

How to Run the Project 
Clone the repository:

Bash

git clone https://github.com/your-username/my-first-fastapi-server.git
cd my-first-fastapi-server
Set up the environment:

Bash

python -m venv venv
# On Windows:
.\venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
Install dependencies:

Bash

pip install "fastapi[all]" uvicorn
Run the server:

Bash

uvicorn main:app --reload
The server will now be running at http://127.0.0.1:8000.

How to Use the API 
Once the server is running, open your web browser and navigate to http://127.0.0.1:8000/docs to access the interactive API documentation. You can use the interface there to test all the available endpoints.
