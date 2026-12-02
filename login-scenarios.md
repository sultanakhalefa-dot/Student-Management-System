# Login Scenarios

## Successful login
- **Given** an active account and a visitor on the login page
- **When** the visitor submits the correct email and password
- **Then** the system signs them in and opens their dashboard

## Failed login
- **Given** an active account and a visitor on the login page
- **When** the visitor submits the correct email with an incorrect password
- **Then** the system shows “Invalid email or password” and keeps the dashboard inaccessible
