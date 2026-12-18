Sure. Here’s a more detailed walkthrough of how the auth service works and how its pieces connect. I’m treating the duplicated path you sent as **`/home/rayane/thh/backend/auth`**.

## 1. What the auth service is responsible for

Think of the auth service as the system’s **identity and access manager**. It owns the main user records and answers questions such as:

- Who is this user?
- Is their account active?
- What role do they have?
- Are these credentials valid?
- Are these two users friends?
- Can they access this friend conversation?

Other services handle their own data. For example, the notification service stores notifications and tracks live WebSocket connections. But auth supplies the user identity and checks access.

```mermaid
flowchart TD
  UI[React app] -->|Login, profile, friends, chat| Auth[Auth service]
  Auth --> DB[(Auth database)]
  Auth -->|Create notifications and look up presence| Notif[Notification service]
  UI -->|Notifications and live presence connection| Notif
  UI --> Proxy[Nginx reverse proxy]
  Proxy -->|Ask auth to verify protected requests| Auth
  Proxy --> Other[Pool, loan, scheduler and circle services]
```

The main startup and route files are [index.js](/home/rayane/thh/backend/auth/auth-src/index.js:1) and [auth.routes.js](/home/rayane/thh/backend/auth/auth-src/routes/auth.routes.js:1).

## 2. What happens when the service starts

In [index.js](/home/rayane/thh/backend/auth/auth-src/index.js:1), the service:

1. Creates an Express app.
2. Enables JSON request parsing and cookie parsing.
3. Sets up a short-lived Express session used for OAuth state.
4. Initializes Passport, which provides the JWT and GitHub strategies.
5. Enables cross-origin requests with cookies.
6. Serves uploaded avatar files under `/uploads`.
7. Mounts user-facing routes at `/auth` and internal routes at `/internal`.
8. Starts the HTTP server.
9. Starts the background worker for friend-message notifications.
10. Attaches a separate WebSocket handler for friend chat.

The Express session in this setup is used for the OAuth handshake. The regular logged-in session is represented by JWTs, with refresh-token sessions also recorded in the database.

The [Dockerfile](/home/rayane/thh/backend/auth/auth-src/Dockerfile:1) builds the Node service. [start.sh](/home/rayane/thh/backend/auth/auth-src/start.sh:1) generates Prisma’s client and syncs the database schema before starting the app.

## 3. The GitHub OAuth2 flow, step by step

OAuth2 is the process that lets your app ask GitHub to confirm a user’s identity. GitHub does not issue the user’s MicroLend access token; after GitHub confirms the identity, **your auth service issues its own JWTs**.

### Step A: The user starts sign-in

The GitHub button in [LoginForm.jsx](/home/rayane/thh/front-end/src/features/auth/components/LoginForm.jsx:19) sends the whole browser to:

```text
GET /auth/github
```

The route checks that the GitHub client settings are configured. If they are, Passport redirects the browser to GitHub and requests access to the user’s email information. The strategy enables OAuth state checking, which helps the service reject a callback that does not match the sign-in attempt it started. See [auth.routes.js](/home/rayane/thh/backend/auth/auth-src/routes/auth.routes.js:72) and [passport.js](/home/rayane/thh/backend/auth/auth-src/lib/passport.js:70).

### Step B: GitHub gets the user’s consent

GitHub shows the user its authorization screen. If the user approves, GitHub redirects the browser back to the callback URL configured for this app. That request includes a short-lived authorization code and the state value.

The route is:

```text
GET /auth/github/callback
```

### Step C: Passport exchanges the code and identifies the account

Passport handles the code exchange with GitHub and then runs the strategy callback in [passport.js](/home/rayane/thh/backend/auth/auth-src/lib/passport.js:85). That code:

1. Looks for an existing account with the same `github_id`.
2. Rejects the sign-in if that linked account is frozen or otherwise not active.
3. If there is no linked account, asks GitHub for the verified primary email.
4. Creates a local user record with the GitHub ID, a username, and GitHub’s avatar.
5. Generates a random password value and stores only its bcrypt hash. The user is meant to use GitHub sign-in, not that random password.

The service matches returning GitHub users by **GitHub ID**. If the GitHub email already belongs to a different local account, it does not automatically connect the two accounts by email.

### Step D: Auth creates MicroLend tokens

After Passport supplies a user, [githubCallback](/home/rayane/thh/backend/auth/auth-src/controllers/auth.controller.js:255):

1. Creates an access JWT and a refresh JWT.
2. Stores the refresh token as a row in `user_sessions`.
3. Sends the tokens in HTTP-only cookies.
4. Redirects the browser to `/dashboard`.

