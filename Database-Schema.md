# Database Schema

## Overview
The application uses PostgreSQL with Prisma ORM for data management. The schema is designed to efficiently store and manage class action lawsuit member information.

## Member Model
The primary data model is the `Member` entity, which includes comprehensive information about each lawsuit member.

### Schema Definition
```prisma
model Member {
  // Primary Key
  id            Int      @id @default(autoincrement())

  // Basic Information
  firstName     String
  lastName      String?  // Optional
  email         String?
  
  // Contact Information
  homePhone     String?
  mobilePhone   String?
  
  // Address Details
  address1      String?
  address2      String?
  city          String?
  state         String?
  zip           String?
  zip4          String?
  
  // Case-Specific Information
  productName   String?  // Product involved in lawsuit
  datePurchased DateTime? // Purchase date
  paidAmount    Float?    // Amount paid
  coveredWeeks  Float?    // Coverage period
  lastStateWorked String? // Employment information
  
  // Metadata & System Fields
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt
  version       Int      @default(1)  // For optimistic locking
  lastModifiedBy String? // Audit trail
  isLocked      Boolean @default(false) // Concurrency control

  // Indexes for Performance
  @@index([lastName])
  @@index([email])
  @@index([mobilePhone])
}
```

### Field Descriptions

#### Required Fields
- `id`: Unique identifier (auto-incrementing)
- `firstName`: Member's first name
- `createdAt`: Record creation timestamp
- `updatedAt`: Last modification timestamp
- `version`: Record version for optimistic locking

#### Optional Fields
- Contact Information
  - `lastName`: Member's last name
  - `email`: Email address
  - `homePhone`: Home telephone number
  - `mobilePhone`: Mobile phone number

- Address Information
  - `address1`: Primary address line
  - `address2`: Secondary address line
  - `city`: City name
  - `state`: State/province
  - `zip`: ZIP/Postal code
  - `zip4`: Extended ZIP code (US-specific)

- Case Details
  - `productName`: Name of product involved
  - `datePurchased`: Product purchase date
  - `paidAmount`: Amount paid for product
  - `coveredWeeks`: Period of coverage
  - `lastStateWorked`: Last employment state

- System Fields
  - `lastModifiedBy`: Username of last modifier
  - `isLocked`: Record locking status

### Indexes
The schema includes strategic indexes for optimizing common queries:
- `lastName`: Facilitates name-based searches
- `email`: Optimizes email lookups
- `mobilePhone`: Improves phone number searches

### Data Integrity
- Optimistic locking via `version` field
- Record locking with `isLocked` field
- Audit trail through `lastModifiedBy`
- Automatic timestamps for `createdAt` and `updatedAt`

### Database Configuration
```prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
  binaryTargets = ["native", "rhel-openssl-1.0.x"]
  previewFeatures = ["driverAdapters"]
}
```

### 2. API Documentation

```markdown
# API Documentation

## Overview
The application provides a RESTful API for managing class action lawsuit members. All endpoints are prefixed with `/api/members`.

## Endpoints

### 1. Get All Members
```typescript
GET /api/members
```
- **Description**: Retrieves all members
- **Response**: Array of Member objects
- **Error Handling**: 
  - 500: Server error with error message

### 2. Search Members
```typescript
GET /api/members/search
```
- **Description**: Search members with various criteria
- **Query Parameters**:
  - Basic Search:
    - `lastName`: Partial/full last name
    - `email`: Email address
    - `mobilePhone`: Mobile phone number
  - Advanced Search:
    - `firstName`: First name
    - `homePhone`: Home phone
    - `address`: Address search
    - `city`: City name
    - `state`: State code
    - `zip`: ZIP code
    - `productName`: Product name
    - `datePurchased`: Purchase date
    - `paidAmountMin`: Minimum paid amount
    - `paidAmountMax`: Maximum paid amount
    - `hasCoveredWeeks`: Boolean for coverage
- **Response**: Array of matching Member objects
- **Error Handling**:
  - 500: Search failure with error message

### 3. Get Single Member
```typescript
GET /api/members/{id}
```
- **Description**: Retrieve a specific member
- **Parameters**: 
  - `id`: Member ID (number)
- **Response**: Single Member object
- **Error Handling**:
  - 404: Member not found
  - 500: Server error

### 4. Create Member
```typescript
POST /api/members
```
- **Description**: Create a new member
- **Request Body**: Member data (without id)
- **Validation**: 
  - Required: firstName
  - Optional: all other fields
- **Response**: Created Member object
- **Error Handling**:
  - 400: Invalid data
  - 500: Creation failure

### 5. Update Member
```typescript
PUT /api/members/{id}
```
- **Description**: Update existing member
- **Parameters**: 
  - `id`: Member ID
- **Request Body**: Updated member data
- **Concurrency Control**:
  - Version checking
  - Lock status verification
- **Response**: Updated Member object
- **Error Handling**:
  - 404: Member not found
  - 409: Version conflict or locked record
  - 500: Update failure

### 6. Delete Member
```typescript
DELETE /api/members/{id}
```
- **Description**: Delete a member
- **Parameters**: 
  - `id`: Member ID
- **Response**: Success message
- **Error Handling**:
  - 404: Member not found
  - 409: Locked record
  - 500: Deletion failure

## Data Validation
All endpoints use Zod schema validation:
```typescript
const MemberInput = z.object({
  firstName: z.string(),
  lastName: z.string().optional().nullable(),
  email: z.string().optional().nullable(),
  homePhone: z.string().optional().nullable(),
  mobilePhone: z.string().optional().nullable(),
  // ... other fields
});
```

## Error Responses
Standard error response format:
```typescript
{
  error: string,
  details?: any
}
```

### 3. Component Organization

```markdown
# Component Organization

