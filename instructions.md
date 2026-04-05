# Applyr — Build Instructions

You are building **Applyr**, an AI-powered job application command center. It is a personal-use web app that helps the user tailor resumes to job descriptions, generate cover letters, and draft cold outreach messages — all powered by OpenAI's API.

Read this entire document before writing any code. Follow the phases in order. Do not skip ahead.

---

## Table of contents

1. Tech stack and setup
2. Project structure
3. Data models
4. Phase 1 — Scaffold and layout
5. Phase 2 — Profile vault
6. Phase 3 — Resume studio
7. Phase 4 — Tailoring engine
8. Phase 5 — Resume directory
9. Phase 6 — Cover letter lab
10. Phase 7 — Outreach hub
11. Phase 8 — Dashboard
12. AI integration details
13. Export system
14. Design system and UI rules
15. Error handling and edge cases

---

## 1. Tech stack and setup

### Core

- **Framework**: Next.js 14+ with App Router (not Pages Router). Use TypeScript everywhere.
- **Styling**: Tailwind CSS 3.4+. Install and configure shadcn/ui as the component library (use the `npx shadcn@latest init` flow).
- **Icons**: `lucide-react` — import icons individually (e.g., `import { Upload } from "lucide-react"`).
- **State management**: Zustand for global stores. No Redux, no Context API for state.
- **Validation**: Zod for all schemas (API inputs, form data, AI response parsing).

### AI

- **Provider**: OpenAI API via the `openai` npm package.
- **Models**: `gpt-5.4`
- **API key**: Stored in `.env.local` as `OPENAI_API_KEY`. Never exposed to the client. All AI calls go through Next.js API routes (`app/api/ai/...`).

### Document handling

- **Import .docx → HTML**: `mammoth` npm package (server-side or client-side).
- **Export HTML → .docx**: `docx` npm package (the one from `npm install docx`, which is docx-js). Generate .docx files server-side in an API route and return the buffer.
- **Export HTML → .pdf**: `html2pdf.js` (client-side) or `puppeteer` (server-side, heavier). Start with `html2pdf.js` for simplicity.
- **Rich text editing**: `@tiptap/react` with `@tiptap/starter-kit` and `@tiptap/extension-placeholder`. This is the editor used in the resume studio, cover letter editor, and outreach message editor.

### Persistence

- **Database**: IndexedDB via `dexie` (Dexie.js). Zero backend. Everything persists in the browser.
- **File storage**: Blobs stored directly in IndexedDB (Dexie supports this natively).
- **Backup**: Provide a JSON export/import mechanism under settings so the user can back up all their data.

### Other dependencies

- `react-dropzone` — drag-and-drop file uploads
- `date-fns` — date formatting
- `sonner` — toast notifications (already included with shadcn/ui)
- `uuid` — generating unique IDs (or use `crypto.randomUUID()`)
- `diff` — text diffing for the tailoring engine's diff view (the `diff` npm package)

### Initial setup commands

```bash
npx create-next-app@latest applyr --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"
cd applyr
npx shadcn@latest init
# When prompted: style=default, baseColor=slate, cssVariables=yes

# Install shadcn components (install all at once)
npx shadcn@latest add button card dialog dropdown-menu input label textarea tabs badge separator sheet tooltip scroll-area select switch command accordion avatar

# Install other dependencies
npm install openai mammoth docx html2pdf.js @tiptap/react @tiptap/starter-kit @tiptap/extension-placeholder dexie react-dropzone date-fns sonner zustand zod uuid diff lucide-react
npm install -D @types/diff @types/uuid
```

Create `.env.local`:
```
OPENAI_API_KEY=sk-...your-key-here...
```

---

## 2. Project structure

Create this exact directory structure. Every file listed here must exist. Do not rename files or move things around.

