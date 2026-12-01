# Firebase Notification Manager – Topic Notifications

A Flask-based web application that integrates **Firebase Cloud Messaging (FCM)** with **MySQL** to send push notifications to devices subscribed to specific Firebase topics.

The application provides a simple web interface where users can retrieve available topics, compose notification titles and messages, and send notifications through Firebase Cloud Messaging. Notification details are also recorded in the MySQL database.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [How the Application Works](#how-the-application-works)
- [Database Integration](#database-integration)
- [Firebase Integration](#firebase-integration)
- [Prerequisites](#prerequisites)
- [Installation and Setup](#installation-and-setup)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [Application Routes](#application-routes)
- [Security Considerations](#security-considerations)
- [Troubleshooting](#troubleshooting)
- [Future Improvements](#future-improvements)

---

## Project Overview

Firebase Notification Manager – Topics is designed to simplify sending push notifications to groups of devices using Firebase topics.

Firebase Cloud Messaging allows application devices to subscribe to topics. A notification sent to a topic can then be delivered to the devices subscribed to that topic.

This project provides a centralized interface to:

1. Retrieve available topic names from a MySQL database.
2. Select a topic from a dropdown list.
3. Compose a notification title and message.
4. Send the notification using Firebase Admin SDK.
5. Record notification details in the database.

The project combines Flask, Python, MySQL, HTML, CSS, JavaScript, and Firebase Cloud Messaging.

---

## Features

### 1. Topic Selection

- Retrieve available topic names from the MySQL `Topics` table.
- Display the available topics in a dropdown.
- Select the topic that should receive the notification.

### 2. Notification Composition

- Enter a custom notification title.
- Enter a notification message.
- Select a topic before sending.
- Validate that all required fields are provided.

### 3. Firebase Cloud Messaging

- Integrate Firebase Admin SDK with the Flask backend.
- Create Firebase notification messages.
- Send notifications to selected Firebase topics.
- Receive a Firebase message ID when a send operation succeeds.

### 4. Notification Logging

- Store notification details in MySQL.
- Record the topic name, notification title, message body, and timestamp.
- Convert timestamps from GMT to Indian Standard Time (IST) before storing them.

### 5. Web Interface

- Display available topics.
- Provide input fields for notification titles and messages.
- Enable the send button when the required fields are filled.
- Display errors and sending results through browser console messages.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming language |
| Flask | Web application framework |
| Firebase Admin SDK | Firebase integration |
| Firebase Cloud Messaging | Push notification delivery |
| MySQL | Database |
| MySQL Connector | Python-to-MySQL connectivity |
| HTML | Web page structure |
| CSS | Frontend styling |
| JavaScript | Frontend interactions and API requests |
| pytz | Timezone conversion |
| Visual Studio Code | Development environment |
| MySQL Workbench | Database management |
| Postman | Optional API testing |

---

## Project Structure

```text
NotificationManager-Topics/
│
├── database/
│   └── db.py
│
├── routers/
│   └── notifications.py
│
├── static/
│   ├── styles.css
│   └── images/
│
├── templates/
│   └── index.html
│
├── app.py
├── config.py
├── notifier.cfg
├── requirements.txt
├── .gitignore
└── README.md
```

### File Descriptions

**`app.py`**

The main entry point of the Flask application.

Responsibilities:

- Create the Flask application.
- Configure the application.
- Import the notification blueprint.
- Register the blueprint.
- Start the Flask development server.

**`config.py`**

Handles configuration and Firebase initialization.

Responsibilities:

- Read database configuration from `notifier.cfg`.
- Initialize Firebase Admin SDK using service-account credentials.
- Create the database configuration dictionary.
- Make database connection details available to other modules.

**`notifier.cfg`**

Stores database configuration settings, such as:

- Database host.
- Database port, if configured.
- Database username.
- Database password.
- Database name.

Actual credentials should be supplied locally and must not be committed to GitHub.

**`database/db.py`**

Contains database-related operations.

Main functions:

- `get_topics()` – Retrieves topic names from the MySQL `Topics` table.
- `log_notification()` – Inserts notification details into the `TopicsLogs` table.

**`routers/notifications.py`**

Contains the Flask notification blueprint and application routes.

Responsibilities:

- Render the main notification page.
- Retrieve available topics.
- Handle logout.
- Receive notification requests.
- Send notifications using Firebase Cloud Messaging.
- Return success or error responses.

**`templates/index.html`**

Contains the main web interface.

It provides:

- Topic dropdown.
- Notification title input.
- Notification message input.
- Send notification button.
- JavaScript logic for fetching topics and submitting notification requests.

**`static/`**

Contains frontend resources such as CSS stylesheets and images used by the web interface.

**`requirements.txt`**

Lists the Python dependencies required to run the application.

---

## How the Application Works

The application follows a simple frontend-backend-database architecture.

```text
             Administrator
                   |
                   v
             Web Interface
             HTML / CSS / JS
                   |
                   v
              Flask App
                   |
          +--------+---------+
          |                  |
          v                  v
     MySQL Database     Firebase Admin SDK
          |                  |
          v                  v
    Retrieve Topics     Firebase Cloud
    Store Logs          Messaging
                             |
                             v
                     Topic Subscribers
                             |
                             v
                    Push Notifications
```

### Notification Sending Workflow

1. The user opens the notification web page.
2. The frontend sends a request to the Flask backend to retrieve available topics.
3. The backend calls `get_topics()` from `database/db.py`.
4. The database function retrieves topic names from the MySQL `Topics` table.
5. The frontend displays the topics in a dropdown.
6. The user selects a topic and enters a notification title and message.
7. JavaScript sends the notification details to the `/send_notification` endpoint.
8. Flask validates the required fields.
9. Firebase Admin SDK creates and sends a notification message to the selected topic.
10. The application records the notification details in the `TopicsLogs` table.
11. The backend returns a JSON response to the frontend.

---

## Database Integration

The application uses MySQL to retrieve topic names and maintain notification logs.

### 1. Topics Table

The application expects a table named `Topics`.

The `get_topics()` function executes:

```sql
SELECT topic_name FROM Topics;
```

The retrieved topic names are returned to the frontend and displayed in the topic dropdown.

### 2. TopicsLogs Table

The application stores notification details in a table named `TopicsLogs`.

The logging operation inserts the following fields:

| Column | Description |
|---|---|
| `topic_name` | Firebase topic receiving the notification |
| `title` | Notification title |
| `messageBody` | Notification message |
| `timestamp` | Notification logging timestamp |

The application converts the current GMT time to `Asia/Kolkata` before inserting the timestamp.

**Note:** The database tables must exist before running the application. The repository's Python code expects these tables to be available in the configured database.

---

## Firebase Integration

The project uses the Firebase Admin SDK to send push notifications.

### Firebase Setup

1. Open the [Firebase Console](https://console.firebase.google.com/).
2. Create a Firebase project or select an existing project.
3. Open Project Settings.
4. Navigate to the Service Accounts section.
5. Generate a Firebase Admin SDK private key.
6. Download the service-account JSON file.
7. Store the file securely on your local machine.
8. Configure the application to use the correct JSON file path.

### Topic-Based Messaging

The application creates a Firebase message using:

- Notification title.
- Notification body.
- Topic name.

The message is sent using Firebase Admin SDK:

```python
message = messaging.Message(
    notification=messaging.Notification(
        title=title,
        body=message_body,
    ),
    topic=topic_name,
)

response = messaging.send(message)
```

Firebase handles delivery to devices subscribed to the selected topic.

**Important:** Adding a topic name to the MySQL `Topics` table does not automatically subscribe devices to that topic. The mobile or client application must subscribe devices using Firebase topic subscription functionality.

---

## Prerequisites

Install or configure the following before running the project:

1. Python 3.
2. MySQL Server.
3. MySQL Workbench (recommended).
4. A Firebase project.
5. Firebase Cloud Messaging enabled.
6. Firebase Admin SDK service-account credentials.
7. Git.
8. Visual Studio Code or another Python IDE.

You should also have a MySQL database containing the `Topics` and `TopicsLogs` tables expected by the application.

---

## Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/M-Kavya1505/NotificationManager-Topics.git
```

Navigate into the project directory:

```bash
cd NotificationManager-Topics
```

### Step 2: Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment.

**Windows:**

```bash
.venv\Scripts\activate
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

### Step 3: Install Dependencies

Run:

```bash
pip install -r requirements.txt
```

The project uses Flask, Firebase Admin SDK, MySQL Connector, and other listed dependencies.

The database module also imports `pytz`. If it is not already included in your requirements, install it:

```bash
pip install pytz
```

For reproducible installations, add `pytz` to `requirements.txt`.

### Step 4: Configure MySQL

1. Start your MySQL server.
2. Open MySQL Workbench.
3. Create a database for the application.
4. Create the required `Topics` and `TopicsLogs` tables.
5. Configure the database connection values in `notifier.cfg`.

Use your own database credentials. Do not copy credentials from another environment or commit them to GitHub.

### Step 5: Configure Firebase

1. Create or select a Firebase project.
2. Enable Firebase Cloud Messaging.
3. Generate a Firebase Admin SDK service-account JSON file.
4. Store the JSON file locally in a secure location.
5. Update the Firebase credential path used by `config.py`.

The current `config.py` contains a placeholder hard-coded path (`./XYZ`). Replace this implementation with the path to your own local credential file, or preferably load it from an environment variable.

Never commit the actual service-account JSON file.

---

## Configuration

### Database Configuration

The `notifier.cfg` file should contain the following structure:

```ini
[DEFAULT]

[DATABASE]
host=YOUR_DATABASE_HOST
user=YOUR_DATABASE_USERNAME
password=YOUR_DATABASE_PASSWORD
database=YOUR_DATABASE_NAME
```

Replace the placeholders with your local MySQL configuration.

If your MySQL setup requires a port, configure it consistently in the configuration file and the database connection code.

### Firebase Configuration

The Firebase Admin SDK must be initialized using the service-account JSON file generated from your Firebase project.

For example:

```python
from firebase_admin import credentials

cred = credentials.Certificate(
    "path/to/your/firebase-service-account.json"
)
```

Use your own local credential path. Do not commit the JSON file to the repository.

### Important Configuration Notes

- Do not publish database passwords.
- Do not publish Firebase private keys.
- Do not publish real Flask secret keys.
- Keep local configuration files out of Git.
- Use environment variables or a secure secrets-management system for production.

---

## Running the Application

After completing the installation and configuration steps, run the following command from the project root directory:

```bash
python app.py
```

The Flask development server will start.

Open the local application in your browser:

```text
http://127.0.0.1:5000/
```

The application should display the topic notification interface.

**Note:** The current application uses Flask debug mode. Debug mode is intended only for local development and must be disabled before production deployment.

---

## Application Routes

The application defines the following routes in `routers/notifications.py`.

| Route | HTTP Method | Purpose |
|---|---|---|
| `/` | GET | Displays the main notification page |
| `/get_topics` | GET | Retrieves available topic names |
| `/logout` | GET | Clears the current session |
| `/send_notification` | POST | Sends a notification to the selected Firebase topic |

### `/get_topics`

Retrieves topic names from the MySQL database and returns them as JSON.

### `/send_notification`

Accepts the following form fields:

- `title`
- `message`
- `topic`

It validates the required values, sends a Firebase topic notification, logs the notification details, and returns a JSON response.

---

## Security Considerations

Security is important because the application interacts with Firebase credentials and database connections.

### 1. Protect Firebase Credentials

Never commit Firebase service-account JSON files to a public repository.

If a real service-account private key has been exposed, revoke or rotate it through Google Cloud/Firebase.

### 2. Protect Database Credentials

Do not store actual database passwords in public configuration files or README documentation.

Use environment variables or a secure configuration-management solution.

If a database password has been committed publicly, change it immediately.

### 3. Protect the Flask Secret Key

Use a strong, randomly generated secret key.

Do not hard-code a real secret key in `app.py` or publish it in GitHub.

### 4. Disable Debug Mode in Production

The current application starts Flask with debug mode enabled.

Use a production-ready WSGI server and disable debug mode before deployment.

### 5. Secure Notification Endpoints

The notification-sending endpoint should require authentication and authorization before it is exposed to users.

Validate and sanitize all incoming notification data.

---

## Troubleshooting

### 1. Database Connection Error

Check:

- Whether MySQL Server is running.
- Whether the database exists.
- Whether the host and port are correct.
- Whether the username and password are valid.
- Whether the required tables exist.

### 2. Firebase Credential Error

Check:

- Whether the service-account JSON file exists.
- Whether the configured path is correct.
- Whether the JSON file belongs to the intended Firebase project.
- Whether the service account has the required permissions.

### 3. No Topics Displayed

Check:

- Whether the `Topics` table exists.
- Whether it contains topic records.
- Whether the database connection is successful.
- Whether the `/get_topics` endpoint returns the expected JSON response.

### 4. Notification Sending Error

Check:

- Whether Firebase Cloud Messaging is configured.
- Whether the selected topic name is valid.
- Whether devices are subscribed to that topic.
- Whether the Firebase Admin SDK was initialized successfully.

---

## Future Improvements

The project can be extended with the following features:

- Add secure administrator authentication.
- Add notification history and a dashboard.
- Display notification results directly on the web page instead of only in the browser console.
- Add scheduled notification delivery.
- Add notification retry handling.
- Add topic creation and management.
- Add improved request validation and error handling.
- Add logging and monitoring.
- Use environment variables for all sensitive configuration.
- Deploy using a production-ready WSGI server.

---

## Learning Outcomes

This project demonstrates practical implementation of:

- Python Flask application development.
- Flask Blueprints and route management.
- MySQL database connectivity.
- SQL queries using MySQL Connector.
- Firebase Admin SDK integration.
- Firebase Cloud Messaging.
- Topic-based push notifications.
- Frontend-backend communication using JavaScript Fetch API.
- JSON-based API responses.
- Timezone conversion using Python.
- Notification logging.

---

## Conclusion

Firebase Notification Manager – Topics provides a simple interface for sending push notifications to Firebase topic subscribers.

By integrating Flask, MySQL, JavaScript, and Firebase Cloud Messaging, the application demonstrates how a Python web application can retrieve topic information, send notifications, and maintain notification logs.

It serves as a practical example of implementing topic-based push notification management using Firebase Admin SDK.
