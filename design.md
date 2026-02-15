# Wayu - Design Document

## 1. System Architecture

### 1.1 High-Level Architecture
```
┌─────────────────┐
│   Mobile App    │
│  (React Native) │
└────────┬────────┘
         │
    ┌────┴────┐
    │   API   │
    │ Gateway │
    └────┬────┘
         │
    ┌────┴──────────────────────────┐
    │                               │
┌───┴────┐                    ┌─────┴──────┐
│   AI   │                    │  Backend   │
│ Agent  │◄───────────────────┤  Services  │
│Service │                    └─────┬──────┘
└────────┘                          │
                          ┌─────────┴─────────┐
                          │                   │
                    ┌─────┴─────┐      ┌─────┴──────┐
                    │ Database  │      │  External  │
                    │  (NoSQL)  │      │    APIs    │
                    └───────────┘      └────────────┘
```

### 1.2 Core Components

**Frontend Layer**
- React Native mobile application
- Voice input/output interface
- Real-time chat interface
- Map integration for location services
- Multilingual UI support

**API Gateway**
- Request routing and load balancing
- Authentication and authorization
- Rate limiting and security
- API versioning

**AI Agent Service**
- Natural language processing
- Context understanding and user profiling
- Intent classification
- Recommendation engine
- Multilingual support (translation)

**Backend Services**
- User management service
- Helper verification service
- Matching and recommendation service
- Booking and transaction service
- Notification service
- Review and rating service

**Data Layer**
- User profiles database
- Helper profiles and services database
- Booking and transaction records
- Location and resource data
- Chat history and interactions

## 2. User Experience Design

### 2.1 User Onboarding Flow
```
Start → Language Selection → Voice/Text Preference → 
Purpose of Visit → Location Input → Profile Creation → 
AI Introduction → Mode Selection → Dashboard
```

### 2.2 Core User Interfaces

**Home Dashboard**
- AI chat interface (voice + text)
- Dynamic emoji badge selector
- Quick access to active bookings
- Nearby resources map view
- Emergency contacts (quick dial)

**AI Chat Interface**
- Voice waveform animation during speech
- Text input fallback
- Message history
- Quick reply suggestions
- Language toggle

**Service Badge Selector**
- Context-aware badge display
- Visual emoji representation
- Badge categories:
  - 🏠 Accommodation
  - 🗺️ Local Guide
  - 🗣️ Translation
  - 🏥 Medical Help
  - 👮 Safety/Police
  - 🚗 Transport
  - 🛒 Shopping/Markets
  - 🤝 Travel Companion
  - 📚 Student Support
  - 💼 Professional Network

**Helper Profile View**
- Profile photo and verification badge
- Services offered (emoji badges)
- Ratings and reviews
- Languages spoken
- Availability status
- Pricing (if applicable)
- Response time
- Distance from user

**Map View**
- User location marker
- Helper locations (clustered)
- Public resources (hospitals, police, etc.)
- Safe routes
- Filter by service type

### 2.3 Mode-Specific Interfaces

**Student Mode**
- Campus map integration
- Hackathon partner matching
- Study group finder
- Affordable accommodation filter
- Student discount highlights

**Foreigner Mode**
- Translation widget (always visible)
- Legal information cards
- Embassy/consulate locations
- Currency converter
- Cultural tips and etiquette

**Professional Mode**
- Commute planner
- Networking event calendar
- Co-working space finder
- Professional service providers
- Business district highlights

**Elderly Mode**
- Large text and icons
- Simplified navigation
- Medical facility priority
- Emergency button (prominent)
- Family notification features

**Travel Partner Mode**
- Companion matching filters
- Shared itinerary planner
- Group chat functionality
- Safety check-ins
- Route sharing

## 3. AI Agent Design

### 3.1 Conversation Flow
```
User Input (Voice/Text)
    ↓
Speech-to-Text (if voice)
    ↓
Language Detection
    ↓
Translation to English (if needed)
    ↓
Intent Classification
    ↓
Context Analysis (user profile, location, history)
    ↓
Response Generation
    ↓
Translation to User Language
    ↓
Text-to-Speech (if voice mode)
    ↓
User Output
```

### 3.2 Intent Categories
- Accommodation search
- Local guidance request
- Translation help
- Emergency assistance
- Transportation query
- Service booking
- Information request
- Complaint/feedback

### 3.3 Context Understanding
- User mode (student, foreigner, etc.)
- Current location
- Time of day
- Previous interactions
- Booking history
- Preferences and constraints
- Budget range
- Language preference

### 3.4 Recommendation Algorithm
```
Input: User context + Intent
    ↓
Filter helpers by:
  - Service type match
  - Location proximity
  - Availability
  - Language compatibility
  - Mode-specific criteria
    ↓
Rank by:
  - Rating and reviews
  - Response time
  - Price (if applicable)
  - Verification status
  - Previous successful matches
    ↓
Output: Top 5-10 recommendations
```

## 4. Helper Verification System

### 4.1 Verification Levels
- **Basic**: Phone + Email verification
- **Standard**: + ID proof + Address verification
- **Premium**: + Background check + References
- **Certified**: + Platform training + Quality audits

