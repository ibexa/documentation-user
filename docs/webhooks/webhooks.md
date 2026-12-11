---
description: Learn how webhooks notify external systems about changes in your content.
edition: lts-update
month_change: true
---

# Webhooks

Webhooks automatically notify external systems, such as a CRM, a search engine, or a marketing automation platform, when something changes in [[= product_name =]].
For example, every time an editor publishes an article, a webhook can inform your website's search engine that it must index the new content.

Each webhook sends a short message to a web address (URL) provided by the external system.
The message describes what happened, for example, "content published", who did it, and which content item it concerns.

If you have the right permissions, you can create webhooks, decide which events they react to, and limit them to specific content types, sections, or parts of the content tree.
You can also check the history of all messages sent by a webhook, see whether they've been received, and send them again if needed.

Webhooks are available once your organization's development team has [installed and configured]([[= developer_doc =]]/webhooks/configure_webhooks/) them.

For more information, see [Work with webhooks](work_with_webhooks.md).
