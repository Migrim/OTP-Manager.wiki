# OTP-Manager Wiki

## Table of Contents

- [What is OTP-Manager?](#what-is-otp-manager)
- [How to Install OTP-Manager](#how-to-install-otp-manager)
- [How to Configure OTP-Manager](#how-to-configure-otp-manager)
- [How to Use OTP-Manager](#how-to-use-otp-manager)
- [Troubleshooting](#troubleshooting)

## What is OTP-Manager?

OTP-Manager is a secure, easy-to-use tool designed to manage one-time passwords (OTP) for various applications. It supports TOTP (Time-based One-Time Password) and is built to integrate seamlessly with various authentication systems.

## How to Install OTP-Manager

### Prerequisites

- Python 3.6 or higher
- Flask

### Steps

1. Clone the repository:
    ```bash
    git clone https://github.com/Migrim/OTP-Manager.git
    ```
2. Navigate to the project directory:
    ```bash
    cd OTP-Manager
    ```
3. Install the required dependencies:
    ```bash
    pip install -r requirements.txt
    ```
4. Run the application:
    ```bash
    python app.py
    ```

## How to Configure OTP-Manager

1. Open the configuration file `config.py` located in the project directory.
2. Update the following settings:
    - `SECRET_KEY`: A random string for Flask session management.
    - `DATABASE_URI`: URI for the database connection.
3. Save the changes and restart the application.

## How to Use OTP-Manager

1. Open your web browser and navigate to `http://localhost:5000`.
2. Register a new account or log in with your existing credentials.
3. To add a new OTP entry:
    - Click on "Add New OTP".
    - Enter the service name and the secret key.
    - Click "Save".
4. To view the OTP for a service, navigate to the service entry and the OTP will be displayed.

## Troubleshooting

### Common Issues

1. **Application not starting**:
    - Ensure all dependencies are installed.
    - Check the configuration settings in `config.py`.

2. **OTP not generating**:
    - Verify the secret key.
    - Ensure your system time is synchronized.
