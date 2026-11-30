# LeadHub for Claude

Plan, draft, schedule, and review LinkedIn posts and articles in your LeadHub workspace, straight from a Claude conversation.

## Use it

Install the plugin and sign in to LeadHub when Claude asks. Then ask Claude in plain language, for example "Draft a LinkedIn post about our new onboarding flow", "Schedule that for Tuesday at 9am", or "What is scheduled this week?"

The plugin includes three skills: drafting posts and articles, scheduling or cancelling them, and reviewing what is scheduled, published, or failed.

## Setup

1. Install the LeadHub plugin in Claude.
2. Connect the LeadHub connector and sign in with your LeadHub account.
3. Choose the workspace Claude should use, then allow access.

You need an active LeadHub account with LinkedIn connected to the workspace.

## Data this plugin sends

Requests go from Claude to the LeadHub API at `https://leadhub-api.leadsnipper.com/mcp`. They include the post and article text, the media you attach, and the scheduling details you ask for. LeadHub uses that data to store your drafts and publish to LinkedIn on your behalf. The plugin itself stores nothing. Read the LeadHub privacy policy at https://leadhub.leadsnipper.com/privacy for how LeadHub stores and retains data.

## Permissions

The connector can read and write posts and articles in the workspace you choose. Access is limited to that workspace and ends when you disconnect the connector in Claude or remove yourself from the workspace.

## Support

Contact LeadHub through https://leadhub.leadsnipper.com.

## License

Proprietary. See LICENSE.
# leadhub-claude-plugin
