## Hi, I'm Mihail

I'm a backend developer working mostly with C# and .NET. I care about code that stays easy to change as a project grows, which usually means clear service boundaries, good test coverage and a CI pipeline that catches problems before they reach `master`.

Lately most of my public work has gone into Vibify.

### Vibify

<a href="https://github.com/Vibify"><img src="https://raw.githubusercontent.com/Vibify/.github/master/assets/banner.png" alt="Vibify: share posts, follow people and chat in real time"></a>

[**Vibify**](https://github.com/Vibify) is a social media backend split into four .NET 11 services: [Identity](https://github.com/Vibify/Vibify.Identity), [Posts](https://github.com/Vibify/Vibify.Posts), [Chats](https://github.com/Vibify/Vibify.Chats) and [Follows](https://github.com/Vibify/Vibify.Follows). They sit behind an [nginx gateway](https://github.com/Vibify/Vibify.Gateway) and talk to each other through Kafka events. It started as a single repository called InstaConnect, and each service now has its own.

| Repository | What it does | CI |
|---|---|---|
| [**Vibify.Identity**](https://github.com/Vibify/Vibify.Identity) | Users, sign-in, roles and password reset | [![CI](https://github.com/Vibify/Vibify.Identity/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/Vibify/Vibify.Identity/actions/workflows/ci.yml) |
| [**Vibify.Posts**](https://github.com/Vibify/Vibify.Posts) | Posts, comments and likes | [![CI](https://github.com/Vibify/Vibify.Posts/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/Vibify/Vibify.Posts/actions/workflows/ci.yml) |
| [**Vibify.Chats**](https://github.com/Vibify/Vibify.Chats) | Chats and real-time messages | [![CI](https://github.com/Vibify/Vibify.Chats/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/Vibify/Vibify.Chats/actions/workflows/ci.yml) |
| [**Vibify.Follows**](https://github.com/Vibify/Vibify.Follows) | Followers and real-time notifications | [![CI](https://github.com/Vibify/Vibify.Follows/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/Vibify/Vibify.Follows/actions/workflows/ci.yml) |
| [**Vibify.Gateway**](https://github.com/Vibify/Vibify.Gateway) | The nginx gateway in front of all services | [![CI](https://github.com/Vibify/Vibify.Gateway/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/Vibify/Vibify.Gateway/actions/workflows/ci.yml) |
| [**Vibify.Common**](https://github.com/Vibify/Vibify.Common) | Shared code, published as NuGet packages | [![CI](https://github.com/Vibify/Vibify.Common/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/Vibify/Vibify.Common/actions/workflows/ci.yml) |
| [**Vibify.Infrastructure**](https://github.com/Vibify/Vibify.Infrastructure) | Docker Compose stacks that run the platform | [![CI](https://github.com/Vibify/Vibify.Infrastructure/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/Vibify/Vibify.Infrastructure/actions/workflows/ci.yml) |

- Each service follows Clean Architecture, with MediatR commands and queries, FluentValidation and Mapster
- [Shared code](https://github.com/Vibify/Vibify.Common) and event contracts are versioned and published as NuGet packages
- Event-driven messaging over Kafka with MassTransit, with SASL authentication, retries for transient failures and a MongoDB inbox and outbox
- MongoDB with transactions, Redis for caching and SignalR for real-time chat and notifications
- Unit, integration and functional tests using xUnit, NSubstitute and Testcontainers
- GitHub Actions pipelines that test every change and publish the packages and Docker images
- One [Docker Compose stack](https://github.com/Vibify/Vibify.Infrastructure) runs the whole platform with Grafana, checked end to end by a smoke test, and each service also starts on its own with a lighter one

### What I work with

**Languages and frameworks:** C#, .NET, ASP.NET Core<br>
**Data:** MongoDB, SQL Server, MySQL, Redis<br>
**Messaging:** Kafka, RabbitMQ, MassTransit, SignalR<br>
**Testing:** xUnit, NSubstitute, FluentAssertions, Testcontainers<br>
**Tooling:** Docker, nginx, GitHub Actions, OpenTelemetry, Git, Jira

### Get in touch

[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=flat&logo=instagram&logoColor=white)](https://www.instagram.com/mihailnikolov1/)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=flat&logo=leetcode&logoColor=black)](https://leetcode.com/VTUMihail/)
