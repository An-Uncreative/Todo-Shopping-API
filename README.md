# Todo/Shopping List API

RESTful API backend for the Todo and Shopping List React application.

## Tech Stack

- **json-server**: Mock REST API
- **CORS**: Cross-origin resource sharing
- **Node.js**: Runtime environment

## API Endpoints

Base URL: `https://your-api-url.onrender.com`

### Get All Items

```
GET /items
```

### Get Single Item

```
GET /items/:id
```

### Create Item

```
POST /items
Content-Type: application/json

{
  "id": "4",
  "checked": false,
  "item": "New item"
}
```

### Update Item

```
PUT /items/:id
Content-Type: application/json

{
  "id": "4",
  "checked": true,
  "item": "Updated item"
}
```

### Delete Item

```
DELETE /items/:id
```

## Local Development

```bash
npm install
npm start
```

Server runs on `http://localhost:3500`

## Deployment

Deployed on Render.com with automatic deployments from GitHub.
