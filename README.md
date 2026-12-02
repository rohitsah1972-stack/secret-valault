# SecretVault — Private VS Code-Inspired Workspace & Project Documentation Vault

SecretVault is a unified, VS Code Dark+-inspired private workspace built with **React + Vite**, **Node.js + Express**, **MongoDB Community Edition**, **Multer**, and **PDF.js**. It protects all notes, code files, and uploaded project documentation behind a single **secret-code-only** session gate (no user registration or login accounts).

---

## Features

### 1. Dontpad-Style Shared Secret Workspaces
- **Create New Workspace**: Manually choose any custom secret code (`POST /api/auth/create`). Rejects taken codes (`409 Conflict`) and creates an isolated independent workspace if available.
- **Open Existing Workspace**: Enter an existing secret code (`POST /api/auth/unlock`). Returns an error if no workspace exists for that code (never auto-creates on unknown codes).
- **Shared Access & Real-Time Sync (Socket.IO)**: Multiple friends entering the same secret code access the same workspace simultaneously, see connected participant count (`N online`), and receive live updates for note editing (with 3-way line-aware merge for simultaneous edits) and file/folder changes.
- **Share Code**: Copy the active workspace secret code from the status bar to share with friends.
- **Security**: Workspace codes are stored as HMAC-SHA256 keyed hashes (`Workspace.codeHash`), all records and stored files are isolated by `workspaceId`, every API and Socket.IO connection validates the `HttpOnly` `sv_session` cookie in MongoDB, and auth/API routes are rate-limited via `express-rate-limit`.

### 2. VS Code-Inspired Explorer & Notes/Code Editor
- **Notes & Code** section in the Explorer sidebar:
  - Create folders, Markdown notes, and code files.
  - Edit in the built-in line-numbered monospace editor with `Ctrl+S` save and Markdown preview toggle.
  - Right-click context menu: Open, New File Here, New Subfolder, Rename, Copy name, Delete.

### 3. Project Documentation & Multi-Type Upload
- **Project Documentation** section in the Explorer sidebar:
  - Organize documents by project folder (e.g., `Lung Cancer Detection`, `Influencer ROI Estimator`, `React Projects`, or custom nested folders).
  - **Drag-and-drop or browse** for:
    - **PDFs** (`.pdf`)
    - **Word & Presentation Docs** (`.doc`, `.docx`, `.rtf`, `.odt`, `.ppt`, `.pptx`)
    - **Images** (`.png`, `.jpg`, `.jpeg`, `.webp`, `.gif`, `.svg`, `.bmp`)
    - **Text & Code Files** (`.txt`, `.md`, `.csv`, `.json`, `.log`, `.js`, `.jsx`, `.ts`, `.tsx`, `.py`, `.html`, `.css`, `.xml`, `.yaml`, `.sql`, etc.)
    - **Entire Folders** (recursively traverses dropped folders or `webkitdirectory` selection and preserves nested subfolders).
  - Live upload progress bar, file name & size display, file type and size validation (max `50 MB` per file), and clear success/error feedback.
  - Files are stored permanently on server disk (`server/storage/documents/`) while metadata is stored in MongoDB.

### 4. In-App Editor Tabs & Viewers
- Clicking any file opens it in a separate **Editor Tab** without leaving the workspace:
  - **PDF Viewer (PDF.js)**: Zoom in/out, reset zoom, previous/next page, direct page number input, fullscreen reading mode, and original PDF download.
  - **Word Document Viewer**: Renders `.docx` files cleanly in-app via Mammoth HTML conversion, plus original file download for `.doc`/`.docx`/`.ppt`/`.pptx`.
  - **Image Viewer**: Zoom in/out, rotate 90°, reset, fullscreen, and download.
  - **Text/Code Viewer & Editor**: View, edit, and save uploaded `.txt`/`.md`/code files directly back to server storage.
- Right-click context menu on every document: **Open**, **Rename**, **Download**, **Copy file name**, **Delete**.

---

## Project Structure

