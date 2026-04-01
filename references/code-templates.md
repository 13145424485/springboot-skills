# Code Templates

Reusable skeletons for enterprise Spring Boot domains. Replace `com.example` and the sample domain names with the target module.

Choose the security profile before copying auth-related templates. The API, service, persistence, and error examples are profile-agnostic unless a section says otherwise.

## Security Profile Map
- Use `session-cookie` for same-site admin systems, intranet backoffice applications, or BFF-controlled browser flows.
- Use `access-refresh-token` for public user-facing APIs, mobile apps, cross-origin clients, or multi-device user sessions.
- Use `external-idp` when OIDC, SAML, or enterprise SSO already owns authentication.
- Use `machine-to-machine` for scheduled jobs, service accounts, or system integrations.

## API Layer

### Request DTO
```java
package com.example.user.api.dto;

import jakarta.validation.constraints.NotBlank;

public record UserProfileUpdateRequest(
        @NotBlank String nickname,
        String avatarUrl
) {}
```

### Response DTO
```java
package com.example.user.api.dto;

public record UserProfileResponse(
        String userId,
        String nickname,
        String avatarUrl
) {}
```

### Current User Resolver For JWT-Based Profiles
Choose one resolver variant only. Do not keep both JWT and session variants in the same module.
Use this resolver when the chosen profile exposes a decoded JWT at the web boundary, such as `access-refresh-token` or `external-idp` with resource-server validation.
```java
package com.example.common.security;

import org.springframework.security.oauth2.jwt.Jwt;

public interface CurrentUserResolver {
    CurrentUser resolve(Jwt jwt);

    record CurrentUser(
            String userId,
            String subject
    ) {}
}
```

```java
package com.example.common.security;

import com.example.common.exception.BusinessException;
import com.example.common.exception.ErrorCode;
import org.springframework.security.oauth2.jwt.Jwt;
import org.springframework.stereotype.Component;

@Component
public class JwtCurrentUserResolver implements CurrentUserResolver {

    @Override
    public CurrentUser resolve(Jwt jwt) {
        String userId = jwt.getClaimAsString("user_id");
        if (userId == null || userId.isBlank()) {
            userId = jwt.getClaimAsString("uid");
        }
        if (userId == null || userId.isBlank()) {
            userId = jwt.getSubject();
        }
        if (userId == null || userId.isBlank()) {
            throw new BusinessException(ErrorCode.UNAUTHORIZED, "missing user identity");
        }
        return new CurrentUser(userId, jwt.getSubject());
    }
}
```

### Current User Resolver For Session-Based Profiles
Use this variant when the application relies on server-managed session state and the web boundary exposes a generic `Principal`.
```java
package com.example.common.security;

import java.security.Principal;

public interface CurrentUserResolver {
    CurrentUser resolve(Principal principal);

    record CurrentUser(
            String userId,
            String username
    ) {}
}
```

```java
package com.example.common.security;

import com.example.common.exception.BusinessException;
import com.example.common.exception.ErrorCode;
import java.security.Principal;
import org.springframework.stereotype.Component;

@Component
public class SessionCurrentUserResolver implements CurrentUserResolver {

    @Override
    public CurrentUser resolve(Principal principal) {
        if (principal == null || principal.getName() == null || principal.getName().isBlank()) {
            throw new BusinessException(ErrorCode.UNAUTHORIZED, "missing user identity");
        }
        return new CurrentUser(principal.getName(), principal.getName());
    }
}
```

### Controller With JWT Principal
```java
package com.example.user.api;

import com.example.user.api.dto.UserProfileResponse;
import com.example.user.api.dto.UserProfileUpdateRequest;
import com.example.common.security.CurrentUserResolver;
import com.example.user.service.UserProfileService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.security.oauth2.jwt.Jwt;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PatchMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/v1/users/profile")
@RequiredArgsConstructor
public class UserProfileController {

    private final UserProfileService userProfileService;
    private final CurrentUserResolver currentUserResolver;

    @PatchMapping
    public ResponseEntity<Void> updateProfile(@AuthenticationPrincipal Jwt jwt,
                                              @Valid @RequestBody UserProfileUpdateRequest request) {
        String userId = currentUserResolver.resolve(jwt).userId();
        userProfileService.updateProfile(userId, request);
        return ResponseEntity.noContent().build();
    }

    @GetMapping
    public UserProfileResponse getProfile(@AuthenticationPrincipal Jwt jwt) {
        String userId = currentUserResolver.resolve(jwt).userId();
        return userProfileService.getProfile(userId);
    }
}
```

