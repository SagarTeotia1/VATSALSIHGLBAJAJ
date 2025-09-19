# 🌱 Green Crush - Sustainability Game MVP

A Candy Crush-style web game focused on sustainability tasks, built with Flask and AI-powered verification.

## ✨ Features

- **Level Map**: 10 sustainability challenge levels with candy-style UI
- **Video Upload**: Upload videos showing task completion via ImageKit
- **AI Verification**: Gemini AI analyzes videos to verify task completion  
- **Leaderboard**: Compete with other eco-warriors
- **Progress Tracking**: Track your sustainability journey
- **Responsive Design**: Beautiful candy-themed Bootstrap UI

## 🚀 Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Set Up Environment Variables

Copy the example environment file:
```bash
cp .env.example .env
```

Edit `.env` and add your API keys:
```env
IMAGEKIT_PUBLIC=your_imagekit_public_key
IMAGEKIT_PRIVATE=your_imagekit_private_key
GEMINI_API_KEY=your_gemini_api_key
```

### 3. Run the Application

```bash
python app.py
```

Visit `http://localhost:5000` to start playing!

## 🔑 API Keys Setup

### ImageKit (Video Hosting)
1. Sign up at [imagekit.io](https://imagekit.io)
2. Get your Public and Private keys from the dashboard
3. Add them to your `.env` file

### Gemini AI (Video Verification)
1. Get API key from [Google AI Studio](https://aistudio.google.com)
2. Add it to your `.env` file

**Note**: The app works without API keys in demo mode, but won't have video upload/verification features.

## 🎮 How to Play

1. **View Level Map**: See all 10 sustainability challenges
2. **Select a Level**: Click on green (completed) or yellow (current) levels
3. **Upload Video**: Record yourself completing the sustainability task
4. **AI Verification**: Let Gemini AI verify your task completion
5. **Earn Points**: Get points and unlock the next level
6. **Climb Leaderboard**: Compete with other players

## 📁 Project Structure

```
green-crush/
├── app.py              # Main Flask application
├── requirements.txt    # Python dependencies
├── .env.example       # Environment variables template
├── README.md          # This file
├── templates/         # HTML templates
│   ├── base.html      # Base template with candy styling
│   ├── index.html     # Level map homepage
│   ├── level.html     # Individual level page
│   └── leaderboard.html # Leaderboard page
└── uploads/           # Temporary upload folder (auto-created)
```

## 🌍 Sustainability Tasks

1. Plant a seed
2. Wash car with filtered water  
3. Use separate bins for waste
4. Switch to LED light bulbs
5. Start composting organic waste
6. Use public transportation
7. Install a water filter
8. Choose renewable energy
9. Reduce plastic consumption
10. Create a sustainable garden

## 🚀 Deploy to Render

1. Connect your GitHub repo to Render
2. Set environment variables in Render dashboard
3. Deploy as a Web Service
4. Your app will be live at `https://your-app-name.onrender.com`

## 🛠️ Technologies Used

- **Backend**: Flask (Python)
- **Frontend**: Bootstrap 5, HTML5, CSS3, JavaScript
- **AI**: Google Gemini 1.5 Pro for video analysis
- **Storage**: ImageKit for video hosting
- **Deployment**: Render-ready

## 🎨 UI Features

- Candy Crush-inspired design with gradients and animations
- Responsive Bootstrap layout
- Confetti animations on task completion
- Progress tracking and achievement badges
- Interactive level map with status indicators

## 📝 License

MIT License - Feel free to use this for your own sustainability projects!

---

🌱 **Start your sustainability journey today with Green Crush!** 🍃