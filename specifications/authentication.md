# Multi-Player Chess Game with ELO Rating System - Authentication & Session Management

## 1. Overview

This document outlines the comprehensive authentication and session management system for our multi-player chess game platform. The system ensures secure user access, protects user data, and maintains session integrity across all user interactions.

## 2. Authentication Architecture

### 2.1 Authentication Methods
- **Email/Password**: Traditional username and password authentication
- **Social Login**: OAuth 2.0 integration with Google, Facebook, and GitHub
- **Guest Access**: Temporary accounts for trial users with limited features
- **Two-Factor Authentication (2FA)**: Optional TOTP-based 2FA for enhanced security

### 2.2 Authentication Flow Components
- **Frontend Authentication Layer**: React components for login/register forms
- **Authentication Service**: Backend service handling authentication logic
- **JWT Token Management**: Token generation, validation, and refresh
- **Session Store**: Redis-based session storage
- **User Database**: MongoDB for user profiles and credentials

## 3. User Registration Process

### 3.1 Registration Flow
```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Auth Service
    participant User DB
    participant Email Service
    participant Redis
    
    User->>Frontend: Submit Registration Form
    Frontend->>Frontend: Client-side Validation
    Frontend->>Auth Service: POST /auth/register
    Auth Service->>Auth Service: Validate Input Data
    Auth Service->>User DB: Check for Existing User
    User DB-->>Auth Service: User Availability Status
    
    alt User Exists
        Auth Service-->>Frontend: Error: User Already Exists
        Frontend-->>User: Display Error Message
    else User Available
        Auth Service->>Auth Service: Hash Password (bcrypt)
        Auth Service->>User DB: Create New User
        User DB-->>Auth Service: User Created
        Auth Service->>Email Service: Send Verification Email
        Auth Service->>Redis: Store Verification Token
        Auth Service->>Auth Service: Generate JWT Tokens
        Auth Service-->>Frontend: Success Response with Tokens
        Frontend-->>User: Registration Success
    end
```

### 3.2 Registration Validation Rules
- **Username**: 3-20 characters, alphanumeric + underscores, unique
- **Email**: Valid email format, unique, verification required
- **Password**: Minimum 8 characters, at least one uppercase, one lowercase, one number, one special character
- **Terms Acceptance**: Required checkbox for terms of service and privacy policy

### 3.3 Email Verification Process
1. User receives verification email with unique token
2. Token expires after 24 hours
3. User clicks verification link or enters token manually
4. System validates token and activates account
5. Unverified accounts have limited functionality (cannot play rated games)

## 4. User Login Process

### 4.1 Login Flow
```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Auth Service
    participant User DB
    participant Redis
    participant Rate Limiter
    
    User->>Frontend: Submit Login Form
    Frontend->>Frontend: Client-side Validation
    Frontend->>Rate Limiter: Check Rate Limit
    Rate Limiter-->>Frontend: Rate Limit Status
    
    alt Rate Limited
        Frontend-->>User: Too Many Attempts Error
    else Within Limits
        Frontend->>Auth Service: POST /auth/login
        Auth Service->>User DB: Find User by Email/Username
        User DB-->>Auth Service: User Data
        
        alt User Not Found
            Auth Service-->>Frontend: Invalid Credentials Error
        else User Found
            Auth Service->>Auth Service: Compare Password Hash
            alt Password Mismatch
                Auth Service-->>Frontend: Invalid Credentials Error
            else Password Match
                Auth Service->>Auth Service: Check 2FA Status
                alt 2FA Enabled
                    Auth Service-->>Frontend: Request 2FA Code
                    Frontend->>User: Enter 2FA Code
                    User->>Frontend: Submit 2FA Code
                    Frontend->>Auth Service: Verify 2FA Code
                end
                Auth Service->>Auth Service: Generate JWT Tokens
                Auth Service->>Redis: Store Session Data
                Auth Service->>User DB: Update Last Login
                Auth Service-->>Frontend: Success with Tokens
                Frontend-->>User: Login Success
            end
        end
    end
```

### 4.2 JWT Token Structure
```json
{
  "header": {
    "alg": "HS256",
    "typ": "JWT"
  },
  "payload": {
    "sub": "user_id",
    "username": "player123",
    "email": "player@example.com",
    "role": "user",
    "rating": 1500,
    "iat": 1634567890,
    "exp": 1634571490,
    "iss": "chess-game-api",
    "aud": "chess-game-client"
  }
}
```

