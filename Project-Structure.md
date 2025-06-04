# Project Structure

## Directory Overview

```bash
cpt-example/
├── src/
│   ├── app/                 # Next.js App Router
│   ├── components/          # React Components
│   ├── contexts/           # React Contexts
│   ├── lib/                # Utilities & Config
│   ├── types/              # TypeScript Types
│   └── styles/             # Global Styles
├── prisma/                 # Database Schema
├── public/                 # Static Assets
└── scripts/               # Utility Scripts
```

## Detailed Structure

### `src/app/`
The core of the Next.js application using the App Router pattern.

```bash
app/
├── api/                    # API Routes
│   └── members/           # Member-related Endpoints
│       ├── route.ts       # GET/POST handlers
│       ├── [id]/         # Dynamic Routes
│       └── search/       # Search Endpoint
├── layout.tsx             # Root Layout
└── page.tsx              # Main Page
```

#### Key Files:
- `layout.tsx`: Global layout with providers and configuration
- `page.tsx`: Main application page with member management
- `api/`: Server-side API endpoints

### `src/components/`
Reusable React components organized by feature.

```bash
components/
├── forms/                 # Form Components
│   ├── AddMemberForm.tsx
│   ├── EditMemberForm.tsx
│   ├── MemberFormBase.tsx
│   └── SearchForm.tsx
├── layout/               # Layout Components
│   ├── Footer.tsx
│   └── Header.tsx
└── members/             # Member Components
    └── MemberTable.tsx
```

#### Component Categories:
- **Forms**: User input and data submission
- **Layout**: Page structure and navigation
- **Members**: Member-specific functionality

### `src/contexts/`
React Context providers for global state management.

```bash
contexts/
├── ThemeContext.tsx      # Theme Management
├── ToastContext.tsx      # Notifications
└── EasterEggContext.tsx  # Easter Egg Features
```

### `src/lib/`
Utility functions and shared configurations.

```bash
lib/
├── prisma.ts            # Prisma Client Instance
└── utils/              # Utility Functions
    ├── validation.ts
    └── formatting.ts
```

### `src/types/`
TypeScript type definitions.

```bash
types/
├── member.ts           # Member-related Types
└── api.ts             # API-related Types
```

### `prisma/`
Database schema and migrations.

```bash
prisma/
├── schema.prisma      # Database Schema
└── migrations/       # Database Migrations
```

### `scripts/`
Utility scripts for data management.

```bash
scripts/
└── import-csv.ts     # CSV Import Script
```

## File Naming Conventions

1. **Components**
   - PascalCase for component files
   - `.tsx` extension for React components
   - Example: `MemberTable.tsx`

2. **Utilities**
   - camelCase for utility files
   - `.ts` extension for TypeScript files
   - Example: `validation.ts`

3. **API Routes**
   - `route.ts` for API handlers
   - Folder names for path segments
   - Example: `api/members/route.ts`

## Import Organization

```typescript
// 1. External imports
import { useState } from 'react';
import { Button } from 'primereact/button';

// 2. Internal imports (absolute paths)
import { useTheme } from '@/contexts/ThemeContext';
import type { Member } from '@/types/member';

// 3. Internal imports (relative paths)
import { MemberForm } from './MemberForm';
```

## Best Practices

1. **Component Organization**
   - One component per file
   - Co-locate related components
   - Keep components focused and single-responsibility

2. **File Location**
   - Place files close to where they're used
   - Group related functionality together
   - Use index files for cleaner imports

3. **Type Organization**
   - Keep types close to their usage
   - Share common types in `types/` directory
   - Use explicit type exports

4. **Context Organization**
   - One context per file
   - Include provider and hook in same file
   - Export both provider and hook

## Module Boundaries

The project maintains clear module boundaries:

1. **API Layer**
   - Located in `app/api`
   - Handles data validation
   - Manages database operations

2. **UI Layer**
   - Located in `components`
   - Handles user interaction
   - Manages local state

3. **Data Layer**
   - Located in `lib` and `prisma`
   - Handles data access
   - Manages database schema

## Configuration Files

```bash
root/
├── .env                 # Environment Variables
├── .eslintrc.js        # ESLint Configuration
├── tailwind.config.js  # Tailwind CSS Configuration
├── tsconfig.json       # TypeScript Configuration
└── package.json        # Project Dependencies
```

## Version Control

```bash
root/
├── .gitignore         # Git Ignore Rules
└── .github/          # GitHub Configuration
    └── workflows/    # GitHub Actions
```

## Additional Resources

- [Component Organization](./Component-Organization)
- [API Structure](./API-Structure)
- [Database Schema](./Database-Schema)
- [Development Guidelines](./Development-Guidelines)