```
src/
├── app/
│   ├── layout.tsx              # Root layout: sidebar + providers + Toaster
│   ├── page.tsx                # Dashboard (stats, quick actions, readiness)
│   ├── profile/
│   │   └── page.tsx            # Profile vault
│   ├── resume/
│   │   └── page.tsx            # Resume studio (upload + preview + edit)
│   ├── tailor/
│   │   ├── page.tsx            # Tailoring engine (new tailoring session)
│   │   └── [id]/
│   │       └── page.tsx        # View/edit a specific job application
│   ├── directory/
│   │   └── page.tsx            # All tailored resumes as a card grid
│   ├── outreach/
│   │   └── page.tsx            # Outreach hub (create + log)
│   ├── settings/
│   │   └── page.tsx            # Backup/restore, API key config, preferences
│   └── api/
│       └── ai/
│           ├── tailor/
│           │   └── route.ts    # POST: tailors resume to JD
│           ├── cover-letter/
│           │   └── route.ts    # POST: generates cover letter
│           ├── outreach/
│           │   └── route.ts    # POST: generates cold DM
│           ├── extract-jd/
│           │   └── route.ts    # POST: extracts structured data from JD text
│           ├── vision/
│           │   └── route.ts    # POST: image → text via OpenAI Vision
│           └── suggest-profile/
│               └── route.ts    # POST: AI suggests profile additions
├── components/
│   ├── ui/                     # shadcn components (auto-generated)
│   ├── layout/
│   │   ├── Sidebar.tsx         # App sidebar navigation
│   │   └── PageHeader.tsx      # Reusable page header (title + description + actions)
│   ├── profile/
│   │   ├── ProfileSection.tsx  # Single collapsible profile section
│   │   ├── SkillsEditor.tsx    # Tag input for skills by category
│   │   ├── ExperienceEditor.tsx # Experience entry form
│   │   └── EducationEditor.tsx # Education entry form
│   ├── resume/
│   │   ├── ResumeUploader.tsx  # Dropzone for .docx upload
│   │   ├── ResumePreview.tsx   # Rendered HTML preview of resume
│   │   └── RichTextEditor.tsx  # Tiptap editor wrapper (reused everywhere)
│   ├── tailor/
│   │   ├── JDInput.tsx         # Textarea + image paste for job descriptions
│   │   ├── DiffView.tsx        # Side-by-side diff of original vs tailored
│   │   ├── SkillPills.tsx      # Renders skill/tool pills
│   │   └── TailoringControls.tsx # Accept all / reject all / download
│   ├── directory/
│   │   ├── JobAppCard.tsx      # Single job application card in the grid
│   │   ├── JobAppGrid.tsx      # Grid layout of all job app cards
│   │   └── StatusBadge.tsx     # Application status indicator
│   ├── cover-letter/
│   │   └── CoverLetterModal.tsx # Modal for generating/editing cover letter
│   ├── outreach/
│   │   ├── OutreachForm.tsx    # Target input + channel + instructions
│   │   ├── OutreachPreview.tsx # Generated message preview + copy
│   │   └── OutreachLog.tsx     # History of sent outreach messages
│   └── shared/
│       ├── ExportButtons.tsx   # .docx / .pdf download buttons
│       ├── ImagePasteArea.tsx  # Handles clipboard image paste → base64
│       └── LoadingState.tsx    # Skeleton/spinner for AI calls
├── lib/
│   ├── db.ts                   # Dexie.js database setup + table definitions
│   ├── openai.ts               # OpenAI client initialization
│   ├── prompts.ts              # All AI prompt templates (system + user)
│   ├── schemas.ts              # Zod schemas for all data types
│   ├── mammoth-parse.ts        # .docx → HTML conversion utility
│   ├── docx-export.ts          # HTML → .docx export utility
│   ├── pdf-export.ts           # HTML → .pdf export utility
│   ├── utils.ts                # Helpers: slug generation, date formatting, ID generation
│   └── constants.ts            # App-wide constants (navigation items, default values)
├── stores/
│   ├── useProfileStore.ts      # Zustand store for profile vault
│   ├── useResumeStore.ts       # Zustand store for base resume
│   └── useJobsStore.ts         # Zustand store for job applications
└── types/
    └── index.ts                # All TypeScript interfaces and types
```

---

## 3. Data models

Define these in `src/types/index.ts`. Also create matching Zod schemas in `src/lib/schemas.ts`.

### UserProfile

```typescript
interface UserProfile {
  id: string;
  personalInfo: {
    name: string;
    email: string;
    phone: string;
    location: string;
    linkedinUrl?: string;
    portfolioUrl?: string;
    githubUrl?: string;
  };
  skills: SkillCategory[];
  education: Education[];
  experience: Experience[];
  projects: Project[];
  certifications: Certification[];
  summary: string; // elevator pitch / professional summary
  customFields: { key: string; value: string }[];
  updatedAt: Date;
}

interface SkillCategory {
  id: string;
  category: string; // e.g., "Programming Languages", "Frameworks", "Tools", "Soft Skills"
  items: string[];  // e.g., ["Python", "SQL", "R"]
}

interface Education {
  id: string;
  degree: string;
  institution: string;
  year: string;
  gpa?: string;
  honors?: string;
}

interface Experience {
  id: string;
  company: string;
  role: string;
  startDate: string;
  endDate?: string; // null = "Present"
  bullets: string[];
  order: number; // for drag-and-drop reordering
}

interface Project {
  id: string;
  title: string;
  description: string;
  techStack: string[];
  link?: string;
}

interface Certification {
  id: string;
  name: string;
  issuer: string;
  date: string;
}
```

### BaseResume

```typescript
interface BaseResume {
  id: string;
  fileName: string;
  rawFile: Blob;           // original .docx binary
  htmlContent: string;     // mammoth output (for preview)
  editedHtmlContent: string; // user's edited version (from Tiptap)
  plainText: string;       // stripped text (sent to AI)
  uploadedAt: Date;
  lastEditedAt: Date;
}
```

### JobApplication

```typescript
interface JobApplication {
  id: string;
  title: string;            // auto-generated: "Data Analyst - Python Focus"
  company: string;
  rawJD: string;            // original pasted JD text
  jdImageBase64?: string;   // if pasted as image
  extractedMeta: {
    role: string;
    company: string;
    keySkills: string[];
    requirements: string[];
    niceToHaves: string[];
  };
  skillPills: string[];     // ["Python", "SQL", "Tableau"]
  tailoredResumeHtml: string;
  coverLetter?: {
    html: string;
    tone: "professional" | "conversational" | "enthusiastic";
    customInstructions?: string;
    generatedAt: Date;
  };
  status: "draft" | "ready" | "applied" | "interviewing" | "offered" | "closed";
  createdAt: Date;
  updatedAt: Date;
}
```

### OutreachMessage

```typescript
interface OutreachMessage {
  id: string;
  targetName: string;
  targetTitle: string;
  targetCompany: string;
  targetImageBase64?: string;
  channel: "linkedin" | "email" | "twitter";
  linkedJobId?: string;       // FK to JobApplication
  customInstructions?: string;
  generatedMessage: string;
  emailSubject?: string;       // only for email channel
  createdAt: Date;
}
```

### Dexie setup (`src/lib/db.ts`)