### 4.3 Token Management
- **Access Token**: 15-minute expiration for API access
- **Refresh Token**: 7-day expiration for token renewal
- **Token Storage**: HTTP-only secure cookies for refresh tokens, memory for access tokens
- **Token Rotation**: New refresh tokens issued on each refresh

## 5. Session Management

### 5.1 Session Storage Architecture
```mermaid
graph TB
    subgraph "Client Side"
        BROWSER[Browser]
        MEMORY[Memory Store]
        COOKIE[HTTP-Only Cookie]
    end
    
    subgraph "Server Side"
        REDIS[Redis Session Store]
        AUTH[Auth Service]
        MIDDLEWARE[Auth Middleware]
    end
    
    BROWSER --> MEMORY
    BROWSER --> COOKIE
    MEMORY --> AUTH
    COOKIE --> AUTH
    AUTH --> REDIS
    REDIS --> MIDDLEWARE
    MIDDLEWARE --> AUTH
```

### 5.2 Session Data Structure
```json
{
  "sessionId": "sess_abc123def456",
  "userId": "user_uuid",
  "username": "player123",
  "role": "user",
  "rating": 1500,
  "loginTime": "2023-10-18T10:30:00Z",
  "lastActivity": "2023-10-18T11:45:00Z",
  "ipAddress": "192.168.1.100",
  "userAgent": "Mozilla/5.0...",
  "activeGames": ["game_1", "game_2"],
  "preferences": {
    "theme": "dark",
    "notifications": true,
    "autoMatch": false
  }
}
```

### 5.3 Session Lifecycle
1. **Creation**: Session created on successful login
2. **Validation**: Session validated on each API request
3. **Update**: Last activity timestamp updated on interaction
4. **Expiration**: Session expires after 30 minutes of inactivity
5. **Destruction**: Session removed on logout or expiration

## 6. Social Authentication Integration

### 6.1 OAuth 2.0 Flow
```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Auth Service
    participant OAuth Provider
    participant User DB
    
    User->>Frontend: Click Social Login Button
    Frontend->>Auth Service: GET /auth/oauth/google
    Auth Service->>OAuth Provider: Redirect to OAuth Provider
    OAuth Provider->>User: Show Consent Screen
    User->>OAuth Provider: Grant Permission
    OAuth Provider->>Auth Service: Redirect with Authorization Code
    Auth Service->>OAuth Provider: Exchange Code for Tokens
    OAuth Provider-->>Auth Service: Access Token + User Info
    Auth Service->>User DB: Check for Existing User
    
    alt User Exists
        Auth Service->>User DB: Update OAuth Info
    else New User
        Auth Service->>User DB: Create New User
    end
    
    Auth Service->>Auth Service: Generate JWT Tokens
    Auth Service->>Redis: Store Session
    Auth Service-->>Frontend: Redirect with Tokens
    Frontend-->>User: Login Success
```

### 6.2 Supported Providers
- **Google OAuth 2.0**: Full integration with Google accounts
- **Facebook Login**: Facebook authentication support
- **GitHub OAuth**: Developer-focused authentication option
- **Microsoft Account**: Enterprise authentication support

## 7. Security Measures

### 7.1 Password Security
- **Hashing Algorithm**: bcrypt with salt rounds (12 rounds)
- **Password Policy**: Enforced complexity requirements
- **Password Reset**: Secure token-based reset process
- **Password History**: Prevent reuse of recent passwords

### 7.2 Token Security
- **Secret Key Management**: Environment variables with rotation
- **Token Signing**: HS256 algorithm for JWT signing
- **Token Validation**: Comprehensive validation on each use
- **Token Blacklisting**: Immediate invalidation on logout

### 7.3 Rate Limiting
- **Login Attempts**: 5 attempts per 15 minutes per IP
- **Registration**: 3 attempts per hour per IP
- **Password Reset**: 3 attempts per hour per email
- **API Requests**: 100 requests per minute per user

### 7.4 Session Security
- **Session Fixation**: Regenerate session IDs on login
- **Session Hijacking**: IP and User-Agent validation
- **Cross-Site Scripting**: XSS protection headers
- **Cross-Site Request Forgery**: CSRF token validation

