# AI Interview Generator

An AI-powered interview preparation platform that helps users practice technical and HR interviews using personalized questions generated from their resume and job description.

## Features

- Upload resume (PDF)
- AI-generated interview questions
- Job description analysis
- Personalized interview experience
- AI-based answer evaluation and feedback
- Skill gap analysis
- Download interview report as PDF
- User authentication
- Interview history

## Tech Stack

### Frontend
- React
- Vite
- Tailwind CSS
- React Router
- Axios

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose

### AI & Utilities
- Google Gemini API
- Zod
- Puppeteer
- PDF Parser

## Installation

### Clone the repository

```bash
git clone https://github.com/yourusername/ai-interview-generator.git
```

### Install dependencies

Frontend

```bash
cd frontend
npm install
npm run dev
```

Backend

```bash
cd backend
npm install
npm run dev
```

## Environment Variables

Create a `.env` file and add:

```env
MONGODB_URI=your_mongodb_connection
JWT_SECRET=your_secret
GEMINI_API_KEY=your_api_key
```

## Project Structure

```
frontend/
backend/
```

## Future Improvements

- Voice-based interviews
- Webcam monitoring
- Interview scheduling
- Multi-language support
- Advanced analytics dashboard

## License

MIT