<div align="center">

# Network Log Translator

**Paste a network error or log line and get a plain explanation and the steps to fix it, in your language.**

A Streamlit app built at a hackathon, running Llama 3.3 70B on Groq.

<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
<img src="https://img.shields.io/badge/Groq-Llama_3.3_70B-F55036?style=for-the-badge" alt="Groq">
<img src="https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.11">

</div>

## What it does

Error messages like `DNS_PROBE_FINISHED_NO_INTERNET` or `SSL Handshake Failed` mean a lot to a network engineer and nothing to most people. This app turns them into a short explanation of what went wrong and what to try, step by step.

- **Text or voice input.** Type or paste the error, or say it out loud.
- **One-click common errors.** DNS failure, connection timed out, no route to host, connection refused and SSL handshake failed.
- **10 output languages.** English, Urdu, Spanish, French, Arabic, Afrikaans, Zulu, Xhosa, Sotho and Tswana.

Example input:

```
SSL Handshake Failed
```

The app explains what the error means in simple words and gives troubleshooting steps you can follow, in the language you picked.

## Run it locally

You need Python 3.11 and a free [Groq API key](https://console.groq.com/keys).

```bash
git clone https://github.com/muhammadibrahim313/Network-Log-Translator.git
cd Network-Log-Translator
pip install -r requirements.txt

mkdir -p .streamlit
cp secrets.toml.example .streamlit/secrets.toml
# then edit .streamlit/secrets.toml and set GROQ_API_KEY

streamlit run app.py
```

Voice input uses your computer's microphone through SpeechRecognition, so it works when you run the app locally. It needs PyAudio installed (`pip install pyaudio`).

You can also open the repo in GitHub Codespaces. The dev container installs everything and starts the app on port 8501.

## Team

Muhammad Humam Tahir, Muhammad Ibrahim Qasmi, Ahmad Fakhar, Muhammad Zia, Tayyab Sajjad and Fafali Cheryl Akpedonu.

## Contact

Open an issue, or reach me on [LinkedIn](https://www.linkedin.com/in/ibrahimqasmi313/) or [Kaggle](https://www.kaggle.com/ibrahimqasimi).
