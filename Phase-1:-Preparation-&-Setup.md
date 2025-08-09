# Phase 1: Preparation & Setup

## Prerequisites

- Node.js LTS  
- Visual Studio Code  
- ESLint, Prettier, DotENV  
- REST Client / Thunder Client  
- Postman / Insomnia

## Project Structure

```bash
mern-thinkboard/
├── backend/
│   └── src/…
├── frontend/
│   └── src/…
├── .gitignore
├── README.md
└── WIKI.md
```

## Backend Initialization

1. `npm init -y`  
2. `"type": "module"` in package.json  
3. `npm install express dotenv mongoose cors`  
4. `npm install --save-dev nodemon`  
5. Add `"dev": "nodemon src/app.js"` to scripts  
6. Create `.env` with PORT, MONGO_URI, CORS_ORIGIN, etc.