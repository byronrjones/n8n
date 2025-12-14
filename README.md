# n8n Job Search Email Automation

This project uses n8n to automatically pull job search emails from Yahoo Mail, parse the data, and store it in a data table for easy tracking and management.

![n8n Workflow](n8n_jobSearch_workflow.png)

![n8n job_search data table](n8n_job_search__data_table.png)

## Overview

The workflow monitors a Yahoo Mail account via IMAP, extracts job-related emails, parses relevant information (datetime, email address, subject, body text), and stores the data in a table while preventing duplicate entries by joining on date and email address.

## Features

- **Automated Email Monitoring**: Uses IMAP Email Trigger to continuously monitor Yahoo Mail for new job search emails
- **Data Parsing**: Extracts key information from emails including:
  - Datetime
  - Email address
  - Subject line
  - Email body text
- **Duplicate Prevention**: Checks for existing records before inserting to avoid duplicates
- **Data Storage**: Stores parsed data in a structured data table
- **Email Notifications**: Sends email notifications upon successful processing

## Prerequisites

- Docker and Docker Compose installed
- Yahoo Mail account
- Basic understanding of n8n workflows

## Setup Instructions

### 1. Docker Setup

This project uses Docker to run n8n locally.

1. Navigate to the project directory:
   ```bash
   cd /home/byron/repos/n8n
   ```

2. Start n8n using Docker Compose:
   ```bash
   docker compose up
   ```

3. Access n8n at `http://localhost:5678`

For more information, see [n8n Docker installation guide](https://docs.n8n.io/hosting/installation/docker/#starting-n8n).

### 2. Yahoo Mail App Password Setup

Yahoo requires an app-specific password for third-party applications like n8n.

1. Log in to your [Yahoo Account Security page](https://login.yahoo.com/account/security)
2. Select **Generate app password** or **Generate and manage app passwords**
3. Select **Get Started**
4. Enter an app name (e.g., "n8n credential")
5. Select **Generate password**
6. **Copy the generated app password** - you'll need this for n8n credentials

For more details, refer to [Yahoo's Generate and manage 3rd-party app passwords documentation](https://help.yahoo.com/kb/generate-manage-third-party-passwords-sln15241.html).

### 3. Yahoo Mail IMAP Configuration

IMAP is used to retrieve emails from Yahoo Mail with 2-way syncing.

#### Incoming Mail (IMAP) Server
- **Server**: `imap.mail.yahoo.com`
- **Port**: `993`
- **Requires SSL**: Yes

#### Outgoing Mail (SMTP) Server
- **Server**: `smtp.mail.yahoo.com`
- **Port**: `465` or `587`
- **Requires SSL**: Yes
- **Requires authentication**: Yes

#### Login Information
- **Email address**: Your full email address (name@domain.com)
- **Password**: Use the generated App Password
- **Requires authentication**: Yes

### 4. Create IMAP Credentials in n8n

1. In n8n, go to **Credentials**
2. Create new **IMAP** credentials
3. Enter your Yahoo email address
4. Use the **App Password** generated in step 2
5. Configure IMAP settings:
   - Host: `imap.mail.yahoo.com`
   - Port: `993`
   - Secure: Yes (SSL/TLS)

### 5. Email Filtering with IMAP

The IMAP Email Trigger node supports custom email filtering rules:

#### Example Filters:
```javascript
// Get only unseen (unread) emails
["UNSEEN"]

// Get all emails since a specific date
["ALL", ["SINCE", "01-Oct-2025"]]

// Combine multiple criteria
["UNSEEN", ["SINCE", "01-Oct-2025"]]
```

Configure these in the IMAP Email Trigger node's "Search" parameter.

## Workflow Structure

The workflow consists of the following nodes:

1. **Email Trigger (IMAP)**: Monitors Yahoo Mail for job search emails
   - On Success → Edit Fields node
   - On Error → Send email notification

2. **Edit Fields**: Parses and extracts relevant data from emails

3. **If row does not exist**: Checks for duplicate entries

4. **Insert row**: Adds new job search email data to the table

5. **Send email**: Sends notification after processing

## Resources

- [n8n IMAP Documentation](https://docs.n8n.io/integrations/builtin/credentials/imap/)
- [Yahoo Mail IMAP Access Guide](https://docs.n8n.io/integrations/builtin/credentials/imap/yahoo/)
- [node-imap GitHub Repository](https://github.com/mscdex/node-imap)
- [n8n Docker Installation](https://docs.n8n.io/hosting/installation/docker/#starting-n8n)

## Project Structure

```
.
├── docker-compose.yml    # Docker configuration for n8n
└── README.md            # This file
```

## Usage

1. Ensure n8n is running via Docker
2. Import or create the workflow in n8n
3. Configure IMAP credentials with your Yahoo App Password
4. Activate the workflow
5. The workflow will automatically monitor your Yahoo Mail and process job search emails

## Troubleshooting

- **Authentication failed**: Make sure you're using the App Password, not your regular Yahoo password
- **Connection issues**: Verify IMAP settings (server, port, SSL)
- **No emails received**: Check email filter criteria in the IMAP trigger node
- **Duplicates in table**: Verify the join criteria in the "If row does not exist" node

## Notes

- The workflow handles multiple runs to prevent duplicate records
- All timestamps are preserved from the original emails
- Email body text is stored for future reference and analysis

## License

This is a personal automation project.
