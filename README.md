# GrievanceGPT

<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

## Overview

GrievanceGPT is an AI-powered student grievance management system that helps students submit and track their complaints effectively. The system uses Google's Gemini AI to automatically convert informal student complaints into professional, formal letters, categorize them appropriately, and assign the right priority and authority.

*Built during a hackathon to demonstrate rapid AI integration and modern web development practices.*

## Features

- **AI-Powered Complaint Processing**: Automatically converts informal complaints into formal letters
- **Smart Categorization**: Classifies complaints into categories like Academic, Hostel, Harassment, Facilities, etc.
- **Priority Assessment**: Assigns appropriate priority levels (Low, Medium, High, Critical)
- **Authority Routing**: Directs complaints to the right institutional authority
- **Sentiment Analysis**: Detects student sentiment and provides appropriate emojis
- **Student Portal**: Dedicated interface for students to submit and track complaints
- **Institution Dashboard**: Administrative view for managing grievances
- **Real-time Tracking**: Students can track the status of their complaints
- **Letter Preview**: Preview formal complaint letters before submission

## Tech Stack

- **Frontend**: React 19 with TypeScript
- **Build Tool**: Vite
- **Styling**: Tailwind CSS with custom design system
- **Animations**: Framer Motion
- **Routing**: React Router DOM
- **AI Integration**: Google Gemini API
- **Icons**: Lucide React

## Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- Google Gemini API key

## Installation

1. **Clone the repository** (if applicable) or navigate to the project directory

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Set up environment variables**:
   Create a `.env.local` file in the root directory and add your Gemini API key:
   ```
   GEMINI_API_KEY=your_gemini_api_key_here
   ```

4. **Start the development server**:
   ```bash
   npm run dev
   ```

5. **Open your browser** and navigate to `http://localhost:3000`

## Available Scripts

- `npm run dev` - Start the development server
- `npm run build` - Build the project for production
- `npm run preview` - Preview the production build locally
- `npm run clean` - Remove the dist directory
- `npm run lint` - Run TypeScript type checking

## Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── Navbar.tsx      # Main navigation
│   └── StudentLoginModal.tsx
├── context/            # React context providers
│   └── InstitutionContext.tsx
├── lib/               # Utility functions
│   └── utils.ts
├── pages/             # Application pages/routes
│   ├── Landing.tsx    # Home page
│   ├── Register.tsx   # Institution registration
│   ├── Dashboard.tsx  # Admin dashboard
│   ├── StudentPortal.tsx # Student complaint submission
│   ├── Track.tsx      # Complaint tracking
│   └── LetterPreview.tsx # Formal letter preview
└── services/          # External service integrations
    └── aiService.ts   # Google Gemini AI integration
```

## API Integration

The application integrates with Google's Gemini AI for complaint processing. Make sure to:

1. Obtain a Gemini API key from [Google AI Studio](https://ai.google.dev/)
2. Set the `GEMINI_API_KEY` environment variable
3. The AI service processes complaints and returns structured data including:
   - Formal complaint letter
   - Category classification
   - Priority level
   - Appropriate authority
   - Sentiment analysis

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support or questions, please open an issue in the repository or contact the development team.
