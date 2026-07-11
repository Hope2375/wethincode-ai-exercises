# Exercise 5: API Documentation - User Registration Endpoint (Python/Flask)
**Student:** Khanyisile  
**Course:** WeThinkCode Generative AI  
**Exercise:** API Documentation

---

## Option Chosen
**Option 3: Document a Python/Flask API example** — User Registration Endpoint

---

## 1. Original Endpoint Code

```python
@app.route('/api/users/register', methods=['POST'])
def register_user():
    """Register a new user"""
    data = request.get_json()
    # Validate required fields
    required_fields = ['username', 'email', 'password']
    for field in required_fields:
        if field not in data:
            return jsonify({
                'error': 'Missing required field',
                'message': f'{field} is required'
            }), 400
    # Check if username or email already exists
    if User.query.filter_by(username=data['username']).first():
        return jsonify({
            'error': 'Username taken',
            'message': 'Username is already in use'
        }), 409
    if User.query.filter_by(email=data['email']).first():
        return jsonify({
            'error': 'Email exists',
            'message': 'An account with this email already exists'
        }), 409
    # Validate email format
    if not re.match(r"^[^@]+@[^@]+\.[^@]+$", data['email']):
        return jsonify({
            'error': 'Invalid email',
            'message': 'Please provide a valid email address'
        }), 400
    # Validate password strength
    if len(data['password']) < 8:
        return jsonify({
            'error': 'Weak password',
            'message': 'Password must be at least 8 characters long'
        }), 400
    # Create new user
    try:
        password_hash = generate_password_hash(data['password'])
        new_user = User(
            username=data['username'],
            email=data['email'].lower(),
            password_hash=password_hash,
            created_at=datetime.utcnow(),
            role='user'
        )
        db.session.add(new_user)
        db.session.commit()
        confirmation_token = generate_confirmation_token(new_user.id)
        try:
            send_confirmation_email(new_user.email, confirmation_token)
        except Exception as e:
            app.logger.error(f"Failed to send confirmation email: {str(e)}")
        user_data = {
            'id': new_user.id,
            'username': new_user.username,
            'email': new_user.email,
            'created_at': new_user.created_at.isoformat(),
            'role': new_user.role
        }
        return jsonify({
            'message': 'User registered successfully',
            'user': user_data
        }), 201
    except Exception as e:
        db.session.rollback()
        app.logger.error(f"Error registering user: {str(e)}")
        return jsonify({
            'error': 'Server error',
            'message': 'Failed to register user'
        }), 500
```

---

## 2. Documentation Generated Using Prompt 1 (Endpoint Documentation Generation)

### `POST /api/users/register`

**Description:** Registers a new user account. Validates required fields, checks for duplicate username/email, validates email format and password strength, creates the user record with a hashed password, and sends a confirmation email. Returns the newly created user's public data (excluding the password).

**Request:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `username` | string | Yes | Desired username. Must not already exist. |
| `email` | string | Yes | User's email address. Must be valid format and not already registered. |
| `password` | string | Yes | Plain-text password. Must be at least 8 characters; hashed before storage. |

**Example Request:**
```json
POST /api/users/register
Content-Type: application/json

{
  "username": "khanyisile_t",
  "email": "khanyisile@example.com",
  "password": "SecurePass123"
}
```

**Success Response — `201 Created`:**
```json
{
  "message": "User registered successfully",
  "user": {
    "id": 42,
    "username": "khanyisile_t",
    "email": "khanyisile@example.com",
    "created_at": "2026-06-30T10:15:00",
    "role": "user"
  }
}
```

**Error Responses:**

| Status Code | Error | Trigger Condition |
|-------------|-------|-------------------|
| 400 | Missing required field | One of username, email, password is missing |
| 400 | Invalid email | Email doesn't match the required pattern |
| 400 | Weak password | Password is shorter than 8 characters |
| 409 | Username taken | Username already exists in the database |
| 409 | Email exists | Email already exists in the database |
| 500 | Server error | Unexpected exception during user creation |

**Authentication:** None — public endpoint.