```typescript
import Dexie, { type Table } from "dexie";

class ApplyrDB extends Dexie {
  profile!: Table<UserProfile>;
  baseResume!: Table<BaseResume>;
  jobApplications!: Table<JobApplication>;
  outreachMessages!: Table<OutreachMessage>;

  constructor() {
    super("applyr");
    this.version(1).stores({
      profile: "id",
      baseResume: "id",
      jobApplications: "id, status, createdAt",
      outreachMessages: "id, linkedJobId, createdAt",
    });
  }
}

export const db = new ApplyrDB();
```

---

## 4. Phase 1 — Scaffold and layout

### Root layout (`src/app/layout.tsx`)

- Import global CSS, Tailwind, shadcn styles.
- Render a two-column layout: fixed sidebar on the left (240px wide), main content area on the right.
- The sidebar is always visible on desktop. On mobile, use a Sheet (shadcn) triggered by a hamburger icon.
- Import and render the `<Toaster />` from sonner at the root.
- Wrap children in any necessary providers.

### Sidebar (`src/components/layout/Sidebar.tsx`)

Navigation items (top to bottom):

| Label | Icon (lucide) | Route |
|-------|---------------|-------|
| Dashboard | `LayoutDashboard` | `/` |
| Profile | `User` | `/profile` |
| Resume | `FileText` | `/resume` |
| Tailor | `Scissors` | `/tailor` |
| Directory | `FolderOpen` | `/directory` |
| Outreach | `Send` | `/outreach` |
| Settings | `Settings` | `/settings` |

- Active state: highlight the current route's nav item with a subtle background color and bold text.
- At the top of the sidebar, render the app name "Applyr" in bold, 18px, with a small sparkles icon (`Sparkles` from lucide) next to it.
- At the bottom of the sidebar, render a small "Powered by OpenAI" text in muted color.

### PageHeader (`src/components/layout/PageHeader.tsx`)

Reusable component. Props: `title: string`, `description?: string`, `actions?: ReactNode`. Renders a top bar on each page with the title on the left and optional action buttons on the right.

### Design tokens

Use these Tailwind classes consistently:
- Page background: `bg-background`
- Cards: `bg-card border rounded-lg p-6`
- Muted text: `text-muted-foreground`
- Primary actions: shadcn `<Button>` with default variant
- Destructive actions: shadcn `<Button variant="destructive">`
- Ghost/secondary actions: `<Button variant="ghost">` or `<Button variant="outline">`

---

## 5. Phase 2 — Profile vault (`/profile`)

This is a single-page form with collapsible sections (use shadcn `Accordion`).

### Sections (in order)

1. **Personal information** — Text inputs for: name, email, phone, location, LinkedIn URL, portfolio URL, GitHub URL. All fields auto-save on blur (debounced write to IndexedDB via zustand store).

2. **Professional summary** — A Tiptap rich text editor (or a plain `<Textarea>` — keep it simple). 200-word target. An "AI Suggest" button (with `Sparkles` icon) that sends current profile data to `/api/ai/suggest-profile` and returns a suggested summary.

3. **Skills** — Grouped by category. The user types a category name (e.g., "Programming Languages") and then adds skill tags within it. Use a tag/pill input: the user types a skill, presses Enter, and it appears as a removable pill. Each category is a row. The user can add new categories with a "+" button.

4. **Experience** — A list of experience entries. Each entry has: company (text), role (text), start date (month/year picker or text), end date (month/year or "Present" checkbox), and bullet points (a list of text inputs, each with a "+" to add more and "x" to remove). Entries are reorderable via drag-and-drop (or simple up/down arrow buttons if drag-and-drop is complex). An "Add Experience" button at the bottom.

5. **Education** — Similar list structure. Fields: degree, institution, year, GPA (optional), honors (optional). "Add Education" button.

6. **Projects** — List of projects. Fields: title, description (textarea), tech stack (tag input like skills), link (optional URL). "Add Project" button.

7. **Certifications** — List. Fields: name, issuer, date. "Add Certification" button.

8. **Custom fields** — Key-value pairs. The user adds rows with a "key" input and a "value" input. For anything that doesn't fit above (e.g., "Languages spoken: English, Urdu, Arabic").

### Behavior

- All changes auto-save to IndexedDB (via the zustand store, which syncs to Dexie).
- Show a small "Saved" indicator (a check icon that fades in and out) whenever data is persisted.
- The "AI Suggest" button on the summary section calls the API and streams back suggestions. The user can accept or dismiss.
- Add a "Import from resume" button at the top of the profile page. When clicked, it reads the base resume's plain text (if one exists), sends it to the AI, and pre-fills the profile sections with extracted data. This is a one-time convenience action. Show a confirmation dialog before overwriting existing data.

### Zustand store (`src/stores/useProfileStore.ts`)

```typescript
interface ProfileStore {
  profile: UserProfile | null;
  isLoading: boolean;
  loadProfile: () => Promise<void>;
  updateProfile: (updates: Partial<UserProfile>) => Promise<void>;
  updatePersonalInfo: (info: Partial<UserProfile["personalInfo"]>) => Promise<void>;
  addSkillCategory: (category: string) => Promise<void>;
  addSkillToCategory: (categoryId: string, skill: string) => Promise<void>;
  removeSkillFromCategory: (categoryId: string, skill: string) => Promise<void>;
  addExperience: (exp: Experience) => Promise<void>;
  updateExperience: (id: string, updates: Partial<Experience>) => Promise<void>;
  removeExperience: (id: string) => Promise<void>;
  // ... similar for education, projects, certifications
}
```

Each mutation writes to IndexedDB immediately after updating the zustand state.

---

## 6. Phase 3 — Resume studio (`/resume`)

### Layout

Two-column split layout (resizable if possible, otherwise 50/50):

