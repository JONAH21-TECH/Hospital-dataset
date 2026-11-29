# Architecture
User -> assessment form -> input validation -> saved preprocessing pipeline -> trained classifier -> results page.
Single Streamlit process; no separate frontend, backend or API. Session state holds the latest result only; nothing is persisted.
