# Study Buddy - Advanced Features Setup Guide

This guide covers the three advanced features added to Study Buddy: Stripe payment processing, Socket.io real-time chat, and Vercel Blob image uploads.

## 1. Stripe Payment Processing

### Setup Steps

1. **Create Stripe Account**
   - Go to https://stripe.com
   - Sign up for a free account
   - Navigate to the Dashboard

2. **Get API Keys**
   - Click "Developers" in the left sidebar
   - Click "API keys"
   - Copy your:
     - Publishable Key (starts with `pk_`)
     - Secret Key (starts with `sk_`)

3. **Create Price Objects** (Optional but Recommended)
   - In Stripe Dashboard, go to Products
   - Click "Add product"
   - Create two products:
     - Monthly: $4.99/month
     - Yearly: $59.88/year
   - Note the Price IDs (starts with `price_`)

4. **Update Environment Variables**
   ```
   NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_your_key
   STRIPE_SECRET_KEY=sk_test_your_key
   STRIPE_MONTHLY_PRICE_ID=price_monthly_id (optional)
   STRIPE_YEARLY_PRICE_ID=price_yearly_id (optional)
   STRIPE_WEBHOOK_SECRET=whsec_your_webhook_secret (see below)
   ```

5. **Setup Webhooks**
   - In Stripe Dashboard, go to Developers > Webhooks
   - Click "Add endpoint"
   - URL: `https://yourdomain.com/api/subscription/webhook`
   - Select events:
     - `checkout.session.completed`
     - `customer.subscription.updated`
     - `customer.subscription.deleted`
     - `charge.failed`
   - Copy the Webhook Signing Secret and add to env as `STRIPE_WEBHOOK_SECRET`

### How It Works

1. **Checkout Flow**
   - User clicks "Upgrade" on subscription page
   - Frontend calls `/api/subscription/checkout` with plan type
   - Backend creates Stripe checkout session
   - User is redirected to Stripe's hosted checkout page
   - After payment, user returns to success page

2. **Webhook Processing**
   - Stripe sends webhook events to `/api/subscription/webhook`
   - Server verifies webhook signature
   - Subscription status is updated in database
   - User's premium features are activated immediately

3. **Feature Gating**
   - Subscription data is checked in middleware
   - Premium features are restricted to active subscriptions
   - Daily match limit is enforced (5 for free, unlimited for premium)

### Testing

Use Stripe test cards:
- Success: `4242 4242 4242 4242`
- Decline: `4000 0000 0000 0002`
- Expiry: Any future date
- CVC: Any 3 digits

### Files Created

- `lib/stripe.ts` - Stripe SDK configuration and helpers
- `app/api/subscription/checkout/route.ts` - Checkout session creation
- `app/api/subscription/webhook/route.ts` - Webhook event handling
- `app/api/subscription/stripe-key/route.ts` - Public key endpoint

---

## 2. Socket.io Real-time Chat

### Setup Steps

1. **Socket.io Server Setup**
   - Socket.io is already configured in `lib/socket.ts`
   - Two deployment options:

   **Option A: Embedded in Next.js (Development)**
   - Socket.io server runs on port 3001
   - Start with: `npm run dev` (includes Socket.io)

   **Option B: Separate Node.js Server (Production)**
   - Run Socket.io as standalone service
   - Use: `npx ts-node lib/socket-server.ts`
   - Update `NEXT_PUBLIC_SOCKET_URL` to point to server

2. **Update Environment Variables**
   ```
   NEXT_PUBLIC_SOCKET_URL=http://localhost:3000 (or your Socket.io server URL)
   SOCKET_PORT=3001 (only needed for standalone server)
   ```

3. **Frontend Integration**
   - Socket.io client is initialized in `lib/hooks/useSocket.ts`
   - Used in messages page for real-time communication
   - Typing indicators and read receipts are automatic

### How It Works

1. **Connection**
   - User logs in and connects to Socket.io with JWT token
   - Token is verified server-side
   - User is added to personal notification room

2. **Chat Flow**
   - User joins conversation room
   - Messages are sent via `send_message` event
   - Message is saved to database
   - Broadcasting to conversation room for real-time delivery
   - Typing indicators appear as users type
   - Read receipts update when messages are viewed

3. **Events Handled**
   - `join_conversation` - User joins a chat room
   - `leave_conversation` - User leaves a chat room
   - `send_message` - New message is sent
   - `typing_start` - User starts typing
   - `typing_stop` - User stops typing
   - `mark_as_read` - Messages marked as read
   - `user_online` - User comes online
   - `disconnect` - User disconnects

### Key Features

- Real-time message delivery
- Typing indicators
- Read receipts
- Online status tracking
- Message persistence (saved to MongoDB)
- Automatic reconnection on disconnect
- Support for WebSocket and polling

### Files Created

- `lib/socket.ts` - Socket.io server configuration
- `lib/socket-server.ts` - Standalone server startup
- `lib/hooks/useSocket.ts` - Frontend Socket.io hooks
- Updated `app/messages/page.tsx` - Real-time chat integration

### Troubleshooting

**"Socket not connected" warning**
- Ensure Socket.io server is running
- Check NEXT_PUBLIC_SOCKET_URL is correct
- Verify JWT token is valid

**Messages not appearing**
- Check MongoDB connection
- Verify Socket.io is running on correct port
- Check browser console for errors

**CORS errors**
- Update CORS origin in `lib/socket.ts` to match frontend URL
- For production, use your actual domain

---

## 3. Vercel Blob Image Upload

### Setup Steps

1. **Create Vercel Account**
   - Go to https://vercel.com
   - Sign up or log in
   - Go to Settings > Storage