### Controller With Session Principal
```java
package com.example.user.api;

import com.example.common.security.CurrentUserResolver;
import com.example.user.api.dto.UserProfileResponse;
import com.example.user.api.dto.UserProfileUpdateRequest;
import com.example.user.service.UserProfileService;
import jakarta.validation.Valid;
import java.security.Principal;
import lombok.RequiredArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PatchMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/v1/users/profile")
@RequiredArgsConstructor
public class UserProfileController {

    private final UserProfileService userProfileService;
    private final CurrentUserResolver currentUserResolver;

    @PatchMapping
    public ResponseEntity<Void> updateProfile(Principal principal,
                                              @Valid @RequestBody UserProfileUpdateRequest request) {
        String userId = currentUserResolver.resolve(principal).userId();
        userProfileService.updateProfile(userId, request);
        return ResponseEntity.noContent().build();
    }

    @GetMapping
    public UserProfileResponse getProfile(Principal principal) {
        String userId = currentUserResolver.resolve(principal).userId();
        return userProfileService.getProfile(userId);
    }
}
```

## Authentication Layer For Access And Refresh Token Profile
Load this section only when the chosen profile is `access-refresh-token`.

### Auth DTOs
```java
package com.example.auth.api.dto;

import jakarta.validation.constraints.NotBlank;

import java.time.Instant;

public record LoginRequest(
        @NotBlank String principal,
        @NotBlank String credential
) {}

public record AuthUserResponse(
        String userId,
        String displayName
) {}

public record TokenResponse(
        String accessToken,
        Instant accessTokenExpiresAt,
        String refreshToken,
        Instant refreshTokenExpiresAt
) {}

public record AuthResponse(
        AuthUserResponse user,
        TokenResponse token
) {}

public record TokenRefreshRequest(
        @NotBlank String refreshToken
) {}

public record LogoutRequest(
        @NotBlank String refreshToken
) {}
```

### Auth Controller
```java
package com.example.auth.api;

import com.example.auth.api.dto.AuthResponse;
import com.example.auth.api.dto.AuthUserResponse;
import com.example.auth.api.dto.LoginRequest;
import com.example.auth.api.dto.LogoutRequest;
import com.example.auth.api.dto.TokenRefreshRequest;
import com.example.auth.api.dto.TokenResponse;
import com.example.auth.service.AuthService;
import com.example.common.security.CurrentUserResolver;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.security.oauth2.jwt.Jwt;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/v1/auth")
@RequiredArgsConstructor
public class AuthController {

    private final AuthService authService;
    private final CurrentUserResolver currentUserResolver;

    @PostMapping("/login")
    public AuthResponse login(@Valid @RequestBody LoginRequest request) {
        return authService.login(request);
    }

    @PostMapping("/token/refresh")
    public TokenResponse refresh(@Valid @RequestBody TokenRefreshRequest request) {
        return authService.refresh(request);
    }

    @PostMapping("/logout")
    public ResponseEntity<Void> logout(@Valid @RequestBody LogoutRequest request) {
        authService.logout(request);
        return ResponseEntity.noContent().build();
    }

    @GetMapping("/me")
    public AuthUserResponse me(@AuthenticationPrincipal Jwt jwt) {
        String userId = currentUserResolver.resolve(jwt).userId();
        return authService.me(userId);
    }
}
```

### Refresh Token Store
```java
package com.example.auth.service;

import java.time.Instant;

public interface RefreshTokenStore {
    void store(String subject, String refreshTokenId, Instant expiresAt);

    boolean isValid(String subject, String refreshTokenId);

    void revoke(String subject, String refreshTokenId);
}
```

### Login Authenticator
```java
package com.example.auth.service;

import com.example.auth.api.dto.LoginRequest;
import com.example.auth.api.dto.AuthUserResponse;

public interface LoginAuthenticator {
    AuthenticatedUser authenticate(LoginRequest request);

    record AuthenticatedUser(
            String userId,
            String displayName
    ) {
        public AuthUserResponse toUserResponse() {
            return new AuthUserResponse(userId, displayName);
        }
    }
}
```

