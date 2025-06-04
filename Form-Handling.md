# Form Handling

## Overview
The application implements a robust form handling system using React Hook Form, PrimeReact components, and Zod validation. This system ensures data consistency, validation, and optimal user experience.

## Form Components

### Base Form Structure
The application uses a `MemberFormBase` component that provides common functionality:

```typescript
interface MemberFormBaseProps {
  initialData?: Partial<MemberFormData>;
  onSubmit: (data: MemberFormData) => void;
  isSubmitting: boolean;
  children?: React.ReactNode;
  formId?: string;
}
```

### Form Types

#### 1. Add Member Form
- Purpose: Create new member records
- Components:
  - Input fields for all member properties
  - Submit/Cancel buttons
  - Validation feedback
- State Management:
  - Local form state
  - Submission status
  - Field validation

#### 2. Edit Member Form
- Purpose: Modify existing member records
- Features:
  - Pre-populated fields
  - Version control
  - Optimistic locking
  - Concurrent access handling

#### 3. Search Form
- Purpose: Member search functionality
- Features:
  - Basic/Advanced search modes
  - Multiple search criteria
  - Dynamic query building
  - Easter egg integration

## Form Fields

### Common Field Structure
```typescript
const formFields = [
  { name: 'firstName', label: 'First Name', required: true },
  { name: 'lastName', label: 'Last Name', required: true },
  { name: 'email', label: 'Email' },
  // ... other fields
];
```

### Field Types
1. **Text Fields**
   - Input validation
   - Optional/Required status
   - Error messaging

2. **Numeric Fields**
   - Currency formatting
   - Range validation
   - Decimal precision

3. **Date Fields**
   - Date picker integration
   - Format validation
   - Range restrictions

4. **Special Fields**
   - Phone numbers
   - ZIP codes
   - Email addresses

## Validation

### Client-Side Validation
```typescript
const MemberInput = z.object({
  firstName: z.string(),
  lastName: z.string().optional().nullable(),
  email: z.string().optional().nullable(),
  // ... other fields
});
```

### Validation Features
- Real-time validation
- Form-level validation
- Field-level validation
- Custom validation rules
- Error messaging
- Submission blocking

## State Management

### Form State
- Field values
- Validation state
- Submission status
- Error states
- Loading states

### Error Handling
- Field-level errors
- Form-level errors
- Server validation errors
- Conflict resolution
- Version conflicts

## UI/UX Considerations

### Loading States
- Form submission indicator
- Field disable during submission
- Progress feedback

### Error Feedback
- Inline validation messages
- Toast notifications
- Error summaries
- Recovery options

### Accessibility
- ARIA labels
- Keyboard navigation
- Focus management
- Screen reader support

## Best Practices

### 1. Form Submission
- Prevent double submission
- Validate before submit
- Handle submission errors
- Provide feedback

### 2. Data Handling
- Clean data before submission
- Format data appropriately
- Handle null/undefined values
- Type checking

### 3. User Experience
- Clear error messages
- Intuitive layout
- Responsive design
- Progressive enhancement

### 6. Development Guidelines

```markdown
# Development Guidelines

## Code Organization

### Directory Structure
```
src/
├── app/              # Next.js app directory
├── components/       # React components
├── contexts/         # React contexts
├── lib/             # Utility functions
├── types/           # TypeScript types
└── styles/          # Global styles