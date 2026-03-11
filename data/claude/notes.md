# Technical Architecture Meeting - January 2024

**Date**: January 18, 2024  
**Attendees**: Engineering Team, Product Manager, CTO  
**Duration**: 2 hours

## Executive Summary

Key architectural decisions were finalized for the upcoming product launch. The team agreed on MongoDB for data persistence, Auth0 for authentication, and mandatory RTL support for Hebrew-speaking users.

## Database Decision: MongoDB

### Rationale
After extensive evaluation of PostgreSQL, MySQL, and MongoDB, the team unanimously selected **MongoDB** as the primary database.

### Key Advantages
- **Schema Flexibility**: Supports evolving data models without migrations
- **JSON-Native**: Seamless integration with Node.js/Next.js stack
- **Horizontal Scaling**: Built-in sharding for future growth
- **Performance**: Fast read/write operations for document-based queries
- **Developer Experience**: Intuitive query language and excellent tooling

### Implementation Plan
```javascript
// Connection configuration
const mongoConfig = {
  uri: process.env.MONGODB_URI,
  options: {
    maxPoolSize: 50,
    minPoolSize: 10,
    serverSelectionTimeoutMS: 5000,
  }
};
```

### Collections Structure
- **users**: User profiles and preferences
- **sessions**: Active user sessions
- **projects**: Main application data
- **audit_logs**: Activity tracking and compliance
- **notifications**: User notifications queue

### Indexing Strategy
- Create compound indexes on frequently queried fields
- Implement TTL indexes for session expiration
- Use text indexes for search functionality

### Backup and Recovery
- Automated daily backups to AWS S3
- Point-in-time recovery enabled
- 30-day retention policy
- Cross-region replication for disaster recovery

## Authentication: Auth0

### Decision
The team selected **Auth0** as the authentication provider instead of building a custom solution.

### Benefits
- **Security**: Industry-standard OAuth 2.0 and OpenID Connect
- **Social Login**: Pre-built integrations (Google, GitHub, Microsoft)
- **MFA Support**: Built-in multi-factor authentication
- **Compliance**: SOC 2, GDPR, HIPAA compliant
- **Scalability**: Handles millions of users without infrastructure management

### Integration Details
```typescript
// Auth0 configuration
export const auth0Config = {
  domain: process.env.AUTH0_DOMAIN,
  clientId: process.env.AUTH0_CLIENT_ID,
  clientSecret: process.env.AUTH0_CLIENT_SECRET,
  audience: process.env.AUTH0_AUDIENCE,
  scope: 'openid profile email',
};
```

### User Flow
1. User clicks "Login" button
2. Redirect to Auth0 Universal Login
3. User authenticates (email/password or social)
4. Auth0 returns JWT token
5. Application validates token and creates session
6. User redirected to dashboard

### Token Management
- **Access Token**: 1-hour expiration
- **Refresh Token**: 7-day expiration, stored in HTTP-only cookie
- **ID Token**: Contains user profile information

### Role-Based Access Control (RBAC)
- Define roles in Auth0 dashboard: `admin`, `user`, `viewer`
- Attach permissions to roles
- Enforce authorization in API routes

## RTL Support for Hebrew

### Critical Requirement
The application **must** fully support Right-to-Left (RTL) layout for Hebrew-speaking users. This is a non-negotiable requirement for market entry.

### Technical Implementation

#### CSS Strategy
Use logical properties for directional independence:
```css
/* Instead of margin-left */
margin-inline-start: 1rem;

/* Instead of padding-right */
padding-inline-end: 0.5rem;

/* Instead of text-align: left */
text-align: start;
```

#### Tailwind RTL Plugin
```javascript
// tailwind.config.js
module.exports = {
  plugins: [
    require('tailwindcss-rtl'),
  ],
};
```

#### React Context for Direction
```typescript
// contexts/DirectionContext.tsx
export const DirectionContext = createContext<'ltr' | 'rtl'>('ltr');

export const DirectionProvider = ({ children }) => {
  const [direction, setDirection] = useState<'ltr' | 'rtl'>('rtl');
  
  useEffect(() => {
    document.documentElement.dir = direction;
  }, [direction]);
  
  return (
    <DirectionContext.Provider value={direction}>
      {children}
    </DirectionContext.Provider>
  );
};
```

#### Internationalization (i18n)
- **Library**: `next-intl` for Next.js
- **Languages**: Hebrew (he), English (en)
- **Fallback**: English as default

```typescript
// i18n configuration
export const locales = ['en', 'he'];
export const defaultLocale = 'en';

export const messages = {
  en: () => import('./locales/en.json'),
  he: () => import('./locales/he.json'),
};
```

#### Component Adaptation
All UI components must:
- Support bidirectional text
- Mirror layout in RTL mode (navigation, icons, arrows)
- Handle mixed LTR/RTL content (numbers, English words in Hebrew text)

#### Testing Requirements
- Test all pages in both LTR and RTL modes
- Verify form validation messages in Hebrew
- Check date/time formatting for Hebrew locale
- Validate MongoDB storage of Hebrew characters (UTF-8)
- Test search functionality with Hebrew queries

### Browser Support
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Action Items

### Backend Team
- [ ] Set up MongoDB Atlas cluster (M30 tier) - **Due: Jan 22**
- [ ] Configure Auth0 tenant and applications - **Due: Jan 23**
- [ ] Implement JWT validation middleware - **Due: Jan 25**
- [ ] Create database indexes and schemas - **Due: Jan 26**

### Frontend Team
- [ ] Implement RTL context and provider - **Due: Jan 24**
- [ ] Configure next-intl with Hebrew translations - **Due: Jan 26**
- [ ] Update all components for RTL support - **Due: Jan 30**
- [ ] Integrate Auth0 SDK - **Due: Jan 27**

### DevOps Team
- [ ] Set up MongoDB backups and monitoring - **Due: Jan 23**
- [ ] Configure Auth0 environment variables - **Due: Jan 22**
- [ ] Set up staging environment - **Due: Jan 25**

### QA Team
- [ ] Create test cases for RTL functionality - **Due: Jan 26**
- [ ] Test Auth0 integration flows - **Due: Jan 28**
- [ ] Validate Hebrew input/output - **Due: Jan 29**

## Next Meeting
**Date**: February 1, 2024  
**Agenda**: Review implementation progress and address blockers
