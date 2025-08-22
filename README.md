# 🚍 PLS Travels Fleet Management System

A comprehensive fleet management system built with **Next.js**, **Supabase**, and **shadcn/ui** for managing drivers, vehicles, trips, and payouts.

## 🚀 Features

### Core Modules
- **Authentication & Authorization** - Role-based access control (Admin, Manager, Driver)
- **Driver Management** - Complete HR system for driver onboarding and management
- **Vehicle Management** - Fleet catalog with maintenance tracking
- **Assignment Management** - Driver-vehicle assignment system
- **Shift Planning** - Daily shift scheduling and rotation
- **Trip Logging** - Manual trip entry with revenue tracking
- **Payout Management** - Automated payout calculation with approval workflow
- **Incident Management** - Accident reporting and deduction tracking
- **Document Management** - License, insurance, and permit tracking
- **Reporting & Analytics** - Comprehensive business intelligence

### Business Logic
- **Smart Payout Formula**: `pay = min(revenue, 2250) * 0.30 + max(revenue - 2250, 0) * 0.70`
- **Role-based Dashboards** with different views for Admin, Manager, and Driver
- **Mobile-first Driver Experience** optimized for smartphones
- **Real-time Notifications** (in-app + email only)

## 🛠️ Tech Stack

- **Frontend**: Next.js 14 with App Router, TypeScript, TailwindCSS
- **UI Components**: shadcn/ui with Radix UI primitives
- **Backend**: Supabase (PostgreSQL, Auth, Storage, RLS)
- **Authentication**: Supabase Auth with Row Level Security
- **State Management**: React hooks with Supabase real-time subscriptions
- **Styling**: TailwindCSS with responsive design
- **Icons**: Lucide React

## 📋 Prerequisites

- Node.js 18+ and npm
- Supabase account
- Git

## 🚀 Quick Start

### 1. Clone the Repository

\`\`\`bash
git clone https://github.com/akuprof/pls.git
cd pls-travels
\`\`\`

### 2. Install Dependencies

\`\`\`bash
npm install
\`\`\`

### 3. Environment Setup

Create a \`.env.local\` file in the root directory:

\`\`\`env
# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

# App Configuration
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Email Configuration (for notifications)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password
\`\`\`

### 4. Database Setup

1. Create a new Supabase project
2. Run the SQL migration from \`supabase/schema.sql\` in your Supabase SQL editor
3. This will create all tables, RLS policies, and default roles

### 5. Run the Development Server

\`\`\`bash
npm run dev
\`\`\`

Visit [http://localhost:3000](http://localhost:3000) to see your application.

## 🎯 User Roles & Access

### Admin Dashboard
- **Full System Access**: Manage users, drivers, vehicles, and system settings
- **Financial Overview**: Revenue tracking, payout approvals, cost analysis
- **Fleet Management**: Vehicle maintenance, driver assignments, incident handling
- **System Administration**: User roles, permissions, system configuration

### Manager Dashboard
- **Operations Management**: Trip monitoring, payout approvals, driver oversight
- **Performance Analytics**: Revenue tracking, driver performance, fleet utilization
- **Incident Management**: Review and process accident reports and deductions
- **Approval Workflows**: Payout approvals, expense approvals, incident resolutions

### Driver Dashboard (Mobile-First)
- **Trip Logging**: Manual trip entry with pickup/drop locations and earnings
- **Earnings Tracker**: Real-time payout calculations and target progress
- **Document Management**: Upload and manage licenses, permits, and certificates
- **Shift Management**: View assigned shifts and vehicle information

## 📊 Database Schema

The system uses a comprehensive PostgreSQL schema with the following key entities:

- **Users & Roles**: Authentication and authorization
- **Drivers**: Driver profiles, licenses, and contact information
- **Vehicles**: Fleet catalog with maintenance tracking
- **Assignments**: Driver-vehicle pairings
- **Shifts**: Daily work schedules
- **Trips**: Individual trip records with revenue data
- **Payouts**: Calculated earnings with approval workflow
- **Incidents**: Accident reports and deductions
- **Documents**: File storage for licenses and permits

## 🔐 Security Features

- **Row Level Security (RLS)**: Database-level access control
- **Role-based Authentication**: Secure user roles and permissions
- **Session Management**: Automatic session refresh and security
- **Data Validation**: Input sanitization and validation
- **Audit Trail**: Comprehensive logging of all system actions

## 📱 Mobile Optimization

The driver interface is specifically optimized for mobile devices:

- **Responsive Design**: Mobile-first approach with touch-friendly interfaces
- **Progressive Web App**: Can be installed on mobile devices
- **Offline Support**: Basic functionality works without internet connection
- **Touch Gestures**: Optimized for smartphone usage patterns

## 🚀 Deployment

### Vercel (Recommended)

1. Push your code to GitHub
2. Connect your repository to Vercel
3. Add environment variables in Vercel dashboard
4. Deploy automatically

### Other Platforms

The application can be deployed on any platform that supports Next.js:
- Netlify
- Railway
- DigitalOcean App Platform
- AWS Amplify

## 🔧 Development

### Available Scripts

- \`npm run dev\` - Start development server
- \`npm run build\` - Build for production
- \`npm run start\` - Start production server
- \`npm run lint\` - Run ESLint

### Project Structure

\`\`\`
src/
├── app/                 # Next.js App Router
│   ├── dashboard/       # Dashboard pages
│   ├── login/          # Authentication
│   └── globals.css     # Global styles
├── components/         # React components
│   ├── dashboard/      # Dashboard components
│   └── ui/            # shadcn/ui components
├── lib/               # Utilities and configurations
│   ├── hooks/         # Custom React hooks
│   ├── supabase/      # Supabase client configuration
│   ├── types/         # TypeScript type definitions
│   └── utils/         # Utility functions
└── middleware.ts      # Next.js middleware for auth
\`\`\`

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: \`git checkout -b feature/new-feature\`
3. Commit your changes: \`git commit -am 'Add new feature'\`
4. Push to the branch: \`git push origin feature/new-feature\`
5. Submit a pull request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

For support and questions:
- Create an issue in the GitHub repository
- Check the documentation in the \`docs/\` folder
- Review the Supabase documentation for database-related questions

## 🎯 Roadmap

### Phase 1 (Current)
- ✅ Core authentication and dashboard system
- ✅ Basic trip logging and payout calculation
- ✅ Role-based access control

### Phase 2 (Next)
- 🔄 Advanced trip management features
- 🔄 Comprehensive reporting system
- 🔄 Email notification system

### Phase 3 (Future)
- 📱 Native mobile app
- 🔍 Advanced analytics and insights
- 🔗 Third-party integrations (payment gateways, etc.)

---

**Built with ❤️ for PLS Travels**