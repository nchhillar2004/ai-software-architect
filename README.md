# AI Software Architect

AI Software Architect helps turn a software idea into a complete project plan.

Users can:

- Create an account
- Enter a project idea
- Answer four simple questions
- Generate requirements and architecture
- View technology options, database design, file structure, roadmap, and SRS
- Ask AI to update the project plan
- Save and delete projects

## How It Works

1. Enter an idea.
2. AI asks four important questions.
3. Answer the questions.
4. AI creates the complete project plan.
5. Review or edit the plan using simple text commands.

## Built With

- Next.js
- React
- TypeScript
- Tailwind CSS
- MongoDB and Mongoose
- Google Gemini API
- JWT authentication
- Zod

## Setup

### 1. Clone the project

```bash
git clone https://github.com/nchhillar2004/ai-software-architect.git
cd ai-software-architect
npm install
```

### 2. Create environment variables

Copy `.env.example` to `.env.local`:

```bash
cp .env.example .env.local
```

Add these values:

```env
MONGODB_URI=your_mongodb_connection_string
GEMINI_API_KEY=your_gemini_api_key
JWT_SECRET=your_secret_key
```

Use a strong random value for `JWT_SECRET`.

### 3. Run the app

```bash
npm run dev
```

Open `http://localhost:3000`.

## Build

```bash
npm run lint
npm run build
npm start
```

## Deployment

The project can be deployed on Vercel.

Add `MONGODB_URI`, `GEMINI_API_KEY`, and `JWT_SECRET` in:

**Vercel → Project → Settings → Environment Variables**

For GitHub Actions deployment, add these secrets:

- `VERCEL_TOKEN`
- `VERCEL_ORG_ID`
- `VERCEL_PROJECT_ID`
