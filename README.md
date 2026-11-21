# Generative AI Applications

A collection of small Streamlit prototypes exploring practical applications of generative AI with Google's Gemini API.

## Projects

### 1. Smart ATS
A resume-versus-job-description matching prototype. The app accepts a PDF resume and a job description and is intended to return a match assessment and missing keywords.

**Current implementation note:** The current `app.py` defines a prompt template but does not yet interpolate the uploaded resume text or the entered job description before calling the model. Treat this as a prototype until that flow is completed and tested.

### 2. AI Code Generation
A simple prompt-to-Python-code interface. Enter a code specification and the app asks Gemini to generate a Python snippet.

## Tech stack

- Python
- Streamlit
- Google Generative AI Python SDK
- PyPDF2
- python-dotenv

## Setup

1. Clone the repository and move into its directory.
2. Create and activate a virtual environment.
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Create a local `.env` file:

   ```env
   GOOGLE_API_KEY=replace-with-your-api-key
   ```

5. Run an application:

   ```bash
   streamlit run app.py
   ```

   For the code-generation prototype:

   ```bash
   streamlit run gen.py
   ```

## Security

- Never commit `.env`, API keys, credentials, or other secrets.
- If a real key was previously committed, revoke it and create a new one; deleting it from the latest version does not remove it from Git history.

## Limitations and next steps

- These are learning/demo prototypes, not production-ready services.
- Add input validation, exception handling, tests, and clear model-output validation.
- Complete the Smart ATS prompt construction so it uses the uploaded resume text and job description.
- Review generated code before executing it.
- Verify SDK/model compatibility before deployment.

## License

No license is currently specified. Contact the repository owner before reusing this code.
