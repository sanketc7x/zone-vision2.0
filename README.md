# ZoneVision AI - Intelligent Building & Zoning Risk Analyzer

A production-quality React + TypeScript single-page application for professional building risk assessment and zoning analysis.

## 🚀 Features

- **Comprehensive Risk Analysis**: Multi-category risk scoring (Fire, Structural, Environmental, Compliance)
- **Interactive Building Form**: Detailed building profile input with validation
- **Visual Building Prototype**: Dynamic SVG-based building visualization with risk-based color coding
- **Smart Recommendations**: Prioritized mitigation plans with actionable insights
- **Demo Scenarios**: 5 pre-configured scenarios for different building types and risk profiles
- **AI Assistant**: Gemini AI chatbot for instant help and building analysis support
- **Responsive Design**: Optimized for desktop and mobile devices
- **Modern UI/UX**: Clean, professional interface with smooth animations

## 🛠 Tech Stack

- **Frontend**: React 18 + TypeScript
- **Styling**: Tailwind CSS
- **Build Tool**: Vite
- **State Management**: React Hooks
- **Deployment**: Vercel-ready (static hosting)

## 📦 Installation & Setup

### Prerequisites
- Node.js 18+ 
- npm or yarn

### Installation
```bash
# Clone or download the project
cd zonevision-ai

# Install dependencies
npm install

# Start development server
npm run dev
```

The application will be available at `http://localhost:3000`

### Build for Production
```bash
# Build for production
npm run build

# Preview production build
npm run preview
```

### AI Chatbot Setup (Optional)
The app includes a Gemini AI chatbot assistant. To enable it:

1. **Get Gemini API Key**:
   - Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
   - Create a new API key
   - Copy your API key

2. **Configure Environment**:
   ```bash
   # Copy the example environment file
   cp .env.example .env
   
   # Edit .env and add your API key
   VITE_GEMINI_API_KEY=your_actual_api_key_here
   ```

3. **The chatbot will be available**:
   - Click the chat button in the bottom-right corner
   - The AI assistant can help with building analysis, zoning questions, and general support
   - Works without API key but shows a configuration message

**Note**: The chatbot is optional and the app works without it. If no API key is provided, it will show a helpful message directing users to set up their key.

## 🏗 Project Structure

```
src/
├── components/           # React components
│   ├── BuildingForm.tsx     # Input form with all building parameters
│   ├── RiskSummary.tsx      # Risk analysis results and recommendations
│   ├── BuildingPrototype.tsx # Visual building representation
│   ├── ScenarioLibrary.tsx  # Demo scenario selector
│   └── GeminiChatBot.tsx   # AI chatbot assistant with Gemini integration
├── data/
│   └── scenarios.ts         # Pre-configured demo scenarios
├── utils/
│   └── riskCalculation.ts   # Core risk scoring algorithms
├── types.ts                # TypeScript type definitions
├── App.tsx                 # Main application component
├── main.tsx               # Application entry point
└── index.css              # Global styles and Tailwind imports
```

## 🎯 Core Functionality

### Risk Scoring Algorithm
The application calculates risk across four categories:
- **Fire & Life Safety** (30% weight): Building height, occupancy, fire safety systems, emergency response distance
- **Structural Risk** (25% weight): Building age, seismic zone, structural material, height
- **Environmental & Climate Exposure** (20% weight): Flood zone, seismic activity, location factors
- **Regulatory & Compliance** (25% weight): Documentation quality, access/egress, regulatory requirements

### Risk Levels
- **Low** (0-25): Minimal concerns, routine maintenance
- **Moderate** (26-50): Some areas need attention, planned improvements
- **High** (51-75): Significant risks require attention, urgent mitigation
- **Critical** (76-100): Severe risks, immediate action required

## 🏢 Demo Scenarios

1. **High-rise Residential Tower** - Urban density and fire safety challenges
2. **Riverside Warehouse** - Industrial flooding and compliance issues
3. **Tertiary Care Hospital** - Seismic risk with critical infrastructure
4. **Shopping Mall Complex** - Mixed-use occupancy and crowd management
5. **Overcrowded PG Hostel** - Critical residential safety concerns

## 💼 Professional Use Cases

- **Real Estate Due Diligence**: Pre-purchase risk assessment
- **Insurance Underwriting**: Property risk evaluation
- **Urban Planning**: Zoning and development impact analysis
- **Safety Audits**: Building compliance and safety reviews
- **Investment Analysis**: Risk-adjusted property valuations

## 🎨 Design Features

- **Clean Typography**: Clear hierarchy with professional fonts
- **Color-Coded Risk Levels**: Intuitive visual risk representation
- **Responsive Cards**: Flexible layout adapting to screen sizes
- **Smooth Animations**: Polished transitions and hover effects
- **Accessibility**: Proper contrast ratios and semantic HTML

## 🚀 Deployment

The application is optimized for static hosting and can be easily deployed to:

- **Netlify** (recommended with AI chatbot): Easy deployment with environment variable support
- **Vercel**: Connect your GitHub repo for automatic deployments
- **GitHub Pages**: Use the included GitHub Actions workflow
- **Any static host**: Upload the `dist` folder contents

### Netlify Deployment (Recommended)
```bash
# Build for production
npm run build

# Deploy to Netlify:
# 1. Go to https://netlify.com
# 2. Drag and drop the 'dist' folder
# 3. Add environment variable: VITE_GEMINI_API_KEY=AIzaSyAaT_nk_45mZWCvICoZMumK80BGcx4VqPU
```

**Full deployment guide**: See [NETLIFY_DEPLOYMENT.md](./NETLIFY_DEPLOYMENT.md)

### Vercel Deployment
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel

# Follow the prompts to connect your project
```

## 📊 Technical Highlights

- **Type-Safe**: Full TypeScript coverage for reliability
- **Performance Optimized**: Efficient rendering and minimal bundle size
- **Maintainable Code**: Clean separation of concerns and reusable components
- **Scalable Architecture**: Easy to extend with new risk categories or features
- **Production Ready**: Error handling, loading states, and responsive design

## 🔧 Customization

### Adding New Risk Categories
1. Update the `types.ts` interface
2. Implement calculation logic in `riskCalculation.ts`
3. Add UI components in `RiskSummary.tsx`
4. Update weighting in the overall score calculation

### Modifying Scenarios
Edit `src/data/scenarios.ts` to add or modify demo scenarios.

### Styling Customization
- Modify `tailwind.config.js` for theme colors
- Update `src/index.css` for global styles and custom components

## 📈 Future Enhancements

- **Data Export**: PDF reports and CSV data export
- **Historical Analysis**: Track risk changes over time
- **Integration APIs**: Connect to real estate and weather APIs
- **Advanced Visualizations**: 3D building models and interactive maps
- **Machine Learning**: Predictive risk modeling based on historical data

## 🤝 Contributing

This is a demo project showcasing professional React development practices. Feel free to use it as a reference for your own projects.

## 📄 License

MIT License - feel free to use this project for learning and commercial purposes.

---

**Built with ❤️ using React, TypeScript, and Tailwind CSS**