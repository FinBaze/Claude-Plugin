# FinBaze plugin for Claude

FinBaze is bookkeeping, tax and payroll software for small businesses and accountants. This plugin connects Claude to your FinBaze books and teaches it how FinBaze works: how drafts, booking and filing differ, how bank lines are matched, how a period is closed, and which steps need a person. It also helps developers build on FinBaze for Platforms.

## Install

You need a FinBaze account to work in your books. The developer documentation and skills work without one.

**Claude Code**

```bash
claude plugin marketplace add FinBaze/claude-plugin
claude plugin install finbaze@finbaze
```

Then run `/mcp` in a session, choose **finbaze** and sign in. Your browser opens FinBaze, where you pick the companies and permissions.

**claude.ai, Claude Desktop and Cowork**

Add `FinBaze/claude-plugin` as a marketplace on the [plugins page](https://claude.ai/customize/plugins) and install **FinBaze**. Then connect **finbaze** under **Connectors** on the plugin's page. If Claude asks for an OAuth client ID, enter `finbaze-mcp` and leave the secret empty.

Did you add the FinBaze connector by hand before? Remove that one, so Claude does not see the same tools twice.

## What is in the plugin

- **Skills.** Written instructions only. They run no code.
- **The `finbaze` connector** (`https://mcp.finbaze.com/mcp`). It works on your live books, after you sign in. See below for what it can do.
- **The `finbaze-docs` server** (`https://mcp.finbaze.com/docs/mcp`). It searches and reads the public FinBaze developer documentation. It is read-only, needs no sign-in, and cannot see or change your books.

The plugin has no hooks, scripts or local servers. It sends data only to `mcp.finbaze.com` and, when you sign in, to FinBaze's sign-in pages.

## What the FinBaze connector can do

The connector works on your **live books and can change them**.

Its `graphql_execute_query` and `graphql_execute_named_query` tools only read. Its `graphql_execute_mutation` and `graphql_execute_named_mutation` tools make changes. Within your own FinBaze permissions, those two tools can:

- **Create and change** records such as invoices, quotes, contacts, bank transactions, journal entries and payroll data, and book or reopen invoices and periods.
- **Send** invoices, payment reminders, invitations and other emails to your customers, suppliers, clients and colleagues.
- **File** VAT, payroll and other tax returns, and annual accounts, with the authorities. A filing cannot be undone from Claude.
- **Delete** records such as draft invoices, contacts, attachments, bank accounts and Drive files. Some deletions are permanent.
- **Pay and refund.** Refund a customer's online payment, which moves real money. Prepare and export payment batches, start a tax payment (you complete it at your bank), and mark items as paid. Paying a batch directly through a linked bank needs a second sign-in step in FinBaze, which Claude cannot complete.
- **Change access and billing.** Invite or remove members, change roles, create or revoke API keys, and change the FinBaze subscription.
- **Publish** intake forms and engagement letter templates for your firm.
- **Start background agent tasks** that keep working on FinBaze's servers after the chat ends.

### Staying in control

- When you connect, you choose which companies Claude may use and, per topic, whether it may view or change. Your FinBaze role still applies.
- Keep the two mutation tools set to ask for approval in Claude, and read what is about to happen before you approve.
- The skills tell Claude to ask before it sends, files, deletes, pays or changes access. That is guidance, not a technical lock.
- Successful changes are recorded in the company's **Settings → Audit log**.
- Disconnect the connector in Claude, or turn off or uninstall the plugin, to end its use there.

## Try it

- "Which sales invoices are overdue, and who should I remind first?"
- "Prepare the VAT return for last quarter as a draft and show me what to check."
- "How do I embed the FinBaze VAT return in my app?"

## Help

- Guide: https://docs.finbaze.com/en-GB/assistants/use-finbaze-from-assistant
- Permissions and audit log: https://docs.finbaze.com/en-GB/assistants/mcp-access-and-audit
- Support: https://finbaze.com/contact
- Privacy: https://finbaze.com/privacy
- Terms: https://finbaze.com/terms
