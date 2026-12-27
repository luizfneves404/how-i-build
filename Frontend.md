For anything that is not a web app.

# CLI

Typer (if Python)

# Python quick frontend

(especially for computational/data apps)
JUST USE `streamlit` (Rule 1). Deploy on Streamlit Community Cloud. if you hit some limitation (see [https://docs.streamlit.io/deploy/streamlit-community-cloud/status](https://docs.streamlit.io/deploy/streamlit-community-cloud/status) and [https://docs.streamlit.io/deploy/streamlit-community-cloud/manage-your-app#app-resources-and-limits](https://docs.streamlit.io/deploy/streamlit-community-cloud/manage-your-app#app-resources-and-limits)), consider (in order)

- Render
- GCP cloud run and Terraform
- dokploy on best VPS provider.

# Mobile app

- If you need true apps, think about React Native (probably with Expo) vs native languages

# Desktop app

- Electron? Tauri?

# Deployment

Streamlit

- Streamlit community cloud
- Other PaaS if hit limitations

Mobile app

- codemagic? (CI/CD for mobile apps)
