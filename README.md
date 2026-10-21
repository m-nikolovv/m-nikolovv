## Hi, I'm Mihail

I'm a backend developer working mostly with C# and .NET. I care about code that stays easy to change as a project grows, which usually means clear service boundaries, good test coverage and a CI pipeline that catches problems before they reach `master`.

Lately most of my public work has gone into InstaConnect.

### InstaConnect

[**InstaConnect**](https://github.com/m-nikolovv/InstaConnect) is a social media backend split into four services (Identity, Posts, Chats and Follows) that sit behind an nginx gateway and talk to each other through Kafka events.

- Each service follows Clean Architecture, with MediatR commands and queries, FluentValidation and Mapster
- Event-driven messaging over Kafka with MassTransit, with SASL authentication, retries for transient failures and a MongoDB inbox and outbox
- MongoDB with transactions, Redis for caching and SignalR for real-time chat and notifications
- Unit, integration and functional tests using xUnit, NSubstitute and Testcontainers
- A GitHub Actions pipeline that only builds and tests the services a change actually touches
- The whole stack, including the gateway and observability, runs locally with Docker Compose

### What I work with

**Languages and frameworks:** C#, .NET, ASP.NET Core<br>
**Data:** MongoDB, SQL Server, MySQL, Redis<br>
**Messaging:** Kafka, RabbitMQ, MassTransit, SignalR<br>
**Testing:** xUnit, NSubstitute, FluentAssertions, Testcontainers<br>
**Tooling:** Docker, nginx, GitHub Actions, OpenTelemetry, Git, Jira

### Get in touch

[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=flat&logo=instagram&logoColor=white)](https://www.instagram.com/mihailnikolov1/)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=flat&logo=leetcode&logoColor=black)](https://leetcode.com/VTUMihail/)
