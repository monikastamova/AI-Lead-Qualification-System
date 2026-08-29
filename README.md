AI Lead Qualification System

This is one of my first automation projects built with n8n.

I wanted to build something that could actually be useful for a business, so I created a workflow that takes new leads from a form, analyzes them with AI and decides how they should be handled.

How it works

When someone submits the form, the workflow collects information such as their name, company, email, service they are interested in, budget, urgency and message.

The lead is then saved in Google Sheets.

After that, the information is sent to OpenAI, which analyzes the lead and returns:

- a short summary
- lead score
- priority
- recommended next action

The workflow then uses this information to decide which path the lead should follow.

The basic flow looks like this:

Form Submission
      ↓
Google Sheets
      ↓
OpenAI
      ↓
Process AI Response
      ↓
     IF
   ↙    ↘
High   Standard
  ↓       ↓
Gmail   Gmail

Depending on the result, an HTML email is automatically generated with the lead information and AI analysis.

The email contains the contact details, company, budget, urgency, lead score, priority and the recommended next action.

Technologies I used

- n8n
- OpenAI API
- Google Sheets
- Gmail
- HTML
- JSON

What I learned

This project helped me understand how data moves between different applications and how APIs and AI models can be used inside an automated workflow.

I also worked with conditional logic, dynamic data, JSON responses and HTML emails.

I'm currently learning Python and software engineering, so I plan to keep improving this project as my programming skills develop.

Workflow file

The n8n workflow is included in this repository:

AI-Powered_CRM_Lead_Qualification_Workflow_PUBLIC.json

The public version has been cleaned of my personal credentials and configuration.

If you want to test it, you will need to import the JSON file into n8n and connect your own OpenAI, Google Sheets and Gmail credentials.
