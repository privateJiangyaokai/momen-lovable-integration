# Momen + Lovable Integration Guide

Build custom frontend applications with [Lovable.dev](https://lovable.dev) powered by [Momen.app](https://momen.app) as a headless Backend-as-a-Service (BaaS).

This repository provides the "Custom Knowledge" required to teach Lovable how to interact with Momen's backend infrastructure (GraphQL API, Actionflows, Authentication, etc.).

## Momen.app Overview

Momen is a full-stack no-code development platform, but its backend architecture is designed to be used headlessly. This allows building completely custom frontend applications while leveraging Momen as a pure backend-as-a-service (BaaS).

### Core Architecture

* **Database**: A powerful, enterprise-grade relational database built on PostgreSQL. This provides the foundation for structured data, relationships, and constraints.
* **Actionflow**: For building custom workflows and automations.
* **Third-party API**: Imported third-party HTTP API definitions, the server acts as a relay.
* **AI Agent**: AI agent builder / runtime capable of RAG, tool use (depending on model), multi-modal input/output (depending on model), structured JSON output (depending on model).
* **GraphQL**: All backend interactions, including data operations and business logic execution, are exposed through a single, unified GraphQL API. There are no traditional REST endpoints for data CRUD operations.

## 🚀 How to Use

Follow these steps to build a Momen-powered app in Lovable:

### Step 1: Initialize Empty Lovable Project
Start a new project in Lovable. When asked what to build, simply type:
> DO NOTHING

This creates an empty project without pre-generated code, ensuring a clean slate for the integration.

### Step 2: Add Custom Knowledge
1. Open the **Knowledge** tab in your Lovable project (refer to [Lovable Docs](https://docs.lovable.dev/features/knowledge)).
2. Copy the entire content of [`lovable-knowledge.md`](./lovable-knowledge.md) from this repository.
3. Paste it into Lovable's knowledge base.

This teaches Lovable about Momen's architecture, Apollo Client setup, authentication flows, and data handling.

### Step 3: Ingest Momen Backend Structure
1. Go to your project dashboard in [Momen.app](https://momen.app).
2. Find your project, right-click, and select **Download simplified schema**.
3. Open the downloaded file.
4. Copy the content and paste it into the Lovable chat window with a prompt like:
> Here is the schema for my Momen backend. Please analyze it.

### Step 4: Build Your App
Now you can instruct Lovable to build your application. Provide your project details in the prompt:

> Build a [App Description] connected to my Momen backend.
>
> **Configuration:**
> - **Project exId:** [Your Project exId] (found in Momen project URL or settings)
> - **Authentication:** [Username/Password OR Email/OTP]
>
> [Optional: Include specific requirements like "Use Stripe for payments" or "Implement image upload"]

## 🛠️ Debugging & Troubleshooting

When working with Lovable and Momen, use these strategies to identify and fix issues:

### 1. Lovable Native Tools
* **"Try to Fix" Button**: Use this for syntax errors or minor UI glitches.
* **Revert**: If a change breaks the app, immediately revert to the last working state.
* **Visual Debugging**: Take screenshots of errors or weird UI behavior and paste them into the Lovable chat.
* **Console Logs**: Lovable's preview window has a console. Check it for JavaScript errors.

### 2. Prompt Engineering for Debugging
If something isn't working, be specific in your prompt:
* **Bad**: "It's not working."
* **Good**: "The login button is clicking but nothing happens. Please check the console logs and verify the Apollo Client mutation."
* **Good**: "I'm getting a 403 error on the `update_user` mutation. Please check my permission role in the Momen backend schema."

### 3. Debugging Momen Integration (Crucial)
Since Momen provides the backend, most data issues will be visible in the **Network Tab** of your browser's developer tools:
* **Inspect GraphQL Requests**: Look for requests to `graphql-v2`.
    * **Status 200 with `errors` array**: This is a common GraphQL error pattern. The request "succeeded" HTTP-wise, but the query failed. Check the `message` inside the `errors` array.
    * **Status 403**: Permission denied. Check your Momen Actionflow permissions or Table RLS (Row Level Security) settings.
    * **Status 400**: Bad Request. Often means the query syntax doesn't match the schema.
* **WebSocket**: Check the WS connection for subscription errors.

## 📄 What is in lovable-knowledge.md?

The knowledge file contains comprehensive documentation on:
- **Core Architecture**: How Momen's PostgreSQL database maps to GraphQL.
- **Client Setup**: Apollo Client configuration with WebSocket support.
- **Authentication**: Mutations for login/register (Email or Username).
- **Data Operations**: Querying, filtering, sorting, and mutating data.
- **Advanced Features**: Actionflows, AI Agents, File Uploads, and Payment integration.

## Why Use Momen as BaaS?

✅ **Enterprise-Grade PostgreSQL** - Powerful relational database with full ACID compliance  
✅ **Auto-Generated GraphQL API** - Your data model automatically becomes a type-safe GraphQL schema  
✅ **Built-in Backend Logic** - Actionflows for complex workflows without writing backend code  
✅ **Native AI Integration** - Built-in AI agents with RAG, tool use, and structured output  
✅ **Third-party API Relay** - Import OpenAPI specs, use as backend relay with authentication  
✅ **Stripe Integration** - Native payment processing for subscriptions and one-time charges  
✅ **File Storage** - Image and binary asset management with CDN  
✅ **Authentication** - Built-in user management with JWT tokens  
✅ **Real-time Subscriptions** - WebSocket support via GraphQL subscriptions  
✅ **Predictable Pricing** - Project-based pricing, no per-request charges

## 🔗 Resources

### Momen
- [Momen.app](https://momen.app) - The backend-as-a-service platform.
- [Momen Documentation](https://docs.momen.app) - Official documentation.
- [Quick Start Guide](https://docs.momen.app/starts/starts/)
- [Database Configuration](https://docs.momen.app/data/database/configuration/)
- [Actionflow Guide](https://docs.momen.app/actions/actionflow/overview/)
- [AI Agent Tutorial](https://docs.momen.app/actions/ai/overview/)
- [Stripe Integration](https://docs.momen.app/actions/payment/)

### Lovable
- [Lovable.dev](https://lovable.dev) - The frontend builder.
- [Lovable Knowledge Docs](https://docs.lovable.dev/features/knowledge) - Guide on using custom knowledge.
- [Debugging Guide](https://docs.lovable.dev/prompting/prompting-debugging) - Official debugging tips.

### Payment Integration (Stripe)
- [Stripe React SDK Docs](https://docs.stripe.com/sdks/stripejs-react) - For implementing payment flows on the frontend.
- [Stripe.js Reference](https://js.stripe.com/clover/stripe.js) - Underlying Stripe library.

### GraphQL Resources
- [Apollo Client Docs](https://www.apollographql.com/docs/react/)
- [GraphQL Best Practices](https://graphql.org/learn/best-practices/)
- [Subscriptions Guide](https://www.apollographql.com/docs/react/data/subscriptions/)

### Community & Support
- [Momen Twitter/X](https://x.com/Momen_HQ)
- [Momen LinkedIn](https://www.linkedin.com/company/momen-hq/)
- [Momen YouTube](https://www.youtube.com/channel/UCItxhdjDH1L-C5Nhx7_AKYQ)
- Email Support: [hello@momen.app](mailto:hello@momen.app)
