# HomeVault

A web application for managing personal and family documents with controlled access and secure document storage.

## Key Features

- User registration and authentication
- Personal and family document management
- Controlled document sharing
- Document upload and retrieval
- Organized document access

## Tech Stack

- HTML5
- CSS3
- JavaScript
- Firebase Authentication
- Cloud Firestore
- Firebase Security Rules
- Firebase Hosting
- Supabase Storage

## Project Link

**Live Application:** https://homevault-3d291.web.app/index.html
## Screenshots

<img width="1901" height="905" alt="image" src="https://github.com/user-attachments/assets/e61b219b-875e-4745-90c4-44b2ec5210b0" />


## Technical Overview

HomeVault uses Firebase for authentication, database management, security rules and hosting, along with Supabase Storage for document storage.

- **Firebase Authentication:** User login and registration.
- **Cloud Firestore:** Application and document metadata.
- **Firebase Security Rules:** Data access restrictions.
- **Supabase Storage:** Uploaded document storage.
- **Firebase Hosting:** Web application deployment.

### Project Structure

| File / Folder | Description |
|---|---|
| `assets/` | Logos and images |
| `css/` | Application stylesheets |
| `docs/` | Project documentation |
| `js/` | Application scripts |
| `index.html` | Main application page |
| `firebase.json` | Hosting configuration |
| `firestore.rules` | Database access rules |
| `firestore.indexes.json` | Database index definitions |
| `package.json` | Project scripts and dependencies |
| `package-lock.json` | Locked dependency versions |
| `vite.config.js` | Vite configuration |
| `.gitignore` | Git exclusion rules |
| `.env.example` | Environment variable template |

## Testing & Documentation

Requirement-based manual testing covering functional, UI, security and usability aspects. Project diagrams and supporting documentation were also prepared.

## Workflow

1. Register or log in through Firebase Authentication.
2. Access the dashboard to manage documents.
3. Upload documents to Supabase Storage.
4. Manage document-related data through Cloud Firestore.
5. Access restrictions are enforced through security rules.
6. The application is hosted on Firebase Hosting.