## 8. Authorization System

### 8.1 Role-Based Access Control (RBAC)
```json
{
  "roles": {
    "guest": {
      "permissions": [
        "view_public_games",
        "read_leaderboard",
        "create_temp_account"
      ]
    },
    "user": {
      "permissions": [
        "play_games",
        "view_profile",
        "edit_profile",
        "join_tournaments",
        "chat_in_games"
      ]
    },
    "moderator": {
      "permissions": [
        "moderate_chat",
        "suspend_users",
        "view_reports"
      ]
    },
    "admin": {
      "permissions": [
        "manage_users",
        "system_configuration",
        "view_analytics",
        "manage_tournaments"
      ]
    }
  }
}
```

### 8.2 Permission Validation
- **Middleware Integration**: Express middleware for route protection
- **Resource-Based Authorization**: Check user permissions for specific resources
- **Dynamic Permissions**: Context-aware permission checking
- **Permission Caching**: Redis cache for frequent permission checks

## 9. API Authentication

### 9.1 Authentication Middleware
```typescript
// Authentication Middleware Example
interface AuthenticatedRequest extends Request {
  user?: {
    id: string;
    username: string;
    role: string;
    rating: number;
  };
}

const authenticateToken = async (
  req: AuthenticatedRequest,
  res: Response,
  next: NextFunction
) => {
  const authHeader = req.headers['authorization'];
  const token = authHeader && authHeader.split(' ')[1];

  if (!token) {
    return res.status(401).json({ error: 'Access token required' });
  }

  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET!) as any;
    const session = await redis.get(`session:${decoded.sub}`);
    
    if (!session) {
      return res.status(401).json({ error: 'Invalid session' });
    }

    req.user = JSON.parse(session);
    next();
  } catch (error) {
    return res.status(403).json({ error: 'Invalid token' });
  }
};
```

### 9.2 Protected Routes
- **Public Routes**: No authentication required (leaderboard, game viewing)
- **User Routes**: Authentication required (profile, game play)
- **Moderator Routes**: Moderator role required (moderation tools)
- **Admin Routes**: Admin role required (system management)

## 10. Two-Factor Authentication

### 10.1 2FA Implementation
- **TOTP Algorithm**: Time-based One-Time Password (RFC 6238)
- **QR Code Generation**: For easy setup in authenticator apps
- **Backup Codes**: 8-digit backup codes for recovery
- **SMS Option**: Optional SMS-based 2FA

### 10.2 2FA Setup Flow
```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Auth Service
    participant TOTP Library
    participant User DB
    
    User->>Frontend: Enable 2FA
    Frontend->>Auth Service: POST /auth/2fa/setup
    Auth Service->>TOTP Library: Generate Secret
    TOTP Library-->>Auth Service: Secret + QR Code
    Auth Service->>User DB: Store 2FA Secret (encrypted)
    Auth Service-->>Frontend: QR Code + Backup Codes
    Frontend-->>User: Show QR Code
    User->>User: Scan QR Code with Authenticator App
    User->>Frontend: Enter 6-digit Code
    Frontend->>Auth Service: POST /auth/2fa/verify
    Auth Service->>TOTP Library: Verify Code
    TOTP Library-->>Auth Service: Valid/Invalid
    Auth Service->>User DB: Enable 2FA for User
    Auth Service-->>Frontend: 2FA Enabled
    Frontend-->>User: Success Message
```

## 11. Password Management

### 11.1 Password Reset Process
```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Auth Service
    participant Email Service
    participant User DB
    participant Redis
    
    User->>Frontend: Request Password Reset
    Frontend->>Auth Service: POST /auth/reset-request
    Auth Service->>User DB: Find User by Email
    User DB-->>Auth Service: User Found
    Auth Service->>Auth Service: Generate Reset Token
    Auth Service->>Redis: Store Reset Token (1-hour expiry)
    Auth Service->>Email Service: Send Reset Email
    Email Service-->>User: Reset Email with Link
    User->>Frontend: Click Reset Link
    Frontend->>Auth Service: GET /auth/reset?token=xxx
    Auth Service->>Redis: Validate Token
    Redis-->>Auth Service: Token Valid
    Auth Service-->>Frontend: Show Reset Form
    User->>Frontend: Enter New Password
    Frontend->>Auth Service: POST /auth/reset-confirm
    Auth Service->>Auth Service: Validate Password
    Auth Service->>User DB: Update Password Hash
    Auth Service->>Redis: Invalidate All User Sessions
    Auth Service-->>Frontend: Password Reset Success
    Frontend-->>User: Success Message
```

