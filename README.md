# Python API User Fetch Task

This is a simple Python script submitted for an internship assignment. 
The script fetches user data from a public API, parses the JSON response, and displays the results in a readable format.

## Task Description

The script performs the following actions:
* Fetches a list of users from the `https://jsonplaceholder.typicode.com/users` endpoint.
* Loops through each user and displays their:
    * Name
    * Username
    * Email
    * City
* **Bonus Feature:** Filters the list to show only users whose city name starts with the letter 'S'.
* **Bonus Feature:** Includes error handling for API and network-related issues.

## How to Run

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/YourUsername/python-api-task.git](https://github.com/YourUsername/python-api-task.git)
    cd python-api-task
    ```

2.  **Install the required library:**
    The script uses the `requests` library.
    ```bash
    pip install requests
    ```

3.  **Run the script:**
    ```bash
    python your_script_name.py
    ```