- **Left pane**: Resume preview — rendered HTML from mammoth output. Read-only visual preview styled to look like a document (white background, page margins, drop shadow). Scrollable.
- **Right pane**: Tiptap editor loaded with the same HTML content. The user can edit the resume text here. Changes update `editedHtmlContent` in the store (not `htmlContent` — that stays as the original mammoth output for reference).

### Upload flow

- If no base resume exists, show a centered upload area with:
  - A large dashed-border drop zone (use `react-dropzone`).
  - Icon: `Upload` from lucide.
  - Text: "Drop your resume here or click to upload"
  - Subtext: "Supports .docx files"
  - Accept only `.docx` files. Reject all others with a toast error.
- On upload:
  1. Read the file as an ArrayBuffer.
  2. Convert to HTML using `mammoth.convertToHtml()`. Store the HTML result.
  3. Extract plain text using `mammoth.extractRawText()`. Store the plain text.
  4. Store the raw file as a Blob.
  5. Save all of this to IndexedDB as a `BaseResume` record.
  6. Switch to the split-pane view.

### Replacing the resume

- If a resume already exists, show a small "Replace resume" button (with `RefreshCw` icon) in the page header actions area. Clicking it opens a confirmation dialog: "This will replace your current base resume. Your tailored resumes will not be affected. Continue?" On confirm, the upload flow runs again and overwrites the existing record.

### Tiptap editor (`src/components/resume/RichTextEditor.tsx`)

This component is reused in multiple places (resume editing, cover letter editing). Build it as a generic wrapper:

```typescript
interface RichTextEditorProps {
  content: string;           // HTML content
  onChange: (html: string) => void;
  editable?: boolean;        // default true
  placeholder?: string;
}
```

Include a minimal toolbar: Bold, Italic, Underline, Bullet List, Ordered List, Heading (dropdown for H1-H3). Style the toolbar with shadcn buttons (ghost variant, small size).

### Zustand store (`src/stores/useResumeStore.ts`)

```typescript
interface ResumeStore {
  baseResume: BaseResume | null;
  isLoading: boolean;
  loadResume: () => Promise<void>;
  uploadResume: (file: File) => Promise<void>;
  updateEditedContent: (html: string) => Promise<void>;
  deleteResume: () => Promise<void>;
  getPlainText: () => string; // returns editedHtmlContent stripped of tags, or plainText
}
```

---

## 7. Phase 4 — Tailoring engine (`/tailor`)

This is the core feature. Get it right.

### Layout

Three-pane layout, but the panes appear sequentially as the user progresses:

**Step 1 — JD Input (full width initially):**

- A large textarea for pasting job descriptions. Placeholder text: "Paste the job description here..."
- Below the textarea, a section labeled "Or paste a screenshot" with a dashed-border area that accepts pasted images from the clipboard.
- Image paste handling: Listen for the `paste` event on the image area. If the clipboard contains an image, capture it as base64, display a small thumbnail, and send it to `/api/ai/vision` to extract text. Replace the textarea content with the extracted text. Show a loading spinner during extraction.
- A prominent "Tailor my resume" button (with `Sparkles` icon). Disabled if textarea is empty and no image is pasted. Also disabled if no base resume is uploaded (show a tooltip: "Upload a base resume first").

**Step 2 — Processing (replaces step 1 content):**

- Show a loading state: skeleton UI or a progress indicator with steps:
  1. "Analyzing job description..."
  2. "Matching your skills..."
  3. "Tailoring resume..."
- The API call happens here. Send to `/api/ai/tailor`.

**Step 3 — Review (three columns):**

- **Left column (30%)**: The original base resume (read-only HTML preview). Label: "Original".
- **Center column (40%)**: The tailored resume in a Tiptap editor. The user can make final edits. Label: "Tailored".
- **Right column (30%)**: Metadata panel:
  - Auto-generated title (editable text input). Format: "[Role] - [Focus Area] Resume". Example: "Data Analyst - Python Focus".
  - Company name (editable).
  - Skill pills: rendered as a row of colored badges. These come from the AI response. The user can remove pills by clicking the "x" on each, or add more by typing.
  - Status dropdown (default: "draft").
  - "Save to directory" button (primary, with `Check` icon).
  - "Download .docx" button (outline, with `Download` icon).
  - "Download .pdf" button (outline, with `Download` icon).

### Diff view (`src/components/tailor/DiffView.tsx`)

Optional enhancement: instead of showing original and tailored side by side, show a unified diff where additions are highlighted green and removals are highlighted red. Use the `diff` npm package to compute word-level diffs between `baseResume.plainText` and the tailored resume's plain text. Render inline with styled `<span>` elements. However, start with the simpler three-column layout described above and add the diff view as a toggle option ("Show changes" toggle).

### Saving to directory

When the user clicks "Save to directory":
1. Create a `JobApplication` record with all the data.
2. Store the raw JD text and any JD image.
3. Store the tailored resume HTML.
4. Store the extracted metadata and skill pills.
5. Set status to "ready".
6. Navigate to `/directory` or show a success toast with a link to the new entry.

### After saving

The user is taken back to a clean tailoring page, ready for the next JD. The saved application appears in the directory.

---

## 8. Phase 5 — Resume directory (`/directory`)

### Layout

- **Page header**: Title "Resume directory", description "All your tailored resumes in one place."
- **Filters bar**: A row of filter controls:
  - Status filter: dropdown or pill toggle for "All", "Draft", "Ready", "Applied", "Interviewing", "Offered", "Closed".
  - Search: text input to search by title or company name.
  - Sort: dropdown for "Newest first", "Oldest first", "Company A-Z".
- **Grid**: Responsive card grid (3 columns on large screens, 2 on medium, 1 on small).

### Job application card (`src/components/directory/JobAppCard.tsx`)

