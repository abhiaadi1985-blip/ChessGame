# Multi-Player Chess Game with ELO Rating System - API Specifications

## 1. Overview

This document outlines the complete API specifications for our multi-player chess game platform. The API follows RESTful principles and provides endpoints for user management, game operations, rating systems, and all platform features.

## 2. API Architecture

### 2.1 API Design Principles
- **RESTful Design**: Resource-oriented API with proper HTTP methods
- **JSON Format**: JSON for all request/response bodies
- **Versioning**: API versioning through URL path (/api/v1/)
- **Stateless**: Each request contains all necessary information
- **Consistent Responses**: Standardized response format across all endpoints

### 2.2 Base URL
```
Production: https://api.chessgame.com/v1
Development: https://dev-api.chessgame.com/v1
```

### 2.3 Authentication
- **Bearer Token**: JWT token in Authorization header
- **API Key**: For service-to-service communication
- **Rate Limiting**: 100 requests per minute per user

## 3. Response Format

### 3.1 Success Response
```json
{
  "success": true,
  "data": {
    // Response data
  },
  "message": "Operation completed successfully",
  "timestamp": "2023-10-18T10:30:00Z",
  "requestId": "req_abc123def456"
}
```

### 3.2 Error Response
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": [
      {
        "field": "email",
        "message": "Invalid email format"
      }
    ]
  },
  "timestamp": "2023-10-18T10:30:00Z",
  "requestId": "req_abc123def456"
}
```

### 3.3 Pagination Response
```json
{
  "success": true,
  "data": [
    // Array of items
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 100,
    "totalPages": 5,
    "hasNext": true,
    "hasPrev": false
  },
  "timestamp": "2023-10-18T10:30:00Z",
  "requestId": "req_abc123def456"
}
```

## 4. Authentication Endpoints

### 4.1 User Registration
```http
POST /auth/register
Content-Type: application/json

{
  "username": "player123",
  "email": "player@example.com",
  "password": "SecurePass123!",
  "confirmPassword": "SecurePass123!",
  "termsAccepted": true
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "username": "player123",
      "email": "player@example.com",
      "emailVerified": false,
      "createdAt": "2023-10-18T10:30:00Z"
    },
    "tokens": {
      "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
      "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
      "expiresIn": 900
    }
  },
  "message": "User registered successfully"
}
```

### 4.2 User Login
```http
POST /auth/login
Content-Type: application/json

{
  "email": "player@example.com",
  "password": "SecurePass123!",
  "rememberMe": true
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "username": "player123",
      "email": "player@example.com",
      "rating": 1500,
      "role": "user"
    },
    "tokens": {
      "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
      "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
      "expiresIn": 900
    }
  },
  "message": "Login successful"
}
```

### 4.3 Refresh Token
```http
POST /auth/refresh
Content-Type: application/json
Authorization: Bearer {refreshToken}

