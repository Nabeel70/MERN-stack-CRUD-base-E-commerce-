# Architecture

High-level flow:

Client (React) -> Express Routes -> Controllers -> Mongoose Models -> MongoDB
                                    |-> Multer (images)
                                    |-> Themes (pluggable)

Mermaid Diagram:
```mermaid
graph TD;
  Browser --> API[Express];
  API --> Auth[JWT Middleware];
  API --> Routes;
  Routes --> Controllers;
  Controllers --> Models[(Mongoose)];
  Models --> MongoDB[(MongoDB)];
  Controllers --> Images[/Disk Storage/];
  Controllers --> Themes[/Store Themes/];
```

Key Components:
- server.js: bootstrap & static serving
- authmiddleware.js: JWT verification
- routes/: endpoint declarations
- controlers/: business logic
- models/: persistence layer
- themes/: template assets
- images/: user-uploaded media

Security Recommendations:
- Protect currently open mutation routes
- Input validation (express-validator) on all writes
- Rate limiting (e.g. express-rate-limit) for auth endpoints
