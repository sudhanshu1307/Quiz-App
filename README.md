# AZ-900 Quiz App - Deployment Guide

## 🎯 Features Included

### Dashboard Features
✅ **Multi-Quiz Management** - Upload and manage multiple certification PDFs
✅ **Quiz Library** - All your quizzes in one place with progress tracking
✅ **Continue Where You Left** - Resume any quiz from where you stopped
✅ **Best Score Tracking** - Track your highest score for each quiz
✅ **Last Score Display** - See your most recent attempt
✅ **Progress Overview** - Visual progress bars for each quiz
✅ **One-Click Delete** - Remove quizzes you no longer need

### Quiz Features
✅ **Mobile-First Design** - Optimized for mobile devices
✅ **Dark Mode** - Toggle between light and dark themes (persists across sessions)
✅ **Auto-Save Progress** - Every answer is automatically saved
✅ **Random Order** - Shuffle questions for each quiz attempt
✅ **One Question at a Time** - Clean, focused quiz experience
✅ **Instant Feedback** - See explanations immediately after answering
✅ **Visual Progress** - Track completion with progress bars
✅ **Detailed Results** - Score breakdown with correct/incorrect count
✅ **New Best Score Badge** - Get notified when you beat your high score

## 📱 How to Deploy on Netlify (FREE)

### Method 1: Drag & Drop (Easiest)

1. Go to [https://app.netlify.com/drop](https://app.netlify.com/drop)
2. Create a free account (if you don't have one)
3. Drag the `index.html` file directly onto the page
4. Done! Your app is live instantly

### Method 2: From Git (Recommended for updates)

1. Create a new folder on your computer
2. Put `index.html` inside it
3. Initialize git: `git init`
4. Create a GitHub repository
5. Push to GitHub
6. Connect Netlify to your GitHub repo
7. Deploy automatically on every commit

## 🚀 Current Status

**Dashboard Version 2.3 with Enhanced Multi-Format Support**: Full-featured quiz management system!

**What Works Now:**
- ✅ **REAL PDF PARSING** - Uploads your actual PDF and extracts ALL questions!
- ✅ **Multiple PDF Formats Supported**:
  - Format 1: "QUESTION X" (older exam dumps)
  - Format 2: "Question X:" with bullets (newer practice sets)
  - Auto-detects which format to use!
- ✅ **Unlimited Options** - Supports A, B, C, D, E, F, G... (not just 4 options!)
- ✅ **Smart Bullet Conversion** - Converts • ● ▪ ■ to A, B, C, D automatically
- ✅ Upload multiple PDFs and manage them from one dashboard
- ✅ Each quiz tracks its own progress, scores, and settings
- ✅ Continue any quiz from where you left off
- ✅ Track best scores and last scores for each quiz
- ✅ Randomize questions per quiz
- ✅ Delete quizzes you don't need
- ✅ All data persists in browser (works offline after first load)
- ✅ Automatically skips HOTSPOT questions (image-based)

**Supported PDF Examples:**
- ✅ **AZ-900.pdf** (old format) → All questions with any number of options
- ✅ **AZ-900 Fresh Practice Set 2026** (new format) → Bullet points auto-converted
- ✅ **Any certification PDF** with similar structure

**The app intelligently handles various formats and option counts!**
- Each question includes:
  - Question text
  - Multiple choice options (A, B, C, D)
  - Correct answer
  - Detailed explanation
  - Section category (Cloud Concepts, Core Services, etc.)

**The app now extracts REAL questions from your PDF!** No more sample questions - you get the actual exam questions you uploaded.

## 📖 How to Use

### First Time Setup:
1. Open the app on your mobile device
2. You'll see the dashboard with "Upload New Quiz" section
3. Click "📄 Choose PDF File" and select your AZ-900 PDF
4. Wait for processing (takes ~2 seconds)
5. Your quiz appears in "My Quizzes" section!

### Taking a Quiz:
1. From the dashboard, find your quiz
2. (Optional) Enable "Randomize questions" checkbox
3. Click "🚀 Start Quiz" (or "▶️ Continue" if you've already started)
4. Select an answer
5. Click "Submit Answer" to see if you're correct
6. Read the detailed explanation
7. Click "Next Question →" to continue
8. Your progress saves automatically after each answer!

### Managing Multiple Quizzes:
1. Upload different certification PDFs (AZ-900, AZ-104, SC-900, etc.)
2. Each quiz tracks its own progress separately
3. Switch between quizzes anytime from the dashboard
4. Click "🔄 Restart" to start fresh with new randomized questions
5. Click "🗑️" to delete a quiz you no longer need

### Viewing Your Progress:
- **Dashboard shows**: Questions answered, best score, last score, upload date
- **Green badge** = Completed (100% answered)
- **Orange badge** = In Progress (some questions answered)
- **Progress bar** = Visual representation of completion

### After Completing:
1. See your final score and breakdown
2. Get notified if it's your new best score! 🏆
3. Click "Try Again" to restart with new random order
4. Click "← Dashboard" to return and try other quizzes

## 🔧 Technical Details

- **Framework**: React 18 (standalone, no build needed)
- **Styling**: Custom CSS with CSS variables
- **Storage**: Browser LocalStorage (no backend needed)
- **PDF Parsing**: PDF.js library
- **Total Size**: ~15KB (super lightweight!)
- **Works Offline**: Yes, after first load

## 🎨 Customization

All colors and styling are in CSS variables at the top of the file. You can customize:
- Primary color (currently blue)
- Success/Error colors
- Font sizes
- Spacing

## 📝 Notes

- The app skips HOTSPOT questions (image-based)
- Progress auto-saves after each answer
- Dark mode preference is saved
- Works on all modern mobile browsers

## 🐛 Troubleshooting

**PDF taking long to upload?**
- Large PDFs may take 10-30 seconds to parse
- The app extracts text from every page and parses questions
- Wait for the "Processing your PDF..." message to disappear
- You'll see the quiz appear in your dashboard when done

**"No questions found" error?**
- Make sure your PDF follows the format: QUESTION X, options A-D, Correct Answer
- HOTSPOT questions are automatically skipped (they use images)
- If you get 0 questions, your PDF format might be different

**Getting fewer questions than expected?**
- HOTSPOT questions are skipped (image-based, can't parse)
- Your AZ-900.pdf has 82 parseable questions (HOTSPOT excluded)
- Questions without clear A, B, C, D options are skipped
- This is normal and expected!

**Quiz disappeared from dashboard?**
- Don't clear browser cache/data (quizzes stored locally)
- Each browser/device has its own separate quiz library
- Use the same browser to access your quizzes

**Lost progress?**
- Progress saves after each answer automatically
- Check if you're using the same browser
- Don't clear browser's local storage

**Dark mode not saving?**
- Check browser privacy settings
- Allow cookies/local storage for the site

**"Continue" vs "Start Quiz"?**
- "Continue" appears when you've answered some questions
- "Start Quiz" appears for new/untouched quizzes
- Both buttons work the same way - they load the quiz

**Can't delete a quiz?**
- Click the 🗑️ button on the quiz card
- Confirm the deletion in the popup
- Deletion is permanent (can't be undone)

**PDF parsing takes too long (>2 minutes)?**
- Your PDF might be very large (>500 pages)
- Try a smaller subset PDF if available
- Make sure you have a stable internet connection (for loading PDF.js library)

## 📧 Support

If you need help or want to add features, feel free to modify the code or reach out!

---

**Good luck with your AZ-900 certification! 🎓**
