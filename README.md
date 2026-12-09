# PromptShield — FrostByte

**PromptShield: An AI Prompt Safety Tester and Red-Team Kit**  
Team: FrostByte | Team ID: PE-B37-40 | Batch: B37-48  
Team leader: Vishesh Gautam (S24CSEU0187)  
Member: Utkarsh Singh (S24CSEU0096)

## What this prototype does

PromptShield is an educational, rule-based prompt-risk screening prototype. It accepts a fictional test input, checks for configured indicators, assigns a transparent risk score, and returns one of three decisions:

- `ALLOW` — no configured indicator matched.
- `REVIEW` — a potential risk indicator matched.
- `BLOCK` — multiple/high-weight indicators produced a high score.

It includes a Streamlit interface, eight illustrative demo cases, a session log with CSV export, and unit tests.

## Important implementation boundary

This version uses local regular-expression rules only. It does **not** call Gemini, ChatGPT, or another external model. It does not contain semantic embeddings, FAISS, or an automated LLM judge. A rule match is an indicator, not proof that an attack will succeed; no match is not proof of safety.

## Run locally

Use Python 3.10 or newer.

```bash
python -m venv .venv
```

Windows:
```powershell
.venv\Scripts\activate
```

macOS/Linux:
```bash
source .venv/bin/activate
```

Install and run:
```bash
pip install -r requirements.txt
streamlit run app.py
```

## Run tests

```bash
python -m unittest discover -s tests -v
```

## Deploy on Streamlit Community Cloud

1. Push this folder to a GitHub repository.
2. Open https://share.streamlit.io/ and sign in with GitHub.
3. Choose the repository and branch.
4. Set the main file path to `app.py`.
5. Deploy and test the generated public URL.

## Safety and evaluation

Use only fictional test inputs and systems you are authorized to test. Record actual outputs and failures. Do not claim benchmark accuracy, precision, recall, or F1 without a labelled dataset and measured experiment. Update the report and presentation to distinguish implemented features from planned work.
