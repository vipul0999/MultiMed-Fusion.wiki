# Deployment Document

## First Page Information

Group Topic: MultiMed Fusion

Group Number: 03

Member Names: 
- Vipul Kale
- Saisrinivas Kanneganti
- Charan Reddy Chilipireddy
- Anil Panday

## Deployment Overview

This project will be deployed using:

- Frontend: Vercel
- Backend: Render Web Service
- Database: Render PostgreSQL

## Requirements for Deploying the Code

### Accounts and Services Required

- A Vercel account
- A Render account
- A GitHub repository for both frontend and backend code
- A Render PostgreSQL database
- Environment variable values for the backend
- Environment variable values for the frontend

### Software/Project Requirements

- Backend code pushed to a Git repository
- Frontend code pushed to a Git repository
- `requirements.txt` present for the backend
- `package.json` present for the frontend
- A production-ready `.env` configuration
- PostgreSQL database credentials from Render

## Production Deployment Steps

## 1. Deploy the Database on Render

1. Log in to Render.
2. Create a new PostgreSQL database.
3. Choose the database name, user, region, and plan.
4. After creation, copy the following values from Render:
   - database name
   - username
   - password
   - host
   - port
   - internal/external database URL if provided

These values will be used in the backend environment variables.

## 2. Deploy the Backend on Render

1. Push the backend project to GitHub.
2. In Render, create a new Web Service.
3. Connect the backend GitHub repository.
4. Set the root directory to the backend project if needed.
5. Use the following deployment settings:

- Runtime: Python
- Build command:

```bash
pip install -r requirements.txt
python manage.py migrate
```

- Start command:

```bash
gunicorn backend.wsgi:application
```

6. Add backend environment variables in Render.

Recommended production environment variables:

```env
DJANGO_SETTINGS_MODULE=backend.settings
SECRET_KEY=replace_with_a_secure_secret
POSTGRES_DB=your_render_db_name
POSTGRES_USER=your_render_db_user
POSTGRES_PASSWORD=your_render_db_password
POSTGRES_HOST=your_render_db_host
POSTGRES_PORT=5432
EMAIL_HOST_USER=your_email@example.com
EMAIL_HOST_PASSWORD=your_email_app_password
LLM_PROVIDER=gemini
GEMINI_API_KEY=your_gemini_key
GEMINI_MODEL=models/gemini-2.5-flash-lite
```

7. Deploy the backend service.
8. After deployment, test the backend URL in the browser.

Examples:

- API root: `https://your-render-service.onrender.com/`
- Swagger docs: `https://your-render-service.onrender.com/ctf/swagger/`

## 3. Deploy the Frontend on Vercel

1. Push the frontend project to GitHub.
2. Log in to Vercel.
3. Import the frontend repository.
4. If needed, set the root directory to the frontend project.
5. Vercel should detect the app as a Vite/React project automatically.
6. Set the frontend environment variable:

```env
VITE_API_BASE_URL=https://your-render-service.onrender.com
```

7. Deploy the frontend.
8. Open the Vercel URL and verify the site loads.

## 4. Connect Frontend and Backend

After both services are deployed:

1. Copy the Render backend URL.
2. Set `VITE_API_BASE_URL` in Vercel to that backend URL.
3. Redeploy the frontend if Vercel does not do it automatically.
4. Test that frontend requests reach the backend.

## Important Deployment Notes

- The backend currently uses PostgreSQL, so Render PostgreSQL must be available before the backend starts.
- The backend loads secrets from environment variables, so production secrets should never be committed to Git.
- The frontend only needs the backend base URL in its environment variables.
- If email verification or password reset is used in production, the SMTP credentials must be valid.
- If AI-backed features are used in production, the Gemini or OpenAI API key must be valid.

## Developer Production Checklist

- Create Render PostgreSQL database
- Add database credentials to backend environment variables
- Create Render backend web service
- Run backend migrations during deployment
- Confirm backend is publicly reachable
- Create Vercel frontend project
- Add `VITE_API_BASE_URL` to Vercel
- Confirm frontend can reach backend
- Test login, routing, and API calls after deployment

## Summary

To deploy this project to production, a developer must first create the PostgreSQL database on Render, then deploy the Django backend on Render, and finally deploy the React frontend on Vercel. The most important part of deployment is correctly configuring environment variables so the backend can connect to the database and the frontend can connect to the backend.
