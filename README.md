# WhatsApp AI Customer Support Chatbot

A demo project: a WhatsApp chatbot that answers customer questions from a knowledge base and alerts a support person when it cannot. It runs on a self-hosted server.

Workflow file: [`WhatsApp-AI-Customer-Support.json`](WhatsApp-AI-Customer-Support.json)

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

These checks were run on the Indonesian-language version of the workflow:

- A customer message gets a reply on WhatsApp.
- The bot remembers a name given earlier in the chat.
- With the AI model deliberately broken, the customer gets the fallback message and support is alerted.
- An out-of-scope question triggers a support alert, and a greeting does not.

The workflow file here has the prompts and messages translated into English. The English version has not yet been tested end to end.

## Limitations

This is a demo, not a client deployment, so it has no usage or time-saving figures. Fonnte is not the official WhatsApp Business API from Meta.
