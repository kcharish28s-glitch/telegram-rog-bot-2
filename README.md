# telegram-rog-bot-2
Telegram bot that answers questions from Telugu history PDF using n8n + Gemini API RAG

-# 📚 Telegram PDF RAG Bot

> Ask questions from a Telugu history book via Telegram — get AI answers with page numbers

## 🎯 What it does
- Send any question to Telegram bot
- Bot searches 117-page Telugu history PDF
- Gemini AI gives detailed Telugu answer with page references
- Works 24/7 automatically

## 🛠️ Tech Stack
- n8n workflow automation
- Gemini 2.0 Flash API
- Python HTTP server (PDF page serving)
- Telegram Bot API
- ngrok (HTTPS tunnel)

## 📖 How it works
User Question → Telegram → n8n Webhook →
Search PDF Pages → Gemini AI → Telugu Answer → Telegram
## ✅ Status
- 117-page PDF converted to JSON ✅
- Webhook working ✅
- Telugu answers with page numbers ✅

## 🔜 Coming Soon
- Batch Q&A export to Excel (50 questions at once)

## 👨‍💻 Built by
Harish — Panchayat Secretary & AI Developer, Andhra Pradesh
