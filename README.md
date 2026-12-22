# VOXTRAIL AI

Voice-first field sales and support logger.

## Stack
- React, TypeScript, Vite, Recharts, Lucide
- Express and TypeScript API
- Supabase Auth, PostgreSQL, Storage, and Row Level Security
- OpenAI Whisper and structured chat extraction

## Local setup
1. Create a Supabase project.
2. Run `supabase/schema.sql` in the Supabase SQL editor.
3. Copy `.env.example` to `.env` and add the Supabase project URL and anon key.
4. Copy `server/.env.example` to `server/.env` and add the Supabase URL, service-role key, and optional OpenAI key.
5. Install and run:

```sh
npm install
npm run dev
cd server
npm install
npm run dev
```

Frontend: `http://localhost:5173`  
API: `http://localhost:4000`

## AI configuration
Set `OPENAI_API_KEY` in `server/.env` to enable Whisper transcription and structured extraction. Without a key, the API returns an explicit configuration error; it never labels missing processing as successful.

## Supabase authentication
Enable Email authentication in Supabase. Configure the site URL and password-reset redirect URL for the frontend.

## Production deployment
Deploy the Vite `dist` directory to a static host, set frontend environment variables, deploy the Express server to Node hosting, and set server secrets through the hosting provider. Restrict Supabase Storage access with RLS and signed URLs.