### 11.2 Password Policy Enforcement
- **Minimum Length**: 8 characters
- **Complexity Requirements**: Mix of character types
- **Password History**: Prevent reuse of last 5 passwords
- **Expiration**: Optional password expiration (90 days)
- **Breach Detection**: Check against known breached passwords

## 12. Guest Access System

### 12.1 Guest User Features
- **Temporary Account**: 24-hour guest account
- **Limited Features**: Can play unrated games only
- **No Rating**: ELO rating not calculated for guest games
- **Conversion Option**: Easy conversion to full account

### 12.2 Guest to Full Account Conversion
```mermaid
sequenceDiagram
    participant Guest
    participant Frontend
    participant Auth Service
    participant User DB
    
    Guest->>Frontend: Convert to Full Account
    Frontend->>Auth Service: POST /auth/convert
    Auth Service->>User DB: Create Full Account
    Auth Service->>User DB: Migrate Guest Data
    Auth Service->>Auth Service: Generate JWT Tokens
    Auth Service->>Redis: Store Session
    Auth Service-->>Frontend: Conversion Success
    Frontend-->>Guest: Welcome Message
```

## 13. Monitoring and Logging

### 13.1 Authentication Events
- **Login Attempts**: Successful and failed logins with IP addresses
- **Registration Events**: New user registrations and verification
- **Password Changes**: Password reset and change events
- **Security Events**: Suspicious activities and blocked attempts

### 13.2 Security Monitoring
- **Brute Force Detection**: Multiple failed attempts from same IP
- **Anomalous Behavior**: Unusual login patterns or locations
- **Token Abuse**: Detection of token manipulation attempts
- **Session Anomalies**: Multiple concurrent sessions from different locations

## 14. Compliance and Privacy

### 14.1 Data Protection
- **GDPR Compliance**: Right to be forgotten and data portability
- **Data Minimization**: Collect only necessary user data
- **Data Encryption**: Encrypt sensitive data at rest and in transit
- **Data Retention**: Clear policies for data retention periods

### 14.2 Privacy Features
- **Profile Privacy**: Users can control profile visibility
- **Game History Privacy**: Options to hide game history
- **Data Export**: Users can export their data
- **Account Deletion**: Complete account and data deletion

## 15. Performance Considerations

### 15.1 Authentication Performance
- **Token Validation**: Efficient JWT validation with caching
- **Session Storage**: Redis for fast session access
- **Database Optimization**: Indexed queries for user lookups
- **Connection Pooling**: Optimized database connections

### 15.2 Scalability
- **Stateless Authentication**: JWT tokens enable horizontal scaling
- **Distributed Sessions**: Redis cluster for session storage
- **Load Balancing**: Multiple authentication service instances
- **Caching Strategy**: Multi-level caching for frequently accessed data

## 16. Testing Strategy

### 16.1 Authentication Testing
- **Unit Tests**: Individual authentication function testing
- **Integration Tests**: End-to-end authentication flows
- **Security Tests**: Penetration testing and vulnerability scanning
- **Performance Tests**: Load testing for authentication endpoints

### 16.2 Test Scenarios
- **Valid Login/Logout**: Standard authentication flows
- **Invalid Credentials**: Error handling for bad inputs
- **Token Expiration**: Proper handling of expired tokens
- **Concurrent Sessions**: Multiple device login scenarios
- **Security Attacks**: Protection against common attacks

## 17. Future Enhancements

### 17.1 Advanced Authentication
- **Biometric Authentication**: Fingerprint and face recognition
- **Hardware Tokens**: YubiKey and other hardware authenticators
- **Passwordless Authentication**: WebAuthn and FIDO2 support
- **Social Login Expansion**: Additional OAuth providers

### 17.2 Security Improvements
- **Machine Learning**: Anomaly detection for security threats
- **Advanced Rate Limiting**: More sophisticated rate limiting algorithms
- **Zero Trust Architecture**: Implement zero trust security model
- **Blockchain Integration**: Decentralized identity verification
