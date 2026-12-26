# CST1510 
This is a Python and Streamlit app for looking at COVID-19 country data. It puts cleaned data into SQLite. It also gives you a login system, a table you can search, a dashboard, record management and an optional AI helper.

## What it can do

- You can sign up and log in. Passwords are hashed with bcrypt.

- On the Data page you can search and sort records.

- On the Dashboard you can filter by category. See numbers and charts.

- On the Manage page you can add, change and remove records.

- On the Ask AI page you can ask questions about a summary of the data, if an API key is set up.

- You can run automated tests with pytest.

## What you need

- Python 3.10 or a newer version that works

- Internet access to pull data or to use the AI feature

- A Groq API key for the default AI provider, if you use Ask AI

## Windows setup

Open PowerShell in the project folder or move to it first.

~~~powershell

cd "C:\Users\adamh\OneDrive\Documents\CST1510_CW2-main"

python -m venv.venv

..\.Venv\scripts\python.exe -m pip install -r requirements.txt

~~~

The requirements include TensorFlow, so the install can take a while.

## Get the database ready

If `DATA/raw.csv` is already there, you can load it away. To pull data from Disease.sh first, run

~~~powershell

&.\.venv\Scripts\python.exe fetch_data.py

~~~

Then load the CSV into SQLite.

~~~powershell

..\.Venv\scripts\python.exe load_data.py

~~~

**Careful**. `Load_data.py` swaps the existing records table for whatever's in the CSV. Back up any changes you want to keep before you run it again. It also brings in accounts from `DATA/users.txt` if that old file is still there.

## Run the app

~~~powershell

&.\.venv\Scripts\python.exe -m streamlit run main.py

~~~

Open the address that shows up in the terminal. Sign up for an account, then log in. Use the sidebar to move between pages. Press **Ctrl+C** in PowerShell to stop the server.

## Set up Ask AI

The default provider is Groq, set by `AI_PROVIDER` in `app_model/ai.py`. Make a key at [Groq Console](https://console.groq.com/keys).

Create `.streamlit/secrets.toml` in the project folder. Add

~~~toml

AI_API_KEY = "your_groq_api_key"

~~~

Swap the example value for your key, save the file and restart Streamlit. Keep the private. The project ignores `secrets.toml` in Git.

Now the Ask AI page reads the key from Streamlit secrets. Its environment-variable lookup does not yet return the environment value.

To use OpenAI instead, change `AI_PROVIDER` to `"openai"`. Use an OpenAI key. Model names and endpoints are set in `AI_SETTINGS` in `app_model/ai.py`.

Ask AI sends the question, the chat history and a summary of the data to the provider you picked. The summary includes statistics, some category counts and sample rows. Do not use data without checking what will be sent.

## Run tests

~~~powershell

&.\.venv\Scripts\python.exe -m pytest -v

~~~

The tests in `tests/test_project.py` cover sign-up, login, usernames, password storage, record operations, search and AI responses. The AI tests use a client and do not need a real API key.

## What is in the project

~~~text

main.py                 Home page, registration and login

fetch_data.py           Fetch and clean API data

load_data.py            Load CSV data and migrate legacy users

auth.py                 Legacy terminal-based authentication

app_model/

ai.py               AI client and dataset summaries

db.py                connection

records.py          Record queries and changes

schema.py           Users table creation

session.py          Streamlit login state and page protection

users.py            Password hashing and account operations

pages/

1_Data.py           Searchable and sortable records

2_Dashboard.py      Metrics and charts

3_Manage.py         Add, edit and delete records

4_Ask_AI.py         AI chat interface

DATA/

raw.csv             Cleaned dataset

app.db              Local SQLite database, created at runtime

tests/

test_project.py     Automated tests

~~~

## How the data moves

1. `Fetch_data.py` asks the Disease.sh countries endpoint, tidies the JSON, picks Country, Continent and Cases and saves `DATA/raw.csv`.

2. `Load_data.py` loads the CSV into the SQLite records table. Makes the users table if it is missing.

3. The Streamlit pages read records through `app_model/records.py`.

4. `App_model/session.py` keeps the login state for the Streamlit session and blocks protected pages until you log in.

## Security and limits

- Passwords are hashed with bcrypt, which makes a salt. SQL values are passed with placeholders.

- now any logged-in user can get to Manage. You would need role-based rules to limit who can change records.

- Keep `DATA/app.db`, `DATA/users.txt` and `.streamlit/secrets.toml` out of version control. They may hold account details or credentials.

- SQLite here is meant for use. Hosted files may be temporary and than one app instance may not share a database.

- The app does not load the CSV by itself on startup. Run `load_data.py` before you open the app on a local setup.

## If something goes wrong

- **No records or missing records table**. Check that `DATA/raw.csv` is there, then run `load_data.py`. Back up any edited records first.

- **Ask AI asks for a key**. Check the file is named secrets.toml`, the key is named `AI_API_KEY` and you started the app from the project folder. Restart Streamlit.

- **AI login or model error**. Check the matches the provider you picked and that your account can use the model you set.

- **API fetch fails**. Check your internet connection and the error `fetch_data.py` prints. You can still load an existing CSV.

