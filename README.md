# Help Desk Ticketing System - React + Vite + TypeScript

## 📋 Deskripsi Project
Aplikasi help desk ticketing system untuk mengelola customer support tickets, built dengan React, Vite, dan TypeScript menggunakan arsitektur feature-based.


## 🏗️ Struktur Project

```
helpdesk-ticketing/
├── public/
│   └── assets/
├── src/
│   ├── features/                 # Feature modules (domain-driven)
│   │   ├── auth/
│   │   │   ├── components/
│   │   │   │   ├── LoginForm.tsx
│   │   │   │   ├── RegisterForm.tsx
│   │   │   │   └── ProtectedRoute.tsx
│   │   │   ├── hooks/
│   │   │   │   ├── useAuth.ts
│   │   │   │   └── useRoles.ts
│   │   │   ├── api/
│   │   │   │   └── authApi.ts
│   │   │   ├── types/
│   │   │   │   └── auth.types.ts
│   │   │   ├── utils/
│   │   │   │   └── validation.ts
│   │   │   └── index.ts
│   │   │
│   │   ├── tickets/
│   │   │   ├── components/
│   │   │   │
│   │   │   ├── hooks/
│   │   │   │  
│   │   │   ├── api/
│   │   │   │   └── ticketsApi.ts
│   │   │   ├── types/
│   │   │   │   └── ticket.types.ts
│   │   │   ├── constants/
│   │   │   │  
│   │   │   └── index.ts
│   │   │
│   │   ├── users/
│   │   │   ├── components/
│   │   │   │ 
│   │   │   ├── hooks/
│   │   │   │  
│   │   │   ├── api/
│   │   │   │   └── usersApi.ts
│   │   │   ├── types/
│   │   │   │   └── user.types.ts
│   │   │   └── index.ts
│   │   │
│   │   ├── dashboard/
│   │   │   ├── components/
│   │   │   │   ├── DashboardStats.tsx
│   │   │   │   ├── TicketMetrics.tsx
│   │   │   │   ├── AgentPerformance.tsx
│   │   │   │   ├── RecentTickets.tsx
│   │   │   │   ├── SLAWidget.tsx
│   │   │   │   └── ChartWidgets.tsx
│   │   │   ├── hooks/
│   │   │   │   ├── useDashboardStats.ts
│   │   │   │   └── useMetrics.ts
│   │   │   ├── api/
│   │   │   │   └── dashboardApi.ts
│   │   │   ├── types/
│   │   │   │   └── dashboard.types.ts
│   │   │   └── index.ts
│   │   │
│   │   └── settings/
│   │       ├── components/
│   │       │   ├── GeneralSettings.tsx
│   │       │   ├── EmailTemplates.tsx
│   │       │   ├── SLASettings.tsx
│   │       │   ├── CategorySettings.tsx
│   │       │   └── IntegrationSettings.tsx
│   │       ├── hooks/
│   │       │   └── useSettings.ts
│   │       ├── api/
│   │       │   └── settingsApi.ts
│   │       ├── types/
│   │       │   └── settings.types.ts
│   │       └── index.ts
│   │
│   ├── shared/                   # Shared/reusable code
│   │   ├── components/
│   │   │   ├── ui/
│   │   │   │   ├── Button/
│   │   │   │   │   ├── Button.tsx
│   │   │   │   │   ├── Button.types.ts
│   │   │   │   │   └── index.ts
│   │   │   │   ├── Input/
│   │   │   │   ├── Select/
│   │   │   │   ├── TextArea/
│   │   │   │   ├── Modal/
│   │   │   │   ├── Card/
│   │   │   │   ├── Badge/
│   │   │   │   ├── Dropdown/
│   │   │   │   ├── Table/
│   │   │   │   ├── Tabs/
│   │   │   │   ├── Loading/
│   │   │   │   ├── Spinner/
│   │   │   │   ├── Toast/
│   │   │   │   ├── Alert/
│   │   │   │   ├── Tooltip/
│   │   │   │   └── Avatar/
│   │   │   ├── layout/
│   │   │   │   ├── Header.tsx
│   │   │   │   ├── Sidebar.tsx
│   │   │   │   ├── Footer.tsx
│   │   │   │   └── Breadcrumb.tsx
│   │   │   ├── common/
│   │   │   │   ├── ErrorBoundary.tsx
│   │   │   │   ├── Pagination.tsx
│   │   │   │   ├── SearchBar.tsx
│   │   │   │   ├── EmptyState.tsx
│   │   │   │   └── ConfirmDialog.tsx
│   │   │   └── form/
│   │   │       ├── FormField.tsx
│   │   │       ├── FormError.tsx
│   │   │       └── FormLabel.tsx
│   │   ├── hooks/
│   │   │   ├── useDebounce.ts
│   │   │   ├── useLocalStorage.ts
│   │   │   ├── useMediaQuery.ts
│   │   │   ├── useClickOutside.ts
│   │   │   ├── useAsync.ts
│   │   │   ├── usePagination.ts
│   │   │   └── useWebSocket.ts
│   │   ├── utils/
│   │   │   ├── formatters.ts
│   │   │   ├── validators.ts
│   │   │   ├── dateUtils.ts
│   │   │   ├── stringUtils.ts
│   │   │   ├── fileUtils.ts
│   │   │   └── constants.ts
│   │   ├── types/
│   │   │   ├── common.types.ts
│   │   │   ├── api.types.ts
│   │   │   └── role.types.ts
│   │   └── index.ts
│   │
│   ├── layouts/
│   │   ├── MainLayout.tsx
│   │   ├── AuthLayout.tsx
│   │   ├── SuperAdminLayout.tsx
│   │   ├── AdminLayout.tsx
│   │   ├── AgentLayout.tsx
│   │   ├── UserLayout.tsx
│   │   └── index.ts
│   │
│   ├── pages/                    # Route components
│   │   ├── auth/
│   │   │   ├── LoginPage.tsx
│   │   │   └── RegisterPage.tsx
│   │   ├── dashboard/
│   │   │   ├── AdminDashboard.tsx
│   │   │   ├── AgentDashboard.tsx
│   │   │   └── CustomerDashboard.tsx
│   │   ├── tickets/
│   │   │   ├── TicketsPage.tsx
│   │   │   ├── TicketDetailPage.tsx
│   │   │   ├── CreateTicketPage.tsx
│   │   │   └── MyTicketsPage.tsx
│   │   ├── settings/
│   │   │   └── SettingsPage.tsx
│   │   ├── users/
│   │   │   ├── UsersPage.tsx
│   │   │   └── UserProfilePage.tsx
│   │   └── NotFoundPage.tsx
│   │
│   ├── routes/                   # Routing configuration
│   │   ├── AppRouter.tsx
│   │   ├── routes.config.ts
│   │   ├── PrivateRoute.tsx
│   │   ├── RoleBasedRoute.tsx
│   │   └── index.ts
│   │
│   ├── services/                 # App-wide services
│   │   ├── api/
│   │   │   ├── axios.config.ts   # Axios instance & interceptors
│   │   │   ├── endpoints.ts
│   │   │   └── errorHandler.ts
│   │   ├── storage/
│   │   │   └── localStorage.ts
│   │   ├── websocket/
│   │   │   └── websocket.service.ts
│   │   └── notification/
│   │       └── notification.service.ts
│   │
│   ├── store/                    # State management (Zustand)
│   │   ├── slices/
│   │   │   ├── authSlice.ts
│   │   │   ├── ticketSlice.ts
│   │   ├── store.ts
│   │   └── index.ts
│   │
│   ├── config/                   # App configuration
│   │   ├── env.ts
│   │   └── app.config.ts
│   │
│   ├── styles/                   # Global styles
│   │   ├── globals.css
│   │   ├── variables.css
│   │   └── tailwind.css
│   │
│   ├── assets/                   # Static assets
│   │   ├── images/
│   │   ├── icons/
│   │   └── fonts/
│   │
│   ├── App.tsx
│   ├── main.tsx
│   └── vite-env.d.ts
│
├── .env.example
├── .env.local
├── .gitignore
├── .eslintrc.cjs
├── .prettierrc
├── index.html
├── package.json
├── tsconfig.json
├── tsconfig.node.json
├── vite.config.ts
└── README.md
```

