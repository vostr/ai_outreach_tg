# AI Outreach for Telegram

Personalized messaging at any scale: find the right people, write to them like a human being, and sell them whatever you need.

**Stage: beta.**

This repository describes the product. The product code is closed and does not live here.

## What it is

A tool for targeted traffic and sales in Telegram. It is not a mass mailer: every conversation is built for one person.

Three parts work together:

- **Contact base.** Collects and enriches profiles, and reads what the person says publicly: who the person is, what they do, what they discuss, which products they already use. The need is taken from those public messages, not from a guess.
- **AI dialogues.** Writes the first message that answers a need already visible in the person's own words, then leads the conversation to a deal: answers questions, handles objections, agrees on terms and moves to the next step.
- **Tracking.** Keeps the state of every conversation: sent, answered, interested, declined, deal, follow-up date.

## Why not a mailer

Mass sending is what everyone filters out. The value is in the first paragraph, and it only works when it knows what this person needs: that is read from their public messages, not invented by a template.

## How it is built

- Python 3.11+.
- Telegram API through Telethon (MTProto).
- MySQL with SQLAlchemy.
- LLM - any model you connect.

## Stage

- Beta: the pipeline runs on real conversations.
- Questions and early access: [@vvvostr](https://t.me/vvvostr).
