# WhatsApp AI Customer Support Chatbot

A demo project: a WhatsApp chatbot that answers customer questions from a knowledge base and alerts a support person when it cannot. It runs on a self-hosted server.

Workflow file: [`WhatsApp-AI-Customer-Support.json`](WhatsApp-AI-Customer-Support.json)
Demo video: [Watch on YouTube](https://youtube.com/shorts/eemGdjw_u40)

## Problem

Customers message a business at any hour, often with repeat questions. A small team cannot reply around the clock.

## Solution

1. A customer sends a WhatsApp message.
2. Fonnte forwards it to an n8n workflow.
3. An AI agent searches the knowledge base in Supabase and writes the reply.
4. The reply goes back to the customer on WhatsApp.
5. If the agent cannot answer, or the AI step fails, a support person gets a WhatsApp alert.

## Features

- Conversation memory per phone number, stored in Supabase
- Fallback message to the customer when the AI step fails
- Alerts for unanswered questions and for AI errors
- HTTPS access, with the direct n8n port closed to the internet
- Row Level Security on the conversation table
- Access token kept in the n8n credential store
- Server and configuration backups

## Tech stack

| Part | Tool |
| --- | --- |
| Workflow automation | n8n, self-hosted with Docker |
| Web server and HTTPS | Caddy |
| AI model | openai/gpt-oss-120b on Groq |
| Embeddings | Google Gemini (`gemini-embedding-001`) |
| Knowledge base and memory | Supabase |
| WhatsApp gateway | Fonnte |

## How to run

You need a server with Docker, a domain or subdomain pointing to it, and accounts for Supabase, Groq, Google Gemini and Fonnte.

1. Start n8n and Caddy with Docker Compose, with `WEBHOOK_URL` set to your HTTPS address.
2. In Supabase, enable the vector extension and create the `documents` table and the `match_documents` function.
3. Load your knowledge documents into `documents` with the same embedding model as the chatbot.
4. Import the workflow JSON into n8n.
5. Add credentials for Groq, Gemini, Supabase, Postgres and Fonnte.
6. Replace `[Business Name]` in the AI Agent prompt, and `628XXXXXXXXXX` in the two alert nodes.
7. Publish the workflow, then paste its production webhook URL into Fonnte and turn Autoread on.
8. After the first message creates the `n8n_chat_histories` table, enable Row Level Security on it.
9. Send a test message from another phone.

## What was tested

These checks were run over WhatsApp with the English-language workflow:

- A customer message gets a reply in English.
- A question about opening hours is answered from a knowledge base written in Indonesian.
- The bot remembers a name given earlier in the chat.
- An out-of-scope question gets a "cannot answer" reply and triggers a support alert.
- With the AI model deliberately broken, the customer gets the fallback message and support is alerted.

## Limitations

This is a demo, not a client deployment, so it has no usage or time-saving figures. Fonnte is not the official WhatsApp Business API from Meta.