## 📁 Penjelasan Struktur Feature

### 1. **tickets/** - Core Feature
Modul utama untuk manajemen tickets help desk:
- Create, read, update, delete tickets
- Filter & search tickets
- Assign tickets ke agent
- Update status & priority
- Timeline tracking

### 2. **users/** - User Management
- Admin: Kelola semua users
- Agent: List agents & performance
- Customer: Profile management
- Role-based access control

### 3. **dashboard/** - Analytics & Metrics
- Ticket statistics
- Agent performance metrics
- SLA tracking
- Response time analytics
- Real-time dashboard

### 10. **settings/** - Configuration
- System settings
- Email templates
- SLA rules
- Categories & tags
- Integration settings

## 🎭 User Roles & Permissions

### SuperAdmin (Root Access)
- **Full System Control**
- Kelola semua Admin accounts
- System-wide settings & configuration
- Database management
- Audit logs & security
- Billing & subscription management
- Multi-tenant management (jika ada)
- Override semua permissions
- Access semua fitur tanpa batasan

### Admin (Organization Admin)
- **Organization Management**
- Kelola Users, Agents dalam organization
- View & manage semua tickets
- Department & team management
- Category & tag management
- SLA configuration
- Email template settings
- Organization reports & analytics
- Knowledge base management
- Integration settings
- Cannot manage SuperAdmin

### Agent (Support Agent)
- **Ticket Handling**
- View assigned tickets
- View unassigned tickets (dapat claim)
- Respond to tickets
- Update ticket status & priority
- Add internal notes (tidak visible ke user)
- Assign tickets ke agent lain (jika punya permission)
- Upload attachments
- Merge duplicate tickets
- View agent dashboard & metrics
- Create & edit knowledge base articles
- Cannot access system settings
- Cannot manage users

