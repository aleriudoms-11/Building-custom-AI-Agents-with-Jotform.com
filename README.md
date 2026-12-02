# Building custom AI Agents with-Jotform.com

A comprehensive repository and reference guide for configuring, training, and deploying custom, no-code AI customer service agents using Jotform AI Agent Builder.
This project demonstrates how organizations can automate multi-channel customer support—handling product inquiries, taking orders, scheduling calendar appointments, and routing complex or sensitive interactions—without writing code.

Building a customer service assistant requires no programming skills when using platforms like Jotform, allowing creators to easily select deployment channels such as websites, phone calls, or messaging apps. 

Users can customize their bot's visual identity by generating an AI avatar and adjusting color schemes, titles, and logos to match brand aesthetics. To ensure accurate responses, administrators can populate the knowledge base by crawling website URLs, uploading pricing spreadsheets, and providing text documents containing essential business details. Advanced capabilities can be integrated by configuring actions for upset customers, scheduling factory tours through calendar tools, and embedding order forms. Finally, creators can review conversations to refine future interactions before publishing the assistant via direct links, embedded code, or dedicated phone numbers.

## Purpose of the Project

Modern customer service operations often receive inquiries across fragmented communication channels, including website widgets, text/SMS messages, WhatsApp, Facebook Messenger, and incoming phone calls. Responding manually to repetitive questions regarding pricing, business hours, service details, and scheduling creates operational bottlenecks and consumes significant administrative time.

The primary objective of this project is to implement an automated, no-code customer service AI agent that:

- Centralizes Multi-Channel Support: Serves customers seamlessly across standalone web pages, embedded site widgets, messaging applications (WhatsApp, Messenger), and interactive voice/phone channels.
- Automates Repetitive Workflows: Answers frequently asked questions, collects structured data via integrated Jotform forms (e.g., product order forms), and books appointments directly onto calendar systems.
- Maintains Brand Control and Tone: Customizes visual identity (avatars, color schemes, logos) and behavioral guardrails (friendly tone, concise response lengths).
- Ensures Operational Safety: Monitors user sentiment during conversations and automatically escalates negative or upset customer interactions to human support specialists via email.
- Enables Continuous Learning: Captures conversation logs to identify gaps in knowledge and continuously refine response accuracy.

## Tech & Tools Used


![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/0image.png)


## Step-by-Step Implementation Guide

To replicate the project configuration shown in the demonstration source, follow these steps within the Jotform platform:

1) Channel Selection: Access the Jotform AI Agent Builder, choose the primary interaction channel (Standalone, Embeddable Chatbot, Voice, WhatsApp, or Messenger), and accept the program terms:

![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/1image.png)


![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/2image.png)

2) Agent Initialization: Select creation method (Start from Scratch, Form, Template, or Clone Yourself) and provide an initial descriptive prompt detailing the agent's core purpose:

![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/3image.png)

Start a new agent either from scratch or using a template. The AI agent becomes the foundation for handling customer interactions, support requests, sales enquiries, and scheduling tasks:

![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/4image.png)


![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/5image.png)



4) Design & Branding:
- Select or generate an avatar using the built-in AI image generator.
- Apply brand colors, upload company logos, and configure conversation header titles.
- Customize the Welcome Page heading, description, and action buttons.

![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/6image.png)


![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/7image.png)


4) Knowledge Base Training:
- Add site URLs under the Link tab to crawl web pages.
- Upload Excel (.xlsx) files containing structured pricing or inventory tables.
- Paste static text details (hours, address, contact info) into the knowledge repository.
- Conduct sample interactive chats to inject explicit Q&A responses.

![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/8image.png)



![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/9image.png)



![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/10image.png)



![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/11image.png)



![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/12image.png)



I am concerned about customers who have a negative experience. So for them, I will create a new action. The agent will be able to send email to the customer if they flag us about a bad experience with our website:

![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/13image.png)


5) Configuring Actions & Tools:
- Set up an Action triggering an email to human support whenever user sentiment is flagged as negative.
- Add a Tool connecting Google Calendar to handle appointment booking with defined durations and time windows.
- Link existing Forms to handle product ordering within the conversational UI.

![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/14image.png)



![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/15image.png)



![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/16image.png)



![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/17image.png)



![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/18image.png)



![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/19image.png)



![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/20image.png)



![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/21image.png)



6) Persona Tuning: Set the agent tone to Friendly, response length to Short, and define operational guidelines. I will configure an agent to setup appointments with our clients:


![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/23image.png)



![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/24image.png)


Here’s where you can select a form to collect data from your customers:


![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/25image.png)


Here’s how you can train your chatbox with any information you would like them to convey to our customers:


![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/26image.png)


7) Publish & Monitor: Deploy the agent using direct links, website embed scripts, or telephony lines, and monitor active transcripts via the Conversations log view:


![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/27image.png)



8) Now let’s test it! Does it really work?


![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/29image.png)



![Mona](https://github.com/aleriudoms-11/Building-custom-AI-Agents-with-Jotform.com/blob/main/Images/28image.png)


IT WORKS! THANKS GUYS!


