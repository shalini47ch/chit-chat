# Chit Chat

A REST API and real-time messaging backend for one-to-one and group chats. It is built with Node.js, Express, MongoDB/Mongoose, JSON Web Tokens, and Socket.IO.

> The frontend source is not included in this repository. Its deployed URL is referenced in the CORS configuration.

## Features

- User registration and login
- Password hashing with bcrypt
- JWT-based authentication
- Search for users by name or email
- One-to-one chat creation and reuse
- Group chat creation, renaming, and membership management
- Send and retrieve chat messages
- Latest-message tracking for chat previews
- Real-time connection, typing, and message events with Socket.IO
- Shared guest login for quick access
- CORS support for local and configured Vercel frontend origins

## Tech stack

- **Runtime:** Node.js 22
- **Framework:** Express
- **Database:** MongoDB with Mongoose
- **Authentication:** JSON Web Tokens
- **Passwords:** bcryptjs
- **Real-time communication:** Socket.IO
- **Deployment:** Vercel

## Repository structure

```text
chit-chat/
├── backend/
│   ├── config/
│   │   ├── db.js                 # MongoDB connection
│   │   └── generateToken.js      # JWT creation
│   ├── controllers/              # Route business logic
│   ├── middleware/
│   │   ├── authMiddleware.js     # Bearer token protection
│   │   └── errorMiddleware.js    # 404 and error responses
│   ├── models/                   # User, Chat, and Message schemas
│   ├── routes/                   # API route definitions
│   └── server.js                 # Express app and Socket.IO setup
├── package.json
├── package-lock.json
└── vercel.json                   # Vercel serverless configuration
```

## Prerequisites

- Node.js 22
- npm
- A MongoDB database (MongoDB Atlas or a local MongoDB instance)

## Environment variables

Create a `.env` file in the repository root:

```dotenv
MONGO_URI=mongodb+srv://<username>:<password>@<cluster>/<database>
JWT_TOKEN=<a-long-random-secret>
PORT=5000
CLIENT_URL=http://localhost:3000
```

| Variable | Required | Description |
| --- | --- | --- |
| `MONGO_URI` | Yes | MongoDB connection string used by Mongoose |
| `JWT_TOKEN` | Yes | Secret used to sign and verify JWT bearer tokens |
| `PORT` | No | HTTP port for local use; defaults to `5000` |
| `CLIENT_URL` | No | Comma-separated allowed frontend origin(s), for example `https://app.example.com,http://localhost:3000` |

Use a strong, unique JWT secret and never commit `.env` or database credentials to source control.

## Local setup

```bash
git clone https://github.com/shalini47ch/chit-chat.git
cd chit-chat
npm install
```

Create the `.env` file described above, then start the API:

```bash
npm start
```

The server listens on `http://localhost:5000` by default. The health/root endpoint is:

```text
GET http://localhost:5000/
```

Successful startup also requires a reachable MongoDB instance.

## API

All `/api/chat` and `/api/message` routes require authentication. Protected routes must include the JWT returned at login or registration:

```http
Authorization: Bearer <token>
```

### Users

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/api/user` | Public | Register a user |
| `POST` | `/api/user/login` | Public | Log in and receive a JWT |
| `GET` | `/api/user?search=<query>` | Protected | Search for users, excluding the authenticated user |

Registration body:

```json
{
  "name": "Example User",
  "email": "user@example.com",
  "password": "strong-password",
  "pic": "https://example.com/avatar.jpg"
}
```

The `pic` field is optional; the user model provides a default avatar.

### Chats

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/api/chat` | Protected | Find or create a one-to-one chat |
| `GET` | `/api/chat` | Protected | Fetch chats for the authenticated user |
| `POST` | `/api/chat/group` | Protected | Create a group chat |
| `PUT` | `/api/chat/rename` | Protected | Rename a group chat; group admin only |
| `PUT` | `/api/chat/groupadd` | Protected | Add a member; group admin only |
| `PUT` | `/api/chat/groupremove` | Protected | Remove a member; group admin or member only |

One-to-one chat body:

```json
{
  "userId": "<other-user-id>"
}
```

Group creation body:

```json
{
  "name": "Project Team",
  "users": "[\"<user-id-1>\",\"<user-id-2>\"]"
}
```

`users` is a JSON-encoded array. The authenticated user is automatically added as the group admin.

### Messages

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/api/message` | Protected | Send a message |
| `GET` | `/api/message/:chatId` | Protected | Get messages for a chat |

Send-message body:

```json
{
  "chatId": "<chat-id>",
  "content": "Hello!"
}
```

Only users who belong to the chat can send or retrieve its messages.

## Shared guest account

The login controller can automatically create a shared guest account when these credentials are used:

```text
Email: guest@example.com
Password: 123456
```

This guest account is intended for demonstrations and should not be used for sensitive or private data.

## Real-time events

The Socket.IO server exposes these client events:

| Event | Direction | Purpose |
| --- | --- | --- |
| `setup` | Client to server | Join the room identified by the authenticated user's ID |
| `connected` | Server to client | Confirm a successful setup |
| `join chat` | Client to server | Join a chat room |
| `typing` | Client to server | Notify room members that the user is typing |
| `stop typing` | Client to server | Notify room members that typing has stopped |
| `new message` | Client to server | Broadcast a message to other chat members |
| `message recieved` | Server to client | Receive a real-time message |

Socket.IO authentication is not currently enforced by a separate middleware. Applications that expose the API publicly should add and verify event authentication before relying on real-time rooms.

## CORS

CORS accepts:

- Origins listed in `CLIENT_URL`, separated by commas
- `http://localhost` with any port
- The configured Chit Chat frontend Vercel domain and matching preview domains

## Deployment

`vercel.json` routes incoming requests to `backend/server.js` as a Vercel Node.js function.

Configure these environment variables in the Vercel project:

- `MONGO_URI`
- `JWT_TOKEN`
- `CLIENT_URL`

Redeploy after changing environment variables. For a persistent Socket.IO deployment, use a platform that supports WebSockets or long-lived Node.js servers. Vercel serverless functions are better suited to the REST API than persistent socket connections.

## Error handling

The API returns JSON-style errors through the shared Express error middleware. Typical status codes are:

- `400` — invalid or missing request data
- `401` — missing or invalid bearer token
- `403` — authenticated user lacks chat or group permission
- `404` — resource or route not found
- `500` — unexpected server error

## Troubleshooting

- **MongoDB connection fails:** verify `MONGO_URI`, database credentials, network access, and IP allowlists.
- **Requests return 401:** ensure the `Authorization` header uses `Bearer <token>` and that `JWT_TOKEN` matches the server secret.
- **Frontend requests are blocked:** add its exact origin to `CLIENT_URL`.
- **Port 5000 is occupied:** set `PORT` to an available port.
- **Socket.IO does not connect:** confirm the frontend points to the deployed server and that its transport/deployment environment supports WebSockets.

## Contributing

1. Fork the repository.
2. Create a descriptive feature branch.
3. Keep changes focused and add or update tests where behavior changes.
4. Run the application locally before opening a pull request.
5. Open a pull request against `main` with a clear description and test steps.

## License

The package metadata declares the **ISC** license.