{
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### 4.4 Logout
```http
POST /auth/logout
Authorization: Bearer {accessToken}
```

### 4.5 Password Reset Request
```http
POST /auth/reset-password
Content-Type: application/json

{
  "email": "player@example.com"
}
```

### 4.6 Password Reset Confirmation
```http
POST /auth/reset-password/confirm
Content-Type: application/json

{
  "token": "reset_token_here",
  "newPassword": "NewSecurePass123!",
  "confirmPassword": "NewSecurePass123!"
}
```

## 5. User Management Endpoints

### 5.1 Get User Profile
```http
GET /users/profile
Authorization: Bearer {accessToken}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "username": "player123",
    "email": "player@example.com",
    "profile": {
      "displayName": "Chess Master",
      "bio": "Passionate chess player",
      "country": "US",
      "profilePictureUrl": "https://cdn.example.com/avatars/user123.jpg"
    },
    "statistics": {
      "totalGames": 150,
      "wins": 90,
      "losses": 45,
      "draws": 15,
      "currentRating": 1500,
      "highestRating": 1650
    },
    "ratings": [
      {
        "type": "bullet",
        "rating": 1450,
        "gamesPlayed": 50
      },
      {
        "type": "blitz",
        "rating": 1500,
        "gamesPlayed": 75
      },
      {
        "type": "rapid",
        "rating": 1550,
        "gamesPlayed": 25
      }
    ]
  }
}
```

### 5.2 Update User Profile
```http
PUT /users/profile
Authorization: Bearer {accessToken}
Content-Type: application/json

{
  "profile": {
    "displayName": "Chess Master",
    "bio": "Passionate chess player",
    "country": "US"
  },
  "preferences": {
    "boardTheme": "dark",
    "pieceStyle": "classic",
    "soundEnabled": true,
    "notifications": {
      "gameInvites": true,
      "friendRequests": true,
      "tournaments": false
    }
  }
}
```

### 5.3 Get User Statistics
```http
GET /users/statistics
Authorization: Bearer {accessToken}
```

### 5.4 Get User Rating History
```http
GET /users/rating-history?timeControl=blitz&period=30d
Authorization: Bearer {accessToken}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "timeControl": "blitz",
    "period": "30d",
    "history": [
      {
        "date": "2023-10-18T10:30:00Z",
        "rating": 1500,
        "gameId": "550e8400-e29b-41d4-a716-446655440000",
        "result": "win",
        "ratingChange": +12
      },
      {
        "date": "2023-10-17T15:45:00Z",
        "rating": 1488,
        "gameId": "550e8400-e29b-41d4-a716-446655440001",
        "result": "loss",
        "ratingChange": -8
      }
    ]
  }
}
```

## 6. Game Management Endpoints

### 6.1 Create New Game
```http
POST /games
Authorization: Bearer {accessToken}
Content-Type: application/json

{
  "timeControl": {
    "type": "blitz",
    "initialTime": 300,
    "increment": 2
  },
  "color": "random", // "white", "black", "random"
  "rated": true,
  "opponentId": null, // null for matchmaking, specific ID for direct challenge
  "public": true
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "gameId": "550e8400-e29b-41d4-a716-446655440000",
    "status": "pending",
    "players": {
      "white": {
        "id": "550e8400-e29b-41d4-a716-446655440001",
        "username": "player123",
        "rating": 1500,
        "timeRemaining": 300
      },
      "black": null
    },
    "timeControl": {
      "type": "blitz",
      "initialTime": 300,
      "increment": 2
    },
    "createdAt": "2023-10-18T10:30:00Z"
  }
}
```

### 6.2 Get Game Details
```http
GET /games/{gameId}
Authorization: Bearer {accessToken}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "status": "active",
    "players": {
      "white": {
        "id": "550e8400-e29b-41d4-a716-446655440001",
        "username": "player123",
        "rating": 1500,
        "timeRemaining": 245.5
      },
      "black": {
        "id": "550e8400-e29b-41d4-a716-446655440002",
        "username": "opponent456",
        "rating": 1480,
        "timeRemaining": 298.2
      }
    },
    "board": {
      "fen": "rnbqkbnr/pppppppp/8/8/4P3/8/PPPP1PPP/RNBQKBNR b KQkq e3 0 1",
      "currentTurn": "black",
      "moveHistory": [
        {
          "moveNumber": 1,
          "player": "white",
          "from": "e2",
          "to": "e4",
          "notation": "e4",
          "timestamp": "2023-10-18T10:30:00Z"
        }
      ]
    },
    "timeControl": {
      "type": "blitz",
      "initialTime": 300,
      "increment": 2
    },
    "startedAt": "2023-10-18T10:30:00Z",
    "lastMoveAt": "2023-10-18T10:30:15Z"
  }
}
```

### 6.3 Make Move
```http
POST /games/{gameId}/moves
Authorization: Bearer {accessToken}
Content-Type: application/json

{
  "from": "e7",
  "to": "e5",
  "promotion": null // piece type for pawn promotion
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "move": {
      "id": "move_123456",
      "moveNumber": 2,
      "player": "black",
      "from": "e7",
      "to": "e5",
      "notation": "e5",
      "timestamp": "2023-10-18T10:30:45Z",
      "timeRemaining": {
        "white": 302.0,
        "black": 295.8
      }
    },
    "game": {
      "status": "active",
      "currentTurn": "white",
      "fen": "rnbqkbnr/pppp1ppp/8/4p3/4P3/8/PPPP1PPP/RNBQKBNR w KQkq e6 0 2"
    }
  }
}
```

### 6.4 Resign Game
```http
POST /games/{gameId}/resign
Authorization: Bearer {accessToken}
```

### 6.5 Offer Draw
```http
POST /games/{gameId}/draw-offer
Authorization: Bearer {accessToken}
```

### 6.6 Respond to Draw Offer
```http
POST /games/{gameId}/draw-response
Authorization: Bearer {accessToken}
Content-Type: application/json

{
  "accept": true
}
```

### 6.7 Get Active Games
```http
GET /games/active
Authorization: Bearer {accessToken}
```

### 6.8 Get Game History
```http
GET /games/history?page=1&limit=20&timeControl=blitz&result=win
Authorization: Bearer {accessToken}
```

## 7. Matchmaking Endpoints

### 7.1 Join Matchmaking Queue
```http
POST /matchmaking/join
Authorization: Bearer {accessToken}
Content-Type: application/json

{
  "timeControl": {
    "type": "blitz",
    "initialTime": 300,
    "increment": 2
  },
  "preferences": {
    "maxRatingDiff": 200,
    "preferredColor": "random"
  }
}
```

### 7.2 Leave Matchmaking Queue
```http
POST /matchmaking/leave
Authorization: Bearer {accessToken}
```

### 7.3 Get Matchmaking Status
```http
GET /matchmaking/status
Authorization: Bearer {accessToken}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "inQueue": true,
    "queueTime": 45,
    "estimatedWaitTime": 120,
    "timeControl": {
      "type": "blitz",
      "initialTime": 300,
      "increment": 2
    },
    "positionInQueue": 3
  }
}
```

## 8. Rating and Leaderboard Endpoints

### 8.1 Get Leaderboard
```http
GET /leaderboard?type=blitz&page=1&limit=50&country=US
```

**Response:**
```json
{
  "success": true,
  "data": {
    "type": "blitz",
    "period": "current",
    "entries": [
      {
        "rank": 1,
        "user": {
          "id": "550e8400-e29b-41d4-a716-446655440001",
          "username": "chessmaster",
          "country": "US",
          "profilePictureUrl": "https://cdn.example.com/avatars/chessmaster.jpg"
        },
        "rating": 2450,
        "gamesPlayed": 1250,
        "winRate": 78.5
      },
      {
        "rank": 2,
        "user": {
          "id": "550e8400-e29b-41d4-a716-446655440002",
          "username": "grandmaster99",
          "country": "RU",
          "profilePictureUrl": "https://cdn.example.com/avatars/gm99.jpg"
        },
        "rating": 2420,
        "gamesPlayed": 980,
        "winRate": 76.2
      }
    ],
    "userRank": 1250,
    "totalPlayers": 50000
  }
}
```

### 8.2 Get Rating Distribution
```http
GET /ratings/distribution?type=blitz
```

### 8.3 Get Rating Categories
```http
GET /ratings/categories
```

## 9. Tournament Endpoints

### 9.1 Get Tournaments
```http
GET /tournaments?status=upcoming&type=swiss&page=1&limit=20
```

### 9.2 Get Tournament Details
```http
GET /tournaments/{tournamentId}
```

### 9.3 Register for Tournament
```http
POST /tournaments/{tournamentId}/register
Authorization: Bearer {accessToken}
```

### 9.4 Get Tournament Standings
```http
GET /tournaments/{tournamentId}/standings
```

### 9.5 Get Tournament Games
```http
GET /tournaments/{tournamentId}/games?round=1
```

## 10. Analysis Endpoints

### 10.1 Request Game Analysis
```http
POST /analysis/request
Authorization: Bearer {accessToken}
Content-Type: application/json

{
  "gameId": "550e8400-e29b-41d4-a716-446655440000",
  "depth": 20,
  "includeVariations": true
}
```

### 10.2 Get Game Analysis
```http
GET /analysis/{gameId}
Authorization: Bearer {accessToken}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "gameId": "550e8400-e29b-41d4-a716-446655440000",
    "analysis": {
      "overallScore": 85.5,
      "accuracy": {
        "white": 92.3,
        "black": 78.7
      },
      "phases": {
        "opening": {
          "moves": 10,
          "accuracy": 95.0,
          "mistakes": 0,
          "blunders": 0
        },
        "middlegame": {
          "moves": 25,
          "accuracy": 88.5,
          "mistakes": 2,
          "blunders": 1
        },
        "endgame": {
          "moves": 15,
          "accuracy": 76.2,
          "mistakes": 3,
          "blunders": 1
        }
      },
      "criticalMoments": [
        {
          "moveNumber": 18,
          "fen": "r1bqkbnr/pppp1ppp/2n5/4p3/4P3/5N2/PPPP1PPP/RNBQKB1R w KQkq - 0 9",
          "evaluation": 0.5,
          "bestMove": "Nf3-g5",
          "playedMove": "Nf3-e1",
          "mistakeType": "mistake",
          "evaluationChange": -1.2
        }
      ]
    },
    "engineVersion": "Stockfish 15.1",
    "analysisDepth": 20,
    "analysisTime": "2023-10-18T10:45:00Z"
  }
}
```

## 11. Social Features Endpoints

### 11.1 Send Friend Request
```http
POST /friends/request
Authorization: Bearer {accessToken}
Content-Type: application/json

{
  "userId": "550e8400-e29b-41d4-a716-446655440002"
}
```

### 11.2 Respond to Friend Request
```http
POST /friends/request/{requestId}/respond
Authorization: Bearer {accessToken}
Content-Type: application/json

{
  "accept": true
}
```

### 11.3 Get Friends List
```http
GET /friends?status=accepted&page=1&limit=20
Authorization: Bearer {accessToken}
```

### 11.4 Send Game Invitation
```http
POST /games/invite
Authorization: Bearer {accessToken}
Content-Type: application/json

{
  "userId": "550e8400-e29b-41d4-a716-446655440002",
  "timeControl": {
    "type": "blitz",
    "initialTime": 300,
    "increment": 2
  },
  "color": "random",
  "rated": true,
  "message": "Want to play a game?"
}
```

## 12. WebSocket API

### 12.1 Connection
```javascript
const socket = io('wss://api.chessgame.com', {
  auth: {
    token: 'your_jwt_token_here'
  }
});
```

### 12.2 Game Events
```javascript
// Join game room
socket.emit('join-game', { gameId: 'game-id-here' });

// Listen for game updates
socket.on('game-update', (data) => {
  console.log('Game updated:', data);
});

// Listen for opponent moves
socket.on('move-made', (data) => {
  console.log('Opponent moved:', data);
});

// Listen for game end
socket.on('game-ended', (data) => {
  console.log('Game ended:', data);
});

// Listen for chat messages
socket.on('chat-message', (data) => {
  console.log('Chat message:', data);
});
```

### 12.3 Matchmaking Events
```javascript
// Join matchmaking
socket.emit('join-matchmaking', {
  timeControl: { type: 'blitz', initialTime: 300, increment: 2 }
});

// Listen for match found
socket.on('match-found', (data) => {
  console.log('Match found:', data);
});

// Listen for queue updates
socket.on('queue-update', (data) => {
  console.log('Queue status:', data);
});
```

## 13. Error Codes

### 13.1 Authentication Errors
- `AUTH_001`: Invalid credentials
- `AUTH_002`: Token expired
- `AUTH_003`: Invalid token
- `AUTH_004`: Account not verified
- `AUTH_005`: Account suspended

### 13.2 Validation Errors
- `VALIDATION_001`: Required field missing
- `VALIDATION_002`: Invalid email format
- `VALIDATION_003`: Password too weak
- `VALIDATION_004`: Invalid move format
- `VALIDATION_005`: Invalid time control

### 13.3 Game Errors
- `GAME_001`: Game not found
- `GAME_002`: Not your turn
- `GAME_003`: Invalid move
- `GAME_004`: Game already ended
- `GAME_005`: Player not in game

### 13.4 System Errors
- `SYSTEM_001`: Internal server error
- `SYSTEM_002`: Database error
- `SYSTEM_003`: Service unavailable
- `SYSTEM_004`: Rate limit exceeded
- `SYSTEM_005`: Maintenance mode

## 14. Rate Limiting

### 14.1 Rate Limits by Endpoint
- **Authentication**: 5 requests per minute
- **Game Operations**: 60 requests per minute
- **Profile Updates**: 10 requests per minute
- **Analysis Requests**: 20 requests per hour
- **General API**: 100 requests per minute

### 14.2 Rate Limit Headers
```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1697644200
```

## 15. API Versioning

### 15.1 Version Strategy
- **URL Versioning**: `/api/v1/`, `/api/v2/`
- **Backward Compatibility**: Maintain previous versions for 12 months
- **Deprecation Notice**: 6 months notice before version removal
- **Migration Guide**: Documentation for version upgrades

### 15.2 Version Differences
- **v1**: Current stable version
- **v2**: Beta features (tournaments, advanced analysis)
- **v3**: Future enhancements (AI integration, VR support)

## 16. Testing API

### 16.1 Test Environment
- **Base URL**: `https://test-api.chessgame.com/v1`
- **Test Accounts**: Pre-configured test accounts
- **Mock Data**: Sample game data for testing
- **Sandbox Environment**: Isolated testing environment

### 16.2 API Testing Tools
- **Postman Collection**: Complete API collection
- **OpenAPI Specification**: Machine-readable API spec
- **SDK Libraries**: Official client libraries
- **Test Scripts**: Automated testing scripts

## 17. SDK Libraries

### 17.1 JavaScript/TypeScript SDK
```javascript
import { ChessGameAPI } from '@chessgame/api-client';

const client = new ChessGameAPI({
  baseURL: 'https://api.chessgame.com/v1',
  apiKey: 'your-api-key'
});

// Example usage
const games = await client.games.getHistory({ page: 1, limit: 20 });
const game = await client.games.getDetails('game-id-here');
```

### 17.2 Python SDK
```python
from chessgame_api import ChessGameClient

client = ChessGameClient(
    base_url='https://api.chessgame.com/v1',
    api_key='your-api-key'
)

# Example usage
games = client.games.get_history(page=1, limit=20)
game = client.games.get_details('game-id-here')
```

## 18. Monitoring and Analytics

### 18.1 API Metrics
- **Request Volume**: Total requests per endpoint
- **Response Time**: Average response time by endpoint
- **Error Rate**: Error percentage by endpoint
- **User Activity**: Active users and API usage patterns

### 18.2 Performance Monitoring
- **Response Time**: < 200ms for 95th percentile
- **Uptime**: > 99.9% availability
- **Error Rate**: < 0.1% error rate
- **Throughput**: 1000+ requests per second

## 19. Security Considerations

### 19.1 API Security
- **HTTPS Only**: All API calls require HTTPS
- **Input Validation**: Comprehensive input sanitization
- **SQL Injection Prevention**: Parameterized queries
- **XSS Protection**: Output encoding and CSP headers

### 19.2 Authentication Security
- **JWT Security**: Short-lived tokens with refresh mechanism
- **Rate Limiting**: Prevent brute force attacks
- **IP Whitelisting**: Admin API access restrictions
- **Audit Logging**: Complete API access logging

## 20. Future API Enhancements

### 20.1 Planned Features
- **GraphQL API**: Alternative query language
- **Webhooks**: Event-driven notifications
- **Batch Operations**: Bulk API operations
- **Real-time Streaming**: Server-sent events

### 20.2 Advanced Features
- **AI Integration**: Chess engine API endpoints
- **Machine Learning**: Pattern recognition API
- **Analytics API**: Advanced analytics endpoints
- **Admin API**: Comprehensive admin tools
