# Development Setup & Guidelines

## Project Setup

### Prerequisites
| Requirement | Version |
|------------|---------|
| Node.js    | >= 18.0.0 |
| npm        | >= 9.0.0  |
| PostgreSQL | >= 14.0.0 |

### Installation Steps
1. **Clone the repository**
   ```bash
   git clone https://github.com/XYIAN/cpt-example.git
   cd cpt-example
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment**
   Create a `.env` file with:
   ```env
   DATABASE_URL="your-postgresql-url"
   ```

4. **Initialize database**
   ```bash
   npx prisma generate
   npx prisma migrate dev
   ```

5. **Start development server**
   ```bash
   npm run dev
   ```

## Available Scripts
```json
{
  "scripts": {
    "dev": "next dev --turbopack",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "postinstall": "prisma generate"
  }
}
```


## Development Guidelines

### 1. TypeScript Usage
- Strict type checking enabled
- Type definitions in `src/types/`
- ESLint rules for TypeScript:
  ```json
  {
    "@typescript-eslint/no-unused-vars": "error",
    "@typescript-eslint/no-explicit-any": "warn",
    "@typescript-eslint/no-unused-expressions": "error",
    "@typescript-eslint/no-this-alias": "error",
    "@typescript-eslint/no-require-imports": "error"
  }
  ```

### 2. Component Development
- Client components marked with 'use client'
- Components organized by feature
- Shared components in appropriate directories
- PrimeReact components for UI consistency

### 3. State Management
- React Context for global state
- Local state for component-specific data
- Form state using React Hook Form
- Toast notifications for user feedback

### 4. Styling
- TailwindCSS for utility classes
- PrimeReact components styling
- Custom CSS in `globals.css`
- Responsive design patterns

### 6. Form Handling

```markdown
# Form Handling

## Overview
The application uses React Hook Form with PrimeReact components for form management. Forms are built using a base component pattern for consistency.

## Form Components

### MemberFormBase
```typescript
interface MemberFormBaseProps {
  initialData?: Partial<MemberFormData>;
  onSubmit: (data: MemberFormData) => void;
  isSubmitting: boolean;
  children?: React.ReactNode;
  formId?: string;
}
```

### Form Implementation
```typescript
const { control, handleSubmit } = useForm<MemberFormData>({
  defaultValues: {
    firstName: '',
    lastName: '',
    email: null,
    // ... other fields
  }
});
```

## Field Types

### 1. Text Fields
```typescript
<Controller
  name="firstName"
  control={control}
  rules={{ required: true }}
  render={({ field, fieldState }) => (
    <InputText
      {...field}
      className={`w-full ${fieldState.error ? 'p-invalid' : ''}`}
    />
  )}
/>
```

### 2. Numeric Fields
```typescript
<InputNumber
  id="paidAmount"
  value={value}
  onValueChange={(e) => onChange(e.value)}
  mode="decimal"
  minFractionDigits={2}
  maxFractionDigits={2}
/>
```

### 3. Date Fields
```typescript
<Calendar
  id="datePurchased"
  value={value}
  onChange={(e) => onChange(e.value)}
  dateFormat="yy-mm-dd"
/>
```

## Validation

### Schema Validation
```typescript
const MemberInput = z.object({
  firstName: z.string(),
  lastName: z.string().optional().nullable(),
  email: z.string().optional().nullable(),
  // ... other fields
});
```

### Field Validation
- Required fields
- Format validation
- Custom validation rules
- Error messaging

## Form Features

### 1. Loading States
```typescript
<Button 
  label="Save" 
  icon="pi pi-check" 
  loading={isSubmitting} 
/>
```

### 2. Error Handling
```typescript
{fieldState.error?.message && (
  <small className="p-error">
    {fieldState.error.message}
  </small>
)}
```

### 3. Form Layout
```typescript
<form id={formId} onSubmit={handleSubmit(onSubmit)}>
  <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
    {/* Form fields */}
  </div>
</form>
```

### 7. API Integration

```markdown
# API Integration

## Overview
The application uses Next.js API routes for server-side functionality, integrated with Prisma for database operations.

## API Routes

### 1. Get All Members
```typescript
// GET /api/members
export async function GET() {
  try {
    const members = await prisma.member.findMany({
      orderBy: { lastName: 'asc' }
    });
    return NextResponse.json(members);
  } catch (error) {
    return NextResponse.json(
      { error: 'Failed to fetch members' },
      { status: 500 }
    );
  }
}
```

### 2. Search Members
```typescript
// GET /api/members/search
export async function GET(request: Request) {
  const { searchParams } = new URL(request.url);
  // Search implementation with multiple criteria
}
```

### 3. Update Member
```typescript
// PUT /api/members/[id]
export async function PUT(request: Request) {
  try {
    const id = parseInt(request.url.split('/').pop() || '');
    const body = await request.json();
    // Update implementation with optimistic locking
  } catch (error) {
    // Error handling
  }
}
```

## Error Handling

### API Response Format
```typescript
// Success response
return NextResponse.json(data);

// Error response
return NextResponse.json(
  { error: 'Error message' },
  { status: statusCode }
);
```

### Error Types
- 404: Not Found
- 409: Conflict (Version/Lock)
- 500: Server Error

## Data Validation

### Request Validation
```typescript
const MemberInput = z.object({
  firstName: z.string(),
  lastName: z.string().optional(),
  // ... other fields
});

const validatedData = MemberInput.parse(body);
```

### Response Handling
```typescript
try {
  const response = await fetch('/api/members');
  if (!response.ok) {
    const errorData = await response.json();
    throw new Error(errorData.error);
  }
  const data = await response.json();
} catch (error) {
  // Error handling
}
```

