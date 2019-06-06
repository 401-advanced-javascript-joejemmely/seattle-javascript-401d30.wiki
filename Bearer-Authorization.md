# Introduction to JSON Web Tokens

## What is JSON Web Token?

JSON Web Token (JWT) is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. JWTs can be signed using a secret (with the HMAC algorithm) or a public/private key pair using RSA or ECDSA.

## When should you use JSON Web Tokens?

- Authorization
- Information Exchange

## What is the JSON Web Token structure?

### Header

```javascript
{
  "alg": "HS256",
  "typ": "JWT"
}
```

### Payload

```javascript
{
  "sub": "1234567890",
  "name": "John Doe",
  "admin": true
}
```

### Signature

```javascript
HMACSHA256(base64UrlEncode(header) + '.' + base64UrlEncode(payload), secret);
```

## How do JSON Web Tokens work?

![https://jwt.io/introduction/](https://cdn2.auth0.com/docs/media/articles/api-auth/client-credentials-grant.png)

1. The application or client requests authorization to the authorization server. This is performed through one of the different authorization flows. For example, a typical OpenID Connect compliant web application will go through the /oauth/authorize endpoint using the authorization code flow.
2. When the authorization is granted, the authorization server returns an access token to the application.
3. The application uses the access token to access a protected resource (like an API).
