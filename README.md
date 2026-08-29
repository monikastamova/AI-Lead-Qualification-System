 AI Lead Qualification System

An AI-powered lead qualification and routing workflow built with n8n, OpenAI, Google Sheets, and Gmail.

The system automatically collects incoming leads, stores their information, analyzes their potential using AI, assigns a lead score and priority, and routes them to the appropriate email notification flow.

 🎯 Problem

Businesses can receive leads with very different levels of purchase intent.

Manually reviewing every enquiry takes time and can result in high-value opportunities being treated the same way as low-priority enquiries.

This project automates the initial qualification process so that businesses can identify promising leads faster and decide what action should be taken next.

 ⚙️ How It Works

The workflow follows this process:

  text
Lead Form
    ↓
Google Sheets
    ↓
OpenAI Analysis
    ↓
Structured Lead Data
    ↓
Priority Decision
   ↙       ↘
High      Standard
Priority   Lead
   ↓        ↓
Gmail     Gmail
Alert     Notification
```

 1. Lead Capture

A potential customer submits a form containing information such as:

- Name
- Company
- Email
- Requested service
- Budget
- Urgency
- Message

 2. CRM Data Storage

The submitted lead is automatically added to Google Sheets, which acts as a lightweight CRM and keeps a record of incoming opportunities.

 3. AI Lead Analysis

The lead information is sent to an OpenAI model for analysis.

The AI evaluates the enquiry and produces structured information including:

- Lead summary
- Lead score
- Priority
- Recommended next action

 4. Lead Routing

An IF decision node evaluates the processed lead and routes it to the appropriate branch.

This allows higher-priority opportunities to be separated from standard leads automatically.

 5. Automated Email Notification

The system sends a dynamically generated **HTML email through Gmail** containing the relevant lead information and AI analysis.

The notification includes:

- Contact information
- Company
- Requested service
- Budget
- Urgency
- Lead score
- Priority
- AI-generated summary
- Recommended next action

 🧠 Example AI Output

```text
Lead Score: 8/10
Priority: High

AI Summary:
The prospect has demonstrated strong purchase intent
and has provided a realistic project budget and timeline.

Recommended Next Action:
Schedule a discovery call to clarify project requirements
and prepare a tailored proposal.
```

 🛠️ Tech Stack

- n8n — workflow orchestration
- OpenAI API — AI-powered lead analysis
- Google Sheets — lead storage / lightweight CRM
- Gmail — automated notifications
- HTML — formatted email notifications
- JSON — structured workflow and data exchange

 💡 Skills Demonstrated

This project demonstrates practical experience with:

- Business process automation
- Workflow design
- AI integration
- Prompt engineering
- Structured AI outputs
- Conditional routing
- API-based integrations
- Dynamic data mapping
- HTML email generation
- JSON-based workflows

 🔐 Security

The workflow included in this repository is a sanitized portfolio version.

Personal information, credential identifiers, private Google Sheets identifiers, and environment-specific configuration have been removed or replaced with placeholders.

No API keys, passwords, or authentication tokens are included.

 📁 Repository

The exported n8n workflow is available here:

`AI-Powered_CRM_Lead_Qualification_Workflow_PUBLIC.json`

To use the workflow, import the JSON file into n8n and configure your own:

- OpenAI credentials
- Google Sheets credentials and spreadsheet
- Gmail credentials
- Destination email address

 Future Improvements

Potential future improvements include:

- Dedicated CRM integration
- Automated follow-up sequences
- Lead assignment to sales representatives
- Calendar integration for discovery calls
- Lead analytics dashboard
- Duplicate lead detection
- More advanced rule-based and AI-assisted scoring
- Webhook/API integration with external websites

---

 Project Status

Working prototype / Portfolio Project**

Built as part of my practical learning in AI automation and software engineering.
