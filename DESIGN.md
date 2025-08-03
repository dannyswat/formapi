# FormAPI - Design Specification

## Project Overview

FormAPI is a comprehensive form management system that provides a complete solution for receiving, validating, storing, and managing form submissions from websites. It combines both frontend and backend functionality in a single technology stack to handle form data processing, admin management, and automated email notifications.

## Core Requirements

### 1. Form Submission Processing
- **API Endpoint**: Accept POST requests from external websites
- **Data Validation**: Validate submissions against configurable schemas
- **Data Storage**: Store validated submissions in SQLite database
- **Email Notifications**: Send submission details via Gmail API to designated recipients

### 2. Administrative Interface
- **Form Setup**: GUI for creating and configuring forms
- **Schema Management**: Define validation rules and field types
- **Submission Viewing**: Browse and search through submissions
- **Data Export**: Export submissions in various formats (CSV, JSON, Excel)
- **Email Configuration**: Setup Gmail API credentials and recipient lists

### 3. Security & Anti-Abuse
- **Rate Limiting**: Prevent API abuse through request throttling
- **Authentication**: Secure admin access
- **Input Sanitization**: Protect against injection attacks
- **CORS Configuration**: Control cross-origin requests

## Technical Architecture

### Technology Stack: **Next.js (Full-Stack)**

**Rationale for Next.js:**
- Single technology for both frontend and backend (API routes)
- Built-in TypeScript support for type safety
- Server-side rendering capabilities
- Excellent ecosystem and community support
- Easy deployment options (Vercel, self-hosted)
- Built-in API routing eliminates need for separate backend

### Core Technologies
- **Framework**: Next.js 14+ with App Router
- **Language**: TypeScript for type safety
- **Database**: SQLite with Prisma ORM
- **Styling**: Tailwind CSS for responsive UI
- **Email**: Gmail API for notifications
- **Authentication**: NextAuth.js for admin access
- **Validation**: Zod for runtime type checking
- **Rate Limiting**: Built-in middleware

## Database Schema

### Tables

#### 1. Forms
```sql
CREATE TABLE forms (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  name VARCHAR(255) NOT NULL,
  slug VARCHAR(255) UNIQUE NOT NULL,
  description TEXT,
  schema JSON NOT NULL,
  settings JSON, -- email recipients, notifications, etc.
  is_active BOOLEAN DEFAULT true,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

#### 2. Submissions
```sql
CREATE TABLE submissions (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  form_id INTEGER NOT NULL,
  data JSON NOT NULL,
  ip_address VARCHAR(45),
  user_agent TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (form_id) REFERENCES forms(id)
);
```

#### 3. Rate_Limits
```sql
CREATE TABLE rate_limits (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  identifier VARCHAR(255) NOT NULL, -- IP or API key
  form_id INTEGER,
  request_count INTEGER DEFAULT 1,
  window_start DATETIME DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_identifier_form (identifier, form_id),
  FOREIGN KEY (form_id) REFERENCES forms(id)
);
```

## API Specifications

### 1. Form Submission Endpoint
```
POST /api/forms/{slug}/submit
```

**Request Body:**
```json
{
  "data": {
    "field1": "value1",
    "field2": "value2"
  }
}
```

**Response:**
```json
{
  "success": true,
  "message": "Submission received successfully",
  "submissionId": "12345"
}
```

### 2. Admin API Endpoints

#### Forms Management
- `GET /api/admin/forms` - List all forms
- `POST /api/admin/forms` - Create new form
- `PUT /api/admin/forms/{id}` - Update form
- `DELETE /api/admin/forms/{id}` - Delete form

#### Submissions Management
- `GET /api/admin/submissions` - List submissions with pagination
- `GET /api/admin/submissions/{id}` - Get specific submission
- `GET /api/admin/submissions/export` - Export submissions

## Schema Definition System

### Field Types
1. **Text** - Single line text input
2. **Textarea** - Multi-line text input
3. **Email** - Email validation
4. **Number** - Numeric input with min/max
5. **Date** - Date picker
6. **Select** - Dropdown with options
7. **Checkbox** - Boolean input
8. **File** - File upload (with size/type restrictions)

### Validation Rules
- **Required**: Field must be present
- **Min/Max Length**: For text fields
- **Pattern**: Regex validation
- **Custom**: JavaScript validation functions

### Example Schema
```json
{
  "fields": [
    {
      "name": "email",
      "type": "email",
      "label": "Email Address",
      "required": true,
      "validation": {
        "pattern": "^[^@]+@[^@]+\\.[^@]+$"
      }
    },
    {
      "name": "message",
      "type": "textarea",
      "label": "Message",
      "required": true,
      "validation": {
        "minLength": 10,
        "maxLength": 1000
      }
    }
  ]
}
```

## Security Measures

### 1. Rate Limiting
```typescript
// Sliding window rate limiting
const rateLimits = {
  default: { requests: 10, window: '1m' },
  authenticated: { requests: 100, window: '1m' }
};
```

### 2. Input Validation & Sanitization
- **Schema Validation**: All inputs validated against form schema
- **SQL Injection Prevention**: Parameterized queries via Prisma
- **XSS Prevention**: Input sanitization and CSP headers
- **File Upload Security**: Type validation, size limits, virus scanning

### 3. Authentication & Authorization
- **Admin Authentication**: NextAuth.js with secure sessions
- **API Key Support**: Optional API keys for trusted sources
- **RBAC**: Role-based access control for different admin levels

### 4. Infrastructure Security
- **HTTPS Only**: Force SSL in production
- **CORS Configuration**: Whitelist allowed origins
- **Security Headers**: CSP, HSTS, X-Frame-Options
- **Environment Variables**: Secure credential storage

### 5. Anti-Abuse Mechanisms
```typescript
// IP-based rate limiting
const ipRateLimit = {
  windowMs: 60 * 1000, // 1 minute
  max: 10, // 10 requests per minute per IP
  skipSuccessfulRequests: false
};

