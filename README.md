Project 1: Rule-Based AI Chatbot (ForgeBot)

DecodeLabs AI Internship, Batch 2026. Author: Victor Usoh.

ForgeBot is a rule-based chatbot written in Python. It answers questions about Niger Delta SkillForge using fixed rules, so every reply is predictable and traceable.

What it does

• Greets the user and answers questions from a dictionary of 9 intents (greetings, about the bot, about SkillForge, services, location, help, thanks and more).
• Cleans every input first (lowercase, trimmed, punctuation removed), so "Hello!", " HELLO " and "hello" all match.
• Looks up replies with a dictionary and .get(), which handles the lookup and the fallback in one step.
• Replies with a default message when it does not understand.
• Runs in a continuous while True loop until the user types exit, quit, bye or goodbye.

How it works (input, process, output)

1. Input: read the user's text and sanitize it.
2. Process: match it against the knowledge base.
3. Output: print the matching reply or the fallback, then wait for the next message.

Run it

python rule_based_chatbot.py

No extra libraries are needed. On Google Colab, paste the script into a cell and run it.

Example conversation

You: Hello!
ForgeBot: Hello! I'm ForgeBot, the assistant for Niger Delta SkillForge. How can I help you today?
You: what is skillforge
ForgeBot: Niger Delta SkillForge is a youth development initiative that helps young people in the Niger Delta build practical digital and AI skills.
You: blah blah
ForgeBot: Sorry, I don't understand that yet. Type 'help' to see what I can answer.
You: exit
ForgeBot: Goodbye! Thanks for chatting.

Limitations and next steps

• The bot only recognises exact phrases, so a question worded differently will hit the fallback.
• Next step: add keyword matching or similarity scoring so it understands more ways of asking the same thing.