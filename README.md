# BAC_AiExpense

This UiPath Windows process turns BAC expense-notification emails into rows in a Google
spreadsheet. `Bac_AiExpenseControl/Main.xaml` reads up to 10 unread emails from
`NotificacionBAC@baccredomatic.cr`, sends each message to Gemini for extraction, and
appends the amount, date, hour, commerce, and category to the `Hoja 1` worksheet. After
writing a row, it marks that email as read.

## Development

Open `Bac_AiExpenseControl/project.json` in UiPath Studio. The project targets Windows,
uses Visual Basic expressions, and declares its activity dependencies there. Before
running the process, configure the Gmail and Google Sheets connections in Studio and
provide the `GeminiApiKey` Orchestrator asset used by the workflow.

See `Bac_AiExpenseControl/AGENTS.md` for project-specific editing, validation, and build
guidance. Generated `.local/` files are excluded from version control.