### Auth Service Contract
```java
package com.example.auth.service;

import com.example.auth.api.dto.AuthResponse;
import com.example.auth.api.dto.AuthUserResponse;
import com.example.auth.api.dto.LoginRequest;
import com.example.auth.api.dto.LogoutRequest;
import com.example.auth.api.dto.TokenRefreshRequest;
import com.example.auth.api.dto.TokenResponse;

public interface AuthService {
    AuthResponse login(LoginRequest request);

    TokenResponse refresh(TokenRefreshRequest request);

    void logout(LogoutRequest request);

    AuthUserResponse me(String userId);
}
```

### Login / Refresh Flow Outline
This outline keeps credential verification, refresh-token validation, rotation, revocation, and current-user lookup in one auth-local service.
```java
package com.example.auth.service.impl;

import com.example.auth.api.dto.AuthResponse;
import com.example.auth.api.dto.AuthUserResponse;
import com.example.auth.api.dto.LoginRequest;
import com.example.auth.api.dto.LogoutRequest;
import com.example.auth.api.dto.TokenRefreshRequest;
import com.example.auth.api.dto.TokenResponse;
import com.example.auth.service.AuthService;
import com.example.auth.service.AuthUserQueryService;
import com.example.auth.service.LoginAuthenticator;
import com.example.auth.service.RefreshTokenPrincipal;
import com.example.auth.service.RefreshTokenVerifier;
import com.example.auth.service.RefreshTokenStore;
import com.example.auth.service.TokenIssuer;
import com.example.auth.service.TokenPair;
import com.example.common.exception.BusinessException;
import com.example.common.exception.ErrorCode;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;

@Service
@RequiredArgsConstructor
public class AuthServiceImpl implements AuthService {

    private final LoginAuthenticator loginAuthenticator;
    private final AuthUserQueryService authUserQueryService;
    private final RefreshTokenVerifier refreshTokenVerifier;
    private final RefreshTokenStore refreshTokenStore;
    private final TokenIssuer tokenIssuer;

    @Override
    public AuthResponse login(LoginRequest request) {
        LoginAuthenticator.AuthenticatedUser authenticated = loginAuthenticator.authenticate(request);
        TokenPair issued = tokenIssuer.issue(authenticated.userId());
        refreshTokenStore.store(issued.subject(), issued.refreshTokenId(), issued.refreshTokenExpiresAt());
        return new AuthResponse(authenticated.toUserResponse(), toTokenResponse(issued));
    }

    @Override
    public TokenResponse refresh(TokenRefreshRequest request) {
        RefreshTokenPrincipal principal = refreshTokenVerifier.verify(request.refreshToken());
        if (!refreshTokenStore.isValid(principal.subject(), principal.tokenId())) {
            throw new BusinessException(ErrorCode.UNAUTHORIZED, "refresh token is invalid");
        }

        refreshTokenStore.revoke(principal.subject(), principal.tokenId());
        TokenPair rotated = tokenIssuer.issue(principal.subject());
        refreshTokenStore.store(rotated.subject(), rotated.refreshTokenId(), rotated.refreshTokenExpiresAt());

        return toTokenResponse(rotated);
    }

    @Override
    public void logout(LogoutRequest request) {
        refreshTokenVerifier.verifySafely(request.refreshToken())
                .ifPresent(principal -> refreshTokenStore.revoke(principal.subject(), principal.tokenId()));
    }

    @Override
    public AuthUserResponse me(String userId) {
        return authUserQueryService.findById(userId)
                .orElseThrow(() -> new BusinessException(ErrorCode.NOT_FOUND, "user not found"));
    }

    private TokenResponse toTokenResponse(TokenPair tokenPair) {
        return new TokenResponse(
                tokenPair.accessToken(),
                tokenPair.accessTokenExpiresAt(),
                tokenPair.refreshToken(),
                tokenPair.refreshTokenExpiresAt()
        );
    }
}
```

```java
package com.example.auth.service;

import java.time.Instant;

public record TokenPair(
        String subject,
        String accessToken,
        Instant accessTokenExpiresAt,
        String refreshToken,
        Instant refreshTokenExpiresAt,
        String refreshTokenId
) {}
```

```java
package com.example.auth.service;

import com.example.auth.api.dto.AuthUserResponse;

import java.util.Optional;

public interface AuthUserQueryService {
    Optional<AuthUserResponse> findById(String userId);
}
```