Each card shows:
- **Title** (bold, 16px): e.g., "Data Analyst - Python Focus"
- **Company** (muted text): e.g., "Acme Corp"
- **Date** (muted, small): "Created Mar 15, 2026"
- **Skill pills**: A row of small colored badges (max 5 visible, "+N more" if overflow).
- **Status badge**: Colored badge in top-right corner (green for ready, blue for applied, amber for interviewing, etc.)
- **Actions row** (bottom of card):
  - "View" button → navigates to `/tailor/[id]`
  - "Cover letter" button (with `FileText` icon) → opens `CoverLetterModal`
  - Three-dot menu (`MoreHorizontal` icon) with: "Download .docx", "Download .pdf", "Change status", "Delete"

### Detail view (`/tailor/[id]`)

When viewing a specific job application:
- Same three-column layout as the tailoring engine's Step 3, but loaded with saved data.
- The tailored resume is editable (Tiptap). Changes are saved back to the record.
- The raw JD is shown in a collapsible section below the metadata panel.
- Cover letter section (if generated): shown below the resume preview.
- "Generate cover letter" button if none exists yet.

---

## 9. Phase 6 — Cover letter lab

This is not a standalone page. It is a modal (`CoverLetterModal.tsx`) that can be triggered from:
1. A job application card in the directory ("Cover letter" button).
2. The detail view of a job application.
3. The tailoring engine after saving (optional quick action).

### Modal flow

**Step 1 — Configuration** (shown briefly, user can skip):
- Tone selector: Three radio buttons or a shadcn `Select`:
  - "Professional" (default) — formal, polished
  - "Conversational" — warm, personable
  - "Enthusiastic" — energetic, passionate
- Length selector: Three options:
  - "Concise" — 150-200 words
  - "Standard" (default) — 250-350 words
  - "Detailed" — 400-500 words
- Custom instructions textarea (optional): "Any specific points to mention?" Placeholder: "e.g., Mention my experience with their specific tech stack..."
- "Generate" button (with `Sparkles` icon).

**Step 2 — Loading**:
- Skeleton UI while the AI generates.

**Step 3 — Output**:
- Tiptap editor with the generated cover letter. Fully editable.
- "Regenerate" button (with `RefreshCw` icon) — goes back to step 1 with the same settings.
- "Download .docx" and "Download .pdf" buttons.
- "Save" button — saves the cover letter to the job application record and closes the modal.

### API call

