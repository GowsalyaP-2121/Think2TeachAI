# Think2TeachAI

Think2TeachAI is a frontend application designed to support interactive learning experiences. It is built with Vite, TypeScript, React, Tailwind CSS, and shadcn-ui components. The project includes Supabase functions and database migrations for backend integrations.

## Features

- Interactive learning modules and quizzes
- User profile and progress tracking
- AI-assisted chat and quiz generation functions (Supabase edge functions)
- Responsive UI built with shadcn-ui and Tailwind CSS

## Repository layout

- `think2teachai/` - frontend application (Vite + React + TypeScript)
- `think2teachai/src/` - source code
- `think2teachai/public/` - static assets
- `think2teachai/supabase/` - Supabase functions and migrations

## Prerequisites

- Node.js (LTS recommended)
- npm (or pnpm/yarn)
- Git

## Quick start (local development)

```sh
# Clone the repository
git clone https://github.com/GowsalyaP-2121/Think2TeachAI.git

# Change to the frontend project directory
cd Think2TeachAI/think2teachai

# Install dependencies
npm install

# Start the development server
npm run dev
```

Open http://localhost:5173 (or the address shown by Vite) to view the app.

## Deployment

This project can be deployed to services that support static sites and serverless functions. Update the project settings on your chosen platform and point the deployment target to the `think2teachai` folder.

## Contributing

Contributions are welcome. Please open issues for bugs or feature requests and submit pull requests for proposed changes.

## License

Specify your license here (for example, MIT). If no license is specified, assume all rights are reserved.