```java
package com.example.auth.service;

import java.util.Optional;

public interface RefreshTokenVerifier {
    RefreshTokenPrincipal verify(String refreshToken);

    Optional<RefreshTokenPrincipal> verifySafely(String refreshToken);
}
```

```java
package com.example.auth.service;

public record RefreshTokenPrincipal(
        String subject,
        String tokenId
) {}
```

```java
package com.example.auth.service;

public interface TokenIssuer {
    TokenPair issue(String subject);
}
```

## Security Notes For Other Profiles

### Session Cookie
- Keep browser authentication and session lifecycle behind the server boundary.
- Prefer secure, HttpOnly cookies and keep CSRF enabled unless there is a specific alternative control.
- Do not introduce refresh-token endpoints for a session-based admin system unless the requirement is explicit.

### External IdP
- Keep login and token lifecycle owned by the external identity platform.
- Add local adapters only for authorization, user mapping, or role synchronization.
- Do not scaffold a local `AuthController` unless the application is also an identity issuer.

### Machine To Machine
- Prefer client credentials, mTLS, signed requests, or another machine-oriented contract defined by the platform.
- Keep machine caller identity separate from end-user identity and skip refresh-token workflow unless the platform explicitly requires it.

## Service Layer

### Service Interface
```java
package com.example.user.service;

import com.example.user.api.dto.UserProfileResponse;
import com.example.user.api.dto.UserProfileUpdateRequest;

public interface UserProfileService {
    void updateProfile(String userId, UserProfileUpdateRequest request);

    UserProfileResponse getProfile(String userId);
}
```

### Service Implementation
```java
package com.example.user.service.impl;

import com.example.common.exception.BusinessException;
import com.example.common.exception.ErrorCode;
import com.example.user.api.dto.UserProfileResponse;
import com.example.user.api.dto.UserProfileUpdateRequest;
import com.example.user.mapper.UserMapper;
import com.example.user.model.UserProfileRow;
import com.example.user.service.UserProfileService;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;

@Service
@RequiredArgsConstructor
public class UserProfileServiceImpl implements UserProfileService {

    private final UserMapper userMapper;

    @Override
    public void updateProfile(String userId, UserProfileUpdateRequest request) {
        int updated = userMapper.updateProfile(userId, request.nickname(), request.avatarUrl());
        if (updated == 0) {
            throw new BusinessException(ErrorCode.NOT_FOUND, "user not found");
        }
    }

    @Override
    public UserProfileResponse getProfile(String userId) {
        return userMapper.findProfile(userId)
                .map(this::toResponse)
                .orElseThrow(() -> new BusinessException(ErrorCode.NOT_FOUND, "user not found"));
    }

    private UserProfileResponse toResponse(UserProfileRow row) {
        return new UserProfileResponse(row.userId(), row.nickname(), row.avatarUrl());
    }
}
```

## Persistence Layer

### Query Model
```java
package com.example.user.model;

public record UserProfileRow(
        String userId,
        String nickname,
        String avatarUrl
) {}
```

### Mapper Skeleton
```java
package com.example.user.mapper;

import com.example.user.model.UserProfileRow;
import org.apache.ibatis.annotations.Mapper;
import org.apache.ibatis.annotations.Param;

import java.util.Optional;

@Mapper
public interface UserMapper {

    Optional<UserProfileRow> findProfile(@Param("userId") String userId);

    int updateProfile(@Param("userId") String userId,
                      @Param("nickname") String nickname,
                      @Param("avatarUrl") String avatarUrl);
}
```

## Errors

### Error Response DTO
```java
package com.example.common.api.dto;

public record ErrorResponse(
        String code,
        String message
) {}
```

### ErrorCode
```java
package com.example.common.exception;

public enum ErrorCode {
    INVALID_REQUEST("INVALID_REQUEST", "invalid request"),
    UNAUTHORIZED("UNAUTHORIZED", "unauthorized"),
    FORBIDDEN("FORBIDDEN", "forbidden"),
    NOT_FOUND("NOT_FOUND", "resource not found"),
    CONFLICT("CONFLICT", "conflict"),
    INTERNAL_ERROR("INTERNAL_ERROR", "internal server error");

    private final String code;
    private final String message;

    ErrorCode(String code, String message) {
        this.code = code;
        this.message = message;
    }

    public String getCode() {
        return code;
    }

    public String getMessage() {
        return message;
    }
}
```