The access JWT identifies the user and their role. The refresh token also gets a unique JWT ID and is checked against the database when used. OAuth tokens from GitHub are used to retrieve identity information; they are not your app’s login tokens.

```mermaid
sequenceDiagram
  actor User
  participant UI as React login
  participant Auth as Auth service
  participant GitHub
  participant DB as Auth database

  User->>UI: Click GitHub sign-in
  UI->>Auth: GET /auth/github
  Auth->>GitHub: Redirect user for authorization
  GitHub->>User: Request permission
  GitHub->>Auth: Redirect to callback with code and state
  Auth->>GitHub: Exchange code and request profile
  GitHub-->>Auth: Profile and verified email data
  Auth->>DB: Find linked user or create one
  Auth->>DB: Save refresh-token session
  Auth-->>UI: Set cookies and redirect to dashboard
```

If Passport fails, the callback redirects to the frontend with `?oauth=github_failed`, and the login page removes that query parameter.

## 4. Password login, registration, and JWT sessions

The password routes use a different path from GitHub OAuth, but they end with the same kind of MicroLend tokens.

### Registration

`POST /auth/register` validates the email, password, and username. Usernames must be 3–20 characters and use letters, numbers, underscores, or hyphens. The service hashes the password with bcrypt and stores the new user. It then issues tokens and attempts to email a verification code. See [validate.js](/home/rayane/thh/backend/auth/auth-src/middleware/validate.js:17) and [auth.service.js](/home/rayane/thh/backend/auth/auth-src/services/auth.service.js:69).

### Password login

`POST /auth/login` checks the password against the stored bcrypt hash. It also runs bcrypt comparison against a dummy hash when the email is unknown, which helps make the “unknown email” and “wrong password” paths more similar in timing. Both failures return the same message: “Invalid email or password.” Login is rate-limited to 10 attempts per IP in 15 minutes. See [auth.service.js](/home/rayane/thh/backend/auth/auth-src/services/auth.service.js:244) and [auth.routes.js](/home/rayane/thh/backend/auth/auth-src/routes/auth.routes.js:12).

### Access and refresh tokens

Your tokens have different purposes:

| Token | Purpose | Lifetime in the code | Where it is checked |
|---|---|---:|---|
| Access JWT | Authorizes API requests | 15 minutes | Passport JWT middleware, or Nginx’s auth check |
| Refresh JWT | Gets a new access JWT | 7 days | Verified by auth and looked up in `user_sessions` |

The browser’s React auth provider stores the access token in its in-memory auth state. When the page starts, it calls `/auth/refresh` using cookies, then calls `/auth/users/me` with the returned access token. It refreshes periodically while the user is signed in. See [useAuth.jsx](/home/rayane/thh/front-end/src/features/auth/hooks/useAuth.jsx:30).

For a normal password login or registration, the controller sets the access cookie with a 24-hour cookie lifetime, but the JWT inside it still expires after 15 minutes. The cookie’s lifetime does not extend the token’s validity. GitHub login sets that cookie for 15 minutes. In both cases, the React app uses the returned access token for its Bearer requests.

### Logging out

- `POST /auth/logout` deletes the current refresh-token session and clears the cookies.
- `POST /auth/logout-all` deletes all refresh-token sessions for the authenticated user.
- `POST /auth/refresh` verifies the refresh JWT, checks its database session and expiry, then creates a new access JWT.

That database check matters: a refresh JWT that has been logged out or removed from `user_sessions` cannot refresh the session.

## 5. How requests are authenticated

For most auth routes, [authenticate.js](/home/rayane/thh/backend/auth/auth-src/middleware/authenticate.js:1) runs Passport’s JWT strategy. The strategy expects a Bearer token in the `Authorization` header. It verifies the signature, requires `tokenType: "access"`, loads the user, and rejects users whose status is not `active`. See [passport.js](/home/rayane/thh/backend/auth/auth-src/lib/passport.js:13).

Admin routes add [requireAdmin.js](/home/rayane/thh/backend/auth/auth-src/middleware/requireAdmin.js:1), which checks that the authenticated user has the `admin` role.

Some requests to other backend services pass through Nginx. Nginx calls the auth service’s `/internal/verify-user` endpoint first. Auth checks the access token and active user status, then returns the user ID and role in response headers. Nginx forwards those identity headers to the downstream service. The Nginx wiring is in [nginx.conf](/home/rayane/thh/front-end/nginx.conf:43), and the check is in [internal.routes.js](/home/rayane/thh/backend/auth/auth-src/routes/internal.routes.js:38).

## 6. User profiles and account management

The auth routes cover more than login:

- `GET /auth/users/me`, `PATCH /auth/users/me`, and `DELETE /auth/users/me` get, update, and delete the current user.
- `GET /auth/users/:username` returns a limited public profile.
- `GET /auth/users/search?q=...` searches usernames.
- Avatar routes upload or remove an avatar.
- Password change verifies the old password and removes existing refresh sessions afterward.
- Admin routes can edit users, freeze accounts, change roles, and delete users.

Public profile data is deliberately limited to fields such as username, bio, avatar, and account creation date. The user’s email and password hash are not returned by that endpoint. See [auth.service.public.js](/home/rayane/thh/backend/auth/auth-src/services/auth.service.public.js:4).

Avatar uploads use Multer with a 2 MB limit and accept JPEG, PNG, or WebP MIME types. The controller then uses Sharp to rotate, resize, and convert the image to WebP before saving it. See [avatarUpload.js](/home/rayane/thh/backend/auth/auth-src/middleware/avatarUpload.js:1) and [avatar.controller.js](/home/rayane/thh/backend/auth/auth-src/controllers/avatar.controller.js:44).

### Email verification

The verification code is six digits, valid for 10 minutes, and stored as a SHA-256 hash rather than plain text. A user gets up to five attempts; after the fifth incorrect attempt, that code is marked as used. A successful verification sets `email_verified` to true. See [auth.service.js](/home/rayane/thh/backend/auth/auth-src/services/auth.service.js:516).

## 7. How the friend system works

A friendship is one database row with a requester, an addressee, and a status. The statuses mean:

- `PENDING`: a request was sent and is waiting for the recipient.
- `ACCEPTED`: the two accounts are friends.
- `REJECTED`: the request was rejected or the friendship was removed.

The routes are:

| Route | Meaning |
|---|---|
| `POST /auth/friends/request` | Send a friend request |
| `POST /auth/friends/accept` | Accept a request using its relationship ID |
| `POST /auth/friends/reject` | Reject a request |
| `GET /auth/friends/listrequested` | List requests received by the current user |
| `GET /auth/friends/list` | List accepted friends |
| `GET /auth/friends/status/:friendId` | Check the relationship status |
| `DELETE /auth/friends/:friendId` | Remove an accepted friend |

The service uses the authenticated user as the requester or recipient; clients do not get to choose that identity. When accepting a request, it checks that the current user is the request’s addressee. When removing a friend, it changes the relationship to `REJECTED` and closes any open chat sockets for that conversation. See [friend.service.js](/home/rayane/thh/backend/auth/auth-src/services/friend.service.js:81).

When one user sends another a request, auth asks the notification service to create a friend-request notification. Acceptance similarly notifies the original requester. Those notification calls are asynchronous: a failed notification is logged, but the friend action itself has already succeeded.

## 8. Friend chat: saved messages and live delivery

Chat has two delivery paths:

1. **HTTP** stores and loads messages.
2. **WebSocket** pushes new messages to people already viewing the conversation.

Messages are stored in `friend_messages` and linked to the friendship row. This means the message history has a specific relationship attached to it. The service checks that the friendship is accepted and both users are active before returning or saving messages. The check and the database locks help prevent a message operation from racing with removal of the friendship or account changes.

History is paged in batches of 50. A `before` cursor loads older messages; an `after` cursor loads newer ones. Each message includes a client-generated UUID. If the client retries the same message with the same UUID and text, the server returns the existing message instead of storing a duplicate. If that UUID is reused with different text, the service returns a conflict. See [friend-chat.controller.js](/home/rayane/thh/backend/auth/auth-src/controllers/friend-chat.controller.js:22) and [friend-chat.service.js](/home/rayane/thh/backend/auth/auth-src/services/friend-chat.service.js:10).

For live chat, the client opens `/auth/friends/chat/ws` and sends an access token plus the friend ID as its first WebSocket message. The server verifies the access token, checks the friendship and account status, then subscribes that socket to the conversation. New messages are broadcast to the sockets in that conversation. The server also sends heartbeats and closes subscriptions when the conversation becomes unavailable. See [friend-chat-socket.service.js](/home/rayane/thh/backend/auth/auth-src/services/friend-chat-socket.service.js:76).

When a message is saved, auth queues a notification for the other user. A worker tries delivery immediately and checks for pending work every 15 seconds. Failed delivery is eligible for another attempt after 60 seconds. That notification is separate from the live chat message: a connected user can get the WebSocket event, while the notification provides an alert/history item. See [friend-chat-notifications.service.js](/home/rayane/thh/backend/auth/auth-src/services/friend-chat-notifications.service.js:8).

