# AI-Powered SaaS Vendor Risk Assessment


This workflow intakes SaaS vendor review requests from either a webhook or n8n form, normalizes the vendor details, and gathers public evidence from the vendor website. It uses AI to classify relevant security/privacy links, extracts text from those pages, then runs a second AI analysis to produce a structured vendor risk assessment. The resulting vendor, contact, service, assessment, and risk records are created in Probo, and a Slack message notifies the security review channel.

### Setup steps

- Configure the webhook and/or form fields so submissions include the vendor name, vendor URL, requester details, and any relevant SaaS use-case information.
- Set the values in "Workflow Configuration", especially proboOrganizationId, proboConsoleBaseUrl, slackChannelId, and securityOwnerId.
- Connect valid credentials for OpenAI.
- Connect Probo credentials with permission to create vendors, contacts, services, risk assessments, and risk records in the target organization.
- Connect Slack credentials and ensure the configured channel ID is accessible to the Slack app.


### Flow:

Request

↓

Normalize Vendor 

↓

Discover Public Evidence 

↓

Classify Relevant Pages 

↓

Fetch Evidence 

↓

AI Risk Analysis 

↓

Normalize Assessment 

↓

Create Vendor & Service in Probo 

↓

Create Risk Assessment & Risk Record 

↓

Notify Security


### Goal:

Use AI and public vendor evidence to produce a structured risk assessment, reduce manual security research, and give the security team a clear Probo record for human review and approval.
