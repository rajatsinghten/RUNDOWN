# RunDown

Flask app that extracts tasks and events from Gmail messages and connects them to Google Calendar.

![rundown project preview](https://raw.githubusercontent.com/ashokkumar272/ashok-kumar-portfolio/main/assets/rundown.png)

## Try a sample message

Send a test mailbox a message such as “Please submit the project brief by Friday at 4 pm.” Connect that mailbox, run the email processing flow and check the extracted task and deadline against the original message. Inspect the resulting event in the test calendar.

## Run locally

Use Python 3.11 and a Google Cloud project with Gmail and Calendar APIs enabled. Create a web OAuth client and register `http://localhost:5000/oauth/callback` as its redirect URI. Download the client configuration as `credentials.json` in the project root.

~~~sh
git clone https://github.com/ashokkumar272/rundown-email-task-planner.git
cd rundown-email-task-planner
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
~~~

On Windows, activate with `.\.venv\Scripts\Activate.ps1` in PowerShell. Create a local `.env` file using your Gemini API key.

~~~dotenv
GOOGLE_API_KEY=replace_with_your_key
OAUTH_REDIRECT_URI=http://localhost:5000/oauth/callback
~~~

Run `python app.py` and visit http://localhost:5000. The redirect URI must match the OAuth client configuration. Keep the local configuration and token files private.

## Follow the implementation

- [Authentication](utils/auth.py) configures the Google OAuth flow.
- [Gmail routes](routes/gmail_routes.py) handle mailbox operations.
- [Calendar routes](routes/calendar_routes.py) expose event operations.

[License](LICENSE)
