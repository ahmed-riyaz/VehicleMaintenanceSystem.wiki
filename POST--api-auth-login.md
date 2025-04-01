POST /api/auth/login

Code

**Request:**
```json
{
  "username": "string",
  "password": "string"
}
**Response:**

JSON
{
  "token": "string",
  "expires": "timestamp",
  "user": {
    "id": "number",
    "username": "string",
    "email": "string"
  }
}