# Go Electrify — Backend

REST API for an EV charging station system: drivers book a charger, charge, and pay from an in-app wallet; staff and admins manage stations, chargers and incidents.

Web client: [go-electrify-frontend](https://github.com/Go-Electrify-FrontEnd/go-electrify-frontend)

## Tech stack

- .NET 9, ASP.NET Core Web API, Entity Framework Core
- PostgreSQL, Redis
- Ably (realtime), PayOS (wallet top-up), Resend (email)
- JWT, Google OAuth, email OTP
- Docker, GitHub Actions, Render

## Architecture

```mermaid
flowchart LR
    Web[Web client] -->|REST + JWT| Api
    Dock[Charging dock] -->|REST + Dock JWT| Api
    subgraph Backend
        Api[GoElectrify.Api<br/>controllers, background jobs] --> BLL[GoElectrify.BLL<br/>business rules, contracts]
        Api --> DAL[GoElectrify.DAL<br/>repositories, infrastructure]
        DAL -->|implements contracts| BLL
    end
    DAL --> PG[(PostgreSQL)]
    DAL --> Redis[(Redis)]
    DAL --> Resend
    Api --> Ably
    BLL --> PayOS
    Ably -.realtime events.-> Web
    Ably -.realtime events.-> Dock
```

`GoElectrify.DockConsole` is a small service that simulates a charging dock.

## Design notes

**Sessions that stop reporting.** A dock can lose power or network in the middle of a charge and never send "complete". A background service scans running sessions every 10 seconds and stops one if no telemetry arrives within 120 seconds of starting, or if telemetry goes silent for 60 seconds. A second service marks chargers offline when their heartbeat is older than 90 seconds (configurable).

**Separate identities for people and devices.** Docks authenticate with their own JWT scheme, signing key and audience, so a user token cannot be used as a device token. A dock can only start or complete the session on its own charger.

**Passwordless sign-in.** Email OTP expires after 5 minutes, with limits on requests (3 per 10 minutes) and verification attempts (5 per 10 minutes) and a 15-minute lockout, all kept in Redis. Refresh tokens are stored as SHA-256 hashes and rotated on every refresh.

## Run locally

Requirements: .NET 9 SDK, PostgreSQL, Redis.

Set these with `dotnet user-secrets` or environment variables:

| Key | Purpose |
|---|---|
| `ConnectionStrings__PostgreSql` | Database |
| `ConnectionStrings__Redis` | `redis://` or `rediss://` URL |
| `Jwt__Secret` | User token signing key (32+ characters) |
| `DockAuth__SigningKey` | Dock token signing key (32+ characters) |
| `Resend__ApiToken` | Email delivery |
| `Ably__ApiKey` | Realtime |
| `PayOS__ClientId`, `PayOS__ApiKey`, `PayOS__ChecksumKey` | Payments |
| `Authentication__Google__ClientId`, `Authentication__Google__ClientSecret` | Google sign-in |

```bash
dotnet run --project GoElectrify.Api
```

Database migrations run on startup. Swagger UI is at `/swagger`.

## My contributions

I'm [@ivorlee22](https://github.com/ivorlee22), one of the backend developers on this team project. I authored 68 of the 72 merged pull requests; the code was written by several people. My main areas:

- **Authentication:** email OTP, Google OAuth, JWT with refresh token rotation
- **Charging sessions:** start, bind booking, complete; dock endpoints and dock authentication
- **Reliability:** session and heartbeat watchdogs
- **Realtime:** Ably token issuing and session events
- **Management APIs:** chargers, subscription plans, user profile
- **Dock simulator**

## License

[MIT](LICENSE)
