# FlutterGoDemo

A workout log app: a Flutter client talking to a Go gRPC service backed by PostgreSQL.

## What it does

- Register, log in, and manage an account (name, date of birth, email, deactivation)
- Create, list, edit and delete workout logs, each with a category (Chest, Back, Legs, Shoulders, Arms, Core, Cardio, Other)
- Filter logs by category, search by date (year, month or day), and sort newest or oldest first

The client and server share one contract, [`user.proto`](backend/internal/proto/user.proto), which defines `UserService` (register, login, profile, account deactivation and workout log CRUD). Passwords are stored as bcrypt hashes.

## Tech stack

- Backend: Go, gRPC, Protocol Buffers, GORM, PostgreSQL
- Frontend: Flutter (Dart) with the `grpc` and `protobuf` packages

## Project structure

```
backend/
  cmd/server/          entry point (gRPC server on :50051)
  internal/db/         database connection
  internal/proto/      user.proto and generated Go code
  internal/user/       user and workout log services
  internal/workout/    workout log model
frontend/flutter_frontend/
  lib/pages/           login, account and workout log screens
  lib/services/        gRPC channel
  lib/proto/           generated Dart code
```

## Running it

### 1. Database

Prerequisites: Go 1.25+, PostgreSQL, and the Flutter SDK (Dart `^3.10.0`). On macOS:

```bash
brew install postgresql@16
brew services start postgresql@16
createdb sample_db
```

The backend connects to PostgreSQL using these environment variables, with the defaults shown:

| Variable | Default |
|---|---|
| `DB_HOST` | `localhost` |
| `DB_PORT` | `5432` |
| `DB_USER` | `postgres` |
| `DB_PASSWORD` | `postgres` |
| `DB_NAME` | `sample_db` |

Set them if your local setup differs. Tables are created automatically on startup.

### 2. Backend

```bash
cd backend
go mod tidy
go run ./cmd/server
```

Expected output:

```text
connected to database
gRPC server listening on :50051
```

### 3. Frontend

The client connects to `localhost:50051` (see `lib/services/grpc_client.dart`). Change the host there when running on a physical device or an Android emulator.

```bash
cd frontend/flutter_frontend
flutter pub get
flutter run
```

## Regenerating gRPC code

The generated files are checked in. After editing `user.proto`, install the plugins and regenerate the Go code:

```bash
go install google.golang.org/protobuf/cmd/protoc-gen-go@latest
go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@latest

cd backend/internal/proto
protoc --go_out=. --go-grpc_out=. \
  --go_opt=paths=source_relative --go-grpc_opt=paths=source_relative \
  user.proto
```

The Dart bindings in `frontend/flutter_frontend/lib/proto/` are generated from the copy at `frontend/flutter_frontend/proto/user.proto`; keep the two files in sync.
