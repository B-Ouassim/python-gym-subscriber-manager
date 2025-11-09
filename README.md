# Gym Subscriber Management System 🧑‍💻

A comprehensive command-line application developed in Python using Object-Oriented Programming (OOP) principles to manage a list of gym subscribers. It features a robust structure with data encapsulation, data validation, and a full set of management tools.

## ✨ Features

The system allows the administrator to perform the following operations via a main menu interface:

1.  **Add a Subscriber:** Create a new subscriber record, automatically assigning a unique `code`.
2.  **Search for a Subscriber:** Retrieve details using the unique subscriber code.
3.  **List of Subscribers:** Display the details of all current subscribers.
4.  **Total Price:** Calculate and display the cumulative price (revenue) from all current subscriptions.
5.  **Remove a Subscriber:** Delete a subscriber by their first name and automatically adjust the codes of all subsequent subscribers to maintain sequence.
6.  **Update Subscriber Information:** Modify details (name, age, height, weight, price) for an existing subscriber by searching for their first name.
7.  **Data Validation:** Implements checks for minimum `age` (>= 15), minimum `price` (>= 200), and minimum length for names.

## 📁 Project Structure

The application is structured across three primary Python files:

| File | Class/Role | Description |
| :--- | :--- | :--- |
| `subscriber.py` | `Subscriber` Class | Defines the blueprint for a gym subscriber, including attributes, properties (`@property`), and setter methods with data validation. It uses `datetime` for the subscription date. |
| `gym.py` | `Gym` Class | Manages the list of `Subscriber` objects. This class holds the core logic for all data operations (add, search, remove, update, total price calculation). |
| `test.py` | Main Application | The entry point of the program. It sets up the initial gym and subscribers, defines the CLI functions (menu), and contains the main loop to run the application. |

## 🚀 Getting Started

### Prerequisites

You need a working installation of **Python 3**.

### Running the Application

1.  **Clone the repository** to your local machine:
    ```bash
    git clone [https://github.com/YourUsername/python-gym-subscriber-manager-oop.git](https://github.com/YourUsername/python-gym-subscriber-manager-oop.git)
    cd python-gym-subscriber-manager-oop
    ```
    (Replace `YourUsername` with your actual GitHub username)

2.  **Run the main script** from your terminal:
    ```bash
    python test.py
    ```

3.  **Note on Clear Screen:** The application uses `subprocess.run('cls', shell=True)` to clear the screen, which is effective primarily on **Windows** operating systems.

---

## 🧩 Other File

You also uploaded the simple Python number guessing game **`GuessTheNum_cpu_.py`**. You may want to consider creating a separate repository for your collection of Python games, or add this file to a sub-folder named `games/` within this project if you want to keep them together.