## 9. Online status and the notification service

“Online” here means **the notification service currently has an open WebSocket connection for that user**.

The frontend notification provider connects to the notification service over WebSocket. The notification service validates the JWT and records the socket in an in-memory map. It supports multiple tabs per user: closing one tab removes only that tab’s connection. See [socket.manager.js](/home/rayane/thh/backend/notification-svc/src/sockets/socket.manager.js:6).

When auth builds the friend list, it sends friend IDs to the notification service’s internal presence endpoint. That endpoint checks which IDs currently have open sockets and returns online flags. Auth adds those flags to the friend-list response. See [notification.service.js](/home/rayane/thh/backend/auth/auth-src/services/notification.service.js:23) and [internal.routes.js](/home/rayane/thh/backend/notification-svc/src/routes/internal.routes.js:18).

This presence is transient. It is not a permanent database field, and a missing presence key or unavailable notification service can make a friend appear offline. Because the connection map is in memory, it also reflects the notification service instance that receives the presence request.

## 10. What the database models represent

The main Prisma schema is [schema.prisma](/home/rayane/thh/backend/auth/auth-src/prisma/schema.prisma:10).

| Model | Purpose |
|---|---|
| `users` | Account identity, profile, role, GitHub ID, and status |
| `user_sessions` | Refresh tokens that are currently allowed to refresh access |
| `email_verification_codes` | Hashed codes, expiry time, attempt count, and used flag |
| `friendships` | Requester, addressee, status, timestamps |
| `friend_messages` | Message text, sender, friendship, client message ID, and notification retry state |
| `Prodcast` | Tracks whether each other service has completed deletion cleanup |

The database relation between users and messages/friendships also supports cascading cleanup. For account deletion, the auth service first removes friendships and sessions, clears sensitive profile fields, marks the account deleted, and then asks the other services to remove that user’s data. See [user-deletion.service.js](/home/rayane/thh/backend/auth/auth-src/services/user-deletion.service.js:12) and [prodcast.service.js](/home/rayane/thh/backend/auth/auth-src/services/prodcast.service.js:3).

## 11. A route and file map

- [auth.routes.js](/home/rayane/thh/backend/auth/auth-src/routes/auth.routes.js:1): User-facing route table.
- [internal.routes.js](/home/rayane/thh/backend/auth/auth-src/routes/internal.routes.js:1): Nginx verification and service-to-service routes.
- [auth.controller.js](/home/rayane/thh/backend/auth/auth-src/controllers/auth.controller.js:1): Translates HTTP requests and responses into service calls.
- [auth.service.js](/home/rayane/thh/backend/auth/auth-src/services/auth.service.js:1): Account, login, session, verification, profile, and admin business logic.
- [auth.service.public.js](/home/rayane/thh/backend/auth/auth-src/services/auth.service.public.js:1): Public search/profile and admin lookup functions.
- [friend.service.js](/home/rayane/thh/backend/auth/auth-src/services/friend.service.js:1): Friendship state and transitions.
- `friend-chat-*`: Chat permissions, persistence, WebSockets, and notification delivery.
- [notification.service.js](/home/rayane/thh/backend/auth/auth-src/services/notification.service.js:1): Auth’s HTTP client for notifications and presence.
- [user-deletion.service.js](/home/rayane/thh/backend/auth/auth-src/services/user-deletion.service.js:1): User anonymization and cleanup kickoff.
- [prodcast.service.js](/home/rayane/thh/backend/auth/auth-src/services/prodcast.service.js:1): Retries deletion requests to connected services.
- [passport.js](/home/rayane/thh/backend/auth/auth-src/lib/passport.js:1): GitHub OAuth and JWT strategies.
- [prisma.js](/home/rayane/thh/backend/auth/auth-src/lib/prisma.js:1): Creates the Prisma database client.
- `middleware/`: JWT checks, admin checks, payload validation, upload validation, and internal-token validation.
- `prisma/`: Database schema and migrations.
- `auth-database/`: PostgreSQL image and SQL schema setup.

## 12. An authorization detail to review

The route `POST /auth/internal/auth/role` is registered without the `authenticate` or `requireAdmin` middleware, even though its controller changes a user’s role. Nginx blocks public requests under `/auth/internal`, but the route itself does not check who is calling it. Any service able to reach the auth container may therefore be able to call it directly. The relevant code is in [auth.routes.js](/home/rayane/thh/backend/auth/auth-src/routes/auth.routes.js:100); the public-path block is in [nginx.conf](/home/rayane/thh/front-end/nginx.conf:32).

I didn’t change files or run tests; this is a deeper explanation of the current implementation.