### BusinessException
```java
package com.example.common.exception;

public class BusinessException extends RuntimeException {

    private final ErrorCode errorCode;

    public BusinessException(ErrorCode errorCode) {
        super(errorCode.getMessage());
        this.errorCode = errorCode;
    }

    public BusinessException(ErrorCode errorCode, String message) {
        super(message);
        this.errorCode = errorCode;
    }

    public ErrorCode getErrorCode() {
        return errorCode;
    }
}
```

### GlobalExceptionHandler
```java
package com.example.common.web;

import com.example.common.api.dto.ErrorResponse;
import com.example.common.exception.BusinessException;
import com.example.common.exception.ErrorCode;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.http.converter.HttpMessageNotReadableException;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(BusinessException.class)
    public ResponseEntity<ErrorResponse> handleBusiness(BusinessException ex) {
        ErrorCode errorCode = ex.getErrorCode();
        return ResponseEntity.status(mapStatus(errorCode))
                .body(errorBody(errorCode.getCode(), ex.getMessage()));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(MethodArgumentNotValidException ex) {
        String message = ex.getBindingResult().getFieldErrors().stream()
                .findFirst()
                .map(error -> error.getDefaultMessage())
                .orElse(ErrorCode.INVALID_REQUEST.getMessage());
        return ResponseEntity.badRequest().body(errorBody(ErrorCode.INVALID_REQUEST.getCode(), message));
    }

    @ExceptionHandler(HttpMessageNotReadableException.class)
    public ResponseEntity<ErrorResponse> handleMalformedPayload(HttpMessageNotReadableException ex) {
        return ResponseEntity.badRequest()
                .body(errorBody(ErrorCode.INVALID_REQUEST.getCode(), ErrorCode.INVALID_REQUEST.getMessage()));
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleUnknown(Exception ex) {
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(errorBody(ErrorCode.INTERNAL_ERROR.getCode(), ErrorCode.INTERNAL_ERROR.getMessage()));
    }

    private ErrorResponse errorBody(String code, String message) {
        return new ErrorResponse(code, message);
    }

    private HttpStatus mapStatus(ErrorCode errorCode) {
        return switch (errorCode) {
            case INVALID_REQUEST -> HttpStatus.BAD_REQUEST;
            case UNAUTHORIZED -> HttpStatus.UNAUTHORIZED;
            case FORBIDDEN -> HttpStatus.FORBIDDEN;
            case NOT_FOUND -> HttpStatus.NOT_FOUND;
            case CONFLICT -> HttpStatus.CONFLICT;
            case INTERNAL_ERROR -> HttpStatus.INTERNAL_SERVER_ERROR;
        };
    }
}
```

## Security

### SecurityConfig For Access And Refresh Token Profile
```java
package com.example.auth.config;

import com.example.common.api.dto.ErrorResponse;
import com.example.common.exception.ErrorCode;
import com.fasterxml.jackson.databind.ObjectMapper;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.web.AuthenticationEntryPoint;
import org.springframework.security.web.access.AccessDeniedHandler;
import org.springframework.security.web.SecurityFilterChain;

import java.nio.charset.StandardCharsets;

@Configuration
@EnableMethodSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http, ObjectMapper objectMapper) throws Exception {
        http
                .csrf(csrf -> csrf.disable())
                .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/actuator/health").permitAll()
                        .requestMatchers("/api/v1/auth/login").permitAll()
                        .requestMatchers("/api/v1/auth/token/refresh").permitAll()
                        .requestMatchers("/api/v1/auth/logout").permitAll()
                        .anyRequest().authenticated()
                )
                .exceptionHandling(exceptions -> exceptions
                        .authenticationEntryPoint(authenticationEntryPoint(objectMapper))
                        .accessDeniedHandler(accessDeniedHandler(objectMapper))
                )
                .oauth2ResourceServer(oauth -> oauth.jwt(Customizer.withDefaults()));
        return http.build();
    }

    @Bean
    public AuthenticationEntryPoint authenticationEntryPoint(ObjectMapper objectMapper) {
        return (request, response, authException) -> writeError(response, objectMapper, HttpServletResponse.SC_UNAUTHORIZED,
                ErrorCode.UNAUTHORIZED.getCode(), ErrorCode.UNAUTHORIZED.getMessage());
    }

    @Bean
    public AccessDeniedHandler accessDeniedHandler(ObjectMapper objectMapper) {
        return (request, response, accessDeniedException) -> writeError(response, objectMapper, HttpServletResponse.SC_FORBIDDEN,
                ErrorCode.FORBIDDEN.getCode(), ErrorCode.FORBIDDEN.getMessage());
    }

    private void writeError(HttpServletResponse response,
                            ObjectMapper objectMapper,
                            int status,
                            String code,
                            String message) throws java.io.IOException {
        response.setStatus(status);
        response.setCharacterEncoding(StandardCharsets.UTF_8.name());
        response.setContentType("application/json");
        objectMapper.writeValue(response.getOutputStream(), new ErrorResponse(code, message));
    }
}
```

