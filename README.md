# Job Blaster n8n Workflow

This repository contains a humorous and satirical n8n workflow for automating the job application process. The `job_blaster.json` file defines an n8n workflow that scrapes job boards, generates cover letters, applies for jobs, and even simulates the outcome.

## Features

*   **Self-Worth Assessor:** Randomly generates your skill level, previous job, and career gap years.
*   **Job Board Scraper:** Scrapes job listings from LinkedIn.
*   **Reality Distortion Field:** Adds unrealistic requirements to the job postings.
*   **Cover Letter Generator:** Creates a unique and "honest" cover letter.
*   **Application Blaster:** Submits your application.
*   **Application Tracker:** Keeps a record of your application and estimates the rejection time.
*   **Outcome Simulator:** Simulates the application outcome (Rejected, Ghosted, or Under Review).
*   **Unemployment CRM:** Logs the application details into Salesforce.
*   **Rejection Response AI:** Generates an automated response to rejection emails.
*   **Retaliation Email:** Sends a follow-up email upon rejection.

## Prerequisites

To use this workflow, you need to have n8n installed and running.

## Installing and Running n8n Locally

Here's how you can install and run n8n on Windows and Linux.

### Windows

1.  **Install Node.js:** Download and install Node.js from the official website: [https://nodejs.org/](https://nodejs.org/)
2.  **Install n8n:** Open your command prompt or PowerShell and run the following command:
    ```bash
    npm install n8n -g
    ```
3.  **Run n8n:** Once the installation is complete, you can start n8n with the following command:
    ```bash
    n8n
    ```
    This will open a new browser window with the n8n interface.

### Linux

1.  **Install Node.js:** You can install Node.js using your distribution's package manager. For example, on Debian/Ubuntu, you can use:
    ```bash
    sudo apt update
    sudo apt install nodejs npm
    ```
2.  **Install n8n:** Run the following command to install n8n globally:
    ```bash
    sudo npm install n8n -g
    ```
3.  **Run n8n:** Start the n8n service by running:
    ```bash
    n8n
    ```
    This will start the n8n server, and you can access the interface by navigating to `http://localhost:5678` in your web browser.

## Usage

1.  **Import the Workflow:**
    *   Open your n8n instance in your browser.
    *   Click on "New" to create a new workflow.
    *   Click on the "Import from File" button.
    *   Select the `job_blaster.json` file from this repository.
2.  **Configure Credentials:**
    *   The workflow uses dummy credentials for LinkedIn, Salesforce, and email nodes. You will need to configure your own credentials for these services to make the workflow fully functional.
3.  **Activate the Workflow:**
    *   Once the workflow is imported and configured, click the "Activate" button to start it.

## Contributing

Contributions are welcome! If you have any ideas for improving this workflow or adding new features, please feel free to open an issue or submit a pull request.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
