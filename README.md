
# 📧 Free Email-to-WhatsApp PDF Automation

An automated document-delivery workflow built using **Make.com, Email, HTTP, and GREEN-API**.

This project automatically monitors a Hostinger email inbox, identifies messages from a specified sender, retrieves PDF attachments, and forwards them to a designated WhatsApp group for free. It can also send complete email as it is from more then one sender.

## 📸 Actual Automation Workflow
![Make.com Automation Workflow](./automation-workflow.png)
The screenshot above shows the actual Make.com scenario used in this project.

### Workflow Components

- **Email – Watch Emails:** Monitors the connected  mailbox.
- **Target Sender Filter:** Filters incoming emails based on a specified sender.
- **HTTP – POST:** Sends an HTTP request to GREEN-API to deliver the PDF.
- **WhatsApp Group:** Receives the PDF automatically.

The scenario is configured to run every hour.

## 🏗️ Technology Stack

| Technology | Purpose |
|---|---|
| Email | Incoming email service |
| Make.com | Workflow automation |
| HTTP | API communication |
| GREEN-API | WhatsApp integration |
| WhatsApp | Document delivery |

## ⚙️ How It Works

1. An email arrives in the connected Hostinger mailbox.
2. Make.com's Email module detects the incoming message.
3. A filter checks whether the sender matches the configured email address.
4. The PDF attachment is retrieved.
5. The HTTP module sends a POST request to GREEN-API.
6. GREEN-API processes the request and delivers the PDF to the configured WhatsApp group.

This eliminates the need to manually check emails, download attachments, and forward documents through WhatsApp.

## 📋 Step-by-Step Implementation Guide

### Step 1: Configure  Email

1. Create or access a  email account.
2. Ensure the mailbox can receive incoming emails.
3. Obtain the required email connection details.
4. Connect the mailbox to Make.com.

### Step 2: Create a Make.com Scenario

1. Visit [Make.com](https://www.make.com/).
2. Create an account.
3. Navigate to the Scenarios section.
4. Create a new scenario.
5. Add the Email module.
6. Select **Watch Emails**.
7. Connect your Hostinger mailbox.
8. Configure the inbox monitoring settings.

### Step 3: Configure the Sender Filter

1. Add a filter after the Email module.
2. Name it `Target Sender`.
3. Select the sender email address field.
4. Set the condition to match the specified sender.
5. Configure the filter to allow only matching emails to continue.

### Step 4: Set Up GREEN-API

1. Visit [GREEN-API](https://green-api.com/).
2. Create an account.
3. Configure and authorize a WhatsApp instance.
4. Identify the destination WhatsApp group.
5. Obtain the required API credentials.
6. Store the credentials securely.

### Step 5: Configure the HTTP Module

1. Add an HTTP module after the sender filter.
2. Select the POST request method.
3. Configure the GREEN-API file-sending endpoint.
4. Configure the required authentication credentials.
5. Set the destination WhatsApp group ID.
6. Map the PDF attachment or its accessible URL, according to the API request format.
7. Configure the document filename and optional caption.
8. Verify the request body and headers.

### Step 6: Test the Automation

1. Send a test email from the specified sender.
2. Attach a sample PDF.
3. Run the scenario in Make.com.
4. Verify that the email is detected.
5. Verify that the sender filter works.
6. Check the HTTP module response.
7. Confirm that the PDF arrives in the WhatsApp group.

### Step 7: Activate the Scenario

1. Configure the execution schedule.
2. Set the desired interval.
3. Activate the scenario.
4. Monitor execution history.

The implemented scenario is configured to execute every hour.

## ✨ Key Features

- Automated email monitoring.
- Sender-specific email filtering.
- PDF attachment retrieval.
- HTTP-based API integration.
- Automated WhatsApp group delivery.
- Scheduled execution.
- Reduced manual document handling.

## 💡 Why Make.com?

Make.com provides a visual no-code automation environment for connecting different applications and services.

It is useful for:

- Business process automation.
- Email and document workflows.
- API integrations.
- Administrative task automation.
- Connecting multiple cloud services.

## 🔐 Security Considerations

- Never publish email passwords.
- Never expose GREEN-API instance IDs or API tokens.
- Keep private WhatsApp group identifiers confidential.
- Do not upload confidential PDF attachments.
- Protect all API credentials.

## 📌 Project Status

Successfully implemented as a practical business process automation solution.

---

**Built using Make.com, Hostinger Email, HTTP, and GREEN-API.**
