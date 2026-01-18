# BMT Consulting Jeopardy Games

Interactive Jeopardy-style games to help students study for project management certification exams.

## Games Included

### 1. PMP Jeopardy
For Project Management Professional exam preparation
- **Files**: `index.html`, `pmp-jeopardy.jsx`

### 2. CAPM Jeopardy
For Certified Associate in Project Management exam preparation
- **Files**: `capm-jeopardy.html`, `capm-jeopardy.jsx`

## Features

- 6 categories covering key exam topics
- 5 difficulty levels per category ($200 - $1000)
- Score tracking for two teams
- Interactive question/answer system
- BMT Consulting branding
- Responsive design for mobile and desktop

## How to Use

### Option 1: Open Locally
Simply open any `.html` file in your web browser (Chrome, Firefox, Safari, Edge).

### Option 2: Deploy to Netlify

#### Method A: Drag and Drop (Easiest)
1. Go to [https://app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag and drop the HTML file onto the page
3. Your site will be live instantly with a URL like: `https://random-name-12345.netlify.app`
4. (Optional) Customize the URL in the site settings

#### Method B: Deploy from GitHub
1. Create a GitHub account if you don't have one
2. Create a new repository
3. Upload the HTML files to the repository
4. Go to [https://app.netlify.com](https://app.netlify.com)
5. Click "Add new site" → "Import an existing project"
6. Connect your GitHub account and select your repository
7. Click "Deploy site"

## Game Instructions

1. Click any dollar amount to reveal a question
2. Read the question aloud or let students read it
3. Click "REVEAL ANSWER" to show the correct response
4. Award points to the team that answered correctly (or deduct for wrong answers)
5. Completed questions are marked with a checkmark

## PMP Categories

1. **Process Groups** - Initiating, Planning, Executing, Monitoring & Controlling, Closing
2. **Agile & Scrum** - Sprints, roles, ceremonies, and values
3. **Risk Management** - Risk strategies, analysis, and planning
4. **Quality Management** - Quality gurus, tools, and concepts
5. **Earned Value** - EV formulas and metrics
6. **Leadership** - Conflict resolution, motivation theories, and leadership styles

## CAPM Categories

1. **Project Integration** - Project charter, change control, project manager role
2. **Scope Management** - Scope statement, WBS, work packages, scope validation
3. **Schedule Management** - Network diagrams, critical path, Gantt charts
4. **Cost Management** - Cost estimating, baselines, fixed vs variable costs
5. **Stakeholder Management** - Stakeholder identification, engagement, power/interest grid
6. **Project Documents** - Issue log, assumption log, risk register, lessons learned

## Customizing Questions

To modify the questions and categories, edit the `categories` array in the JavaScript section of the HTML file (around line 330) or in the React component. Each category has this structure:

```javascript
{
    name: "Category Name",
    questions: [
        { points: 200, question: "Your question here", answer: "What is the answer?" },
        { points: 400, question: "Your question here", answer: "What is the answer?" },
        // ... more questions
    ]
}
```

## Technical Details

- Pure HTML, CSS, and JavaScript (no frameworks required for HTML version)
- React version available for integration into React applications
- Uses Google Fonts (Bebas Neue and Rajdhani)
- Fully responsive design
- Works offline after initial load

## Files Overview

- `index.html` - PMP Jeopardy standalone HTML version
- `pmp-jeopardy.jsx` - PMP Jeopardy React component
- `capm-jeopardy.html` - CAPM Jeopardy standalone HTML version
- `capm-jeopardy.jsx` - CAPM Jeopardy React component

## Branding

Both games feature the BMT Consulting logo and are branded for:
**BMT CONSULTING**
*A Project Management Training and Curriculum Development Company*
*A Disabled Veteran Owned Company*

## License

Created for BMT Consulting. Free to use and modify for educational purposes.
