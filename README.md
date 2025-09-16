# SSN Coding Club - Collaboration Hub

<div align="center">
  <img src="public/assets/banner.png" alt="SSN Coding Club Logo" width="200" height="200" />
  
  <h3>Empowering Future Developers Through Collaboration</h3>
</div>

## 🚀 About

The SSN Coding Club Collaboration Hub is a comprehensive platform designed to foster innovation, learning, and collaboration among students at SSN College. This web application provides a unified space for students to discover projects, attend workshops, access curated resources, and participate in exciting coding campaigns.

## ✨ Features

- **🔐 Authentication & Profiles**: Secure user management with customizable profiles
- **📊 Dashboard**: Centralized hub for all activities and insights
- **🤝 Project Collaboration**: Discover, join, and collaborate on innovative projects
- **📅 Event Management**: Attend workshops, hackathons, and tech events
- **📚 Resource Library**: Access curated learning materials and documentation
- **🏆 Campaigns**: Participate in coding challenges and competitions
- **💎 Credit System**: Gamified rewards for contributions and participation
- **📱 Mobile Responsive**: Optimized for all devices and screen sizes

## 🛠️ Tech Stack

### Frontend
- **React 18** with TypeScript
- **Vite** for fast development and building
- **Tailwind CSS** for styling
- **shadcn/ui** for beautiful, accessible components
- **React Router** for navigation
- **React Query** for data fetching
- **React Hook Form** with Zod validation

### Backend
- **Supabase** (PostgreSQL database)
- **Real-time subscriptions**
- **Edge Functions** for serverless logic
- **Row Level Security** for data protection
- **Authentication** with social providers

### Development Tools
- **ESLint** for code quality
- **PostCSS** for CSS processing
- **TypeScript** for type safety

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ and npm
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd ssn-collab-hub
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   Create a `.env.local` file in the root directory:
   ```env
   VITE_SUPABASE_URL=your_supabase_url
   VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

4. **Start the development server**
   ```bash
   npm run dev
   ```

5. **Open your browser**
   Navigate to `http://localhost:5173`

## 📁 Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── ui/             # shadcn/ui components
│   ├── dashboard/      # Dashboard-specific components
│   └── ...            # Other feature components
├── contexts/           # React contexts (Auth, etc.)
├── hooks/              # Custom React hooks
├── integrations/       # External service integrations
├── lib/                # Utility functions and configurations
├── pages/              # Page components
└── main.tsx           # Application entry point
```

## 🔧 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run build:dev` - Build for development
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## 🌐 Deployment

### Build for Production
```bash
npm run build
```

### Deploy to Vercel/Netlify
1. Connect your repository to your deployment platform
2. Set environment variables
3. Deploy automatically on push to main branch

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

For support and questions:
- Create an issue in this repository
- Contact the SSN Coding Club team
- Check the documentation in the `/docs` folder

---

<div align="center">
  <p>Built with ❤️ by the SSN Coding Club Team</p>
  <p>Empowering students to code, collaborate, and create the future</p>
</div>
