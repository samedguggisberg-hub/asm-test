# Deploying asm_test_agent.py

1. Put every file from this ZIP in one folder (or one GitHub repository).
2. Install the libraries:  pip install -r requirements.txt
3. Copy secrets.toml.example to .streamlit/secrets.toml and fill in the values.
   On Streamlit Community Cloud, paste the same lines into the app's Secrets box instead. Never commit real secrets.
4. Run it:  streamlit run asm_test_agent.py

## Staff PIN
The file contains only a scrambled (hashed) copy of the staff PIN, so the PIN cannot be read from it.
To change the PIN without rebuilding, set ASM_TEST_PIN in the secrets. Use at least 6 characters.
After 5 wrong PIN attempts the login locks for 5 minutes.

## Memory backend
The agent saves leads and notes through cloud_memory.py. Set SUPABASE_URL, SUPABASE_KEY and CLIENT_MEMORY_TOKEN
(the token comes from the studio's "Create database key" button), or the MYSQL_* values, or leave them out to use a local file.
SUPABASE_KEY must be the PUBLISHABLE key. Never put the secret (service_role) key in a client app.
If the owner portal or the logs say "Supabase failed", check the token first.

## Things to know before going live
- global_booking.py and multilingual_fallback.py must be next to the agent file. The concierge and full-suite agents do not start without it.
- Free hosting can put an app to sleep after a period with no visitors, so the first visitor may wait for it to wake up.
- The booking form collects names and phone numbers. Check the data-protection rules that apply in your country and
  give customers a way to ask for removal.
- Visitors are rate-limited (chat, bookings, analysis) to protect your AI quota. Limits restart when the app restarts.