### SecurityConfig For Session Cookie Profile
```java
package com.example.auth.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableMethodSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
                .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED))
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/actuator/health").permitAll()
                        .requestMatchers("/login").permitAll()
                        .anyRequest().authenticated()
                )
                .formLogin(Customizer.withDefaults());
        return http.build();
    }
}
```

### SecurityConfig For External IdP Profile
Choose the concrete mode first:
- Use `oauth2Login()` for browser-based SSO applications.
- Use `oauth2ResourceServer().jwt()` when the application validates bearer tokens issued by the IdP.
- Keep local authorization and role mapping separate from upstream authentication.

### SecurityConfig For Machine-To-Machine Profile
- Keep the filter chain stateless.
- Expose only machine-facing endpoints and validate machine credentials with the platform-approved mechanism.
- Do not scaffold browser login, refresh-token, or end-user session endpoints into this profile.

## Redis

### Redis Key Schema Helper
```java
package com.example.common.redis;

public final class RedisKeys {

    private RedisKeys() {
    }

    public static String cache(String namespace, String id) {
        return "cache:%s:%s".formatted(namespace, id);
    }

    public static String counter(String namespace, String id) {
        return "counter:%s:%s".formatted(namespace, id);
    }

    public static String lock(String namespace, String id) {
        return "lock:%s:%s".formatted(namespace, id);
    }

    public static String rateLimit(String namespace, String id) {
        return "rate-limit:%s:%s".formatted(namespace, id);
    }
}
```

## Kafka

### Kafka Naming Helper
```java
package com.example.counter.messaging;

import com.example.common.messaging.KafkaTopology;

public final class CounterKafkaNames {

    public static final String DOMAIN = "counter";
    public static final String PROFILE_VIEW_EVENT = "profile-view";
    public static final String READ_MODEL_GROUP = "read-model";
    public static final String PROFILE_VIEW_TOPIC = KafkaTopology.topic(DOMAIN, PROFILE_VIEW_EVENT);
    public static final String READ_MODEL_GROUP_ID = KafkaTopology.group(DOMAIN, READ_MODEL_GROUP);

    private CounterKafkaNames() {
    }
}
```

```java
package com.example.common.messaging;

public final class KafkaTopology {

    private KafkaTopology() {
    }

    public static String topic(String domain, String eventName) {
        return "events.%s.%s".formatted(domain, eventName);
    }

    public static String group(String domain, String consumerName) {
        return "consumer.%s.%s".formatted(domain, consumerName);
    }
}
```

### Event
```java
package com.example.counter.event;

import java.time.Instant;

public record CounterEvent(
        String eventId,
        String entityType,
        String entityId,
        String metric,
        long userId,
        int delta,
        Instant occurredAt
) {}
```

### Producer
```java
package com.example.counter.integration;

import com.example.counter.event.CounterEvent;
import com.example.counter.messaging.CounterKafkaNames;
import lombok.RequiredArgsConstructor;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.stereotype.Component;

@Component
@RequiredArgsConstructor
public class CounterEventProducer {

    private final KafkaTemplate<String, CounterEvent> kafkaTemplate;

    public void publish(CounterEvent event) {
        kafkaTemplate.send(CounterKafkaNames.PROFILE_VIEW_TOPIC, event.entityId(), event);
    }
}
```

