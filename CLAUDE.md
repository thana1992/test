# Response format

- Every reply must start with the current date and time on its own line, in this format: `🕒 YYYY-MM-DD HH:MM (Asia/Bangkok)`.
- Use the value from the "Current date/time (Asia/Bangkok)" context line that the UserPromptSubmit hook adds to each prompt. Do not guess the time or use the system clock on its own.
- If that context line is missing, say so instead of inventing a time.
