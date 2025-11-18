LLM CHATBOT APPLICATION README
=================================

This is a simple, containerized web application that serves a chatbot. It uses a Flask backend to host a Hugging Face 'transformers' model.


---
TECHNOLOGIES USED
---
* **Backend:** Flask
* **ML Model:** Hugging Face 'transformers' (specifically "facebook/blenderbot-400M-distill")
* **Containerization:** Docker
* **Base Image:** Python 3.10

---
REQUIREMENTS
---
* Python 3.10
* pip (for local installation)
* Docker (for containerized installation)


---
HOW TO RUN THE APPLICATION
---
You can run this application either directly on your local machine using Python or as a Docker container.

**OPTION 1: Running Locally with Python**

1.  **Create a Virtual Environment:**
    (Recommended)
    ```
    python3 -m venv venv
    source venv/bin/activate   # On Windows, use: venv\Scripts\activate
    ```

2.  **Install Dependencies:**
    Install all required packages from the requirements file.
    Install all required packages from the requirements file.
    ```
    pip install -r requirements.txt
    ```

3.  **Run the Application:**
    The Flask app will start on port 5000 by default.
    ```
    python app.py
    ```

4.  **Access the App:**
    Open your web browser and go to: `http://localhost:5000`


**OPTION 2: Running with Docker**

1.  **Build the Docker Image:**
    From the root directory (where the `Dockerfile` is), run:
    ```
    docker build -t llm-chatbot-app .
    ```

2.  **Run the Docker Container:**
    This command runs the container and maps your local port 5000 to the container's exposed port 5000.
    ```
    docker run -p 5000:5000 llm-chatbot-app
    ```

3.  **Access the App:**
    Open your web browser and go to: `http://localhost:5000`


---
ENDPOINTS
---
* **`GET /`**:
    * Serves the main `index.html` chat interface.

* **`POST /chatbot`**:
    * The main API endpoint for the chatbot.
    * It expects a JSON payload with a "prompt" key: `{"prompt": "Hello, how are you?"}`
    * It returns the model's text response.