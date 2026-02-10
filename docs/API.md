# API Documentation

## Base URL
```
Development: http://localhost:5000/api
Production: https://your-domain.com/api
```

## Authentication
All protected endpoints require a Bearer token in the Authorization header:
```
Authorization: Bearer <jwt_token>
```

## Response Format
All API responses follow this format:
```json
{
  "success": true,
  "data": {},
  "error": null,
  "message": "Success message"
}
```

Error responses:
```json
{
  "success": false,
  "data": null,
  "error": "Error message",
  "details": {}
}
```

## Endpoints

### Authentication

#### Register User
```http
POST /auth/register
```

**Request Body:**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "+91 9876543210",
  "password": "password123",
  "role": "BUYER", // or "VENDOR"
  "language": "en",
  "location": {
    "city": "Mumbai",
    "state": "Maharashtra",
    "coordinates": {
      "lat": 19.0760,
      "lng": 72.8777
    }
  }
}
```

**Response:**
```json
{
  "user": {
    "id": "user_id",
    "name": "John Doe",
    "email": "john@example.com",
    "role": "BUYER"
  },
  "token": "jwt_token"
}
```

#### Login User
```http
POST /auth/login
```

**Request Body:**
```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

### Products

#### List Products
```http
GET /products?category=vegetables&search=tomato&page=1&limit=20
```

**Query Parameters:**
- `category` (optional): Product category
- `search` (optional): Search term
- `minPrice` (optional): Minimum price filter
- `maxPrice` (optional): Maximum price filter
- `sortBy` (optional): Sort field (price, rating, distance)
- `sortOrder` (optional): asc or desc
- `page` (optional): Page number (default: 1)
- `limit` (optional): Items per page (default: 20)
- `nearby` (optional): Filter by location (true/false)
- `lat` (optional): User latitude
- `lng` (optional): User longitude
- `radius` (optional): Search radius in km (default: 10)

**Response:**
```json
{
  "products": [
    {
      "id": "product_id",
      "name": "Fresh Tomatoes",
      "description": "Organic tomatoes from local farm",
      "category": "vegetables",
      "images": ["image_url"],
      "basePrice": 50,
      "unit": "kg",
      "inStock": true,
      "vendor": {
        "id": "vendor_id",
        "businessName": "Farm Fresh",
        "rating": 4.5,
        "location": "Mumbai"
      },
      "distance": 2.5
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 100,
    "pages": 5
  }
}
```

#### Get Single Product
```http
GET /products/:id
```

#### Create Product (Vendor Only)
```http
POST /products
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "name": "Fresh Tomatoes",
  "description": "Organic tomatoes",
  "category": "vegetables",
  "basePrice": 50,
  "unit": "kg",
  "stockCount": 100,
  "images": ["image_url"],
  "tags": ["organic", "fresh"]
}
```

### Negotiations

#### List User Negotiations
```http
GET /negotiations?status=ACTIVE&page=1&limit=20
Authorization: Bearer <token>
```

#### Start New Negotiation
```http
POST /negotiations
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "productId": "product_id",
  "quantity": 5,
  "initialPrice": 45
}
```

#### Get Negotiation Details
```http
GET /negotiations/:id
Authorization: Bearer <token>
```

#### Get Negotiation Messages
```http
GET /negotiations/:id/messages
Authorization: Bearer <token>
```

### AI Services

#### Get Negotiation Suggestions
```http
POST /ai/negotiation-suggestions
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "negotiationId": "negotiation_id",
  "currentPrice": 45,
  "marketPrice": 50,
  "userRole": "buyer",
  "productCategory": "vegetables"
}
```

**Response:**
```json
{
  "suggestions": [
    {
      "id": "suggestion_id",
      "type": "price_suggestion",
      "title": "Fair Market Price",
      "description": "This price is close to market rate",
      "suggestedPrice": 48,
      "confidence": 85,
      "reasoning": "Market analysis shows...",
      "action": "accept"
    }
  ]
}
```

#### Translate Text
```http
POST /ai/translate
```