POST to `/api/ai/cover-letter` with:
- `tailoredResumeHtml` (the tailored resume for this job)
- `rawJD` (the original job description)
- `profileData` (the user's profile vault data, serialized)
- `tone` ("professional" | "conversational" | "enthusiastic")
- `length` ("concise" | "standard" | "detailed")
- `customInstructions` (optional string)

---

## 10. Phase 7 — Outreach hub (`/outreach`)

### Layout

Two sections on one page:

**Top section — New outreach** (card with form):

1. **Target information**:
   - Text inputs: Name, Title, Company.
   - OR: An image paste area labeled "Paste a screenshot of their profile". When an image is pasted, send to `/api/ai/vision` to extract name, title, company. Auto-fill the text inputs with the extracted data. Show the pasted image as a small thumbnail.

2. **Channel selector**: Three toggle buttons (use shadcn `Tabs` or radio group styled as pills):
   - `Linkedin` icon + "LinkedIn" (default, 300 char max)
   - `Mail` icon + "Email" (full format, includes subject line)
   - `Twitter` icon + "Twitter/X" (280 char max)

3. **Link to job application** (optional): A dropdown/combobox that lists all job applications from the directory. If selected, the AI receives the related JD and tailored resume as additional context.

4. **Custom instructions** (optional): Textarea. Placeholder: "e.g., Mention our shared alma mater, reference their recent blog post..."

5. **"Generate message" button** (with `Sparkles` icon).

**Output area** (appears below the form after generation):
- The generated message displayed in a styled card.
- If email channel: show a "Subject" field above the message body.
- Character count shown below (with color coding: green if under limit, red if over).
- "Copy to clipboard" button (with `Copy` icon). On click, copy the message text and show a toast: "Copied to clipboard".
- "Regenerate" button.
- "Save to log" button — saves to the outreach messages table and clears the form.

**Bottom section — Outreach log**:
- A table or list of all past outreach messages.
- Columns: Target name, Company, Channel (icon), Date, Actions (view/copy/delete).
- Clicking a row expands it to show the full message text.
- "Clear all" button with confirmation dialog.

---

## 11. Phase 8 — Dashboard (`/`)

The landing page. Shows the user's readiness status and quick actions.

### Content

1. **Readiness checklist** (card at the top):
   - Three items, each with a green check or gray circle:
     - "Profile completed" — green if at least name, email, 1 skill category, and 1 experience entry exist.
     - "Base resume uploaded" — green if a BaseResume record exists.
     - "First resume tailored" — green if at least 1 JobApplication exists.
   - Below the checklist, a CTA button for the first incomplete item (e.g., "Complete your profile →").

2. **Stats cards** (row of 3-4 metric cards):
   - "Tailored resumes" — count of JobApplications.
   - "Cover letters" — count of JobApplications where `coverLetter` is not null.
   - "Outreach sent" — count of OutreachMessages.
   - "Applications" — count of JobApplications with status "applied" or beyond.

3. **Recent activity** (card):
   - List of the 5 most recently created/updated job applications, each as a compact row showing title, company, status badge, and date. Clicking navigates to `/tailor/[id]`.

4. **Quick actions** (row of buttons):
   - "Tailor a resume" → `/tailor`
   - "Upload resume" → `/resume`
   - "Send outreach" → `/outreach`

---

## 12. AI integration details

### OpenAI client (`src/lib/openai.ts`)

```typescript
import OpenAI from "openai";

export const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});
```

Only import this in server-side code (API routes). Never import in client components.

### Prompt templates (`src/lib/prompts.ts`)

Every prompt template is a function that takes typed parameters and returns `{ system: string, user: string }`. This file is the single source of truth for all prompts.

#### Resume tailoring prompt

```typescript
export function buildTailorPrompt(params: {
  baseResumePlainText: string;
  profileData: UserProfile;
  jobDescription: string;
}): { system: string; user: string } {
  return {
    system: `You are an expert resume writer and career coach. Your job is to tailor a resume to match a specific job description while maintaining honesty — never fabricate experience or skills the candidate doesn't have.

Rules:
- Reorder and emphasize existing experience to match the JD's priorities.
- Adjust wording of bullet points to use keywords from the JD where truthful.
- If the candidate has a skill mentioned in the JD, make sure it's prominent.
- If the candidate lacks a required skill, do NOT add it. Instead, emphasize transferable skills.
- Keep the resume format and structure similar to the original.
- Output must be clean HTML suitable for rendering and export.

You must also return structured metadata about the tailoring.

Respond ONLY with a JSON object (no markdown fences, no preamble) in this exact shape:
{
  "title": "string — auto-generated title in format: [Role] - [Focus Area]",
  "company": "string — company name from JD",
  "skillPills": ["string array — 4-8 key hard skills/tools required by this job"],
  "tailoredResumeHtml": "string — the full tailored resume as clean HTML",
  "extractedMeta": {
    "role": "string — job title",
    "company": "string",
    "keySkills": ["string array"],
    "requirements": ["string array — key requirements from JD"],
    "niceToHaves": ["string array — nice-to-haves from JD"]
  }
}

The "title" field must be unique and descriptive. Format: "[Job Title] - [Primary Focus/Tool]". Examples: "Data Analyst - Python Focus", "Frontend Engineer - React & TypeScript", "Marketing Manager - B2B SaaS". Each title should be distinct even for similar roles — differentiate by focus area, tool, or company context.

The "skillPills" should be the 4-8 most critical hard skills, tools, or technologies the job demands. These will be displayed as visual tags on the resume card.`,

    user: `Here is the candidate's profile data:
<profile>
${JSON.stringify(params.profileData, null, 2)}
</profile>

Here is their current base resume:
<resume>
${params.baseResumePlainText}
</resume>

Here is the job description to tailor for:
<job_description>
${params.jobDescription}
</job_description>

Tailor the resume to this job description. Return the JSON response.`,
  };
}
```

#### Cover letter prompt

```typescript
export function buildCoverLetterPrompt(params: {
  tailoredResumeHtml: string;
  rawJD: string;
  profileData: UserProfile;
  tone: "professional" | "conversational" | "enthusiastic";
  length: "concise" | "standard" | "detailed";
  customInstructions?: string;
}): { system: string; user: string } {

  const wordCounts = { concise: "150-200", standard: "250-350", detailed: "400-500" };
  const toneDescriptions = {
    professional: "Formal, polished, and business-appropriate. Confident but not arrogant.",
    conversational: "Warm and personable while remaining professional. Show personality.",
    enthusiastic: "Energetic, passionate, and excited about the opportunity. Still professional.",
  };

  return {
    system: `You are an expert cover letter writer. Write a cover letter for a job application.

Tone: ${toneDescriptions[params.tone]}
Length: ${wordCounts[params.length]} words.

Structure:
- Greeting (use "Dear Hiring Manager" if no specific name is available)
- Opening paragraph: Hook — why this role and company excite the candidate
- Body paragraph(s): Connect the candidate's specific experience to the job requirements. Use concrete examples, not generic claims.
- Closing paragraph: Call to action, express eagerness for next steps
- Sign-off

Rules:
- Never fabricate experience.
- Reference specific requirements from the job description.
- Draw from the candidate's actual experience in their resume and profile.
- Output clean HTML (paragraphs, no headers needed).
- Do NOT include the candidate's address or date header — just the letter body.
${params.customInstructions ? `\nAdditional instructions from the user: ${params.customInstructions}` : ""}

Respond with ONLY the HTML of the cover letter. No JSON wrapping, no markdown fences.`,

    user: `Candidate profile:
<profile>
${JSON.stringify(params.profileData, null, 2)}
</profile>

Tailored resume:
<resume>
${params.tailoredResumeHtml}
</resume>

Job description:
<job_description>
${params.rawJD}
</job_description>

Write the cover letter.`,
  };
}
```

#### Cold outreach prompt

```typescript
export function buildOutreachPrompt(params: {
  targetName: string;
  targetTitle: string;
  targetCompany: string;
  channel: "linkedin" | "email" | "twitter";
  profileData: UserProfile;
  linkedJob?: { rawJD: string; tailoredResumeHtml: string };
  customInstructions?: string;
}): { system: string; user: string } {

  const channelRules = {
    linkedin: "LinkedIn DM. Max 300 characters. No subject line. Casual-professional tone. Short and direct.",
    email: "Cold email. Include a subject line. 100-200 words. Professional but warm. Structure: subject, greeting, hook, value prop, ask, sign-off.",
    twitter: "Twitter/X DM. Max 280 characters. Very concise. Conversational tone. One clear ask.",
  };

  const responseFormat = params.channel === "email"
    ? `Respond with JSON: { "subject": "string", "body": "string (HTML)" }`
    : `Respond with the message text only. No JSON, no markdown fences.`;

  return {
    system: `You are a networking and cold outreach expert. Write a message to a professional.

Channel: ${channelRules[params.channel]}

Rules:
- No generic flattery ("I came across your amazing profile...").
- Lead with a shared connection, mutual interest, or specific value you can offer.
- Be specific about why you're reaching out to THIS person (their role, company, work).
- One clear, low-friction ask (a 15-min call, a quick question, advice on something specific).
- Sound like a real human, not a template.
${params.customInstructions ? `\nUser's custom instructions: ${params.customInstructions}` : ""}

${responseFormat}`,

    user: `About the sender:
<profile>
${JSON.stringify(params.profileData, null, 2)}
</profile>

Target:
Name: ${params.targetName}
Title: ${params.targetTitle}
Company: ${params.targetCompany}

${params.linkedJob ? `Related job application:
<job_description>
${params.linkedJob.rawJD}
</job_description>` : "No specific job linked."}

Write the outreach message.`,
  };
}
```

#### Vision (image to text) prompt

```typescript
export function buildVisionPrompt(context: "jd" | "profile"): { system: string } {
  if (context === "jd") {
    return {
      system: "Extract ALL text from this image of a job description. Return the complete text exactly as it appears, preserving structure (headings, bullet points, paragraphs). Output plain text only.",
    };
  }
  return {
    system: `Extract the person's professional information from this image. Return JSON:
{ "name": "string", "title": "string", "company": "string" }
No markdown fences. JSON only.`,
  };
}
```

### API route patterns

All API routes follow the same pattern:

```typescript
// src/app/api/ai/tailor/route.ts
import { NextResponse } from "next/server";
import { openai } from "@/lib/openai";
import { buildTailorPrompt } from "@/lib/prompts";
import { z } from "zod";

const RequestSchema = z.object({
  baseResumePlainText: z.string().min(1),
  profileData: z.any(), // or use the full UserProfile Zod schema
  jobDescription: z.string().min(1),
});

export async function POST(request: Request) {
  try {
    const body = await request.json();
    const parsed = RequestSchema.parse(body);
    const { system, user } = buildTailorPrompt(parsed);

    const response = await openai.chat.completions.create({
      model: "gpt-4o",
      messages: [
        { role: "system", content: system },
        { role: "user", content: user },
      ],
      temperature: 0.7,
      max_tokens: 4096,
    });

    const content = response.choices[0]?.message?.content;
    if (!content) throw new Error("Empty response from OpenAI");

    // Parse JSON response (strip markdown fences if present)
    const cleaned = content.replace(/```json\n?|```\n?/g, "").trim();
    const result = JSON.parse(cleaned);

    return NextResponse.json(result);
  } catch (error: any) {
    console.error("Tailor API error:", error);
    return NextResponse.json(
      { error: error.message || "Failed to tailor resume" },
      { status: 500 }
    );
  }
}
```

For the vision endpoint, use the OpenAI Vision API:

```typescript
// src/app/api/ai/vision/route.ts
const response = await openai.chat.completions.create({
  model: "gpt-4o",
  messages: [
    { role: "system", content: buildVisionPrompt(context).system },
    {
      role: "user",
      content: [
        {
          type: "image_url",
          image_url: { url: `data:image/png;base64,${imageBase64}` },
        },
      ],
    },
  ],
  max_tokens: 2048,
});
```

---

## 13. Export system

### .docx export (`src/lib/docx-export.ts`)

Use the `docx` npm package to generate .docx files from HTML content. Since `docx` works with its own document model (not raw HTML), you need to convert the HTML to docx elements. The simplest approach:

1. Parse the HTML string into a DOM tree (use `jsdom` or `cheerio` on the server, or `DOMParser` on the client).
2. Walk the DOM tree and create `Paragraph`, `TextRun`, `Table`, etc. elements from the `docx` library.
3. Handle: `<p>`, `<h1>`-`<h3>`, `<strong>`, `<em>`, `<ul>`, `<ol>`, `<li>`, `<a>`, `<br>`.
4. Generate the buffer with `Packer.toBuffer(doc)`.
5. Return the buffer for download.

Create an API route at `src/app/api/export/docx/route.ts` that accepts HTML content and returns a .docx file as a downloadable blob.

Alternatively, do the conversion client-side using `DOMParser` and trigger a download with `URL.createObjectURL(blob)` and a hidden `<a>` element click.

### .pdf export (`src/lib/pdf-export.ts`)

Use `html2pdf.js` on the client:

```typescript
import html2pdf from "html2pdf.js";

export async function exportToPdf(htmlContent: string, fileName: string) {
  const element = document.createElement("div");
  element.innerHTML = htmlContent;
  element.style.padding = "40px";
  element.style.fontFamily = "Arial, sans-serif";
  element.style.fontSize = "11pt";
  element.style.lineHeight = "1.5";
  document.body.appendChild(element);

  await html2pdf()
    .set({
      margin: [0.75, 0.75, 0.75, 0.75],
      filename: `${fileName}.pdf`,
      image: { type: "jpeg", quality: 0.98 },
      html2canvas: { scale: 2 },
      jsPDF: { unit: "in", format: "letter", orientation: "portrait" },
    })
    .from(element)
    .save();

  document.body.removeChild(element);
}
```

### ExportButtons component (`src/components/shared/ExportButtons.tsx`)

```typescript
interface ExportButtonsProps {
  htmlContent: string;
  fileName: string; // e.g., "Data_Analyst_Python_Focus_Resume"
}
```

Renders two buttons side by side: "Download .docx" and "Download .pdf". Both trigger the respective export function. The file name is slugified from the job application title.

---

## 14. Design system and UI rules

### General

- Use shadcn/ui components for all form elements, buttons, cards, dialogs, tooltips, etc. Do not build custom versions of things shadcn already provides.
- Use Tailwind for layout and spacing. Do not write custom CSS except for the Tiptap editor styling.
- Keep the color scheme neutral (slate/gray base from shadcn defaults). The only strong colors should be:
  - Skill pills (use a rotation of soft colors: blue, green, purple, amber, teal, coral — assign based on hash of the skill name so the same skill always gets the same color).
  - Status badges (consistent per status: draft=gray, ready=green, applied=blue, interviewing=amber, offered=emerald, closed=red).
- Dark mode: shadcn/ui handles this. Add a theme toggle in the sidebar footer or settings page using `next-themes`.

### Typography

- Use the default shadcn font stack (Inter or the system font).
- Page titles: `text-2xl font-semibold`
- Section headers: `text-lg font-medium`
- Body text: `text-sm` (14px) for most content
- Muted/secondary text: `text-sm text-muted-foreground`

### Spacing

- Page padding: `p-6` on the main content area
- Card padding: `p-6`
- Section gaps: `space-y-6` between major sections
- Form field gaps: `space-y-4` between fields

### Loading states

- Use skeleton loaders (shadcn `Skeleton` component) for content that's being loaded.
- Use a small inline spinner (lucide `Loader2` with `animate-spin`) for buttons that are processing.
- All AI-powered buttons show a loading state and are disabled during the API call.

### Toast notifications

Use `sonner` (already installed with shadcn). Import `toast` from `sonner`.
- Success: `toast.success("Resume saved to directory")`
- Error: `toast.error("Failed to generate cover letter")`
- Info: `toast.info("Copied to clipboard")`

### Empty states

Every list/grid that could be empty must have an empty state:
- Centered icon (large, muted color)
- Heading: what's missing
- Description: what the user should do
- CTA button to the relevant action

Examples:
- Directory empty: `FolderOpen` icon, "No tailored resumes yet", "Tailor your first resume by pasting a job description.", button "Tailor a resume →"
- Outreach log empty: `Send` icon, "No outreach messages yet", "Generate your first cold outreach message above."

---

## 15. Error handling and edge cases

### API errors

- If any OpenAI API call fails, show a toast error with a human-readable message. Do not show raw error objects.
- If the API key is missing or invalid, show a persistent banner at the top of the app: "OpenAI API key not configured. Add it in Settings to enable AI features."
- Rate limiting: If OpenAI returns a 429, show: "AI is busy. Please try again in a few seconds."

### Data validation

- All form data is validated with Zod before being saved to IndexedDB.
- The JD input must have at least 50 characters before the "Tailor" button becomes active.
- File uploads validate the file type (only .docx) and size (max 10MB).

### Browser storage

- On first load, check if IndexedDB is available. If not (rare), show an error page explaining that the app requires a modern browser.
- Warn the user that clearing browser data will delete all their information. Add a backup/restore feature in Settings.

### Settings page (`/settings`)

- **API key**: An input field for the OpenAI API key. Store it in localStorage (NOT IndexedDB — it's accessed by API routes via env vars, so this is for a future enhancement where the key is sent from the client). For now, display the current env var status (configured / not configured) and instruct the user to set it in `.env.local`.
- **Data management**:
  - "Export all data" button: Exports all IndexedDB data as a JSON file.
  - "Import data" button: Upload a JSON file to restore.
  - "Clear all data" button (destructive): Confirmation dialog, then wipes all IndexedDB tables.
- **Theme toggle**: Light / Dark / System.

---

## Build order checklist

Follow this order strictly. Do not skip ahead. Each phase should be fully functional before moving to the next.

- [ ] Phase 1: Next.js scaffold, Tailwind, shadcn, sidebar, layout, routing
- [ ] Phase 2: Profile vault — all sections, auto-save, skill tag input
- [ ] Phase 3: Resume studio — upload .docx, mammoth parse, preview, Tiptap editor
- [ ] Phase 4: Tailoring engine — JD input, image paste, API call, review pane, save
- [ ] Phase 5: Resume directory — card grid, filters, status management, detail view
- [ ] Phase 6: Cover letter lab — modal, tone/length controls, generation, editing, export
- [ ] Phase 7: Outreach hub — form, channel selection, image paste for profiles, generation, log
- [ ] Phase 8: Dashboard — readiness checklist, stats, recent activity, quick actions
- [ ] Phase 9: Export system — .docx and .pdf download for resumes and cover letters
- [ ] Phase 10: Settings — theme toggle, data backup/restore
- [ ] Phase 11: Polish — empty states, loading states, error handling, responsive design

---

## Non-functional requirements

- **Performance**: IndexedDB reads should be fast. Use zustand's `getState()` for synchronous access where possible. Lazy-load heavy components (Tiptap editor, diff view) with `next/dynamic`.
- **Accessibility**: Use semantic HTML. All interactive elements must be keyboard-accessible. Form fields must have labels. Use `aria-label` on icon-only buttons.
- **Responsive**: The app must work on desktop (primary) and tablet. Mobile is a nice-to-have but not required for v1. The sidebar collapses to a hamburger menu on screens under 768px.
- **Security**: The OpenAI API key never leaves the server. All AI calls go through API routes. No secrets in client-side code.

---

## What NOT to build

- **No authentication** — this is a personal-use app. No login, no user accounts.
- **No backend database** — everything is IndexedDB. No Postgres, no Supabase, no Firebase.
- **No real-time collaboration** — single user only.
- **No payment/billing** — the user provides their own OpenAI API key.
- **No Google Docs direct integration** — support .docx file upload only. If the user has a Google Doc, they export it as .docx first and then upload.