# AI-Powered Personal Knowledge Manager

An intelligent, full-stack **MERN application** for managing personal notes, documents, and ideas. The app integrates with the **OpenAI API** to automatically **summarize content**, **generate tags**, and **enable smart semantic search**.

Think of it as a mix between **Notion**, **Evernote**, and **ChatGPT** for personal knowledge management.

---

## Features

### Core Features

* **User Authentication**

  * Sign up, login, logout using JWT authentication
  * Secure password hashing with `bcrypt`
  * Role-based access (Admin, User)

* **CRUD Operations for Notes**

  * Create, view, update, and delete notes
  * Rich-text or plain text content support
  * File upload support for `.txt` and `.pdf`

* **AI-Powered Enhancements**

  * Automatic **summaries** for long notes
  * **Auto-tagging** of notes by topic
  * **Smart search** using natural language queries
  * Insight generation for groups of notes

* **Real-Time Search and Filtering**

  * Search by keywords, tags, or semantic meaning
  * AI-driven search powered by OpenAI embeddings

* **Responsive UI**

  * Built with React and Tailwind CSS
  * Mobile-friendly, modern, and clean design

---

## Tech Stack

| Layer                     | Technology                                 |
| ------------------------- | ------------------------------------------ |
| **Frontend**              | React, Tailwind CSS, Redux Toolkit         |
| **Backend**               | Node.js, Express                           |
| **Database**              | MongoDB Atlas                              |
| **Authentication**        | JWT, bcrypt                                |
| **AI Integration**        | OpenAI API (GPT-4, embeddings)             |
| **Deployment**            | Vercel (Frontend), Render/Heroku (Backend) |
| **Optional File Storage** | AWS S3 or Cloudinary                       |

---

## Project Structure

```
├── client/               # React frontend
│   ├── src/
│   │   ├── components/   # Reusable UI components
│   │   ├── pages/        # Page-level components (Login, Dashboard)
│   │   ├── redux/        # Redux state management
│   │   └── utils/        # Helper functions
│   └── public/
│
├── server/               # Node.js backend
│   ├── controllers/      # Route controllers
│   ├── models/           # Mongoose schemas
│   ├── routes/           # API route definitions
│   ├── middlewares/      # Auth & error handling
│   └── utils/            # OpenAI API integration
│
└── README.md
```

---

## Installation

### Prerequisites

* Node.js v18+
* MongoDB Atlas account (or local MongoDB)
* OpenAI API key
* (Optional) AWS or Cloudinary account for file uploads

### 1. Clone the repository

```bash
git clone https://github.com/your-username/ai-knowledge-manager.git
cd ai-knowledge-manager
```

### 2. Install dependencies

#### Backend

```bash
cd server
npm install
```

#### Frontend

```bash
cd ../client
npm install
```

### 3. Setup environment variables

Create a `.env` file in the `server` folder with the following:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
OPENAI_API_KEY=your_openai_api_key
```

For the `client` folder (if needed):

```env
VITE_API_URL=http://localhost:5000
```

### 4. Run the development servers

#### Backend

```bash
cd server
npm run dev
```

#### Frontend

```bash
cd client
npm run dev
```

---

## Usage

1. **Register or login** with your email.
2. **Create a new note** by typing or uploading a file.
3. The backend sends the note content to **OpenAI** for:

   * Summary generation
   * Auto-tagging
4. **Search your notes** using either:

   * Regular keyword search
   * Natural language queries powered by AI
5. View AI-generated **insights** across multiple notes.

---

## API Endpoints

| Method | Endpoint             | Description               |
| ------ | -------------------- | ------------------------- |
| POST   | `/api/auth/register` | Register a new user       |
| POST   | `/api/auth/login`    | Login user                |
| GET    | `/api/notes`         | Fetch all notes           |
| POST   | `/api/notes`         | Create a new note         |
| PUT    | `/api/notes/:id`     | Update a note             |
| DELETE | `/api/notes/:id`     | Delete a note             |
| GET    | `/api/search`        | Search notes (AI-powered) |

---

## Roadmap

* [x] User authentication (JWT)
* [x] CRUD for notes
* [x] AI summarization and tagging
* [ ] Smart semantic search with OpenAI embeddings
* [ ] File upload (AWS/Cloudinary)
* [ ] Collaborative workspaces for teams
* [ ] Export notes as Markdown or PDF
* [ ] Voice note transcription via OpenAI Whisper API

---

## Deployment

**Frontend:** Vercel

```bash
npm run build
vercel deploy
```

**Backend:** Render or Heroku

```bash
git push render main
```

---

## Contributing

Pull requests are welcome. For major changes, please open an issue first
to discuss what you would like to change.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## License

Distributed under the MIT License. See `LICENSE` for more information.

---

## Acknowledgments

* [OpenAI](https://openai.com/) for AI APIs
* [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) for database hosting
* [Tailwind CSS](https://tailwindcss.com/) for modern styling
* [Vercel](https://vercel.com/) for frontend deployment