```text
SecretVault/
├── client/                     # React + Vite frontend
│   ├── src/
│   │   ├── components/
│   │   │   ├── CodeEditorPane.jsx
│   │   │   ├── ContextMenu.jsx
│   │   │   ├── DocViewerPane.jsx
│   │   │   ├── EditorTabs.jsx
│   │   │   ├── ExplorerSidebar.jsx
│   │   │   ├── FileIcon.jsx
│   │   │   ├── ImageViewerPane.jsx
│   │   │   ├── PdfViewerPane.jsx
│   │   │   ├── PromptModal.jsx
│   │   │   ├── UploadModal.jsx
│   │   │   └── VaultLockScreen.jsx
│   │   ├── services/api.js
│   │   ├── utils/
│   │   │   ├── dropHelpers.js
│   │   │   └── treeUtils.js
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   └── vite.config.js
├── server/                     # Node.js + Express + MongoDB backend
│   ├── src/
│   │   ├── middleware/auth.js
│   │   ├── models/
│   │   │   ├── DocumentFile.js
│   │   │   ├── ProjectFolder.js
│   │   │   ├── Session.js
│   │   │   └── WorkspaceItem.js
│   │   ├── routes/
│   │   │   ├── auth.js
│   │   │   ├── documents.js
│   │   │   ├── folders.js
│   │   │   └── workspace.js
│   │   ├── utils/
│   │   │   ├── fileTypes.js
│   │   │   └── seed.js
│   │   ├── app.js
│   │   └── index.js
│   ├── storage/documents/      # Persistent server file storage
│   ├── tests/api.test.js       # End-to-end API integration tests
│   └── .env.example
└── package.json
```

---

## MongoDB Metadata Schema (`DocumentFile`)

| Field | Type | Description |
| --- | --- | --- |
| `fileId` | String (UUID) | Unique document / PDF ID |
| `originalFilename` | String | Original uploaded filename |
| `displayFilename` | String | Editable display name shown in Explorer & tabs |
| `fileSize` | Number | File size in bytes |
| `mimeType` | String | Resolved MIME type |
| `extension` | String | Lowercase file extension |
| `category` | String | `pdf`, `doc`, `image`, `text`, or `presentation` |
| `projectFolder` | String | Project folder path (supports nested subfolders) |
| `uploadDate` | Date | Upload timestamp |
| `storagePath` | String | Persistent file path on server disk |

---

## API Endpoints

All endpoints below (except `/api/health` and `/api/auth/*`) require a valid `sv_session` secret-code session cookie.

### Authentication & Shared Workspaces
- `POST /api/auth/create` — Create a new isolated workspace with a manual `secretCode` (`409` if already taken)
- `POST /api/auth/unlock` — Open an existing workspace by `secretCode` (`401` if unknown; never auto-creates)
- `GET /api/auth/session` — Check current vault session and `workspaceId`
- `POST /api/auth/lock` — Destroy session and clear cookie

### Project Folders
- `GET /api/folders` — List project folders
- `POST /api/folders` — Create a project folder or subfolder
- `PATCH /api/folders/rename` — Rename folder and update nested document paths
- `DELETE /api/folders` — Delete folder, subfolders, and contained files

### PDFs & Project Documents (`/api/documents/*` and `/api/pdfs/*`)
- `POST /api/documents/upload` — Upload multiple files or folder contents (`files` + `projectFolder` + `relativePaths`)
- `GET /api/documents` — List uploaded documents (optional `projectFolder`, `category`, `search`)
- `GET /api/documents/:id/preview` — Stream file inline (supports HTTP `Range` requests)
- `GET /api/documents/:id/download` — Download original file
- `GET /api/documents/:id/docx-html` — Render `.docx` file to HTML for in-app reading
- `GET /api/documents/:id/text` — Read text/code file content
- `PUT /api/documents/:id/content` — Save edits to text/code file content
- `PATCH /api/documents/:id/rename` — Rename `displayFilename`
- `DELETE /api/documents/:id` — Delete MongoDB record and disk file

### Workspace (Notes & Code Editor)
- `GET /api/workspace` — List notes, code files, and folders
- `POST /api/workspace/items` — Create note, code file, or folder
- `PUT /api/workspace/items/:itemId` — Save file content
- `PATCH /api/workspace/items/:itemId/rename` — Rename item
- `DELETE /api/workspace/items/:itemId` — Delete item or folder tree

---

## Setup & Running Locally

### 1. Prerequisites
- Node.js 18+
- MongoDB Community Edition running locally on `127.0.0.1:27017`

### 2. Configure Environment
Copy `server/.env.example` to `server/.env` (already pre-configured for local development):
```env
PORT=5050
MONGO_URI=mongodb://127.0.0.1:27017/secretvault
VAULT_SECRET_CODE=vault-2026
SESSION_SECRET=change-this-session-signing-secret
CLIENT_ORIGIN=http://localhost:5173
MAX_FILE_SIZE_MB=50
```

### 3. Install Dependencies
```bash
npm run install:all
```

### 4. Run Backend & Frontend (Development)
In two terminals from `E:\SecretVault`:
```bash
npm run dev:server
```
```bash
npm run dev:client
```
Open `http://localhost:5173` and enter the secret code (`vault-2026` by default).

### 5. Run Production Build (Single Server)
```bash
npm run build:client
npm start
```
Then open `http://localhost:5050`.

### 6. Run API Integration Tests
```bash
npm test --prefix server
```
