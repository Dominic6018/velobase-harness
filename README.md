# Velobase Harness

Velobase Harness is an open-source foundation for building paid AI services. It provides the parts that most online services need, such as sign-in, payments, usage credits, AI chat and administration, so you can focus on what makes your own product different.

It is a source code framework for development teams, not a finished service or a no-code tool. You receive the full code, run it on your own infrastructure and build your product on top of it.

## What problem does it solve?

A working AI prototype can be built quickly. Turning it into a service that customers pay for takes much more: accounts, payments, usage tracking, refunds, protection against abuse, customer email and tools for your operations team.

Velobase Harness brings these parts together in one codebase. This offers three benefits:

- **A shorter path to launch**: start from a working application instead of an empty project.
- **Control over cost**: record what each customer uses, and limit abuse of free AI usage.
- **Ownership**: you hold the source code and choose where it runs.

## Key features

### Accounts and payments

- **Sign-in**: customers sign in with a Google or GitHub account, or with a code sent by email.
- **Products and orders**: manage products, prices, orders and payment records.
- **Subscriptions**: handle recurring plans, renewals and cancellations.
- **Payment services**: accept payments through Stripe or LemonSqueezy, or accept cryptocurrency through NowPayments.
- **Credits**: grant credits to customers and deduct them as they use AI features. Balances and history are kept in your own database.

### AI capabilities

- **AI chat**: a ready-made chat screen with saved conversations. Answers continue to be generated even if the customer closes the browser.
- **Image generation**: create images through WaveSpeedAI or ModelRunner.
- **Tools for AI agents**: let the AI use registered tools, such as creating documents and images, during a conversation.

### Growth and customer communication

- **Promo codes**: run campaigns and track how codes are redeemed.
- **Affiliate program**: track referrals, calculate commissions and manage payout requests. Your team makes the actual transfers.
- **Marketing measurement**: connect purchases to the channels that brought customers in, using PostHog and Google Ads.
- **Scheduled email**: send messages such as renewal reminders at the right time.
- **Customer support**: manage support email in one inbox. An AI assistant can also draft replies.

### Operations and protection

- **Administration screens**: manage users, products, orders, credits, promo codes, commissions and support email.
- **Feature switches**: turn individual features on or off without deleting past records.
- **Abuse protection**: limit request rates, detect disposable email addresses and suspicious sign-ups, and use Cloudflare Turnstile to block bots.
- **Two languages**: English and Chinese text is included, and further languages can be added.

## How does it work?

The system has two main parts. The web application responds to customers immediately, while the background worker handles tasks that take time or must be retried safely.

### When a customer makes a payment

1. **Order**: the customer selects a product, and the application creates an order.
2. **Payment**: the customer pays through the connected payment service.
3. **Confirmation**: the payment service notifies the application, which verifies that the notification is genuine.
4. **Delivery**: the application grants the credits or subscription the customer bought. Repeated notifications are handled so that the same purchase is not delivered twice.
5. **Follow-up**: other enabled features, such as affiliate commissions and marketing measurement, respond to the completed payment.

If a payment notification is delayed or lost, the background worker checks for incomplete orders and corrects them.

### When a customer sends a chat message

1. **Accept**: the application checks the customer's access and saves the message.
2. **Queue**: the request is handed to the background worker.
3. **Generate**: the worker sends the conversation to the AI model and runs any tools the model needs.
4. **Save**: progress and the final answer are stored in the database.
5. **Display and charge**: the chat screen shows the saved answer, and the recorded usage is settled in credits.

If the worker stops unexpectedly, the system detects the interrupted task and tries to resume it, up to a set limit.

## System components

| Component | Role |
| --- | --- |
| Web application | Provides the customer pages, administration screens and main server functions. |
| Background worker | Runs AI tasks, scheduled jobs, email processing and payment checks. |
| Optional API service | Provides a separate entry point for external systems. It is turned off by default. |
| PostgreSQL | Stores accounts, orders, credits, conversations and settings. |
| Redis | Manages waiting tasks and request limits. |
| File storage | Keeps uploaded and generated files in cloud storage or on the server. |

The web application and background worker can run together on one server or separately as your service grows.

The repository also contains early desktop and mobile apps. They currently show only the connection status of the server and are a starting point for further development.

## External services

You can explore the application on your own computer without any external accounts. Connect the following services when you need the related feature.

| Feature | What it needs |
| --- | --- |
| AI chat | An OpenRouter API key |
| Image generation | A WaveSpeedAI or ModelRunner API key |
| Payments | A Stripe, LemonSqueezy or NowPayments account |
| Social sign-in | Google or GitHub sign-in credentials |
| Outgoing email | A Resend or SendGrid account |
| Support inbox | A mailbox that supports IMAP and SMTP |
| Product analytics | A PostHog account |
| Advertising measurement | A Google Ads account |

When a feature uses an external service, the data it needs is sent to that service. For example, chat messages are sent to the AI model provider. Reflect this in your own privacy policy.

## Getting started

To try the application on your computer, you need Node.js (version 22 is recommended), pnpm 10 and Docker.

1. Download the source code and open its folder in a terminal.
2. Run the following command:

```bash
pnpm install && pnpm dev:local
```

3. When it is ready, open localhost:3003 in your browser.
4. Select **Sign in**, then **Explore as local administrator**.

This prepares a local database with sample data so that you can explore the customer and administration screens. The local administrator sign-in is for development only.

## Before launching your service

- Replace the sample landing page, product information and legal pages with your own.
- Configure sign-in, payment, email and AI services with your own accounts.
- Set new secret values and database passwords. Do not use the sample values.
- Review the abuse protection rules and AI usage limits for your pricing.
- Test payments, refunds, renewals and cancellations in the payment service's test environment.
- Set up backups and monitoring.

Deployment files for Docker and Kubernetes are included. For development and deployment details, see FRAMEWORK_GUIDE.md and the docs/en folder in this repository.

## License

Velobase Harness is released under the MIT license. You may use, modify and distribute it, including in commercial products, as long as you keep the copyright and license notice.

The built-in credit ledger is a separate Velobase component under the MIT License. Keep its license notice as well.

This repository is based on the Velobase Harness project by Velobase.
