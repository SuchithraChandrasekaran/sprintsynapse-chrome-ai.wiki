Welcome to the sprintsynapse-chrome-ai wiki!
# SprintSynapse - AI-Powered Sprint Analytics

**AI-powered sprint reporting that lives in your browser**

Transform 2+ hours of manual sprint reporting into 30 seconds of AI-generated insights using Chrome's built-in AI APIs.

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [System Requirements](#system-requirements)
- [Installation Guide](#installation-guide)
- [User Guide](#user-guide)
- [AI Capabilities](#ai-capabilities)
- [Export & Sharing](#export--sharing)
- [Technical Architecture](#technical-architecture)
- [Privacy & Security](#privacy--security)
- [Troubleshooting](#troubleshooting)
- [Developer Documentation](#developer-documentation)

## Overview

### What is SprintSynapse?

SprintSynapse is a Chrome browser extension that automates sprint reporting and analysis for teams using Jira. It leverages Chrome's built-in AI APIs to generate comprehensive sprint summaries, professional status updates, and visual analytics—all without sending your data to external servers.

### The Problem We Solve

**Before SprintSynapse:**
- 2-3 hours spent on manual sprint reporting
- Creating charts in Excel or Google Sheets
- Writing status emails from scratch
- Manually counting and calculating metrics
- Prone to human error in calculations
- Repetitive work every sprint cycle

**After SprintSynapse:**
- 30 seconds to generate complete reports
- AI-powered insights and recommendations
- Automatic chart generation
- Accurate calculations every time
- Professional formatting out-of-the-box
- Complete privacy (on-device processing)

### Who Should Use This?

| Role | Use Case | Key Benefits |
|------|----------|--------------|
| Scrum Masters | Sprint retrospectives, velocity tracking | 80% time savings, accurate metrics, AI recommendations |
| Product Managers | Stakeholder reporting, milestone tracking | Professional reports instantly, data-driven decisions |
| Team Leads | Team performance monitoring, blocker identification | Proactive issue detection, clear team insights |
| Project Managers | Progress tracking, executive summaries | Quick status updates, visual progress tracking |

## Key Features

### 1. AI-Powered Sprint Analysis

- Comprehensive sprint summaries with completion rates
- Burn-down chart visualization
- Velocity trend analysis
- Sprint health assessment
- Risk level identification
- Actionable AI recommendations

### 2. Professional Status Updates

- Stakeholder-ready email templates
- Progress summaries with visual indicators
- Current status assessments
- Next steps and action items
- Professional formatting and tone

### 3. Visual Analytics

- **Burn-down Charts** - Track ideal vs. actual progress
- **Velocity Charts** - Historical sprint performance comparison
- **Distribution Charts** - Work breakdown visualization
- **Progress Bars** - Visual completion indicators

### 4. Multi-Format Export

- **Copy to Clipboard** - Quick sharing
- **PDF Export** - Professional reports
- **CSV Export** - Data analysis in Excel
- **Gmail Integration** - Direct email sending
- **Outlook Integration** - Microsoft email workflow

### 5. Privacy-First Design

- 100% local processing
- No data uploaded to cloud
- No external API calls

## System Requirements

### Required

| Component | Requirement |
|-----------|-------------|
| Browser | Chrome Canary 131+ or Chrome Dev 131+ |
| Operating System | Windows 10/11, macOS 10.15+, Linux |
| Memory | 4GB RAM minimum (8GB recommended) |
| Internet | Required for Jira access only |
| Jira Access | Any Jira Cloud or Server instance |

### Chrome AI APIs Availability

The extension requires Chrome's built-in AI features:

**Chrome Flags to Enable:**
- `chrome://flags/#optimization-guide-on-device-model`
- `chrome://flags/#prompt-api-for-gemini-nano`
- `chrome://flags/#summarization-api-for-gemini-nano`
- `chrome://flags/#writer-api-for-gemini-nano`

**Check AI Availability:**
1. Open Chrome DevTools (F12)
2. Go to Console
3. Type: `await ai.languageModel.capabilities()`
4. Should return: `{ available: "readily" }`

## Installation Guide

### Step 1: Install Chrome Canary

1. Download Chrome Canary: [Chrome Canary Features For Developers - Google Chrome](https://www.google.com/chrome/canary/)
2. Install and launch Chrome Canary
3. Verify version: `chrome://version/` (must be 131+)

### Step 2: Enable AI Features

1. Open `chrome://flags/`
2. Search for and enable:
   - **Optimization Guide On Device Model** → Enabled BypassPerfRequirement
   - **Prompt API for Gemini Nano** → Enabled
   - **Summarization API for Gemini Nano** → Enabled
   - **Writer API for Gemini Nano** → Enabled
3. Click "Relaunch" at the bottom
4. Wait 5-10 minutes for AI model download (happens in background)

### Step 3: Install SprintSynapse Extension

**Load Unpacked (Development)**

1. Download the extension from GitHub
2. Extract the ZIP file
3. Open `chrome://extensions/`
4. Enable "Developer mode" (top right)
5. Click "Load unpacked"
6. Select the extracted folder
7. SprintSynapse icon appears in toolbar

### Step 4: Verify Installation

1. Navigate to any Jira page
2. Click the SprintSynapse icon in toolbar
3. You should see the input form
4. Check browser console for: "SprintSynapse Professional - Chrome Built-in AI Ready!"

## User Guide

### Quick Start (30 Seconds)

1. **Open Jira** - Navigate to your sprint board
2. **Click Extension** - SprintSynapse icon in toolbar
3. **Enter Data** - Fill in sprint numbers (To Do, In Progress, Done)
4. **Generate** - Click "Generate" button
5. **Export** - Copy, download, or email your report

### Detailed Walkthrough

#### Generating Sprint Analysis

**Step 1: Open the Form**
- Click the SprintSynapse icon while on a Jira page
- A form will appear with gradient purple header

**Step 2: Enter Sprint Information**

| Field | Description | Example |
|-------|-------------|---------|
| Sprint Name | Name of your sprint | "Q1 Sprint 5" |
| To Do | Number of unstarted issues | 8 |
| In Progress | Issues currently being worked on | 3 |
| Done | Completed issues | 12 |

**Step 3: Generate Analysis**
- Click "Generate" button
- AI processing takes 3-5 seconds
- Chrome's Prompt API analyzes your data
- Comprehensive report appears in modal

**What You Get:**
- Progress Overview with metrics
- Completion rate with visual progress bar
- Burn-down chart (ideal vs. actual)
- Velocity chart (historical comparison)
- Key metrics (health, efficiency, risk)
- AI-generated recommendations

#### Generating Status Updates

**Step 1: Click "Generate Status Update"**
- Available from main menu or results screen
- Same form appears with your sprint data

**Step 2: Enter Sprint Details**
- Form may auto-populate from previous entry
- Adjust numbers if needed

**Step 3: Choose Export Method**
- Modal appears with 5 sharing options
- Select your preferred method
- Content is formatted automatically

**Email Template Includes:**
- Professional subject line
- Progress summary with percentages
- Visual progress indicator
- Current status assessment
- Next steps and action items
- Professional sign-off

## AI Capabilities

SprintSynapse leverages three Chrome built-in AI APIs:

### 1. Prompt API (Custom Analysis)

**Used For:** Sprint analysis and recommendations

**What It Does:**
- Analyzes sprint metrics holistically
- Generates custom insights based on your data
- Provides context-aware recommendations
- Creates narrative summaries

**Example Output:**
```
"Based on 52% completion rate with 3 items in progress, 
the sprint shows steady momentum. Team efficiency is 
moderate with manageable risk levels. Recommendation: 
Maintain current workflow and monitor daily blockers."
```

**API Configuration:**
```javascript
const session = await ai.languageModel.create({
    systemPrompt: "You are a professional sprint analyst..."
});
const result = await session.prompt(sprintDataPrompt);
```

### 2. Summarizer API (Key Insights)

**Used For:** Extracting key points from sprint data

**What It Does:**
- Condenses complex sprint information
- Highlights critical metrics
- Identifies patterns and trends
- Creates executive summaries

**Example Output:**
```
Key Points:
• 52% completion rate indicates solid progress
• Current velocity suggests on-track delivery
• 3 items in active development
• Risk assessment shows manageable levels
```

**API Configuration:**
```javascript
const summarizer = await ai.summarizer.create({
    type: 'key-points',
    format: 'markdown',
    length: 'long'
});
const summary = await summarizer.summarize(inputText);
```

### 3. Writer API (Professional Content)

**Used For:** Creating stakeholder-ready emails

**What It Does:**
- Generates professional email content
- Maintains consistent formal tone
- Structures information logically
- Formats for readability

**Example Output:**
```
Subject: Sprint Status Update - Q1 Sprint 5

Dear Team,

I'm pleased to share our sprint progress update...

[Professional formatting and structure]

Best regards,
The Sprint Team
```

**API Configuration:**
```javascript
const writer = await ai.writer.create({
    tone: 'formal',
    format: 'plain-text',
    length: 'medium'
});
const email = await writer.write(context);
```

### AI Fallback Strategy

If AI APIs are unavailable, SprintSynapse uses enhanced templates:

**Fallback Hierarchy:**
1. **First Try:** Prompt API (most flexible)
2. **Second Try:** Summarizer API (structured insights)
3. **Third Try:** Writer API (professional formatting)
4. **Final Fallback:** Enhanced analytics template (built-in)

**You always get a result!**

## Export & Sharing

### Copy to Clipboard

**Use Case:** Quick sharing in Slack, Teams, or documents

**How To:**
1. Click "Copy to Clipboard" button
2. Success notification appears
3. Paste anywhere (Ctrl+ V)

**Format:** Plain text with formatting preserved

### PDF Export

**Use Case:** Professional reports for stakeholders

**How To:**
1. Click "Export as PDF"
2. Print dialog opens automatically
3. Select "Save as PDF" as printer
4. Choose location and save

**Features:**
- Branded header with gradient
- Professional formatting
- Paginated for A4/Letter
- Includes generation date
- Footer with attribution

### CSV Export

**Use Case:** Data analysis in Excel, Google Sheets

**How To:**
1. Click "Export as CSV"
2. File downloads automatically
3. Open in your spreadsheet software

**Data Included:**
```csv
Sprint Report,
Generated,[Date]

Sprint Name,[Your Sprint]

Status,Count
To Do,8
In Progress,3
Done,12
Total,23

Metrics,Value
Completion Rate,52%
Velocity,6 points/week
Remaining Issues,11
```

### Gmail Integration

**Use Case:** Send directly to stakeholders

**How To:**
1. Click "Send via Gmail"
2. Gmail compose window opens
3. Recipients and content pre-filled
4. Review and send

**Pre-filled:**
- Subject: "Sprint Status Update - [Sprint Name]"
- Body: Formatted status update
- All metrics and progress included

### Outlook Integration

**Use Case:** Microsoft email workflow

**How To:**
1. Click "Send via Outlook"
2. Outlook web compose opens
3. Content pre-loaded
4. Add recipients and send

**Compatible with:**
- Outlook.com
- Office 365 web
- Outlook desktop (via web bridge)

## Technical Architecture

### System Overview

```
┌─────────────────────────────────────────────┐
│           Chrome Browser                     │
│  ┌────────────────────────────────────────┐ │
│  │      SprintSynapse Extension           │ │
│  │  ┌──────────────────────────────────┐  │ │
│  │  │     Content Script               │  │ │
│  │  │  (Injected into Jira pages)      │  │ │
│  │  └──────────────────────────────────┘  │ │
│  │                 ↕                       │ │
│  │  ┌──────────────────────────────────┐  │ │
│  │  │   Chrome Built-in AI APIs        │  │ │
│  │  │   • Prompt API                   │  │ │
│  │  │   • Summarizer API               │  │ │
│  │  │   • Writer API                   │  │ │
│  │  └──────────────────────────────────┘  │ │
│  └────────────────────────────────────────┘ │
│                                              │
│  ┌────────────────────────────────────────┐ │
│  │    On-Device AI Model (Gemini Nano)   │ │
│  │    (No internet required for AI)       │ │
│  └────────────────────────────────────────┘ │
└──────────────────────────────────────────────┘
                    ↕
         (Only for Jira access)
                    ↕
┌──────────────────────────────────────────────┐
│              Jira Cloud/Server               │
│        (Your sprint data source)             │
└──────────────────────────────────────────────┘
```

### Component Architecture

**Content Script (content.js)**
- Runs on Jira pages only
- Main class: `SprintSynapseProfessional`
- Checks AI capabilities on load
- Manages UI interactions
- Handles data processing

**AI Integration Layer**
- `tryPromptAPI()` - Custom analysis
- `trySummarizerAPI()` - Key insights
- `tryWriterAPI()` - Email generation
- Fallback cascade for reliability

**UI Components**
- Modal forms with drag support
- Results display with syntax highlighting
- Export options dialog
- Toast notifications

### Data Flow

```
User Input → AI Processing → Results Display → Export
    ↓            ↓               ↓              ↓
Sprint Data  Prompt/Summarize  Formatted     Copy/PDF/
             /Write APIs       Report        Email
```

### File Structure

```
sprintsynapse/
├── manifest.json          # Extension configuration
├── service-worker.js
├── content.js            # Main extension logic
├── popup.html            
├── popup.js             
├── icons/                # Extension icons
│   ├── icon25.png
│   └── icon125.png
└── README.md             # Documentation
```

### Key Functions

| Function | Purpose | AI API Used |
|----------|---------|-------------|
| `generateSummary()` | Creates sprint analysis | Prompt API → Summarizer |
| `generateStatusUpdate()` | Creates status emails | Writer API → Prompt |
| `generateBurnDownChart()` | ASCII burn-down visualization | Template-based |
| `generateVelocityChart()` | Historical velocity chart | Template-based |
| `exportToPDF()` | Generates PDF reports | Browser print API |
| `exportToCSV()` | Creates CSV data export | Native JavaScript |

## Privacy & Security

### Privacy Guarantees

**Your Data Stays Local**
- All processing happens in your browser
- Chrome's AI runs on-device (Gemini Nano model)
- No external API calls for AI processing
- No telemetry or analytics collection

**No Data Storage**
- Extension doesn't store sprint data
- No localStorage or sessionStorage usage
- No cookies or tracking
- Data exists only during session

### Security Features

**Secure by Design**
- Read-only access to Jira pages
- No permission to modify Jira data
- Standard Chrome extension sandboxing
- Content Security Policy enforced

**Minimal Permissions**

```json
{
  "permissions": [
    "activeTab"  // Only to detect Jira pages
  ],
  "host_permissions": [
    "*://*.atlassian.net/*",  // Jira Cloud
    "*://*/jira/*"            // Jira Server
  ]
}
```

**What We DON'T Have Access To:**
- Your browsing history
- Your passwords or credentials
- Other tabs or windows
- Your file system
- Your clipboard (except when you explicitly copy)

### Compliance

| Standard | Status | Details |
|----------|--------|---------|
| GDPR | Compliant | No personal data collection |
| CCPA | Compliant | No data sale or sharing |
| SOC 2 | N/A | No cloud infrastructure |
| HIPAA | N/A | No healthcare data processing |

### Data Processing Transparency

**What the extension sees:**
- Sprint numbers you manually enter
- Generated reports (created locally)
- Your interaction with the UI

**What the extension does NOT see:**
- Your Jira credentials
- Other Jira data beyond what you enter
- Your team members' information
- Historical sprint data (unless you enter it)

## Troubleshooting

### Common Issues

#### "Chrome Built-in AI not available"

**Cause:** AI model not downloaded or flags not enabled

**Solution:**
1. Check Chrome version: `chrome://version/` (need 131+)
2. Verify flags are enabled: `chrome://flags/`
3. Wait 10 minutes after enabling flags (model downloads in background)
4. Check in DevTools: `await ai.languageModel.capabilities()`
5. Expected result: `{ available: "readily" }`

**Still not working?**
- Restart Chrome completely
- Check internet connection (needed for initial model download)
- Verify you have at least 5GB free disk space
- Try clearing Chrome cache: `chrome://settings/clearBrowserData`

#### "This feature only works on Jira pages"

**Cause:** Extension detects you're not on a Jira page

**Solution:**
- Ensure URL contains "jira" or "atlassian"
- Or URL path contains "/browse/" or "/secure/"
- Reload the page
- Try on: `https://[company].atlassian.net/jira/`

**Supported Jira instances:**
- Jira Cloud (atlassian.net)
- Jira Server (self-hosted)
- Jira Data Center
- Non-Jira pages (intentionally blocked)

#### "Form is already open" Warning

**Cause:** You clicked the extension icon twice quickly

**Solution:**
- Look for existing form modal on screen
- Close it with X button or Cancel
- Click extension icon again
- Or refresh the page

#### AI Processing Takes Too Long

**Cause:** AI model is slow or system resources low

**Solution:**
- Check system RAM usage (Task Manager / Activity Monitor)
- Close unnecessary browser tabs
- Wait up to 15 seconds (first AI call is slower)
- If timeout occurs, extension falls back to template

**Performance Tips:**
- 8GB+ RAM recommended
- Close other resource-heavy applications
- First AI call is slower (model loading)
- Subsequent calls are faster

#### Export Features Not Working

**PDF Export Issues:**
- Ensure pop-ups are allowed for current site
- Check browser's print functionality: Ctrl+P
- Try different browser profile

**CSV Export Issues:**
- Check download folder permissions
- Verify browser allows automatic downloads
- Look in Downloads folder for file

**Email Integration Issues:**
- Ensure Gmail/Outlook is signed in
- Check pop-up blocker settings
- Verify mailto: links are allowed

### Debug Mode

**Enable detailed logging:**
1. Open DevTools (F12)
2. Go to Console tab
3. Look for SprintSynapse messages
4. Check for errors (red text)

**Useful Console Commands:**

```javascript
// Check AI capabilities
window.sprintSynapse.aiCapabilities

// Test AI availability
await ai.languageModel.capabilities()
await ai.summarizer.capabilities()
await ai.writer.capabilities()

// Verify extension loaded
window.sprintSynapse
```

**Expected Console Output:**

```
SprintSynapse AI - Enhanced Edition with Chrome Built-in AI Support
SprintSynapse Professional initialized
Prompt API available: true
Summarizer API available: true
Writer API available: true
AI Capabilities: {summarizer: true, writer: true, prompt: true}
SprintSynapse Professional - Chrome Built-in AI Ready!
```

### Where to Get Help:

- **GitHub Issues:** Report a bug
- **Documentation:** This page

**When Reporting Issues, Include:**
- Chrome version: `chrome://version/`
- Extension version: `chrome://extensions/`
- Console errors (screenshot)
- Steps to reproduce
- Expected vs. actual behavior

## Developer Documentation

### For Developers

**Building from Source**

```bash
# Clone repository
git clone https://github.com/yourrepo/sprintsynapse.git
cd sprintsynapse

# No build step needed - pure vanilla JavaScript
# Just load the extension in Chrome

# For development
1. Make changes to content.js
2. Go to chrome://extensions/
3. Click reload icon on SprintSynapse card
4. Test changes on Jira page
```

### Extension Structure

**manifest.json:**

```json
{
  "manifest_version": 3,
  "name": "SprintSynapse",
  "version": "1.0.0",
  "description": "AI-powered sprint analytics for Jira",
  "permissions": ["activeTab"],
  "content_scripts": [{
    "matches": [
      "*://*.atlassian.net/*",
      "*://*/jira/*"
    ],
    "js": ["content.js"]
  }],
  "icons": {
    "25": "icons/icon25.png",
    "125": "icons/icon125.png"
  }
}
```

**Key Classes:**

```javascript
class SprintSynapseProfessional {
  constructor() {
    this.aiCapabilities = {
      summarizer: false,
      writer: false,
      prompt: false,
      rewriter: false
    };
  }

  async initialize() {
    await this.checkAICapabilities();
  }

  async generateSummary() { /* ... */ }
  async generateStatusUpdate() { /* ... */ }

  // AI API wrappers
  async tryPromptAPI(sprintData, type) { /* ... */ }
  async trySummarizerAPI(sprintData) { /* ... */ }
  async tryWriterAPI(sprintData) { /* ... */ }
}
```

### Chrome AI API Examples

**Prompt API Usage:**

```javascript
const session = await ai.languageModel.create({
  systemPrompt: "You are a sprint analyst..."
});
const result = await session.prompt("Analyze this sprint: ...");
await session.destroy(); // Clean up
```

**Summarizer API Usage:**

```javascript
const summarizer = await ai.summarizer.create({
  type: 'key-points',
  format: 'markdown',
  length: 'long'
});
const summary = await summarizer.summarize(longText);
await summarizer.destroy();
```

**Writer API Usage:**

```javascript
const writer = await ai.writer.create({
  tone: 'formal',
  format: 'plain-text',
  length: 'medium'
});
const email = await writer.write(context);
await writer.destroy();
```

### Contributing

**Pull Request Process:**

1. Fork the repository
2. Create feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'Add amazing feature'`
4. Push to branch: `git push origin feature/amazing-feature`
5. Open Pull Request

**Code Style:**
- Use ES6+ features
- Async/await for promises