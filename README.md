# Restaurante Menu

Digital restaurant menu system: a customer-facing menu interface plus an
Express API backed by Supabase/PostgreSQL.

> Cardápio digital de restaurante: interface do cliente + API Express com Supabase/PostgreSQL.

## Structure

- restaurante-frontend/ — menu interface (HTML, CSS, JavaScript)
- restaurante-backend/ — Node.js + Express API (Supabase, PostgreSQL, CORS)

## Run the backend

cd restaurante-backend
npm install
node index.js

Then open the front-end files in restaurante-frontend/ in a browser.
The backend expects its Supabase/PostgreSQL credentials in environment
variables — never commit real keys.
