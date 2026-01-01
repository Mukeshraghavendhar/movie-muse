# MovieMuse - AI Movie Recommendation Engine

A modern, intelligent movie recommendation system built with React, TypeScript, and Vite. Uses advanced content-based filtering with TF-IDF vectorization and Cosine Similarity algorithms to provide personalized movie recommendations.

## 🎬 Features

- **Smart Recommendations**: AI-powered content-based filtering using TF-IDF vectorization
- **User Authentication**: Secure login and registration system with session persistence
- **Movie Browsing**: Browse and search through an extensive movie database
- **Personalized Suggestions**: Get recommendations based on your watched movies
- **Responsive Design**: Beautiful, modern UI built with shadcn/ui and Tailwind CSS
- **Real-time Updates**: Hot module reloading for seamless development experience
- **Error Boundaries**: Robust error handling to prevent app crashes
- **Performance Optimized**: Efficient caching and algorithm optimization

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ (LTS recommended)
- npm or bun package manager

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/movie-muse.git
cd movie-muse

# Install dependencies
npm install

# Start development server
npm run dev
```

The app will be available at `http://localhost:8080`

### Available Scripts

- `npm run dev` - Start development server with hot reload
- `npm run build` - Build for production
- `npm run build:dev` - Build for development
- `npm run preview` - Preview production build locally
- `npm run lint` - Run ESLint to check code quality

## 🤖 How It Works

### Recommendation Algorithm

The recommendation engine uses a content-based filtering approach:

1. **Feature Extraction**: Each movie is converted into a feature vector containing:
   - Genres (weighted 3x for emphasis)
   - Plot overview
   - Director information (weighted 2x)
   - Cast information

2. **TF-IDF Vectorization**: Converts text features to numerical vectors:
   - **TF (Term Frequency)**: How often a term appears in a movie
   - **IDF (Inverse Document Frequency)**: How unique a term is across all movies
   - Combination gives more weight to distinctive movie characteristics

3. **Cosine Similarity**: Measures similarity between movie vectors:
   - Vectors with smaller angles are more similar
   - Returns similarity score between 0 and 1
   - Scores above 0.5 indicate strong similarity

4. **Ranking**: Top N similar movies are returned as recommendations

### Example Flow

```
User selects "The Matrix" 
  ↓
System extracts features (Sci-Fi, Action, Thriller, plot about AI, etc.)
  ↓
Creates TF-IDF vector representation
  ↓
Compares with all other movies using Cosine Similarity
  ↓
Returns top 5 most similar movies (e.g., Inception, Blade Runner, etc.)
```

## 📁 Project Structure

```
src/
├── components/          # React components
│   ├── ui/             # shadcn/ui component library
│   ├── Navbar.tsx      # Navigation bar
│   ├── MovieCard.tsx   # Movie card component
│   ├── Footer.tsx      # Footer component
│   └── ErrorBoundary.tsx # Error handling (NEW)
├── contexts/           # React context providers
│   └── AuthContext.tsx # Authentication state management
├── data/              # Static data
│   └── movies.ts      # Movie database
├── hooks/             # Custom React hooks
│   ├── use-mobile.tsx # Mobile detection hook
│   └── use-toast.ts   # Toast notification hook
├── lib/               # Utility functions
│   ├── recommendation.ts # ML recommendation algorithm (IMPROVED)
│   └── utils.ts       # Helper functions
├── pages/             # Page components
│   ├── Index.tsx      # Home page
│   ├── Login.tsx      # Login page
│   ├── Register.tsx   # Registration page
│   ├── Movies.tsx     # Movies browse page
│   ├── Recommendations.tsx # Recommendations page
│   └── NotFound.tsx   # 404 page
├── App.tsx            # Root component (UPDATED)
├── main.tsx           # Entry point
└── index.css          # Global styles
```

## 🎨 UI Components

Built with **shadcn/ui** component library featuring:

- Buttons, Cards, Dialogs
- Forms with validation
- Accordions, Tabs, Dropdowns
- Tooltips, Popovers
- Toast notifications
- Responsive layouts
- Dark/Light mode support

## 🔐 Authentication

### Features
- Session-based authentication
- User registration with email validation
- Secure password handling
- Persistent login state (localStorage)
- Protected routes

### Demo Account
- Email: `demo@example.com`
- Password: `demo123`

## 🎯 Recommendation System Details

### Similarity Calculation
- **Content Features**: Genres, plot, director, cast
- **Weight Distribution**:
  - Genres: 3x weight (most important)
  - Director: 2x weight
  - Plot & Cast: 1x weight
- **TF-IDF Formula**: `TF(t,d) × IDF(t) = (count/total) × log(N/df)`

### Recommendation Types
1. **Single Movie**: Similar movies based on one selection
2. **Multiple Movies**: Aggregated recommendations from watch history
3. **Genre Filter**: Movies in specific genres
4. **Search**: Full-text search across titles and descriptions

## 📊 Performance

- **Algorithm**: O(n²) for initial vectorization, O(m) for recommendations
- **Caching**: Computed vectors are cached to avoid recalculation
- **Optimization**: Efficient Map-based data structures
- **Bundle Size**: ~180KB gzipped

## 🐛 Error Handling

- **Error Boundaries**: Catches React component errors
- **Graceful Fallbacks**: User-friendly error messages
- **Logging**: Console error logging for debugging
- **Recovery**: "Try Again" button for failed operations

## 🚀 Deployment

### Build for Production
```bash
npm run build
```

### Deploy to Vercel/Netlify
```bash
# The dist folder contains production-ready files
npm run build
# Deploy the dist folder
```

## 🛠️ Tech Stack

- **Frontend**: React 18 + TypeScript
- **Build Tool**: Vite 5
- **Styling**: Tailwind CSS 3 + PostCSS
- **UI Components**: shadcn/ui (Radix UI)
- **Routing**: React Router 6
- **State Management**: React Context + React Query
- **Forms**: React Hook Form + Zod validation
- **Icons**: Lucide React
- **Toast Notifications**: Sonner

## 📦 Dependencies

See `package.json` for complete dependency list. Key packages:
- `react` - UI framework
- `react-router-dom` - Client-side routing
- `@tanstack/react-query` - Data fetching & caching
- `react-hook-form` - Form handling
- `zod` - Schema validation
- `tailwindcss` - Utility-first CSS
- `@radix-ui/*` - Headless UI components

## 🔄 Recent Improvements (Version 2.0)

### New Features
- ✅ Added Error Boundary component for robust error handling
- ✅ Enhanced recommendation algorithm with better caching
- ✅ Improved form validation with user feedback
- ✅ Better loading states and error messages
- ✅ Security vulnerability fixes

### Code Quality
- ✅ Fixed npm audit vulnerabilities (3 packages updated)
- ✅ Improved component error handling
- ✅ Enhanced algorithm performance
- ✅ Comprehensive documentation added
- ✅ Better TypeScript typing

### Bug Fixes
- ✅ Fixed localStorage persistence issues
- ✅ Improved error recovery mechanisms
- ✅ Enhanced form validation

## 📝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- Built with [Vite](https://vitejs.dev)
- Components from [shadcn/ui](https://ui.shadcn.com)
- Icons from [Lucide React](https://lucide.dev)
- Inspired by modern ML recommendation systems

## 📧 Contact

For questions or feedback, please open an issue on GitHub or contact the development team.

---

**Happy Movie Watching! 🎬🍿**