2. **Create Blob Storage**
   - Click "Create Database"
   - Select "Blob"
   - Choose a region
   - Generate token

3. **Get Access Token**
   - In Blob settings, click "Tokens"
   - Create new token (full read/write access)
   - Copy token value

4. **Update Environment Variables**
   ```
   BLOB_READ_WRITE_TOKEN=your_blob_token_here
   ```

### How It Works

1. **Upload Flow**
   - User selects image from file picker
   - Frontend validates file (size, type)
   - Form data is sent to `/api/upload` endpoint
   - Image is uploaded to Vercel Blob storage
   - Public URL is returned
   - URL is saved to database or sent as message

2. **Validation**
   - Max file size: 5MB
   - Allowed types: JPEG, PNG, WebP, GIF
   - Files are organized by folder (avatars, profiles, chat)

3. **Use Cases**
   - Avatar upload in settings
   - Profile images during onboarding
   - Image sharing in messages
   - Future: Study material uploads

### Files Created

- `lib/blob.ts` - Blob upload utilities and validation
- `app/api/upload/route.ts` - Upload endpoint
- Updated `app/settings/page.tsx` - Avatar upload UI
- Updated `app/messages/page.tsx` - Message image upload

### API Endpoint

**POST `/api/upload`**

Request:
```javascript
const formData = new FormData();
formData.append('file', file);
formData.append('folder', 'avatars'); // or 'profiles', 'chat', etc.

const response = await fetch('/api/upload', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${accessToken}`
  },
  body: formData
});

const data = await response.json();
console.log(data.url); // Public URL of uploaded image
```

### Displaying Images

```jsx
<img src={imageUrl} alt="Uploaded image" />
```

### Features

- Automatic file organization by folder
- Unique filenames to prevent conflicts
- Public CDN URLs for fast delivery
- Delete functionality (optional)
- CORS-enabled for easy access

### Troubleshooting

**"Unauthorized" error**
- Check BLOB_READ_WRITE_TOKEN is set correctly
- Token should have read/write permissions

**"File size exceeds limit" error**
- Max size is 5MB
- Compress large images before upload

**Images not loading**
- Verify URL is public
- Check image file is not corrupted
- Try re-uploading

---

## Complete Environment Variables Checklist

```
# MongoDB
MONGODB_URI=mongodb+srv://...

# JWT
JWT_SECRET=...
JWT_REFRESH_SECRET=...

# Email
SMTP_HOST=...
SMTP_PORT=...
SMTP_USER=...
SMTP_PASSWORD=...
SMTP_FROM=...

# URLs
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXT_PUBLIC_API_BASE_URL=http://localhost:3000/api
NEXT_PUBLIC_SOCKET_URL=http://localhost:3000

# Stripe
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...

# Vercel Blob
BLOB_READ_WRITE_TOKEN=...

# Environment
NODE_ENV=development
```

---

## Deployment Considerations

### Vercel (Recommended)
1. Push code to GitHub
2. Connect repo to Vercel
3. Add environment variables
4. Socket.io: Use Edge Functions or separate server
5. Blob: Automatically available in Vercel environment

### Self-Hosted
1. Deploy Node.js backend (API routes)
2. Run Socket.io server separately or embedded
3. Setup Vercel Blob account (or use AWS S3)
4. Configure domain and SSL
5. Setup monitoring and logging

### Socket.io in Production
- Use Redis adapter for multiple server instances
- Enable sticky sessions for load balancing
- Consider dedicated Socket.io server for scalability
- Monitor connection pool

### Database Backups
- Enable MongoDB Atlas backups
- Schedule daily backups
- Test restore procedures

---

## Testing Features

### Stripe
- Use test cards in sandbox mode
- Test failed payments
- Verify webhook handling

### Socket.io
- Open multiple browser windows
- Test real-time messaging
- Test typing indicators
- Verify reconnection on network issues

### Image Upload
- Test with different file formats
- Test file size limits
- Verify images display correctly
- Test concurrent uploads

---

## Next Steps

1. Test all features in development
2. Run through complete user flow (signup → profile → matching → chat → payment)
3. Test payment webhook handling
4. Setup monitoring and error tracking
5. Configure backups and disaster recovery
6. Plan for scaling to 1000+ concurrent users
7. Add analytics and metrics
8. Setup customer support infrastructure

---

## API Reference

### Authentication Endpoints
- `POST /api/auth/signup` - Create account
- `POST /api/auth/login` - Login
- `POST /api/auth/verify` - Verify email
- `POST /api/auth/refresh` - Refresh token
- `POST /api/auth/change-password` - Change password
- `POST /api/auth/delete-account` - Delete account

### Profile Endpoints
- `GET /api/profile` - Get user profile
- `POST /api/profile/update` - Update profile

### Matching Endpoints
- `GET /api/matches/feed` - Get matches
- `POST /api/matches/action` - Like/Pass

### Chat Endpoints
- `GET /api/messages/conversations` - List conversations
- `GET /api/messages/{conversationId}` - Get messages
- `POST /api/messages/send` - Send message

### Upload Endpoints
- `POST /api/upload` - Upload image

### Subscription Endpoints
- `GET /api/subscription/status` - Check subscription
- `POST /api/subscription/checkout` - Create checkout session
- `POST /api/subscription/webhook` - Handle Stripe webhooks

---

## Support

For issues or questions:
1. Check the troubleshooting section above
2. Review console logs for error messages
3. Check MongoDB for data persistence
4. Verify all env variables are set
5. Test with simpler scenarios first

Good luck with your Study Buddy deployment!
