# Changelog

## Version 2.3 - Enhanced Multi-Format & Unlimited Options (Current)

### 🎉 Major Improvements
**Support for unlimited options and better bullet point handling!**

**What Changed:**
- ✅ **Unlimited Options**: Now supports A, B, C, D, E, F, G, H... (not limited to 4!)
- ✅ **Smart Bullet Conversion**: Converts bullets (•, ●, ▪, ■, ◦, ○) to letter options
- ✅ **Line-by-Line Parsing**: More robust Format 2 parser that handles various layouts
- ✅ **Better Error Messages**: Detailed error popup with debugging info
- ✅ **Console Debugging**: Extensive logging to help troubleshoot parsing issues

**Format 2 Parser Improvements:**
- Now processes text line-by-line for better accuracy
- Handles three patterns:
  1. `• A. Text` - Bullet with letter
  2. `A. Text` - Just letter
  3. `• Text` - Just bullet (auto-converts to A, B, C...)
- Validates option sequence (must be A, then B, then C, etc.)
- Supports any number of options (not just 4)

**Format 1 Parser Improvements:**
- Changed from `[A-D]` to `[A-Z]` in regex
- Now supports questions with 5, 6, or more options
- Validates option sequence for consistency

**Bug Fixes:**
- Fixed: Questions with E, F options were being skipped
- Fixed: Bullet points on separate lines weren't recognized
- Fixed: PDF.js text extraction differences from pdftotext
- Fixed: Option validation now checks sequence properly

---

## Version 2.2 - Multi-Format PDF Support

### 🎉 New Feature
**Multiple PDF Format Support**: App now works with different question dump formats!

**What Changed:**
- ✅ Added support for "Question X:" format (with bullets: • A. • B.)
- ✅ Auto-detection: Tries both formats and uses the one that works best
- ✅ Works with newer practice sets (2026 format)
- ✅ Backward compatible with old "QUESTION X" format

**Supported Formats:**

**Format 1** (Old exam dumps):
```
QUESTION 3
When you are implementing...
A. No change is needed
B. defining scalability rules
Correct Answer: D
Section: Understand Cloud Concepts
Explanation: ...
```

**Format 2** (New practice sets):
```
Question 1: Shared Responsibility Model
Which of the following is...
• A. Physical security
• B. Operating system patching
Correct Answer: C Explanation: Under the Microsoft...
```

**Technical Details:**
- Parser now has two separate functions: `parseFormat1()` and `parseFormat2()`
- Main function tries both and returns whichever found more questions
- Handles bullet points (•, ●) in new format
- Question title becomes section name in new format

---

## Version 2.1 - Real PDF Parsing

### 🎉 Major Fix
**ISSUE RESOLVED**: App now parses REAL questions from your uploaded PDF!

**What Changed:**
- ✅ Added full PDF.js integration for text extraction
- ✅ Added intelligent question parser that extracts:
  - Question text
  - All options (A, B, C, D)
  - Correct answer
  - Explanations
  - Section categories
- ✅ Automatically skips HOTSPOT questions (image-based)
- ✅ Validates each question before adding to quiz
- ✅ Error handling for invalid PDFs

**Technical Details:**
- Uses PDF.js library (v3.11.174) to extract text from PDF
- Parses text using regex patterns to identify question blocks
- Filters out HOTSPOT questions automatically
- Extracts ~82 questions from AZ-900.pdf (after filtering)

**Before (v2.0):**
```javascript
// Always used hardcoded sample questions
questions: [...sampleQuestions]  // Only 3 questions!
```

**After (v2.1):**
```javascript
// Parses actual PDF and extracts real questions
const parsedQuestions = await parsePDFQuestions(file);
questions: parsedQuestions  // All your questions!
```

---

## Version 2.0 - Dashboard Release

### Features Added
- ✅ Dashboard view for managing multiple quizzes
- ✅ Progress tracking per quiz
- ✅ Best score and last score tracking
- ✅ Upload multiple certification PDFs
- ✅ Continue where you left off
- ✅ Delete quizzes
- ✅ Per-quiz randomization settings

### UI Improvements
- Professional quiz cards with stats
- Progress bars
- Status badges (Completed, In Progress)
- Relative time display (e.g., "2 hours ago")
- Empty state messaging

---

## Version 1.0 - Initial Release

### Core Features
- Single quiz mode
- One question at a time
- Dark mode toggle
- Progress saving
- Instant explanations
- Results screen

---

## Bug Fixes

### Version 2.1
- **FIXED**: PDF upload now parses actual questions instead of using sample data
- **FIXED**: HOTSPOT questions properly filtered out
- **FIXED**: Questions without proper format are skipped gracefully
- **FIXED**: Error messages when PDF parsing fails

### Version 2.0
- Fixed: Progress not saving across sessions
- Fixed: Dark mode preference not persisting
- Fixed: Quiz state lost on page refresh

---

## Known Limitations

1. **HOTSPOT Questions**: Skipped because they use images (can't be parsed from text)
2. **Question Count**: You get ~82 questions from AZ-900.pdf (not all 177 due to HOTSPOT filtering)
3. **PDF Format**: Only works with PDFs that have extractable text (not scanned images)
4. **Storage Limit**: Browser localStorage limited to ~5-10MB (can store ~10-15 full quizzes)

---

## Coming Soon (Future Versions)

### Planned Features
- Filter questions by section
- Mark questions for review
- Practice mode (random 20 questions)
- Export results to PDF
- Study statistics and analytics
- Spaced repetition algorithm

### Technical Improvements
- Better PDF parsing for complex layouts
- Support for more exam formats
- Compressed storage for more quizzes
- PWA support for offline use

---

## Migration Guide

### From v2.0 to v2.1

**No action needed!** Your existing quizzes will continue to work.

**To get real questions:**
1. Delete your old quiz (with sample questions)
2. Re-upload your PDF
3. New quiz will have all real questions parsed!

**Note**: You can keep both - old quizzes won't break, they just have the 3 sample questions.

---

## Performance Notes

### v2.1 Performance
- **Upload Time**: 10-30 seconds for typical certification PDFs
- **Parsing Speed**: ~1-2 seconds per page
- **Memory Usage**: ~5-10MB per quiz in storage
- **First Load**: ~100KB (includes PDF.js library)
- **Subsequent Loads**: Instant (cached)

---

## Credits

Built with:
- React 18
- PDF.js (Mozilla)
- Vanilla CSS
- localStorage API

---

*Last Updated: February 14, 2026*