**Request Body:**
```json
{
  "text": "Hello, how are you?",
  "from": "en",
  "to": "hi"
}
```

**Response:**
```json
{
  "originalText": "Hello, how are you?",
  "translatedText": "नमस्ते, आप कैसे हैं?",
  "fromLanguage": "en",
  "toLanguage": "hi"
}
```

#### Get Market Insights
```http
GET /ai/market-insights/vegetables?location=mumbai
```

**Response:**
```json
{
  "averagePrice": 45,
  "priceRange": {
    "min": 30,
    "max": 60
  },
  "totalProducts": 150,
  "trend": "increasing",
  "insights": [
    "Average market price is ₹45",
    "Price trend: increasing",
    "150 products available"
  ]
}
```

### Messages

#### List Conversations
```http
GET /messages/conversations
Authorization: Bearer <token>
```

#### Get Messages with User
```http
GET /messages/conversation/:userId
Authorization: Bearer <token>
```

#### Send Message
```http
POST /messages
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "receiverId": "user_id",
  "content": "Hello, interested in your tomatoes",
  "negotiationId": "negotiation_id",
  "messageType": "TEXT",
  "originalLang": "en"
}
```

### Orders

#### List User Orders
```http
GET /orders?status=PENDING
Authorization: Bearer <token>
```

#### Create Order
```http
POST /orders
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "items": [
    {
      "productId": "product_id",
      "quantity": 5,
      "unitPrice": 45
    }
  ],
  "deliveryAddress": {
    "street": "123 Main St",
    "city": "Mumbai",
    "state": "Maharashtra",
    "pincode": "400001"
  },
  "deliveryNotes": "Call before delivery"
}
```

### User Management

#### Get User Profile
```http
GET /users/profile
Authorization: Bearer <token>
```

#### Update User Profile
```http
PUT /users/profile
Authorization: Bearer <token>
```

#### Get Vendor Stats
```http
GET /users/vendor/stats
Authorization: Bearer <token>
```

**Response:**
```json
{
  "totalProducts": 25,
  "activeNegotiations": 8,
  "totalViews": 1250,
  "avgRating": 4.3,
  "todayRevenue": 5000,
  "pendingOrders": 3
}
```

## WebSocket Events

### Connection
```javascript
const socket = io('http://localhost:5000', {
  auth: {
    token: 'jwt_token'
  }
});
```

### Events

#### Join Negotiation Room
```javascript
socket.emit('join_negotiation', 'negotiation_id');
```

#### Send Message
```javascript
socket.emit('send_message', {
  negotiationId: 'negotiation_id',
  content: 'Hello',
  messageType: 'TEXT'
});
```

#### Listen for New Messages
```javascript
socket.on('new_message', (message) => {
  console.log('New message:', message);
});
```

#### Listen for Price Updates
```javascript
socket.on('product_price_update', (data) => {
  console.log('Price updated:', data);
});
```

## Error Codes

| Code | Description |
|------|-------------|
| 400 | Bad Request - Invalid input data |
| 401 | Unauthorized - Invalid or missing token |
| 403 | Forbidden - Insufficient permissions |
| 404 | Not Found - Resource not found |
| 409 | Conflict - Resource already exists |
| 422 | Validation Error - Input validation failed |
| 429 | Too Many Requests - Rate limit exceeded |
| 500 | Internal Server Error |

## Rate Limiting

- **General API**: 100 requests per 15 minutes per IP
- **Authentication**: 5 requests per 15 minutes per IP
- **File Upload**: 10 requests per hour per user

## Pagination

All list endpoints support pagination:
```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 100,
    "pages": 5,
    "hasNext": true,
    "hasPrev": false
  }
}
```

## Filtering and Sorting

Most list endpoints support filtering and sorting:
- Use query parameters for filtering
- Use `sortBy` and `sortOrder` for sorting
- Multiple filters can be combined

Example:
```
GET /products?category=vegetables&minPrice=20&maxPrice=100&sortBy=price&sortOrder=asc
```