### 4.2 Verification Process
```
Helper Registration
    ↓
Document Upload (ID, Address proof)
    ↓
Automated Document Verification
    ↓
Manual Review (if needed)
    ↓
Background Check (Premium+)
    ↓
Reference Verification (Premium+)
    ↓
Approval + Badge Assignment
    ↓
Ongoing Monitoring (ratings, complaints)
```

### 4.3 Trust Indicators
- Verification badge level
- Number of successful bookings
- Average rating (5-star)
- Response time
- Completion rate
- Years on platform
- User reviews and testimonials

## 5. Safety Features

### 5.1 User Safety
- Real-time location sharing
- Emergency SOS button
- Trusted contact notifications
- Safe route recommendations
- In-app calling (masked numbers)
- Check-in reminders
- Suspicious activity reporting

### 5.2 Helper Safety
- User verification requirements
- Payment protection
- Cancellation policies
- Support for disputes
- Insurance options

### 5.3 Platform Safety
- Content moderation
- Fraud detection algorithms
- 24/7 support team
- Incident response protocol
- Data encryption
- Privacy controls

## 6. Data Models

### 6.1 User Profile
```json
{
  "userId": "string",
  "name": "string",
  "phone": "string",
  "email": "string",
  "languages": ["string"],
  "preferredMode": "student|foreigner|professional|elderly|traveler",
  "currentLocation": {
    "lat": "number",
    "lng": "number",
    "city": "string"
  },
  "purposeOfVisit": "string",
  "preferences": {
    "voiceEnabled": "boolean",
    "budget": "string",
    "dietaryRestrictions": ["string"]
  },
  "emergencyContacts": [
    {
      "name": "string",
      "phone": "string",
      "relation": "string"
    }
  ],
  "verificationStatus": "string",
  "createdAt": "timestamp"
}
```

### 6.2 Helper Profile
```json
{
  "helperId": "string",
  "name": "string",
  "phone": "string",
  "email": "string",
  "languages": ["string"],
  "servicesOffered": ["accommodation", "guide", "translation", ...],
  "location": {
    "lat": "number",
    "lng": "number",
    "city": "string",
    "address": "string"
  },
  "verificationLevel": "basic|standard|premium|certified",
  "documents": {
    "idProof": "url",
    "addressProof": "url",
    "backgroundCheck": "url"
  },
  "availability": {
    "status": "available|busy|offline",
    "schedule": {}
  },
  "pricing": {
    "accommodation": "number",
    "guide": "number"
  },
  "stats": {
    "rating": "number",
    "totalBookings": "number",
    "responseTime": "number",
    "completionRate": "number"
  },
  "reviews": ["reviewId"],
  "createdAt": "timestamp"
}
```

### 6.3 Booking
```json
{
  "bookingId": "string",
  "userId": "string",
  "helperId": "string",
  "serviceType": "string",
  "status": "pending|confirmed|completed|cancelled",
  "startDate": "timestamp",
  "endDate": "timestamp",
  "location": {},
  "pricing": {
    "amount": "number",
    "currency": "string"
  },
  "paymentStatus": "pending|paid|refunded",
  "chatThreadId": "string",
  "createdAt": "timestamp"
}
```

## 7. Technology Stack

### 7.1 Frontend
- React Native (iOS + Android)
- React Native Voice for speech input
- React Native TTS for speech output
- React Native Maps for location
- Socket.io for real-time chat

### 7.2 Backend
- Node.js + Express.js
- Python (AI/ML services)
- WebSocket for real-time features
- RESTful APIs

### 7.3 AI/ML
- OpenAI GPT or similar LLM for conversation
- Google Cloud Speech-to-Text
- Google Cloud Text-to-Speech
- Google Translate API
- Custom intent classification model

### 7.4 Database
- MongoDB (user/helper profiles, bookings)
- Redis (caching, session management)
- PostgreSQL (transactions, analytics)

### 7.5 Infrastructure
- AWS/Google Cloud Platform
- Docker containers
- Kubernetes orchestration
- CDN for media assets

### 7.6 Third-Party Services
- Twilio (SMS, voice calls)
- Firebase (push notifications)
- Stripe/Razorpay (payments)
- Google Maps API
- SendGrid (email)

## 8. Security & Privacy

### 8.1 Authentication
- JWT-based authentication
- OAuth 2.0 for social login
- Multi-factor authentication (optional)
- Session management

### 8.2 Data Protection
- End-to-end encryption for chats
- Data encryption at rest
- HTTPS/TLS for all communications
- GDPR compliance
- Data anonymization for analytics

### 8.3 Access Control
- Role-based access control (RBAC)
- API rate limiting
- IP whitelisting for admin
- Audit logging

## 9. Scalability Considerations

### 9.1 Performance
- Horizontal scaling of services
- Load balancing
- Database sharding
- Caching strategy (Redis)
- CDN for static assets
- Lazy loading and pagination

### 9.2 Monitoring
- Application performance monitoring
- Error tracking and logging
- User analytics
- System health dashboards
- Alerting system

## 10. Future Enhancements

- AR navigation for indoor spaces
- Blockchain for verified reviews
- AI-powered safety scoring
- Integration with government databases
- Offline mode capabilities
- Wearable device support
- Community forums and events
- Loyalty and rewards program