// Honeypot fields for bot detection
const honeypotValidation = {
  hiddenField: '', // Should remain empty
  timeThreshold: 2000 // Minimum time to fill form
};
```

## User Interface Design

### 1. Admin Dashboard
- **Overview**: Submission statistics, recent activity
- **Forms Manager**: Create/edit/delete forms
- **Schema Builder**: Drag-and-drop form builder
- **Submissions**: Searchable, filterable submission list
- **Settings**: Gmail configuration, user management

### 2. Form Builder Features
- **Visual Editor**: Drag-and-drop field placement
- **Field Configuration**: Properties panel for each field
- **Preview Mode**: Real-time form preview
- **Schema Export**: JSON schema download
- **Template Library**: Pre-built form templates

### 3. Submission Management
- **Data Grid**: Sortable, filterable submission table
- **Detail View**: Full submission data with metadata
- **Export Options**: CSV, Excel, JSON formats
- **Search**: Full-text search across submissions
- **Bulk Actions**: Delete, export multiple submissions

## Email Integration

### Gmail API Configuration
```typescript
const gmailConfig = {
  clientId: process.env.GMAIL_CLIENT_ID,
  clientSecret: process.env.GMAIL_CLIENT_SECRET,
  refreshToken: process.env.GMAIL_REFRESH_TOKEN,
  redirectUri: process.env.GMAIL_REDIRECT_URI
};
```

### Email Templates
- **HTML Templates**: Customizable email layouts
- **Variable Substitution**: Dynamic content insertion
- **Attachment Support**: Include submission data as attachments
- **Multiple Recipients**: Send to multiple email addresses

## Deployment Architecture

### Environment Configuration
```env
# Database
DATABASE_URL="file:./formapi.db"

# Gmail API
GMAIL_CLIENT_ID="your-client-id"
GMAIL_CLIENT_SECRET="your-client-secret"
GMAIL_REFRESH_TOKEN="your-refresh-token"

# Authentication
NEXTAUTH_SECRET="your-secret-key"
NEXTAUTH_URL="https://your-domain.com"

# Security
RATE_LIMIT_REDIS_URL="redis://localhost:6379"
ALLOWED_ORIGINS="https://yourdomain.com,https://anotherdomain.com"
```

### Production Considerations
- **Database Backups**: Regular SQLite backups
- **Log Management**: Structured logging with rotation
- **Monitoring**: Health checks and error tracking
- **Scaling**: Horizontal scaling with shared database
- **CDN**: Static asset delivery optimization

## Development Phases

### Phase 1: Core API (Week 1-2)
- [ ] Project setup with Next.js + TypeScript
- [ ] Database schema with Prisma
- [ ] Basic form submission endpoint
- [ ] Schema validation system
- [ ] SQLite storage implementation

### Phase 2: Admin Interface (Week 3-4)
- [ ] Authentication system
- [ ] Form management UI
- [ ] Schema builder interface
- [ ] Submission viewing dashboard
- [ ] Basic export functionality

### Phase 3: Email Integration (Week 5)
- [ ] Gmail API integration
- [ ] Email template system
- [ ] Notification configuration
- [ ] Testing and validation

### Phase 4: Security & Polish (Week 6-7)
- [ ] Rate limiting implementation
- [ ] Security headers and validation
- [ ] Comprehensive testing
- [ ] Documentation and deployment guides
- [ ] Performance optimization

### Phase 5: Advanced Features (Week 8+)
- [ ] File upload support
- [ ] Advanced analytics
- [ ] Webhook integrations
- [ ] Multi-language support
- [ ] White-label customization

## File Structure
```
formapi/
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   ├── forms/
│   │   │   └── admin/
│   │   ├── admin/
│   │   └── layout.tsx
│   ├── components/
│   │   ├── forms/
│   │   ├── admin/
│   │   └── ui/
│   ├── lib/
│   │   ├── db.ts
│   │   ├── gmail.ts
│   │   ├── validation.ts
│   │   └── rate-limit.ts
│   └── types/
├── public/
├── tests/
├── docs/
├── package.json
├── tailwind.config.js
├── next.config.js
└── README.md
```

## Success Metrics

### Technical Metrics
- API response time < 200ms for form submissions
- 99.9% uptime
- Zero SQL injection vulnerabilities
- < 1% false positive rate limiting

### Business Metrics
- Successful form submission rate > 95%
- Admin user satisfaction score > 4.5/5
- Email delivery rate > 99%
- Form setup time < 10 minutes for simple forms

This design provides a comprehensive foundation for building a secure, scalable, and user-friendly form management system that meets all specified requirements while maintaining security best practices.
