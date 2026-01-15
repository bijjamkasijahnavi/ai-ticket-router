Ticket Schema:

- ticket_id: INTEGER, Primary Key, Auto-increment
- text: TEXT, the customer ticket message
- category: TEXT, ticket category (optional at creation)
- priority: TEXT, LOW / MEDIUM / HIGH / CRITICAL
- sla_deadline: TEXT, ISO format datetime
- created_at: TEXT, timestamp of ticket creation
- assigned_team: TEXT, team to which ticket is routed
- status: TEXT, OPEN / IN_PROGRESS / CLOSED
