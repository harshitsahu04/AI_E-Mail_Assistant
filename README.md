# AI Email Assistant

Reads an email, tells you what it wants and how urgent it is, then drafts a reply in the tone and length you choose.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/harshitsahu04/AI_E-Mail_Assistant/blob/main/AI_Email_Assistant.ipynb)

![Choosing a tone and length for a reply to a sample complaint](docs/screenshot.png)

## What it does

- **Analyze Email:** category, the sender's intent, priority, sentiment, key points, action items and when to reply.
- **Generate Response:** a draft in one of 6 tones (professional, friendly, formal, casual, empathetic, direct) and 3 lengths, with or without a greeting and closing.

Four sample emails are included.

## Run it

1. Open the notebook in Colab with the button above.
2. Get a free key from [console.groq.com](https://console.groq.com) and save it in Colab under the key icon as `GROQ_API_KEY`. Without that, the notebook asks for it.
3. Choose **Runtime > Run all**. The last cell shows the app and a temporary public link to it.

The install cell fixes the versions of LangChain and Gradio, because newer ones break this code.

## How it works

Two separate prompts, one to analyze and one to write, both answered by Llama 3.3 70B on Groq at temperature 0.7.

## Limits

- It drafts only. It doesn't connect to an inbox or send anything.
- How often it picks the right category hasn't been measured.
- Read a draft before you send it: the model can promise things you didn't.
- The email's text is sent to Groq, so leave out anything confidential.

Built by [Harshit Sahu](https://harshitsahuportfolio.vercel.app).
