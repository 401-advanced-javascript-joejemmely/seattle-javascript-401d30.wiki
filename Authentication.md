# Auth 101
In the context of an HTTP transaction, basic access authentication is a method for an HTTP user agent (e.g. a web browser) to provide a user name and password when making a request. In basic HTTP authentication, a request contains a header field of the form `Authorization: Basic <credentials>`, where credentials is the base64 encoding of id and password joined by a single colon (:).

# JSON Web Token
JSON Web Token (JWT) is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. JWTs can be signed using a secret (with the HMAC algorithm) or a public/private key pair using RSA or ECDSA.

## When to use JWT
* Authorization
* Information Exchange

# What you shouldn't do
## Plain text password
This is insecure because if a hacker gains access to your database, they'll be able to use that password to login as that user on your system. Or even worse, if that user uses the same password for other sites on the internet, the hacker can now login there as well. Your users will be very unhappy.
## sha1
This solution is more secure than storing the plain text password, because in theory it should be impossible to "undo" a one-way hash function and find an input string that outputs the same hash value. Unfortunately, hackers have found ways around this.

# A good password is
* Between 10 and 128 characters
* Contains
  * at least 1 uppercase character (A-Z)
  * at least 1 lowercase character (a-z)
  * at least 1 digit (0-9)
  * at least 1 special character (punctuation) — do not forget to treat space as special characters too
  * not more than 2 identical characters in a row (e.g., 111 not allowed)