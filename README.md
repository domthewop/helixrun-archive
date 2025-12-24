# IMPORTANT NOTE

This repository is preserved here as a legacy artifact, but, in the era of Agentic Coding, HelixRUN is no longer a necessary tool. It has been
completely supplanted by [StackForDevs](https://stackfordevs.com), which continues the spirit of HelixRUN in the new reality of development. It's been fun, and I 
deeply appreciate working with the community all of these years.

# HelixRUN

[//]: # (![HelixRUN Logo]&#40;path_to_logo.png&#41;)

> "Twist, Turn, Launch: Your API journey starts here."

HelixRUN is a foundation for rapidly setting up and deploying full-featured APIs.
Designed with the intention of serving as a blueprint for developers, HelixRUN ensures that 
you start your project on the right foot. Currently, HelixRUN is an opinionated system without 
room for flexibility around technology choices. The roadmap includes plans to change this.

## Mission

Our mission is to simplify the process of setting up reliable, scalable, and efficient APIs. 
With the vast and evolving landscape of backend development, we aim to provide a consistent and 
robust starting point for developers, reducing the initial setup time and allowing them to focus 
on feature development. With a minimum amount of experience with backend APIs, databases, and AWS, 
you should be able to deploy a production-ready API rapidly using HelixRUN.

## Features

- **Rapid Setup**: Get your API up and running in minimal time.
- **Scalability**: Built with the right amount of best practices to ensure your API scales with 
your needs, without adding too much weight to the initial deployment.
- **Security**: Prioritizing security measures from the start.

## Getting Started

1. **Prerequisites**: Ensure you have Node.js and PostgreSQL installed.
2. **Installation**:
    ```bash
    git clone https://github.com/domthewop/helixrun
    cd helixrun
    npm install
    ```
3. **Running** (in dev):
```bash
npm start
```

### Admin Access Configuration

System status endpoints are restricted to specific users. Create `src/constants/Admins.ts` in your deployment with the following format:

```ts
export const AdminIds: string[] = [
  'user-id-1',
  'user-id-2'
];
```

List the `userId` values for anyone allowed to access the admin routes.

## Contributing

We welcome contributions from the community. Whether it's bug fixes, feature additions, or 
documentation improvements, your contributions are valuable to us. Check out the 
[CONTRIBUTING.md](./CONTRIBUTING.md) guide for more details on how you can help improve HelixRUN.

## Documentation

For a deeper dive into HelixRUN's architecture, features, and setup procedures, please refer to 
our ~~[official documentation](https://docs.helix.run)~~ (deprecated).

## Extensions

HelixRUN now supports loading additional routes and data models automatically.
Place your custom route handlers in `src/extensions/routes` and your
TypeORM entities in `src/extensions/entities`. Files in these folders are
discovered at startup and mounted under `/v0/<filename>` while entities are
added to the database schema.

## Message Status Webhooks

Clients can receive real-time updates when AI messages finish processing. Create
a webhook listening for the `conversation.message_completed` event via the
`POST /v0/organizations/:orgId/webhooks` endpoint. Whenever a conversation message's
status transitions to `COMPLETED`, HelixRUN will POST a payload like:

```json
{
  "event": "conversation.message_completed",
  "organizationId": "<org-id>",
  "timestamp": "2024-06-01T12:00:00Z",
  "data": {
    "conversationId": "...",
    "messageId": "...",
    "authorType": "agent",
    "text": "..."
  }
}
```

Use the `/v0/organizations/:id/webhooks/events` route to see all available events.

## License

This project is licensed under the [HelixRUN License](./LICENSE), which may be more or less 
permissible than your use-case requires. You are encouraged to review the license prior to using 
HelixRUN in a production setting.

There's a [License FAQ](./LICENSE_FAQ.md) to explain some of our choices.

## Roadmap

For an overview of our trajectory and plans, please review the ~~[Roadmap](./ROADMAP.md)~~ (deprecated).

[//]: # (## Community & Support)

[//]: # ()
[//]: # (- **Chat**: Join our community chat on ~~Discord~~ (deprecated).)

[//]: # (- **Issues**: If you encounter any issues or wish to request features, please use the GitHub issues section.)

[//]: # (## Acknowledgments)

[//]: # ()
[//]: # (- Thanks to all our generous contributors who have helped shape HelixRUN.)

---

Crafted with ❤️  by Dom Merenda and the HelixRUN community.
