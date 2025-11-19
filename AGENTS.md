# AGENTS.md

## Project Overview
This is a social media API (DevBook) built with Go, featuring user management, publications, followers system, and authentication using JWT tokens.

## Recent Development History

### Initial Release - September 12, 2025
**Commit:** `298ef8b` - feat: add like and unlike functionalities for publications with authentication

This commit represents the initial implementation of the complete social media API with the following features:

## Core Features Implemented

### 1. Authentication & Authorization
- **JWT Token-based Authentication**: Secure authentication system using JSON Web Tokens
- **Middleware Protection**: Routes protected by authentication middleware
- **Token Validation**: Extract and validate user ID from tokens
- **Location**: `src/autenticacao/token.go`, `src/middlewares/middlewares.go`

### 2. User Management
**Controllers**: `src/controllers/usuarios.go`

Endpoints implemented:
- `POST /usuarios` - Create new user (public)
- `GET /usuarios` - Search users by name or nick (authenticated)
- `GET /usuarios/{usuarioId}` - Get user by ID (authenticated)
- `PUT /usuarios/{usuarioId}` - Update user (authenticated, owner only)
- `DELETE /usuarios/{usuarioId}` - Delete user (authenticated, owner only)
- `POST /usuarios/{usuarioId}/seguir` - Follow user (authenticated)
- `POST /usuarios/{usuarioId}/parar-de-seguir` - Unfollow user (authenticated)
- `GET /usuarios/{usuarioId}/seguidores` - Get user followers (authenticated)
- `GET /usuarios/{usuarioId}/seguindo` - Get users being followed (authenticated)
- `POST /usuarios/{usuarioId}/atualizar-senha` - Update password (authenticated, owner only)

Key features:
- Password hashing with bcrypt
- User validation (name, nick, email)
- Follower system with cascading deletes
- Search functionality by name or nickname
- Authorization checks (users can only modify their own data)

### 3. Publications System
**Controllers**: `src/controllers/publicacoes.go`

Endpoints implemented:
- `POST /publicacoes` - Create publication (authenticated)
- `GET /publicacoes` - Get feed (authenticated user + followed users)
- `GET /publicacoes/{publicacaoId}` - Get single publication (authenticated)
- `PUT /publicacoes/{publicacaoId}` - Update publication (authenticated, author only)
- `DELETE /publicacoes/{publicacaoId}` - Delete publication (authenticated, author only)
- `GET /publicacoes/usuarios/{usuarioId}` - Get all publications by user (authenticated)
- `POST /publicacoes/{publicacaoId}/curtir` - Like publication (authenticated)
- `POST /publicacoes/{publicacaoId}/descurtir` - Unlike publication (authenticated)

Key features:
- Publications linked to author
- Feed system showing user's publications and followed users' publications
- Like/unlike functionality
- Authorization checks (users can only modify their own publications)
- Cascading deletes when user is deleted

### 4. Database Layer
**Location**: `src/repositorios/`

Two main repositories:
- **usuarios.go**: User repository with methods for CRUD operations, follow system, and password management
- **publicacoes.go**: Publications repository with methods for CRUD operations, feed generation, and like system

Database schema (`src/sql/schema.sql`):
- `usuarios` table: User information with timestamps
- `seguidores` table: Many-to-many relationship for followers
- `publicacoes` table: Publications linked to authors

All tables use InnoDB engine with UTF-8 support and proper foreign keys with CASCADE deletion.

### 5. Security
**Location**: `src/seguranca/seguranca.go`

Features:
- Password hashing using bcrypt
- Password verification
- Secure password storage

### 6. Configuration Management
**Location**: `src/config/config.go`

Environment variables:
- Database connection (host, port, user, password, database name)
- API port configuration
- JWT secret key

### 7. Project Structure
```
api/
├── main.go                          # Application entry point
├── src/
│   ├── autenticacao/               # JWT authentication
│   ├── banco/                      # Database connection
│   ├── config/                     # Configuration management
│   ├── controllers/                # HTTP handlers
│   │   ├── login.go
│   │   ├── publicacoes.go
│   │   └── usuarios.go
│   ├── middlewares/                # HTTP middlewares
│   ├── modelos/                    # Data models
│   │   ├── Publicacao.go
│   │   ├── Senha.go
│   │   └── Usuario.go
│   ├── repositorios/               # Database repositories
│   │   ├── publicacoes.go
│   │   └── usuarios.go
│   ├── respostas/                  # HTTP response helpers
│   ├── router/                     # Route configuration
│   │   └── rotas/
│   │       ├── login.go
│   │       ├── publicacoes.go
│   │       ├── rotas.go
│   │       └── usuarios.go
│   ├── seguranca/                  # Security utilities
│   └── sql/                        # Database schema
└── .env.example                    # Environment variables template
```

### 8. Dependencies
**go.mod** includes:
- gorilla/mux - HTTP router
- go-sql-driver/mysql - MySQL driver
- dgrijalva/jwt-go - JWT implementation
- joho/godotenv - Environment variables
- golang.org/x/crypto - Password hashing

## Technical Decisions

1. **Architecture**: Clean architecture with separation of concerns (controllers, repositories, models)
2. **Database**: MySQL with InnoDB for transaction support and referential integrity
3. **Authentication**: JWT tokens for stateless authentication
4. **Security**: Bcrypt for password hashing
5. **Error Handling**: Centralized error responses with appropriate HTTP status codes
6. **Validation**: Input validation at model level before database operations

## API Response Format
The API uses JSON for all responses with standardized error handling through the `respostas` package.

## Future Considerations
- Add likes table to track who liked which publications (currently just counting)
- Add comments system
- Add media upload functionality
- Implement pagination for feeds and searches
- Add rate limiting
- Implement refresh tokens
- Add email verification
- Add user profile pictures