**Important Notes and Edge Cases:**
- Password is never returned in the response.
- Email is normalized to lowercase before storage, but the duplicate-email check happens before lowercasing.
- Confirmation email failure does not fail registration — it's logged but the user is still created.
- No rollback occurs for email failures, only for database errors.
- Default role is always `user` — no privilege escalation possible via this endpoint.

---

## 3. Documentation Converted Using Prompt 2 (API Reference Conversion — OpenAPI 3.0)

```yaml
openapi: 3.0.0
info:
  title: User Registration API
  version: 1.0.0
  description: API for registering new user accounts

paths:
  /api/users/register:
    post:
      summary: Register a new user
      description: >
        Creates a new user account after validating required fields,
        checking for duplicate username/email, validating email format
        and password strength. Sends a confirmation email upon success.
      operationId: registerUser
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - username
                - email
                - password
              properties:
                username:
                  type: string
                  example: khanyisile_t
                email:
                  type: string
                  format: email
                  example: khanyisile@example.com
                password:
                  type: string
                  format: password
                  minLength: 8
                  example: SecurePass123
      responses:
        '201':
          description: User registered successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  message:
                    type: string
                  user:
                    type: object
                    properties:
                      id:
                        type: integer
                      username:
                        type: string
                      email:
                        type: string
                      created_at:
                        type: string
                        format: date-time
                      role:
                        type: string
        '400':
          description: Validation error (missing field, invalid email, or weak password)
        '409':
          description: Username or email already exists
        '500':
          description: Internal server error during registration

components:
  schemas:
    User:
      type: object
      properties:
        id:
          type: integer
        username:
          type: string
        email:
          type: string
        created_at:
          type: string
          format: date-time
        role:
          type: string
```

---

## 4. Developer Usage Guide Created Using Prompt 3 (API Usage Guide Creation)

**Target audience:** Junior to intermediate developers integrating with this API for the first time
**Tone:** Friendly and practical

### Authentication
No authentication is required — this is a public endpoint used for account creation.

### Formatting the Request
```python
import requests

response = requests.post(
    "https://yourapi.com/api/users/register",
    json={
        "username": "khanyisile_t",
        "email": "khanyisile@example.com",
        "password": "SecurePass123"
    }
)
```

### Handling Responses
```python
if response.status_code == 201:
    user = response.json()["user"]
    print(f"Welcome, {user['username']}! Your ID is {user['id']}")
```

### Common Errors

| Status | Meaning | What to do |
|--------|---------|-------------|
| 400 Missing required field | A field is missing | Check the request body has username, email, password |
| 400 Invalid email | Email format is wrong | Check for typos |
| 400 Weak password | Password too short | Use 8+ characters |
| 409 Username taken | Username already exists | Try a different username |
| 409 Email exists | Email already registered | Direct user to log in instead |
| 500 Server error | Something went wrong server-side | Retry later or contact support |

### A Heads-Up on Confirmation Emails
Registration can succeed (`201`) even if the confirmation email silently fails to send. Apps relying on confirmation emails should consider a "resend confirmation" feature as a backup.

---

## Reflection

### Which parts of the API were most challenging to document?
The trickiest part wasn't the normal case (the successful registration) — it was the edge cases buried in the code, like the confirmation email failing silently, or the duplicate-email check happening before the email gets lowercased. Those aren't obvious just from reading the response codes; you have to trace the logic carefully.

### How did you adjust your prompts to get better results?
I made sure to paste the actual code rather than describing it, since the AI could pick up on subtle behavior (like the silent email failure) directly from the implementation rather than guessing.

### Which documentation format did you find most effective for your API?
The Markdown documentation (Prompt 1) was the most immediately useful for understanding the endpoint quickly. The OpenAPI/Swagger version (Prompt 2) would be more valuable for actual integration, since it could be loaded into tools for interactive testing.

### How would you incorporate this approach into your development workflow?
I'd document endpoints right after writing them, while the logic is still fresh, rather than leaving it for later. Using Prompt 1 first to get the structure, then Prompt 3 to write a usage guide for anyone consuming the API.

---

*Submitted as part of WeThinkCode Generative AI Course — Exercise: API Documentation*