## Directory Structure
```
src/
├── components/
│   ├── forms/
│   │   ├── AddMemberForm.tsx
│   │   ├── EditMemberForm.tsx
│   │   ├── MemberFormBase.tsx
│   │   └── SearchForm.tsx
│   ├── layout/
│   │   ├── Footer.tsx
│   │   └── Header.tsx
│   └── members/
│       └── MemberTable.tsx
```

## Component Categories

### Form Components
Located in `src/components/forms/`

#### 1. MemberFormBase
- **Purpose**: Base component for member forms
- **Features**:
  - Common form field definitions
  - Shared validation logic
  - Reusable input handling
- **Usage**: Extended by Add and Edit forms

#### 2. AddMemberForm
- **Purpose**: New member creation
- **Key Features**:
  - Form validation
  - Field state management
  - Submit handling
  - Cancel functionality

#### 3. EditMemberForm
- **Purpose**: Member data modification
- **Features**:
  - Pre-populated fields
  - Version control
  - Optimistic locking
  - Concurrent access handling

#### 4. SearchForm
- **Purpose**: Member search interface
- **Features**:
  - Basic/advanced search toggle
  - Multiple search criteria
  - Easter egg functionality
  - Clear form capability

### Layout Components
Located in `src/components/layout/`

#### 1. Header
- **Purpose**: Application header
- **Features**:
  - Logo display
  - Navigation
  - Theme integration
  - Responsive design

#### 2. Footer
- **Purpose**: Application footer
- **Features**:
  - Copyright information
  - Additional links
  - Responsive layout

### Member Components
Located in `src/components/members/`

#### 1. MemberTable
- **Purpose**: Member data display
- **Features**:
  - Sortable columns
  - Pagination
  - Action buttons
  - Loading states
  - Delete confirmation

## Component Integration

### PrimeReact Integration
- Consistent use of PrimeReact components
- Custom styling with Tailwind CSS
- Theme-aware components
- Responsive design patterns

### State Management Integration
- Context consumption
- Props drilling minimization
- Event handling patterns
- Data flow management

### 4. State Management

```markdown
# State Management

## Overview
The application uses React Context API for global state management, complemented by local component state for UI-specific data.

## Context Providers

### 1. ThemeContext
Located in `src/contexts/ThemeContext.tsx`
- **Purpose**: Manages application theming
- **Features**:
  - Dark/light mode toggle
  - Theme persistence
  - Dynamic styling
- **Usage**:
  ```typescript
  const { currentTheme } = useTheme();
  ```

### 2. ToastContext
Located in `src/contexts/ToastContext.tsx`
- **Purpose**: Global notification system
- **Features**:
  - Success messages
  - Error notifications
  - Info alerts
  - Warning displays
- **Usage**:
  ```typescript
  const toast = useToast();
  toast.showSuccess('Operation completed');
  ```

### 3. EasterEggContext
Located in `src/contexts/EasterEggContext.tsx`
- **Purpose**: Special feature management
- **Features**:
  - Party mode trigger
  - Animation states
  - Special effects
- **Usage**:
  ```typescript
  const { triggerPartyMode } = useEasterEgg();
  ```

## Local State Management

### 1. Form State
- **AddMemberForm**:
  - Form data
  - Validation state
  - Submission status

- **EditMemberForm**:
  - Current member data
  - Modified fields
  - Version control
  - Lock status

- **SearchForm**:
  - Search criteria
  - Advanced search toggle
  - Loading state

### 2. Table State
- **MemberTable**:
  - Sorting
  - Pagination
  - Selection
  - Loading states
  - Delete confirmation

## State Flow Patterns

### 1. Data Flow
```
API Calls → Context Updates → Component Re-renders