### Consumer
This is intentionally an outline, not a ready-to-run Spring bean.
```java
package com.example.counter.integration;

import com.example.counter.event.CounterEvent;

public final class CounterEventConsumerOutline {

    public void consume(CounterEvent event) {
        // Outline:
        // 1. Wire this into a Kafka listener in the application module when the domain is ready.
        // 2. Validate, deduplicate, and normalize the event payload.
        // 3. Dispatch to the downstream projection updater or domain service.
        // 4. Add retry, dead-letter, and idempotency handling as required.
    }
}
```

## Elasticsearch

### Search Response DTO
```java
package com.example.search.api.dto;

import java.util.List;

public record SearchResponse(
        List<SearchItem> items,
        String nextCursor,
        boolean hasMore
) {
    public record SearchItem(
            String id,
            String title,
            String snippet
    ) {}
}
```

### Search Service Skeleton
```java
package com.example.search.service;

import com.example.search.api.dto.SearchResponse;

public interface SearchService {
    SearchResponse search(String keyword, int size, String cursor);
}
```

```java
package com.example.search.integration;

import com.example.search.api.dto.SearchResponse;

public interface SearchQueryAdapter {
    SearchResponse search(String keyword, int size, String cursor);
}
```

### Elasticsearch Adapter Outline
This is intentionally an outline, not a ready-to-run Spring bean.

```java
package com.example.search.service.impl;

import com.example.search.api.dto.SearchResponse;
import com.example.search.integration.SearchQueryAdapter;
import com.example.search.service.SearchService;

public class SearchServiceImpl implements SearchService {

    private final SearchQueryAdapter searchQueryAdapter;

    public SearchServiceImpl(SearchQueryAdapter searchQueryAdapter) {
        this.searchQueryAdapter = searchQueryAdapter;
    }

    @Override
    public SearchResponse search(String keyword, int size, String cursor) {
        return searchQueryAdapter.search(keyword, size, cursor);
    }
}
```

```java
package com.example.search.integration;

import co.elastic.clients.elasticsearch.ElasticsearchClient;
import com.example.search.api.dto.SearchResponse;

public class ElasticsearchSearchQueryAdapter implements SearchQueryAdapter {

    private final ElasticsearchClient elasticsearchClient;

    public ElasticsearchSearchQueryAdapter(ElasticsearchClient elasticsearchClient) {
        this.elasticsearchClient = elasticsearchClient;
    }

    @Override
    public SearchResponse search(String keyword, int size, String cursor) {
        // Outline:
        // 1. Build the Elasticsearch query from keyword/size/cursor.
        // 2. Execute the search through elasticsearchClient.
        // 3. Map hits into SearchResponse.items().
        // 4. Return nextCursor / hasMore derived from the response.
        throw new UnsupportedOperationException("Implement Elasticsearch query mapping here.");
    }
}
```

## OSS

### Storage Adapter
```java
package com.example.storage.integration;

public interface StorageAdapter {
    String createUploadUrl(String objectKey, String contentType);

    void delete(String objectKey);
}
```

### Storage Service Skeleton
```java
package com.example.storage.service;

public interface StorageService {
    String createUploadUrl(String objectKey, String contentType);

    void delete(String objectKey);
}
```

### OSS Adapter Outline
This is intentionally an outline, not a ready-to-run Spring bean.

```java
package com.example.storage.service.impl;

import com.example.storage.service.StorageService;
import com.example.storage.integration.StorageAdapter;

public class OssStorageService implements StorageService {

    private final StorageAdapter storageAdapter;

    public OssStorageService(StorageAdapter storageAdapter) {
        this.storageAdapter = storageAdapter;
    }

    @Override
    public String createUploadUrl(String objectKey, String contentType) {
        return storageAdapter.createUploadUrl(objectKey, contentType);
    }

    @Override
    public void delete(String objectKey) {
        storageAdapter.delete(objectKey);
    }
}
```

```java
package com.example.storage.integration;

public class OssStorageAdapter implements StorageAdapter {

    @Override
    public String createUploadUrl(String objectKey, String contentType) {
        // Outline:
        // 1. Call the OSS SDK or client adapter.
        // 2. Generate and return a signed upload URL.
        throw new UnsupportedOperationException("Implement OSS upload-url generation here.");
    }

    @Override
    public void delete(String objectKey) {
        throw new UnsupportedOperationException("Implement OSS delete semantics here.");
    }
}
```
