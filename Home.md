# CPT Group - Class Action Lawsuit Member Management Wiki

Welcome to the CPT Group Member Management System wiki! This comprehensive guide will help you understand, set up, and maintain the application.

## 📚 Table of Contents

1. [Getting Started](#getting-started)
   - [Prerequisites](#prerequisites)
   - [Installation](#installation)
   - [Quick Start](#quick-start)

2. [Architecture](#architecture)
   - [Tech Stack Overview](#tech-stack-overview)
   - [Project Structure](./Project-Structure)
   - [Design Patterns](./Design-Patterns)

3. [Frontend Development](./Frontend-Development)
   - [Component Organization](./Component-Organization)
   - [State Management](./State-Management)
   - [Form Handling](./Form-Handling)
   - [Theming System](./Theming-System)

4. [Backend Development](./Backend-Development)
   - [API Routes](./API-Routes)
   - [Database Schema](./Database-Schema)
   - [Data Validation](./Data-Validation)
   - [Error Handling](./Error-Handling)

5. [Features](./Features)
   - [Member Management](./Member-Management)
   - [Search Functionality](./Search-Functionality)
   - [Data Import/Export](./Data-Import-Export)
   - [Easter Eggs](./Easter-Eggs)

6. [Deployment](./Deployment)
   - [Environment Setup](./Environment-Setup)
   - [Build Process](./Build-Process)
   - [Monitoring](./Monitoring)

7. [Contributing](./Contributing)
   - [Development Guidelines](./Development-Guidelines)
   - [Code Style](./Code-Style)
   - [Testing](./Testing)

8. [Troubleshooting](./Troubleshooting)
   - [Common Issues](./Common-Issues)
   - [FAQ](./FAQ)

## Getting Started

### Prerequisites
- Node.js >= 18.0.0
- npm >= 9.0.0
- PostgreSQL >= 14.0.0
- Git

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/XYIAN/cpt-example.git
   cd cpt-example
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up environment variables:
   ```env
   DATABASE_URL="postgresql://user:password@localhost:5432/cpt_db"
   ```

4. Initialize the database:
   ```bash
   npx prisma generate
   npx prisma db push
   ```

### Quick Start
1. Start the development server:
   ```bash
   npm run dev
   ```

2. Import sample data (optional):
   ```bash
   npm run import-csv
   ```

3. Visit `http://localhost:3000` to see the application.

## Architecture

### Tech Stack Overview

#### Frontend
- **Framework**: Next.js 14 with App Router
- **UI Library**: PrimeReact
- **Styling**: TailwindCSS
- **State Management**: React Context
- **Form Handling**: React Hook Form

#### Backend
- **API**: Next.js API Routes
- **Database**: PostgreSQL
- **ORM**: Prisma
- **Validation**: Zod

#### Development Tools
- **Language**: TypeScript
- **Linting**: ESLint
- **Formatting**: Prettier
- **Version Control**: Git

## Quick Links
- [Project Structure](./Project-Structure) - Detailed folder organization
- [Component Organization](./Component-Organization) - Frontend component architecture
- [Database Schema](./Database-Schema) - Database design and relationships
- [API Documentation](./API-Documentation) - API endpoints and usage
- [Theming Guide](./Theming-Guide) - Customizing application appearance
- [Contributing Guide](./Contributing) - How to contribute to the project

## Support
If you encounter any issues or need help, please:
1. Check the [Troubleshooting](./Troubleshooting) guide
2. Search existing [Issues](https://github.com/XYIAN/cpt-example/issues)
3. Create a new issue if needed

## License
This project is licensed under the MIT License - see the [LICENSE](./LICENSE) file for details.