### User (End User / Customer)
- **Basic Access**
- Create new tickets
- View own tickets only
- Add comments & replies
- Upload attachments (max size limit)
- View ticket history
- Access knowledge base (read-only)
- Edit own profile
- Cannot see other users' tickets
- Cannot access admin features

## 🚀 Getting Started

### Prerequisites
- Node.js >= 18.x
- npm >= 9.x atau yarn >= 1.22.x

### Installation

```bash
# Clone repository
git clone <repository-url>
cd helpdesk-ticketing

# Install dependencies
npm install

# Copy environment variables
cp .env.example .env.local

# Update .env.local dengan konfigurasi Anda
# VITE_API_URL=http://localhost:3000/api
# VITE_WS_URL=ws://localhost:3000

# Run development server
npm run dev
```

### Environment Variables

```env
# API Configuration
VITE_API_URL=http://localhost:3000/api
VITE_WS_URL=ws://localhost:3000

# App Configuration
VITE_APP_NAME=HelpDesk Pro
VITE_APP_VERSION=1.0.0

# File Upload
VITE_MAX_FILE_SIZE=5242880
VITE_ALLOWED_FILE_TYPES=.jpg,.jpeg,.png,.pdf,.doc,.docx

# Feature Flags
VITE_ENABLE_KNOWLEDGE_BASE=true
VITE_ENABLE_REPORTS=true
VITE_ENABLE_WEBSOCKET=true
```

## 📝 Type Definitions

### Ticket Types
```typescript
// features/tickets/types/ticket.types.ts

export enum TicketStatus {
  OPEN = 'OPEN',
  IN_PROGRESS = 'IN_PROGRESS',
  PENDING = 'PENDING',
  RESOLVED = 'RESOLVED',
  CLOSED = 'CLOSED'
}

export enum TicketPriority {
  LOW = 'LOW',
  MEDIUM = 'MEDIUM',
  HIGH = 'HIGH',
  URGENT = 'URGENT'
}

export interface Ticket {
  id: string
  ticketNumber: string
  title: string
  description: string
  status: TicketStatus
  priority: TicketPriority
  category: string
  tags: string[]
  customerId: string
  customerName: string
  customerEmail: string
  assignedToId?: string
  assignedToName?: string
  createdAt: string
  updatedAt: string
  resolvedAt?: string
  closedAt?: string
  dueDate?: string
  slaBreached: boolean
}

export interface CreateTicketDto {
  title: string
  description: string
  priority: TicketPriority
  category: string
  tags?: string[]
}
```

## 🛠️ Tech Stack

### Core
- **React 18** - UI Library
- **TypeScript** - Type Safety
- **Vite** - Build Tool & Dev Server

### Routing & State
- **React Router v6** - Client-side routing
- **Zustand** - Lightweight state management
- **TanStack Query (React Query)** - Server state & caching

### UI & Styling
- **Tailwind CSS** - Utility-first CSS
- **Headless UI** - Unstyled accessible components
- **Lucide React** - Icon library

### Forms & Validation
- **React Hook Form** - Form management
- **Zod** - Schema validation

### Data Fetching
- **Axios** - HTTP client

### Additional Tools
- **date-fns** - Date manipulation
- **recharts** - Data visualization
- **react-dropzone** - File upload
- **react-markdown** - Markdown rendering

## 📦 Available Scripts

```bash
npm run dev          # Start development server (Port 5173)
npm run build        # Build for production
npm run preview      # Preview production build
npm run lint         # Run ESLint
npm run lint:fix     # Fix ESLint errors
npm run type-check   # TypeScript type checking
npm run format       # Format with Prettier
```

## 📊 Dashboard Metrics

### Agent Dashboard
- Assigned tickets count
- Open tickets
- Pending response
- Average response time
- Resolved today
- SLA compliance rate

### Admin Dashboard
- Total tickets (all statuses)
- Ticket by priority
- Ticket by category
- Agent performance
- Customer satisfaction
- SLA breach alerts

### Customer Dashboard
- My open tickets
- Pending response
- Resolved tickets
- Quick create ticket
- Knowledge base search

## 🧪 Testing Strategy (Optional)

```bash
# Unit Tests
npm run test

# Component Tests
npm run test:components

# Integration Tests
npm run test:integration

# E2E Tests
npm run test:e2e

# Coverage Report
npm run test:coverage
```

## 📚 Resources & Documentation

- [React Documentation](https://react.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Vite Guide](https://vitejs.dev/guide/)
- [TanStack Query](https://tanstack.com/query/latest)
- [Zustand](https://github.com/pmndrs/zustand)
- [Tailwind CSS](https://tailwindcss.com/docs)

## 🤝 Contributing

1. Fork repository
2. Create feature branch (`git checkout -b feature/ticket-automation`)
3. Commit changes (`git commit -m 'Add ticket automation'`)
4. Push to branch (`git push origin feature/ticket-automation`)
5. Open Pull Request

## 🐛 Bug Reports

Gunakan issue template untuk melaporkan bug dengan informasi:
- Steps to reproduce
- Expected behavior
- Actual behavior
- Screenshots (jika ada)
- Environment details

## 📄 License

MIT License - see LICENSE file for details

---
**Happy Coding! 🚀**