# Study Buddy - Setup Guide

## Phase 1 Build Complete ✓

You now have a fully functional Study Buddy SaaS application with:
- Complete authentication system (signup, login, email verification)
- User profiles and onboarding flow
- Smart matching algorithm with subject-based recommendations
- Real-time chat system foundation
- Subscription tier system with feature restrictions
- Premium upgrade UI (payment integration placeholder)
- Complete user settings and account management

## Initial Setup

### 1. Environment Variables

Create a `.env.local` file in the root directory with:

```bash
# MongoDB
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/studybuddy?retryWrites=true&w=majority

# JWT Secrets (generate with: openssl rand -base64 32)
JWT_SECRET=your-random-secret-key-here
JWT_REFRESH_SECRET=your-random-refresh-secret-key-here

# Email Configuration (Gmail SMTP example)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASSWORD=your-app-password
SMTP_FROM=noreply@studybuddy.com

# App Configuration
NEXT_PUBLIC_APP_URL=http://localhost:3000
NODE_ENV=development
```

### 2. MongoDB Setup

1. Create a free MongoDB Atlas account at [mongodb.com/atlas](https://mongodb.com/atlas)
2. Create a cluster (free tier available)
3. Create a database user with read/write permissions
4. Get your connection string and add to `.env.local`
5. Whitelist your IP address (or 0.0.0.0/0 for development)

### 3. Email Setup (Optional for Development)

For email verification to work, you need SMTP credentials:
- **Gmail**: Use an [App Password](https://support.google.com/accounts/answer/185833) (not your regular password)
- **SendGrid**: Get API key from [sendgrid.com](https://sendgrid.com)
- **Other**: Any SMTP provider will work

### 4. Install Dependencies and Run

```bash
# Install dependencies
npm install

# Run development server
npm run dev
```

Visit `http://localhost:3000` and start building!

## Project Structure

```
app/
├── (public)/
│   ├── page.tsx                 # Landing page
│   ├── auth/
│   │   ├── signup/page.tsx      # Registration
│   │   ├── login/page.tsx       # Sign in
│   │   └── verify-email/page.tsx # Email verification
│   └── api/
│       ├── auth/                # Auth endpoints
│       ├── profile/             # Profile management
│       ├── matches/             # Matching system
│       ├── messages/            # Chat system
│       └── subscription/        # Billing
├── dashboard/page.tsx           # Main matching feed
├── messages/page.tsx            # Chat interface
├── subscription/page.tsx        # Pricing plans
├── settings/page.tsx            # User settings
└── onboarding/page.tsx          # Profile setup

lib/
├── db.ts                        # MongoDB connection
├── auth.ts                      # JWT utilities
├── email.ts                     # Email sending
├── middleware.ts                # Request authentication
├── api-client.ts                # Axios instance
├── contexts/                    # React contexts
│   ├── AuthContext.tsx
│   └── SubscriptionContext.tsx
└── models/                      # Mongoose schemas
    ├── User.ts
    ├── Subscription.ts
    ├── Match.ts
    ├── Message.ts
    └── Conversation.ts
```

## Key Features

### Authentication
- Email/password registration with verification
- Secure JWT-based authentication
- Automatic token refresh
- Password change and account deletion

### Matching
- Smart algorithm: distance + shared subjects + preferences
- Daily limits per subscription tier
- Mutual match detection
- Common subjects highlighted

### User Management
- Complete profile setup during onboarding
- Edit preferences and study schedule
- Block and report users
- Account settings and security

### Subscription System
- Free tier: 5 matches/day
- Premium tier: unlimited matches + ad-free + groups
- Easy upgrade UI (payment integration needed)

### Chat Foundation
- Conversation management
- Message storage
- Read receipts ready (implement in Phase 2)
- User-friendly interface

## Testing the App

### Create Test Accounts

1. Go to http://localhost:3000/auth/signup
2. Register with email (verification email will be printed in console during dev)
3. Copy verification token from console and click verify link (or visit /auth/verify-email?token=...)
4. Complete onboarding
5. Start exploring!

### Bypass Email Verification (Development Only)

In `lib/email.ts`, you can modify to auto-verify during development:

```typescript
if (process.env.NODE_ENV === 'development') {
  user.isVerified = true
  await user.save()
}
```

## Next Steps / Phase 2 Features

### Immediate (High Priority)
- [ ] Socket.io integration for real-time chat
- [ ] Razorpay/Stripe payment integration
- [ ] Image upload for profiles (AWS S3 or Vercel Blob)
- [ ] Study groups feature
- [ ] Notifications system

### Medium Priority
- [ ] Advanced search and filtering
- [ ] User ratings and reviews
- [ ] Achievement badges
- [ ] Study session scheduling
- [ ] Resource sharing (notes, documents)

### Nice to Have
- [ ] Mobile app (React Native)
- [ ] Video call integration
- [ ] ML-based matching algorithm
- [ ] Referral program
- [ ] Admin dashboard

## Deployment

### Vercel (Recommended for Frontend)

```bash
# Push to GitHub
git push

# Visit vercel.com and import repository
# Environment variables added automatically from .env.local
```

### Backend / MongoDB Atlas

- MongoDB Atlas: Already hosted, just add connection string
- Can deploy Node.js API separately if needed (Render, Railway, AWS)
- For now, API routes run on Vercel

## Troubleshooting

### Database Connection Issues
```
Error: connect ECONNREFUSED
```
- Check MongoDB connection string in `.env.local`
- Verify IP whitelist in MongoDB Atlas
- Ensure VPN is off (can block some MongoDB regions)

### Email Not Sending
```
Error: Invalid login: 535-5.7.8 Username and password not accepted
```
- For Gmail: Use [App Password](https://support.google.com/accounts/answer/185833), not regular password
- Check SMTP credentials in `.env.local`
- Check SMTP_PORT is correct (usually 587 or 465)

### Token Verification Fails
```
Error: Invalid token
```
- JWT_SECRET must be the same across app restarts
- Check token isn't expired (access: 15min, refresh: 7 days)
- Browser localStorage might need clearing

### Build Errors
```
Error: Cannot find module '@/lib/...'
```
- Run `npm install` to ensure all dependencies are installed
- Check `tsconfig.json` has `@/` path alias configured
- Clear `.next` folder: `rm -rf .next && npm run dev`

## API Documentation

### Authentication Endpoints

**POST /api/auth/signup**
```json
{
  "email": "user@example.com",
  "password": "securepassword",
  "firstName": "John",
  "lastName": "Doe"
}
```

**POST /api/auth/login**
```json
{
  "email": "user@example.com",
  "password": "securepassword"
}
```

**POST /api/auth/verify**
```json
{
  "token": "email-verification-token"
}
```

### Profile Endpoints

**GET /api/profile**
Returns current user profile

**POST /api/profile/update**
```json
{
  "firstName": "John",
  "lastName": "Doe",
  "bio": "Student studying Math and Physics",
  "university": "Harvard University",
  "subjects": ["Math", "Physics"],
  "studyLevel": "Bachelor",
  "city": "Boston",
  "state": "MA",
  "latitude": 42.3601,
  "longitude": -71.0589
}
```

### Matching Endpoints

**GET /api/matches/feed**
Returns potential matches with daily limit check

**POST /api/matches/action**
```json
{
  "matchedUserId": "user-id",
  "status": "like" // or "pass"
}
```

### Subscription Endpoints

**GET /api/subscription/status**
Returns current subscription status and features

**POST /api/subscription/upgrade**
```json
{
  "planId": "premium"
}
```

### Message Endpoints

**GET /api/messages/conversations**
Returns all conversations

**GET /api/messages/[conversationId]**
Returns messages in conversation (paginated)

**POST /api/messages/send**
```json
{
  "conversationId": "conv-id",
  "content": "Message text"
}
```

## Contributing

The codebase follows these patterns:
- **API Routes**: Use `verifyAuth()` middleware for protected routes
- **Components**: Use React Context for global state (auth, subscription)
- **Styling**: Tailwind CSS with shadcn/ui components
- **Database**: Mongoose models with proper validation
- **Error Handling**: Return appropriate HTTP status codes

## Support

For issues or questions:
1. Check the troubleshooting section above
2. Review API documentation
3. Check database schema in `lib/models/`
4. Open an issue on GitHub

---

**Happy building! 🚀**
